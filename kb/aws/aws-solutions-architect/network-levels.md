# Network levels: what sits where and what filters it

This file covers how the AWS network is put together, level by level from the edge to the data: what each level contains, what connects to what, and which network controls work there.

[security-checks.md](security-checks.md) explains the three kinds of check and where each one sits. This file takes the **network** kind in depth. The identity and detect-and-audit checks stay there, and each level's section in that file points here.

## How the levels nest

Each box contains the next. The VPC spans every AZ in the Region, and a subnet lives in exactly one AZ. The regional services and API Gateway sit in the Region but outside the VPC. A load balancer is created in the VPC and has a node in a subnet of each AZ you enable.

```mermaid
flowchart TB
    subgraph REGION["Region"]
        SVC["Regional services, outside the VPC<br/>S3, DynamoDB, KMS, Secrets Manager"]
        APIGW["API Gateway<br/>outside the VPC, no security group"]
        subgraph VPC["VPC (spans every AZ in the Region)"]
            IGW["Internet gateway<br/>attached to the VPC"]
            LB["Load balancer<br/>created in the VPC<br/>one node per enabled AZ"]
            subgraph AZA["Availability Zone A"]
                PUBA["Public subnet<br/>route to the internet gateway"]
                PRIVA["Private subnet<br/>route to a NAT gateway<br/>ENIs with security groups"]
            end
            subgraph AZB["Availability Zone B"]
                PUBB["Public subnet<br/>route to the internet gateway"]
                PRIVB["Private subnet<br/>route to a NAT gateway<br/>ENIs with security groups"]
            end
        end
    end
    SVC ~~~ VPC
    APIGW ~~~ VPC
    IGW --- PUBA
    IGW --- PUBB
    LB -.- PUBA
    LB -.- PUBB
    PUBA ~~~ PRIVA
    PUBB ~~~ PRIVB
```

## Above the network

Organizations and accounts hold no network of their own. They decide who can build one.

- **Organization:** no network controls of its own. An SCP can deny network APIs in every account, such as `ec2:AttachInternetGateway` or `ec2:CreateVpcPeeringConnection`, so nobody can open a new path.
- **Account:** no network controls of its own. Each account has its own VPCs, and accounts don't share networks unless you connect them (peering, Transit Gateway, RAM-shared subnets).

## Edge

A request meets the edge first: DNS answers where the app is, then CloudFront, WAF and Shield filter it before it reaches a Region.

```
Browser
  │  "where is the app?"
  ▼
Route 53 (public DNS)  ── resolves the name to CloudFront
  │
  ▼
CloudFront  ── HTTPS policy, minimum TLS, geo restriction
  ├── WAF     layer 7 rules
  └── Shield  DDoS protection
  │
  ▼
Region
```

