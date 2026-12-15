# Choosing load balancers

This file holds the pick-rules and comparisons for load balancers on the Solutions Architect – Associate exam.

## ALB vs NLB

An ALB understands the request and routes on its content. An NLB moves connections quickly and doesn't look inside them.

|  | **ALB** (Application) | **NLB** (Network) |
| --- | --- | --- |
| Layer | **7**: HTTP, HTTPS, gRPC, WebSocket | **4**: TCP, UDP, TLS |
| Routing | By content: path, host name, header, query string | By IP address and port only |
| Targets | EC2 instances, IP addresses, containers, **Lambda functions** | EC2 instances, IP addresses, an ALB |
| Addresses | A DNS name only. The IPs change. | A **static IP per AZ**, and you can attach an **Elastic IP** |
| Client IP | Passed in the `X-Forwarded-For` header | **Preserved** as the source address |
| Performance | Good, with some added latency | **Ultra-low latency**, millions of requests per second, handles sudden spikes |
| WAF | **Yes** | No |
| Extras | Redirects, fixed responses, sign-in with Cognito or OIDC, several certificates on one listener | **PrivateLink** (exposing a service to other VPCs) needs an NLB |
| Minimum AZs | Two | One |
| Cross-zone default | On | Off |

The **Gateway Load Balancer** is the third option: layer 3, for sending traffic through third-party virtual appliances such as firewalls.

### If the question says… pick

| The question says | Pick |
| --- | --- |
| Route `/api` and `/images` to different services, or route by host name | ALB |
| Microservices or containers behind one entry point, or Lambda as a target | ALB |
| Block SQL injection or other web attacks at the load balancer | ALB with WAF |
| A static IP, an Elastic IP, or "the partner must whitelist the address" | NLB |
| Extreme performance, millions of requests per second, or TCP or UDP | NLB |
| Expose a service privately to other VPCs or accounts | NLB with PrivateLink |
| Send traffic through a third-party firewall or inspection appliance | Gateway Load Balancer |
| Survive the failure of an Availability Zone | Any type, with **targets in at least two AZs** |
| Only "distribute traffic across instances" | Any type. Targets in one AZ are enough. |

## Related

- [elastic-load-balancing.md](../aws-services/aws-networking/elastic-load-balancing.md): the service file: how a load balancer spans AZs, and its listeners, target groups and health checks.
- [choosing-orchestration-services.md](../aws-data-engineering/choosing-orchestration-services.md): compares an ALB with API Gateway as the front door for Lambda, which this file doesn't repeat.
- [architecting-on-aws.md](architecting-on-aws.md): the Resilient domain, where spreading targets across AZs behind a load balancer is the standard answer.
