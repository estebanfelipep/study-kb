# AWS Certificate Manager (ACM)

This file covers ACM: SSL/TLS certificates and encryption in transit for pipeline endpoints.

## What it is

ACM provisions, manages and deploys **SSL/TLS certificates** for AWS services and applications. The course lists it under **access management**. It is what makes **encryption in transit** (HTTPS/TLS) work for your own endpoints.

## Characteristics

- **Public certificates are free** when used with integrated services (ALB, CloudFront, API Gateway) and **renew automatically**.
- **Private certificates** come from **AWS Private CA** (paid) for internal services.
- Manages certificates (public/private key pairs tied to a domain), not encryption keys for stored data; that's [KMS](../aws-security/kms.md).

## Example

A data API behind [API Gateway](api-gateway.md) serves `https://data.example.com`. ACM issues the certificate and renews it every year without anyone touching it, so clients' connections stay encrypted and no certificate ever expires in production.

## Related

- [kms.md](../aws-security/kms.md): the two split encryption. ACM certificates protect data in transit (TLS); KMS keys protect data at rest.
- [api-gateway.md](api-gateway.md): API Gateway serves HTTPS endpoints with ACM certificates, which ACM renews automatically.
- [elastic-load-balancing.md](../aws-networking/elastic-load-balancing.md): a load balancer holds the ACM certificate and terminates TLS for its targets.
- [choosing-security-and-monitoring-services.md](../../aws-data-engineering/choosing-security-and-monitoring-services.md): compares ACM with KMS: ACM manages certificates for HTTPS, KMS manages encryption keys for stored data.
- [security-and-monitoring-on-aws.md](../../aws-data-engineering/security-and-monitoring-on-aws.md): ACM is listed under access management, and in the secured pipeline example partners reach API Gateway over HTTPS with an ACM certificate.
