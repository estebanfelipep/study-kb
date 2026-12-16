# aws-solutions-architect — index

This folder covers the AWS Certified Solutions Architect – Associate (SAA-C03) track: how to choose between AWS services for an architecture, and exam traps.

Read [aws-services](../aws-services/aws-services.md) instead for how an individual service works. Read [aws-data-engineering](../aws-data-engineering/aws-data-engineering.md) for the data engineering track, whose `choosing-*` files cover data services.

## How to read this folder

- **Before:** the service files for the services being compared, in [aws-services](../aws-services/aws-services.md).
- **Order:** the four domains first, because every pick-rule is a trade-off between them. Then follow the domain you are studying in the topic list of that same file, which says which topic files, service files and `choosing-*` files to read and in what order. One `choosing-*` file is added per area as it is studied.
- **After:** practice exams. Record mistakes in the matching topic or `choosing-*` file.

## Files (in reading order)

**Foundations**

- [architecting-on-aws.md](architecting-on-aws.md): the four domains (secure, high-performing, resilient, cost-optimized), the design principle behind each, the rule that security is never traded away, and the topics studied so far listed by domain in reading order. Read when: you need what the exam evaluates, how to weigh trade-offs between requirements, or where to go next within a domain.

**Secure**

- [security-checks.md](security-checks.md): every security check a request can meet, from the organization and the edge down to the data, level by level: the identity and detect-and-audit checks (the network checks point to network-levels.md), their defaults, and three requests followed through all the checks. Read when: a question asks which control stops or records something, what a control does by default, or where in the path a check sits.
- [network-levels.md](network-levels.md): how the network is put together level by level, from the edge to the data: what each level contains, what connects to what, which network controls work there, and a diagram for each level. Read when: a question asks where a gateway, endpoint, route table, NACL or security group sits, or how traffic reaches a resource.
- [access-control-and-secrets.md](access-control-and-secrets.md): IAM policy evaluation logic, roles for workloads, Secrets Manager vs Parameter Store, and the least-privilege examples that combine IAM with other services. Read when: a question asks who may do what, how a workload gets permissions, or where a credential lives.

**Choose between services**

- [choosing-secrets-and-configuration-services.md](choosing-secrets-and-configuration-services.md): Secrets Manager vs Parameter Store, and which service holds a secret, a configuration value or an encryption key. Read when: a question asks where to store credentials or application configuration.
- [choosing-load-balancers.md](choosing-load-balancers.md): ALB vs NLB (and the Gateway Load Balancer): layer, routing, static IPs, performance, WAF and PrivateLink, plus the pick-rules. Read when: a question asks which load balancer to use, or how to survive an AZ failure behind one.

## Gaps

- No exam facts yet: domain weights, format, passing score, study progress.
