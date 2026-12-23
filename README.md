# AWS — Learning by Building (and Breaking) Things

I'm learning AWS and DevOps by getting my hands dirty in the console. This session had two goals: a web server behind a load balancer, then building my own VPC from scratch instead of using the default one. Europe (Stockholm), `eu-north-1`.

It didn't all work first time — wrong VPC, overlapping CIDR, AZs left to chance. The screenshots caught it, so I kept the mistakes in. That's where the learning was.

![Architecture overview](screenshots/architecture.png)

## What I built

| Component | Configuration |
| --- | --- |
| Web server | EC2 + Apache (`httpd`) via user data |
| Load balancer | `demo-alb`, internet-facing, HTTP 80 |
| Target group | `demo-tg`, health check `GET /`, code 200 — 2 targets Healthy |
| VPC | `demo-vpc`, `10.0.0.0/16` |
| Public subnets | `10.0.0.0/24` (1a), `10.0.1.0/24` (1b) |
| Private subnets | `10.0.16.0/20` (1c), `10.0.32.0/20` (1a) |
| Gateways | `demo-igw` (internet), `demo-ngw` NAT + Elastic IP |
| Route tables | Public → IGW, private → NAT |
| Security groups | `ssh-http-sg`, `ssh-bastion` |
| Key pair | `ec2-vpc`, RSA `.pem` |

---

## Part 1 — EC2 behind a load balancer

**User data** so the instance set itself up on first boot — install Apache, start it, write a page with its own hostname so I could tell which server answered. Script: [`user-data.sh`](user-data.sh)

![EC2 user data installing Apache](screenshots/01-ec2-user-data-httpd.png)

![The Hello engineer page served by Apache](screenshots/02-hello-engineer.png)

**Target group** `demo-tg` — health checks decide where traffic goes, so I reviewed them properly: path `/`, 30s interval, 5s timeout, success code 200.

![Target group and health check settings](screenshots/03-target-group-review.png)

**Load balancer** `demo-alb` — sits in Provisioning first; worth knowing before debugging a DNS name that doesn't answer yet.

![demo-alb provisioning](screenshots/04-demo-alb-provisioning.png)

**Result:** 2 targets, both Healthy.

![Both targets healthy in demo-tg](screenshots/05-targets-healthy.png)

---

## Part 2 — Building my own VPC

The default VPC hides how networking actually works, so I built `demo-vpc` myself: 2 public subnets, 2 private, gateways, route tables, security groups.

**Subnets** — this screenshot catches mistake #2: the CIDR I typed (`10.0.0.0/20`) would have overlapped the public subnets.

![Creating the fourth subnet](screenshots/06-create-subnets.png)

**Security group + key pair** — and mistake #1: `ssh-http-sg` was created in the default VPC, not `demo-vpc`. Security groups can't move between VPCs, so I had to recreate it later.

![ssh-http-sg created](screenshots/07-security-group-wrong-vpc.png)

![Creating the ec2-vpc key pair](screenshots/08-create-key-pair.png)

**Internet Gateway** — creating it isn't enough, it has to be attached to the VPC.

![Internet Gateway attached to demo-vpc](screenshots/09-internet-gateway-attached.png)

**Route tables** — public subnets associated with `publicroutetable`, routing `0.0.0.0/0` via the IGW. Private subnets route via NAT instead: outbound only, nothing can connect back in.

![Associating the public subnets](screenshots/10-public-subnet-associations.png)

![Public route table via Internet Gateway](screenshots/11-public-route-table.png)

![Private route table updated](screenshots/13-private-route-table.png)

**NAT Gateway + Elastic IP** — NAT lives in a public subnet and bills hourly even with no traffic. The console warns you in plain language; cleanup matters.

![NAT Gateway created, with cost warning](screenshots/12-nat-gateway-created.png)

![Elastic IP allocated](screenshots/14-elastic-ip.png)

![NAT Gateway available](screenshots/18-nat-gateway-available.png)

**Security groups redone in the right VPC**, filtered by VPC ID to prove it this time.

![Security groups inside demo-vpc](screenshots/17-security-groups-in-demo-vpc.png)

**Final state** — VPC Available, resource map showing everything connected.

![demo-vpc details](screenshots/15-demo-vpc-details.png)

![VPC resource map](screenshots/16-vpc-resource-map.png)

---

## Things I got wrong

1. **Security group in the wrong VPC.** The console creates resources wherever it's pointing. Check your VPC before creating anything.
2. **Overlapping subnet CIDR.** `10.0.0.0/20` covered both public subnets. Plan CIDRs on paper first.
3. **AZs left on "No preference".** `privatesubneta` landed in 1c, `b` in 1a — names don't place resources, settings do.
4. **Typo the browser forgave.** `<h1>...<h1>` missing its slash. "It renders" isn't "it's correct" — especially user data, which runs once.
5. **Resources that bill while idle.** NAT Gateway + Elastic IP charge while they exist. Cleanup is part of the build.

## What I took away

- User data turns instance setup into code — identical every boot, no manual SSH.
- Health checks decide where traffic goes; path, interval, thresholds all matter.
- "Public" and "private" are routing decisions, not names.
- Gateways have placement rules: IGW attaches to the VPC, NAT sits in a public subnet.
- Everything is scoped to one VPC. Wrong VPC = recreate, not move.

## Cleanup

Delete ALB + target group, terminate instances, delete NAT Gateway + release Elastic IP, detach/delete IGW, then subnets, route tables, security groups, VPC. NAT and EIP are the ones that keep billing if forgotten.

## Where I'm taking this next

- Recreate it all in **Terraform** — CIDRs, AZs and VPC scoping explicit in code
- ALB + instances inside `demo-vpc`, instances private behind the load balancer
- Bastion host with `ssh-bastion`; SSH restricted to my IP
- VPC Flow Logs

---

*Documenting my AWS journey repo by repo — builds, breaks and fixes.*
