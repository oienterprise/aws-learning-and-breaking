# AWS — Learning by Building (and Breaking) Things

I'm learning AWS and DevOps by getting my hands dirty in the console rather than just reading about it. This repo is one of those sessions, exactly as it happened — mistakes included.

I sat down with two goals: get a web server running behind a load balancer, then build my own VPC from scratch instead of relying on the default one AWS gives you. Both in the Europe (Stockholm) region, `eu-north-1`:

1. **An EC2 web server behind an Application Load Balancer** in the default VPC — Apache installed automatically with user data, a target group with health checks, and both targets reporting Healthy.
2. **A custom VPC built from scratch** (`demo-vpc`) — two public and two private subnets, an Internet Gateway, a NAT Gateway with an Elastic IP, separate route tables, and security groups for SSH/HTTP and bastion access.

Fair warning: this is not a polished "everything worked first time" write-up, because it didn't. I created a security group in the wrong VPC. I typed a subnet CIDR that would have overlapped another subnet. I left Availability Zones to chance and they landed wherever AWS felt like putting them. The screenshots caught all of it, so I've kept them in and explained what each mistake taught me — honestly, that's where most of the learning happened. If you're learning AWS too, maybe you'll spot your own mistakes in mine.

![Architecture overview](screenshots/architecture.png)

## What I built

| Component | Configuration |
| --- | --- |
| Region | Europe (Stockholm), `eu-north-1` |
| Web server | EC2 with Apache (`httpd`), installed and started by user data |
| Load balancer | `demo-alb`, internet-facing Application Load Balancer, HTTP 80 |
| Target group | `demo-tg`, instance targets on port 80, health check `GET /`, success code 200 — 2 targets, both Healthy |
| VPC | `demo-vpc`, IPv4 CIDR `10.0.0.0/16`, DNS resolution enabled |
| Public subnets | `publicsubnetA` `10.0.0.0/24` (eu-north-1a), `publicsubnetb` `10.0.1.0/24` (eu-north-1b) |
| Private subnets | `privatesubnetb` `10.0.32.0/20` (eu-north-1a), `privatesubneta` `10.0.16.0/20` (eu-north-1c) |
| Internet Gateway | `demo-igw`, attached to `demo-vpc` |
| NAT Gateway | `demo-ngw` in `publicsubnetA`, with an Elastic IP |
| Route tables | `publicroutetable` → Internet Gateway, `privateroutetable` → NAT Gateway |
| Security groups | `ssh-http-sg` (SSH/HTTP access), `ssh-bastion` (bastion access) |
| Key pair | `ec2-vpc`, RSA, `.pem` format |

---

## Part 1 — EC2 web server behind a load balancer

### Step 1 — Launch EC2 with user data

Instead of SSH-ing in and installing a web server by hand, I used EC2 **user data** so the instance configured itself on first boot: update the packages, install Apache (`httpd`), start it, enable it on boot, and write a simple page that includes the instance's own hostname. Including the hostname is what makes it possible to tell which server answered a request later. The script is in [`user-data.sh`](user-data.sh).

```bash
#!/bin/bash

yum update -y
yum install -y httpd

systemctl start httpd
systemctl enable httpd

echo "<h1>Hello engineer from $(hostname -f)</h1>" > /var/www/html/index.html
```

![EC2 user data installing Apache](screenshots/01-ec2-user-data-httpd.png)

Opening the instance's public IP in a browser confirmed Apache was serving the page — "Hello engineer from ip-172-31-39-238…", with the `172.31.x.x` address showing this instance was running in the default VPC.

![The Hello engineer page served by Apache](screenshots/02-hello-engineer.png)

### Step 2 — Create the target group

For the load balancer I created a target group, `demo-tg`, for instance targets on HTTP port 80. The health check settings matter as much as the port: the load balancer only sends traffic to targets that pass, so I reviewed them before creating it — HTTP health checks on path `/`, every 30 seconds, 5-second timeout, 5 consecutive successes to mark a target healthy, 2 failures to mark it unhealthy, and success code 200.

![Target group and health check settings](screenshots/03-target-group-review.png)

### Step 3 — Create the Application Load Balancer

I created an internet-facing Application Load Balancer, `demo-alb`. A load balancer is not usable the second you create it — it sits in **Provisioning** state first, which is worth knowing before you start debugging a DNS name that does not answer yet.

![demo-alb provisioning](screenshots/04-demo-alb-provisioning.png)

### Step 4 — Check target health

