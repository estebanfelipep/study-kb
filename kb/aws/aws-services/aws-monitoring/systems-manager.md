# AWS Systems Manager

## What it is

Systems Manager is a set of **operations tools for managing servers at scale from one place**: running commands on many instances, patching them, opening shell sessions, collecting what is installed on them and fixing common problems automatically. It manages EC2 instances and on-premises servers. Each one runs the Systems Manager agent and has an IAM role that allows it to talk to the service.

It also includes **Parameter Store**, which holds configuration values and secrets for applications. Parameter Store is the one feature here that isn't about managing servers. It is described in its own section below.

## Characteristics

- **Operations, not monitoring:** Systems Manager acts on instances and gathers operational data. Most **metrics and alarms** come from [CloudWatch](cloudwatch.md).
- **Run Command:** run a script on many instances at once, without SSH.
- **Session Manager:** shell access with no open ports or SSH keys, logged in CloudTrail.
- **Patch Manager:** patch instances on a schedule.
- **Parameter Store:** stores configuration values and secrets for applications and pipelines (see [Parameter Store](#Parameter%20Store)).
- **OpsCenter and Explorer:** collect operational issues (including from CloudWatch alarms) in one place.
- **Automation runbooks:** fix common problems automatically, for example restart a service when an alarm fires. [Config](config.md) uses them for auto-remediation.
- **Inventory:** what software is installed on each instance.

## Parameter Store

Parameter Store holds **configuration values and secrets** as named parameters, with no extra infrastructure.

| Type | Stores | Encrypted |
| --- | --- | --- |
| `String` | One plain value, such as a URL | No |
| `StringList` | Comma-separated values | No |
| `SecureString` | A secret | Yes, with [KMS](../aws-security/kms.md) |

- **Hierarchy:** names look like `/app/prod/db/url`. One call fetches a whole path, and one IAM policy can allow a whole path.
- **Tiers:** standard is free, up to 10,000 parameters of 4 KB each. Advanced is billed per parameter, up to 100,000 parameters of 8 KB each, and adds parameter policies such as expiration.
- **Read at run time:** an application reads a parameter with the `GetParameter` call, so changing a value, such as switching a feature flag off or changing a support email address, needs no deploy. The application's next read picks it up.
- **`SecureString` encrypts only the value,** never the parameter's name.
- **Versions:** each change creates a new version.
- **No automatic rotation.** For rotation use [Secrets Manager](../aws-security/secrets-manager.md), which Parameter Store can read by path.

## Example

A self-managed Kafka cluster on EC2 runs out of disk. A CloudWatch alarm (from the agent's disk metric) opens an OpsCenter item and starts an Automation runbook that deletes old log segments and restarts the broker.

## Related

- [choosing-security-and-monitoring-services.md](../../aws-data-engineering/choosing-security-and-monitoring-services.md): compares Systems Manager with CloudWatch: CloudWatch observes (metrics, logs, alarms), Systems Manager acts (runs commands, patches, fixes).
- [security-and-monitoring-on-aws.md](../../aws-data-engineering/security-and-monitoring-on-aws.md): lists Systems Manager among the monitoring services, alongside CloudWatch.
- [exam-traps.md](../../aws-data-engineering/exam-traps.md): records that Systems Manager is sometimes described as "application-level monitoring for EC2", but it's mainly an operations management toolkit.
- [cloudwatch.md](cloudwatch.md): a CloudWatch alarm opens an OpsCenter item or starts an Automation runbook, so the two are used together.
- [config.md](config.md): Config uses Systems Manager Automation runbooks to auto-remediate non-compliant resources.
- [cloudtrail.md](cloudtrail.md): Session Manager shell sessions are logged in CloudTrail.
- [secrets-manager.md](../aws-security/secrets-manager.md): the service to use when a secret must rotate automatically. Parameter Store can read its secrets through `/aws/reference/secretsmanager/`.
- [choosing-secrets-and-configuration-services.md](../../aws-solutions-architect/choosing-secrets-and-configuration-services.md): compares Parameter Store with Secrets Manager.
