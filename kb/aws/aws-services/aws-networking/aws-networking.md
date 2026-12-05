# aws-networking — index

Cloud network management: private networks, subnets, endpoints and network firewall rules, and edge delivery through a CDN.

## How to read this folder

- **Before:** Data and network security, in [data-security-and-monitoring.md](../../../data-engineering/data-security-and-monitoring.md).
- **After:** [aws-security](../aws-security/aws-security.md), for protection at the edge.

## Files

- [vpc.md](vpc.md): VPCs, private subnets, VPC endpoints, security groups and network ACLs. Read when: you need how pipeline resources are kept off the public internet, or how security groups and NACLs differ.
- [site-to-site-vpn.md](site-to-site-vpn.md): AWS Site-to-Site VPN, an encrypted tunnel between an on-premises network and a VPC, and its two gateways. Read when: you need how on-premises data reaches AWS securely in transit.
- [cloudfront.md](cloudfront.md): CloudFront, AWS's CDN: cache keys, TTLs and `X-Cache`. Read when: you need why a CDN returned a stored copy, or how cache policies and TTLs interact with the origin's Cache-Control.
