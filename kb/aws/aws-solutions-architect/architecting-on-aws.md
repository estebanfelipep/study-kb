# Architecting on AWS

This file covers the four domains the Solutions Architect – Associate exam evaluates, the design principle behind each, and how to handle trade-offs between them.

## The four domains

Every architecture decision is judged against four concerns. They aren't specific to AWS, because any cloud design has to answer the same four questions.

| Domain | What it means | Design principle |
| --- | --- | --- |
| **Secure** (safety) | Data and access are protected, and only the right identities reach the right resources | **Protect data in transit and at rest** |
| **High-performing** | The system meets its speed and capacity needs, and keeps meeting them as demand changes | **Go global in minutes**: deploy in other Regions quickly, closer to users |
| **Resilient** | The system keeps working, or recovers, when a component fails | **Automatically recover from failure** |
| **Cost-optimized** | The system meets its requirements at the lowest cost | **Adopt a consumption model**: pay for what you actually use, and don't pay for idle services |

## Trade-offs

The principles pull against each other. More resilience (replicas, multiple AZs) costs more, and the cheapest option is often slower. The **requirements in the question decide** which one to favor.

**Security is the exception.** Performance, resilience and cost are traded against each other as the requirements dictate, but security isn't traded for any of them. Trading it away is neither good practice nor what the exam expects.

## Topics by domain

This is where to go after the four domains. Each topic is listed under the domain whose requirement drives it, in the order to read it, and every link says how the topic serves the domain. A topic that also serves another domain is linked there too, with how.

### Secure

**The map of checks**

- [security-checks.md](security-checks.md): implements "protect data in transit and at rest" with layers: it places every network, identity and audit check at its level, so a question can be answered by finding the level that does the job. Read it first, before the topics below.
- [network-levels.md](network-levels.md): takes the network checks from that map in depth: it shows what sits at each level from the edge to the data, so "which control filters this traffic" becomes "which level is it at". Read when: a question is about reaching, or being kept away from, a resource.

**Access control and secrets**

- [access-control-and-secrets.md](access-control-and-secrets.md): who may do what and where credentials live: IAM policy evaluation, roles for workloads, Secrets Manager vs Parameter Store, and the least-privilege examples that combine them. Read when: a question asks who can access a resource, how a workload gets permissions, or where a secret is stored.

### Resilient

**Survive the loss of a failure boundary**

- [vpc.md](../aws-services/aws-networking/vpc.md): the map the other topics rely on: Regions, Availability Zones, and the rule that a subnet lives in one AZ, so spreading resources across subnets spreads them across AZs.
- [elastic-load-balancing.md](../aws-services/aws-networking/elastic-load-balancing.md): implements "automatically recover from failure": one entry point across targets in several AZs, with unhealthy targets removed automatically.
- [choosing-load-balancers.md](choosing-load-balancers.md): which load balancer to pick (ALB, NLB or Gateway), and why surviving an AZ failure needs targets in at least two AZs.

### High-performing

- [elastic-load-balancing.md](../aws-services/aws-networking/elastic-load-balancing.md): an NLB handles millions of requests per second with very low latency, and an ALB sends each request to the service that fits it.

### Cost-optimized

No topics of their own yet. They get a section in the same form when they are studied.