Once everything was up, the target group showed **2 total targets, 2 Healthy, 0 Unhealthy** — the load balancer had working servers behind it and health checks were passing.

![Both targets healthy in demo-tg](screenshots/05-targets-healthy.png)

---

## Part 2 — Building my own VPC

The load balancer setup ran in the default VPC, which AWS builds for you. The second part of the session was building the network myself so I understood what the default VPC had been hiding: subnets, gateways, route tables and security groups, and how they fit together.

### Step 5 — Create the subnets

I created `demo-vpc` with a `10.0.0.0/16` CIDR range and split it into four subnets: two public (for anything that needs direct internet access) and two private (for workloads that should not be reachable from the internet). The final layout was:

| Subnet | CIDR | Availability Zone |
| --- | --- | --- |
| `publicsubnetA` | `10.0.0.0/24` | eu-north-1a |
| `publicsubnetb` | `10.0.1.0/24` | eu-north-1b |
| `privatesubnetb` | `10.0.32.0/20` | eu-north-1a |
| `privatesubneta` | `10.0.16.0/20` | eu-north-1c |

This screenshot catches me mid-creation of the fourth subnet — and it is one of the mistakes discussed below, because the CIDR typed in at that moment (`10.0.0.0/20`) would have overlapped the public subnets.

![Creating the fourth subnet](screenshots/06-create-subnets.png)

### Step 6 — Security group and key pair

I created a security group, `ssh-http-sg`, described as "allows ssh/http access", with two inbound rules (SSH and HTTP). I also created an RSA key pair, `ec2-vpc`, in `.pem` format for SSH access — the private key downloads once, at creation, and AWS does not keep a copy, so it has to be stored somewhere safe straight away.

![ssh-http-sg created](screenshots/07-security-group-wrong-vpc.png)

![Creating the ec2-vpc key pair](screenshots/08-create-key-pair.png)

The security group screenshot is the second mistake in this repo: it was created in the **default VPC**, not in `demo-vpc`. Security groups belong to one VPC and cannot be moved, so it had to be recreated in the right VPC later (Step 10).

### Step 7 — Internet Gateway

Public subnets are only "public" if they have a route to the internet. I created an Internet Gateway, `demo-igw`, and attached it to `demo-vpc`. Attaching the gateway is a separate step from creating it — an unattached gateway does nothing.

![Internet Gateway attached to demo-vpc](screenshots/09-internet-gateway-attached.png)

### Step 8 — Route tables

Each subnet type got its own route table. First I associated both public subnets with `publicroutetable`:

![Associating the public subnets with the public route table](screenshots/10-public-subnet-associations.png)

Then I confirmed the public route table's routes: `0.0.0.0/0` (everything external) via the Internet Gateway, and `10.0.0.0/16` local for traffic inside the VPC.

![Public route table routing via the Internet Gateway](screenshots/11-public-route-table.png)

The private subnets were associated with `privateroutetable`, whose external route points at the NAT Gateway instead of the Internet Gateway — outbound-only internet access for private resources, with no way for the internet to initiate a connection back in.

![Private route table updated](screenshots/13-private-route-table.png)

### Step 9 — NAT Gateway and Elastic IP

I created the NAT Gateway, `demo-ngw`, in `publicsubnetA` — a NAT Gateway has to live in a public subnet, because it needs its own route to the Internet Gateway to forward traffic for the private subnets. The console is explicit about the cost: a NAT Gateway is charged for every hour it exists, even with no traffic, plus per GB processed. That warning is the reason cleanup (below) matters.

![NAT Gateway created, with the AWS cost warning](screenshots/12-nat-gateway-created.png)

A public NAT Gateway needs an Elastic IP, so I allocated one for it:

![Elastic IP allocated for the NAT Gateway](screenshots/14-elastic-ip.png)

Like the load balancer, the NAT Gateway took time to become **Available**, with the Elastic IP attached as its public address and a private address inside `publicsubnetA`.

![NAT Gateway available](screenshots/18-nat-gateway-available.png)

### Step 10 — Security groups in the right VPC, and the final picture

With the network in place, I recreated the security groups inside `demo-vpc`: `ssh-http-sg` for SSH/HTTP access and `ssh-bastion` for bastion access, alongside the VPC's default group. Filtering the list by the `demo-vpc` ID is how I verified these groups really belonged to the new VPC this time.

![Security groups inside demo-vpc](screenshots/17-security-groups-in-demo-vpc.png)

The VPC details page confirmed the end state — `demo-vpc` Available, `10.0.0.0/16`, DNS resolution enabled (DNS hostnames were left disabled, so instances would not get public DNS names; worth enabling if you want to reach instances by name).

