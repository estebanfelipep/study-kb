# Elastic Load Balancing (ELB)

This file covers Elastic Load Balancing: the load balancer types (ALB, NLB, Gateway Load Balancer), how a load balancer spans Availability Zones, and its listeners, target groups and health checks.

## What it is

Elastic Load Balancing spreads incoming traffic across several **targets** (EC2 instances, containers, IP addresses, Lambda functions) and sends it only to the ones that are **healthy**. Clients see one name, and the targets can come and go behind it.

Without one, each server is a single point of failure and a capacity limit: if it fails, the application is down, and if traffic grows, there is nowhere to send it. A load balancer gives the application one entry point, removes failed targets automatically and lets you add targets without clients noticing.

### Where it sits

A load balancer is a **regional resource**: one Region, one VPC, one name and one DNS name. It is **made of nodes**, one in each Availability Zone you enable, and each node sits in the subnet you chose for that AZ. See [vpc.md](vpc.md#Regions%20and%20Availability%20Zones) for how Regions, AZs and subnets relate.

```
 Region us-east-1
 ┌──────────────────────────────────────────────────────┐
 │ VPC (spans every AZ in the Region)                   │
 │                                                      │
 │  AZ a                AZ b                AZ c        │
 │ ┌───────────┐      ┌───────────┐      ┌───────────┐  │
 │ │ public    │      │ public    │      │ (not      │  │
 │ │ subnet    │      │ subnet    │      │  enabled) │  │
 │ │ ┌───────┐ │      │ ┌───────┐ │      │           │  │
 │ │ │LB node│ │      │ │LB node│ │      │           │  │
 │ │ └───────┘ │      │ └───────┘ │      │           │  │
 │ ├───────────┤      ├───────────┤      ├───────────┤  │
 │ │ private   │      │ private   │      │ private   │  │
 │ │ subnet    │      │ subnet    │      │ subnet    │  │
 │ │ ┌───────┐ │      │ ┌───────┐ │      │           │  │
 │ │ │  EC2  │ │      │ │  EC2  │ │      │           │  │
 │ │ └───────┘ │      │ └───────┘ │      │           │  │
 │ └───────────┘      └───────────┘      └───────────┘  │
 └──────────────────────────────────────────────────────┘
          ▲
          │  one DNS name for the whole load balancer
        users
```

| Level | What it is |
| --- | --- |
| **Logical** | One load balancer in one Region and one VPC. It isn't "in" a single AZ. |
| **Physical** | One node per enabled AZ. An AZ with no enabled subnet has no node, so the load balancer can't take traffic there. |

The DNS name resolves to the nodes' addresses, and each node sends traffic to the targets behind it. If an AZ fails, its node goes with it, and the other nodes keep serving.

## Characteristics

**Types**

- **Application Load Balancer (ALB):** works at layer 7 (HTTP, HTTPS, gRPC, WebSocket) and routes on the content of the request. Targets can be EC2 instances, IP addresses, containers and Lambda functions.
- **Network Load Balancer (NLB):** works at layer 4 (TCP, UDP, TLS) and moves connections at very high speed with low latency. It has a static IP per AZ and keeps the client's source IP. Targets can be EC2 instances, IP addresses and an ALB.
- **Gateway Load Balancer:** works at layer 3 and sends traffic through third-party virtual appliances such as firewalls and inspection tools.
- **Classic Load Balancer:** the previous generation, kept for older workloads.

**Building blocks**

- **Listener:** checks for connections on a protocol and port, such as HTTPS on 443.
- **Rule (ALB):** decides where a request goes, by path, host name, header or query string, and can also redirect or return a fixed response.
- **Target group:** the set of targets a rule or listener forwards to. A target group has its own **health check**, and traffic goes only to targets that pass it.

**Behavior**

- **Cross-zone load balancing:** lets each node send traffic to targets in **all** enabled AZs, not only its own, so load stays even when AZs have different numbers of targets. It is on by default for an ALB and off by default for an NLB.
- **Internet-facing or internal:** an internet-facing load balancer has nodes in public subnets. An internal one has them in private subnets, for traffic between your own tiers.
- **TLS termination:** the load balancer can hold the certificate from [ACM](../aws-apis/acm.md), decrypt the traffic and forward it to the targets.
- **WAF:** an ALB can be protected by [WAF](../aws-security/waf.md). An NLB can't.
- **Sticky sessions:** an ALB can keep a client on the same target, using a cookie.
- **Access logs:** delivered to S3, where [Athena](../aws-analytics/athena.md) can query them.
- **Pricing:** billed per hour and per unit of capacity used.

## Example

A web application runs on four EC2 instances, two in AZ a and two in AZ b, behind an internet-facing ALB with a node in a public subnet of each AZ. A rule sends `/api/*` to one target group and everything else to another.

If one instance fails its health check, the load balancer stops sending it requests. If all of AZ a fails, its two instances and its node go down, and the node in AZ b keeps serving through the two healthy instances.

If all four instances were in AZ a, the load balancer would still spread requests across them and survive an instance failure. A failure of AZ a would take the whole application down. That is why the targets, and not only the load balancer, need to span AZs.

## Related

- [vpc.md](vpc.md): a load balancer's nodes sit in the VPC's subnets, one per enabled AZ, and a subnet belongs to one AZ.
- [choosing-load-balancers.md](../../aws-solutions-architect/choosing-load-balancers.md): the side-by-side comparison of ALB and NLB and the "if the question says… pick" rules.
- [acm.md](../aws-apis/acm.md): provides the certificate for a load balancer's TLS termination.
- [waf.md](../aws-security/waf.md): protects an ALB against web attacks at layer 7.
- [api-gateway.md](../aws-apis/api-gateway.md): the alternative front door for Lambda. An ALB is simpler and cheaper at high steady traffic, and also routes to EC2 and containers.
- [athena.md](../aws-analytics/athena.md): queries ALB access logs stored in S3.
- [lambda.md](../aws-compute/lambda.md): an ALB can invoke a Lambda function as a target.
- [architecting-on-aws.md](../../aws-solutions-architect/architecting-on-aws.md): lists load balancing under the Resilient domain.
