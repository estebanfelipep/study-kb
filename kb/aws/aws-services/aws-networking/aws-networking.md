# aws-networking — index

Cloud network management: Regions and Availability Zones, private networks, subnets, endpoints and network firewall rules, load balancing, and edge delivery through a CDN.

## How to read this folder

- **Before:** Data and network security, in [data-security-and-monitoring.md](../../../data-engineering/data-security-and-monitoring.md).
- **After:** [aws-security](../aws-security/aws-security.md), for protection at the edge.

## Files

- [vpc.md](vpc.md): Regions and Availability Zones, VPCs, private subnets, VPC endpoints, security groups and network ACLs. Read when: you need how pipeline resources are kept off the public internet, how security groups and NACLs differ, or how Regions, AZs and subnets relate.
- [elastic-load-balancing.md](elastic-load-balancing.md): Elastic Load Balancing: ALB, NLB and Gateway Load Balancer, how a load balancer spans AZs, and listeners, target groups and health checks. Read when: you need how traffic is spread across targets in several AZs, or what a load balancer's nodes are.
- [site-to-site-vpn.md](site-to-site-vpn.md): AWS Site-to-Site VPN, an encrypted tunnel between an on-premises network and a VPC, and its two gateways. Read when: you need how on-premises data reaches AWS securely in transit.
- [cloudfront.md](cloudfront.md): CloudFront, AWS's CDN: cache keys, TTLs and `X-Cache`. Read when: you need why a CDN returned a stored copy, or how cache policies and TTLs interact with the origin's Cache-Control.