![demo-vpc details](screenshots/15-demo-vpc-details.png)

Finally, the VPC resource map showed the whole build connected up: four subnets, the public and private route tables, and the two gateways (`demo-igw` and `demo-ngw`) as the network connections.

![VPC resource map](screenshots/16-vpc-resource-map.png)

---

## Things I got wrong (and what they taught me)

### 1. A security group in the wrong VPC

My first `ssh-http-sg` was created in the default VPC — the same VPC the load balancer was in — because that is where the console was pointing when I created it. Security groups are scoped to a single VPC: they cannot be moved or shared between VPCs, and an instance in `demo-vpc` simply cannot use a group from another VPC. The fix was to recreate it inside `demo-vpc`. **Lesson: check which VPC you are in before creating anything. The console will happily create resources in the wrong network.**

### 2. A subnet CIDR that overlapped

While creating the fourth subnet I typed `10.0.0.0/20` for a private subnet. That range starts at the same address as `publicsubnetA` (`10.0.0.0/24`) and covers both public subnets — subnet CIDRs inside a VPC cannot overlap, so it could never have worked. The final private subnets use `10.0.16.0/20` and `10.0.32.0/20`, clear of the public `/24`s. The same screenshot shows the name field and the Name tag disagreeing ("private" vs `privatesubneta`), another sign I was rushing the form. **Lesson: plan the CIDR layout on paper before opening the console, and read the form back before submitting.**

### 3. Availability Zones left on "No preference"

I left the Availability Zone on "No preference" when creating subnets, and AWS spread them out for me — but not the way the names suggest. `privatesubneta` landed in eu-north-1c and `privatesubnetb` in eu-north-1a, so the "a" public and private subnets are not in the same AZ. For a design where each AZ should hold a matched public/private pair (so a load balancer and its targets can fail over AZ by AZ), that pairing matters. **Lesson: choose the AZ explicitly for every subnet; names do not place resources, settings do.**

### 4. A typo the browser forgave

My user data wrote `<h1>Hello engineer from $(hostname -f)<h1>` — the closing tag is missing its slash. The page still rendered, because browsers are forgiving about unclosed tags, but it was still wrong. The script in this repo has it fixed. **Lesson: "it renders" is not the same as "it is correct", especially with user data, which only runs once at first boot and is easy to forget about.**

### 5. Resources that bill while you are not looking

Both the NAT Gateway and the Elastic IP carry charges while they exist, and the console warns about the NAT Gateway in plain language: hourly, even with no traffic. A learning lab left running over a weekend is real money. **Lesson: cleanup is part of the build, not an afterthought.**

## What I took away from this session

- **User data turns instance setup into code** — the web server installed and configured itself on first boot, identically every time, with no manual SSH session.
- **Health checks decide where traffic goes.** A load balancer is only as good as its target group settings: path, interval, thresholds and success codes all shape how fast failures are detected.
- **"Public" and "private" are routing decisions, not names.** A subnet is public because its route table points at an Internet Gateway, and private because its route table points at a NAT Gateway instead.
- **Gateways have placement rules.** The Internet Gateway attaches to the VPC; the NAT Gateway must sit in a public subnet with an Elastic IP to serve the private ones.
- **Everything is scoped to a VPC** — subnets, route tables and security groups all belong to exactly one, and creating something in the wrong VPC means recreating it, not moving it.
- **CIDR planning and AZ placement are design work.** Overlapping ranges and randomly placed subnets are mistakes the console will not stop you making (or will only stop at the last step).

## Cost notes and cleanup

To tear this down and stop the charges: delete the load balancer and target group, terminate the EC2 instances, delete the NAT Gateway and release its Elastic IP, detach and delete the Internet Gateway, then delete the subnets, route tables, security groups and finally the VPC. The NAT Gateway and Elastic IP are the ones that keep billing if forgotten.

## Where I'm taking this next

- Recreate the whole setup with **Terraform** so the CIDR plan, AZ placement and VPC scoping are explicit in code and reviewable before anything is created.
- Put the load balancer and web servers inside `demo-vpc` across matched public/private subnet pairs, with the instances in private subnets reachable only through the load balancer.
- A bastion host in a public subnet using `ssh-bastion`, with private instances accepting SSH only from the bastion's security group.
- Restrict SSH to my own IP instead of a broad range, and enable VPC Flow Logs for network visibility.

---

*I'm documenting my AWS journey repo by repo — the builds, the breaks and the fixes. More to come as I go deeper.*