- **Route 53 (public DNS):** answers "where is your app?" before anything reaches you. It offers DNSSEC signing and health checks that steer users away from failed endpoints, and it is protected by Shield Standard. It isn't the VPC's Resolver (see [VPC](#VPC)).
- **CloudFront:** redirects HTTP to HTTPS, sets the minimum TLS version, and allows or blocks countries (**geo restriction**).
- **WAF:** a layer 7 web ACL with managed rule groups (SQL injection, XSS, bad IPs, bots), rate-based rules and geo match. It attaches to CloudFront, ALB, API Gateway (REST), AppSync and Cognito user pools, **not** to NLB or EC2. **Default:** an action **you choose** (allow or block) for requests no rule matches.
- **Shield:** DDoS protection. **Default:** **Standard is on and free** (layers 3 and 4). Advanced is paid and adds layer 7 with WAF, a response team and cost protection.

## Region

The Region holds the services that live outside any VPC. Your VPC reaches them over their endpoints, and API Gateway reaches back into the VPC.

```
Region
├── S3, DynamoDB, KMS, Secrets Manager     (outside any VPC)
│     public endpoints, e.g. s3.us-east-1.amazonaws.com
│
├── API Gateway                            (outside any VPC)
│     private API  ◄── execute-api interface endpoint ◄── VPC callers
│     VPC link     ──► backends in private subnets
│
└── VPC
```

- **Service endpoints:** S3 and the other regional services are public endpoints (`s3.us-east-1.amazonaws.com`). Reach them privately with VPC endpoints. **Default:** public. Newer opt-in Regions are disabled.
- **API Gateway:** a regional service outside any VPC, with no security group. Its filters are a **resource policy** (IP ranges, accounts, VPC endpoints), **throttling** and **usage plans**. A private API needs an interface endpoint with a security group that allows 443 from callers. **Default:** an account throttle of 10,000 requests per second.

## VPC

The VPC's boundary is where paths in and out are created. A gateway or endpoint decides whether a path exists at all.
- [Amazon/AWS VPC (Virtual Private Cloud) Basics | VPC Tutorial | AWS for Beginners](https://www.youtube.com/watch?v=7_NNlnH7sAg)

```
                 ┌──────────────────────── VPC ────────────────────┐
Internet ◄──────►│ Internet gateway                                 │
On-premises ◄───►│ Virtual private gateway, Direct Connect          │
Other VPCs ◄────►│ Transit Gateway, peering                         │
AWS services ◄──►│ VPC endpoints (gateway, interface)               │
Other VPCs ─────►│ PrivateLink (one service, behind an NLB)         │
                 │                                                  │
                 │ Network Firewall   traffic routed through it     │
                 │ Resolver (base + 2), DNS Firewall                │
                 │ Local route        every subnet reaches every    │
                 │                    other subnet                  │
                 └──────────────────────────────────────────────────┘
```

Route tables, NACLs and security groups are all **created in the VPC**, but each one is applied at a different level below it.

| | Created in | Applied at | How many per target | One can serve |
| --- | --- | --- | --- | --- |
| **Route table** | The VPC | A **subnet** | Exactly one per subnet | Many subnets |
| **NACL** | The VPC | A **subnet** | Exactly one per subnet | Many subnets |
| **Security group** | The VPC | A **network interface (ENI)** | Up to 5 per ENI by default | Many ENIs |

**Route table vs NACL:** both sit on the subnet, but they do different jobs. The route table decides **where** traffic can go, which is a path. The NACL decides **whether** the traffic is allowed through, with allow and deny rules. A route table never blocks anything, and a NACL never creates a path.

- **Internet gateway:** creates the internet path, in both directions. The instance also needs a public IPv4 address or Elastic IP (or an IPv6 address). **Default:** the default VPC has one attached, a custom VPC has none.
- **Virtual private gateway, Transit Gateway, Direct Connect:** paths to on-premises networks and other VPCs. Transit Gateway route tables can keep VPCs isolated from each other.
- **VPC endpoints:** a private path from the VPC to an AWS service that lives outside it. There are two types, gateway and interface.
	- **Problem it solves:** S3, DynamoDB and most other AWS services are Region-level services with public endpoints. Without an endpoint, a private subnet reaches them through a NAT gateway and the internet gateway, so the traffic leaves the VPC for the service's public address, and you pay NAT data processing. An endpoint keeps the traffic on the AWS network and needs no NAT or internet path.
	- **Gateway endpoint:** for **S3 and DynamoDB only**. It is free and works as an entry in the route table that sends the service's traffic to the endpoint. It has no security group and can't be reached from outside the VPC.
	- **Interface endpoint:** for most other services, built on **PrivateLink** (below). It is an ENI with a private IP and a security group in your subnet, and the service's name resolves to that IP. It is billed per hour plus per GB, and on-premises or peered networks can reach it over VPN or Direct Connect.
	- **Not permission:** an endpoint adds a path and grants nothing. IAM still has to allow the call, and an endpoint policy can limit what goes through it.
- **PrivateLink:** the technology behind interface endpoints. A provider exposes **one service** behind an NLB, and a consumer VPC, in the same or another account, reaches it through an interface endpoint. AWS services work the same way, which is why most are reached through interface endpoints. It decides which other networks reach in: only that one service, never the whole VPC.
- **Peering:** 
	- [VPC Peering in AWS | Hands-On Tutorial for Beginners in Cloud Computing](https://www.youtube.com/watch?v=ZFe70EZqU18)
	- a way to connect two VPCs so that their services can talk to each other. It decides which other networks reach in. It is **not transitive**, CIDRs can't overlap, and both sides need routes.
	- ````
					       ┌───────────────────────────────┐
					       ▼                               ▼
					  ┌─────────┐     ┌─────────┐     ┌─────────┐
					  │ VPC A   │◄───►│ VPC B   │◄───►│ VPC C   │
					  └─────────┘     └─────────┘     └─────────┘
					  
					  C can't connect to A through B
					  (no transitive routing)
	  ````
	- Useful when trying to connect services across regions or even across accounts 
	- A peering relationship only works between two VPCs. In case you want more VPCs in the system, you need to create more peering connections. 
- **Network Firewall:** stateful and stateless rules, domain filtering and intrusion prevention, for the traffic that route tables send through its endpoints. **Default:** not in the path until you route traffic through it.
- **Route 53 Resolver and DNS Firewall:** the Resolver is the VPC's own DNS server (VPC base + 2) that your workloads ask. DNS Firewall blocks lookups of malicious or unapproved domains.
- **VPC link:** lets API Gateway reach private backends through PrivateLink. REST APIs reach an NLB or an ALB, and HTTP APIs reach an ALB, an NLB or Cloud Map.
- **Local route:** every subnet can reach every other subnet. It can't be removed, so only NACLs and security groups stop internal traffic.

## Load balancer

A load balancer is **created at the VPC level**: it belongs to one VPC, and you extend it across several AZs by enabling one subnet in each. Its nodes, one per enabled AZ, sit in those subnets. It is the entry point that sits inside the VPC, internet-facing or internal, and it forwards to targets in private subnets.

A load balancer has one or more **listeners**, each listener holds **rules**, and each rule points at a **target group**. When a request arrives, the load balancer decides where it goes in two steps. The request's **conditions** pick a **target group**, and then the **health** of its targets decides which ones can receive the request.

```
                    ┌───────────────┐
                    │ Load balancer │
                    └───────┬───────┘
          ┌─────────────────┴──────────────────┐
          ▼                                    ▼
┌───────────────────┐     ┌─────────────────────────────────────────┐
│ Listener          │     │ Listener                                │
│ Rule              │     │      Rule 1                Rule 2       │
└─────────┬─────────┘     └─────────┬─────────────────────┬─────────┘
          │                         │                     │
          ▼                         ▼                     ▼
┌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┐     ┌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┐ ┌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┐
╎ Target group 1    ╎     ╎ Target group 2    ╎ ╎ Target group 3    ╎
╎  Target           ╎     ╎  Target           ╎ ╎  Target *         ╎
╎  Target           ╎     ╎  Target           ╎ ╎  Target           ╎
╎  Health check     ╎     ╎  Target *         ╎ ╎  Target           ╎
└╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┘     ╎  Health check     ╎ ╎  Health check     ╎
                          └╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┘ └╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┘

* One target can belong to more than one target group.
```

- Sources
	- [Create an Application Load Balancer (ALB) in AWS | AWS Elastic Load Balancing Tutorial for Beginners](https://www.youtube.com/watch?v=ZGGpEwThhrM)
	- [Route Traffic to Multiple Target Groups using Load Balancer Listener Rules | AWS Load Balancing](https://www.youtube.com/watch?v=0XMsnAgHXoo)
- At its most basic setup (only one target group set up) a load balancer would route traffic to the target instances based on the health of each of them but it could also be configured so it routes traffic based on other conditions, such as request method and more.
- **Listener:** accepts connections on a protocol and port, such as HTTPS 443. It holds the rules, so it is where the conditions live: the listener decides which target group a request goes to.
- **Rules:** checked in priority order, and the first match wins. A condition can be the path, host name, header, query string or request method, and a default rule catches everything else. The action sends the request to a target group (or redirects it, or returns a fixed response). Different rules can point at different target groups.
- **Target group:** the set of targets a listener rule forwards to. A target can be an EC2 instance, an IP address, a Lambda function (behind an ALB) or even another load balancer (an NLB can forward to an ALB). Each target group has its own health check, and traffic goes only to targets that pass it. Traffic is spread across the healthy targets: health decides which are eligible, and the load balancer doesn't send everything to a single one.
- **Placement:** **internet-facing** (in public subnets, with public DNS) or **internal** (private IPs only).
- **Security group:** an ALB allows 443 from `0.0.0.0/0` or from the CloudFront prefix list, and sends outbound traffic to the app's group. An NLB's groups are optional. Without one, the target's group sees the client IP and must allow it.
- **TLS listener:** uses an ACM certificate, and a security policy sets the allowed TLS versions and ciphers. Redirect 80 to 443.

### Auto Scaling group

An **Auto Scaling group** (ASG) keeps a fleet of EC2 instances at the size you want. The load balancer spreads traffic across the targets, and the ASG decides how many targets exist. It is the usual way targets get into a target group: the ASG is attached to the target group, so new instances register themselves and terminated ones are removed.

- Sources:
	- [Create an Auto Scaling Group that Works with an Application Load Balancer | Beginner AWS Tutorials](https://www.youtube.com/watch?v=KNr3Kq7cah8)

```
                    ┌───────────────┐
                    │ Load balancer │
                    └───────┬───────┘
                            ▼
                    ┌───────────────┐
                    │ Target group  │
                    └───────┬───────┘
                            │ instances register and deregister
┌───────────────────────────┴─────────────────────────────────┐
│ Auto Scaling group (min 2, desired 4, max 8)                │
│                                                             │
│  ┌─────────────────────┐        ┌─────────────────────┐     │
│  │ AZ A, private subnet│        │ AZ B, private subnet│     │
│  │  Instance  Instance │        │  Instance  Instance │     │
│  └─────────────────────┘        └─────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

- **Placement:** the group is created in a VPC and given subnets, normally one private subnet per AZ. It launches instances across those AZs and keeps them balanced.
- **Launch template:** the **blueprint** for the instances. You define it when you create the group, and the ASG launches a new instance from it each time one is needed, whether to reach the desired size, replace an unhealthy instance or scale out. It says what each instance looks like: AMI, instance type, security groups, IAM role and user data, so every instance the group creates is identical. The security group in the template is the one the app tier uses, so the ALB's group can reference it.
- **Size:** a minimum, a desired capacity and a maximum. The group never goes outside the minimum and maximum.
- **Scaling policies:** change the desired capacity automatically. **Target tracking** holds a metric near a value, such as average CPU at 50%. **Step** scaling reacts to CloudWatch alarm thresholds. **Scheduled** scaling changes the size at set times.
- **Health checks:** by default the group replaces an instance that fails its EC2 status checks. Turn on the **ELB** health check type, and it also replaces an instance that fails the target group's health check.

## Subnet and Availability Zone

A subnet is public, private or isolated only because of its route table. A NACL guards each subnet's boundary.

```
 Public subnet         Private subnet        Isolated subnet
 route 0.0.0.0/0       route 0.0.0.0/0       local route only
   → internet gateway    → NAT gateway       (no route out)
 ┌────────────────┐    ┌────────────────┐    ┌────────────────┐
 │ NAT gateway    │◄───│ app servers    │    │ database       │
 │ internet-facing│    └────────────────┘    └────────────────┘
 │ load balancer  │
 └───────┬────────┘
         ▼
   Internet gateway ──► Internet

 A NACL guards each subnet boundary. Each subnet lives in one AZ.
```

- **Availability Zone:** not a filter but an isolation boundary. A failure stays inside one AZ, so spread each tier across at least two. A subnet lives in exactly one AZ, and traffic between AZs is charged.
- **Route table:** created in the VPC and applied at the subnet. A subnet has exactly one, and one table can serve many subnets. Associating a subnet with another table replaces its old one. It decides where traffic can go. Public means a route `0.0.0.0/0` to the internet gateway. Private means a route to a NAT gateway. Isolated means no route out. **Default:** a subnet uses the VPC's **main** route table.
	- Works like a directory: each route maps a destination range (a CIDR) to a target, and the **most specific match wins**. A packet for `10.0.3.15` matches both `10.0.0.0/16` (`local`) and `0.0.0.0/0` (NAT gateway), and goes `local` because the `/16` is more specific. With no matching route there is no path.
- **NACL (Network access control list):** 
	- Resources
		- [What Are NACLs in AWS? A Beginner's Guide to Subnet Security](https://www.youtube.com/watch?v=t4ZUhxBmVJM)
		- [Lecture on academind infinite](https://infinite.academind.com/courses/aws-solutions-architect-associate/ee363883-6ac0-4177-86f7-2241c32f8b70)
	- Created in the VPC and applied at the subnet.
	- Controls the access at the subnet level 
	- Stateless allow **and deny** rules, numbered, lowest first, and the first match wins. 
	- Return traffic needs its own rule, usually the ephemeral ports 1024–65535. One NACL per subnet, and one NACL can cover many subnets. 
	- **Default:** the default NACL **allows all**, and a custom NACL **denies all**.
- **NAT (Network address translation) gateway:** outbound-only internet for private subnets, so nothing on the internet can start a connection in. It sits in a public subnet with an Elastic IP. Create one per AZ for availability.
	- **Purpose:** it is the bridge between a private subnet and the internet. **It lives in a public subnet because** that is where it can reach the internet, and the private subnet's route table sends `0.0.0.0/0` to it. Private resources can start connections out, such as for updates or third-party APIs, and replies come back, but nothing on the internet can start a connection in. Traffic between your own subnets doesn't use it, because that goes over the local route.

## Network interface

The security group attaches to the network interface, not the instance. Chaining groups by reference means each tier admits only the tier in front of it.

```
Internet
   │  443
   ▼
┌─────────┐ app port  ┌─────────┐ database port ┌──────────┐
│   ALB   │──────────►│   app   │──────────────►│ database │
│ sg-alb  │           │ sg-app  │               │  sg-db   │
└─────────┘           └─────────┘               └──────────┘

sg-alb inbound: 443 from 0.0.0.0/0
sg-app inbound: the app port, source sg-alb
sg-db  inbound: the database port, source sg-app
```

- **Security group:** created in the VPC and applied at the **ENI**, not at the subnet or the instance. Stateful and allow-only. The source or destination can be a CIDR, **another security group** or a prefix list. A resource can have up to 5 groups by default, and their rules are combined. **Default:** a new group has **no inbound rules and allows all outbound**. Each VPC's default group allows inbound from itself and all outbound, and can't be deleted.

## Instance and OS

An instance has no security group of its own: the groups sit on its network interface. Below them, the host has its own firewall, and Session Manager removes the need for any inbound port.

```
You ──► Systems Manager service ◄── SSM agent on the instance
                                    (calls out on 443)

Inbound rules on the instance's security group: none
```

- **Host firewall:** an extra layer under the security group.
- **Session Manager:** needs **no inbound port**, because the SSM agent calls out on 443.

## Application

- **API Gateway resource policy and private APIs:** limit who can call the API by IP range, account or VPC endpoint. A private API is reachable only from a VPC through an interface endpoint.

## Data

The data level reaches S3 through a gateway endpoint, and RDS stays in private subnets.

```
App (private subnet)
  │  route table: S3 traffic → gateway endpoint
  ▼
Gateway endpoint  ── endpoint policy allows that bucket
  │
  ▼
S3 bucket  ── bucket policy condition on aws:SourceVpce
```

- **S3:** reached over HTTPS. Restrict paths with bucket policy conditions (`aws:SourceVpce`, `aws:SourceIp`), and force HTTPS with a bucket policy that denies requests when `aws:SecureTransport` is false.
- **RDS:** private subnets, **Publicly accessible = No**, and a security group that allows the database port **only from the app's group**. Force TLS with `rds.force_ssl` (PostgreSQL, SQL Server).

## Related

- [security-checks.md](security-checks.md): the map this file expands. It places the network checks among the identity and detect-and-audit checks, and walks three requests through all of them.
- [vpc.md](../aws-services/aws-networking/vpc.md): defines the VPC, subnet, security group, NACL and endpoint these sections place, and the Region and AZ map the diagram follows.
- [elastic-load-balancing.md](../aws-services/aws-networking/elastic-load-balancing.md): the load balancer level: its nodes sit in your subnets, each with the security group described above.
- [choosing-load-balancers.md](choosing-load-balancers.md): which load balancer to pick when a question needs WAF (ALB only) or a static IP (NLB).
- [site-to-site-vpn.md](../aws-services/aws-networking/site-to-site-vpn.md): the virtual private gateway on the VPC boundary is the AWS end of this VPN.
- [cloudfront.md](../aws-services/aws-networking/cloudfront.md): the edge service that carries the HTTPS policy and geo restriction.
- [waf.md](../aws-services/aws-security/waf.md): the layer 7 filter on CloudFront, ALB and API Gateway.
- [shield.md](../aws-services/aws-security/shield.md): the DDoS protection at the edge, free at Standard and paid at Advanced.
- [acm.md](../aws-services/aws-apis/acm.md): issues the certificate a load balancer's TLS listener uses.
- [api-gateway.md](../aws-services/aws-apis/api-gateway.md): the regional front door whose network filters, private APIs and VPC link are described under Region, VPC and Application.
- [s3.md](../aws-services/aws-general-services/s3.md): S3 sits outside your VPC, so private subnets reach it through a gateway endpoint.
- [systems-manager.md](../aws-services/aws-monitoring/systems-manager.md): holds Session Manager, which needs no inbound port.
