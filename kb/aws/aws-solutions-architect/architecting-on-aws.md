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

## Related

- [choosing-secrets-and-configuration-services.md](choosing-secrets-and-configuration-services.md): applies the Secure domain and the cost trade-off to one choice: Secrets Manager when a secret must rotate, the free Parameter Store when it doesn't.
- [kms.md](../aws-services/aws-security/kms.md): implements "protect data at rest" with encryption keys.
- [acm.md](../aws-services/aws-apis/acm.md): implements "protect data in transit" with TLS certificates.
