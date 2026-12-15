# Choosing secrets and configuration services

This file holds the pick-rules and comparisons for where to store a secret, a configuration value or an encryption key on the Solutions Architect – Associate exam.

## Secrets Manager vs Parameter Store

Both store a value encrypted, control access with IAM and record every access in CloudTrail. They differ in what they are built for.

|  | **Secrets Manager** | **Parameter Store** (Systems Manager) |
| --- | --- | --- |
| Built for | **Secrets**: database credentials, API keys, tokens | **Configuration** values, and secrets if you choose |
| Automatic rotation | **Yes**, built in. Native for RDS, Aurora, Redshift and DocumentDB; a Lambda function you write for anything else | **No.** You build it yourself, for example with EventBridge and Lambda |
| Encryption | Always, with KMS | Only for `SecureString` parameters. `String` and `StringList` are plain text |
| Cost | Billed per secret per month, plus API calls | Standard tier is free; the advanced tier is billed per parameter |
| Size | Up to about 64 KB | Standard 4 KB, advanced 8 KB |
| Organization | Flat names | **Hierarchy** (`/app/prod/db/url`), so one call or one IAM policy covers a whole path |
| Extras | Cross-Region replication, resource policies | Version history, parameter policies such as expiration (advanced tier), public parameters such as the latest AMI ID |

Parameter Store can read a Secrets Manager secret through the path `/aws/reference/secretsmanager/<secret-name>`, so an application can use one API for both.

### If the question says… pick

| The question says | Pick |
| --- | --- |
| "Automatically rotate the database password" | Secrets Manager |
| "Cheapest" or "no additional cost" for storing configuration | Parameter Store (standard tier) |
| "Hierarchical" configuration per environment | Parameter Store |
| Share a secret with another account or replicate it to another Region | Secrets Manager |
| Store a credential, and a `SecureString` "would also encrypt it" | Secrets Manager. A `SecureString` is encrypted but nothing rotates it, and AWS recommends Secrets Manager for database logins, API keys and tokens |
| Give an application AWS access keys | Neither. The application gets an **IAM role** and calls AWS with its temporary credentials |
| Store an encryption key | Neither. Use [KMS](../aws-services/aws-security/kms.md) |

## Where a value lives

```
 Encryption key ............ KMS (CloudHSM if single-tenant hardware)
 Password / API key
     needs rotation ........ Secrets Manager
     no rotation, low cost . Parameter Store (SecureString)
 Plain configuration ....... Parameter Store (String)
```

## Related

- [secrets-manager.md](../aws-services/aws-security/secrets-manager.md): the service file for the left column of the table: rotation, versions, replication and size.
- [systems-manager.md](../aws-services/aws-monitoring/systems-manager.md): the Parameter Store section holds the right column: types, tiers and hierarchy.
- [kms.md](../aws-services/aws-security/kms.md): both services encrypt with KMS, but KMS itself stores keys, not values.
- [choosing-security-and-monitoring-services.md](../aws-data-engineering/choosing-security-and-monitoring-services.md): compares Secrets Manager with KMS and CloudHSM (a stored password vs managed keys vs dedicated hardware).
- [access-control-and-secrets.md](access-control-and-secrets.md): the topic file that puts this pick-rule next to IAM policy evaluation, roles for workloads and the least-privilege example.
