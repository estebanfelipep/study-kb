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

**Who can access: permissions logic**

- [iam.md](../aws-services/aws-identity/iam.md): the permissions logic behind every Secure question: identity-based vs resource-based policies, explicit deny, cross-account access and role trust policies.
- [sts.md](../aws-services/aws-identity/sts.md): what an assumed role hands back (key ID, secret, session token and expiration), so nothing long-term is stored.

**Protect data**

- [kms.md](../aws-services/aws-security/kms.md): implements "protect data at rest" with encryption keys.
- [acm.md](../aws-services/aws-apis/acm.md): implements "protect data in transit" with TLS certificates.
- [elastic-load-balancing.md](../aws-services/aws-networking/elastic-load-balancing.md): terminates TLS with an ACM certificate, and an ALB can sit behind WAF.

**Store secrets and configuration**

- [secrets-manager.md](../aws-services/aws-security/secrets-manager.md): keeps credentials out of code and rotates them automatically, and a resource policy limits who can read each one.
- [systems-manager.md](../aws-services/aws-monitoring/systems-manager.md): its Parameter Store holds configuration values, and secrets that don't need rotation, at no cost on the standard tier.
- [choosing-secrets-and-configuration-services.md](choosing-secrets-and-configuration-services.md): applies the Secure domain and the cost trade-off to one choice: Secrets Manager when a secret must rotate, the free Parameter Store when it doesn't.

### Resilient

**Survive the loss of a failure boundary**

- [vpc.md](../aws-services/aws-networking/vpc.md): the map the other topics rely on: Regions, Availability Zones, and the rule that a subnet lives in one AZ, so spreading resources across subnets spreads them across AZs.
- [elastic-load-balancing.md](../aws-services/aws-networking/elastic-load-balancing.md): implements "automatically recover from failure": one entry point across targets in several AZs, with unhealthy targets removed automatically.
- [choosing-load-balancers.md](choosing-load-balancers.md): which load balancer to pick (ALB, NLB or Gateway), and why surviving an AZ failure needs targets in at least two AZs.

### High-performing

- [elastic-load-balancing.md](../aws-services/aws-networking/elastic-load-balancing.md): an NLB handles millions of requests per second with very low latency, and an ALB sends each request to the service that fits it.

### Cost-optimized

No topics of their own yet. They get a section in the same form when the course reaches them.
