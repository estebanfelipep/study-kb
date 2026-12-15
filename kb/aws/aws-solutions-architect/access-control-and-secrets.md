# Access control and secrets

This file covers access control and secrets for the Solutions Architect – Associate exam: how AWS decides who may do what, how a workload gets permissions, where secrets and configuration live, and the examples that combine the services.

## What it is

Deciding who (a person, an application, an AWS service or another account) may do what to which resource, and where the credentials and settings they need are kept. IAM supplies the permissions, STS issues the temporary credentials when a role is assumed, and Secrets Manager and Parameter Store hold secrets and configuration.

## Why it matters

Every job, function and analyst reaches AWS through access control, so it limits the damage when one of them is compromised: a job that may only read one bucket prefix can't touch the HR data. A password in a settings file can be read by everyone with a copy, and changing it means a deploy. Stored in one place, it can be rotated on a schedule, read only by the identities you allow, and every read is audited. Security is the one domain that is never traded away (see [Trade-offs](architecting-on-aws.md#Trade-offs)).

## IAM policy evaluation logic

A request is allowed when a policy allows it and no policy denies it, and **an explicit deny always wins**. Within one account one allow is enough, from the identity-based or the resource-based policy. Across accounts both sides must allow it. The policy elements and the identity-based vs resource-based comparison are in [iam.md](../aws-services/aws-identity/iam.md#Identity-based%20vs%20resource-based%20policies).

The resource policy on a secret follows the same rule: in one account an Allow alone keeps nobody out, so the policy denies everyone except the roles that need the secret. That case is in [secrets-manager.md](../aws-services/aws-security/secrets-manager.md).

### An EC2 instance reading a bucket, with a policy on each side

An EC2 instance runs as the role `report-reader`, through an instance profile. It reads from the bucket `reports`. Two policies can apply to the request:

````
┌──────────────────────┐   GetObject   ┌──────────────────────┐
│ EC2 instance         │ ────────────▶ │ S3 bucket "reports"  │
│ role "report-reader" │               │                      │
│                      │               │                      │
│ identity policy:     │               │ bucket policy:       │
│ allow GetObject on   │               │ allow role           │
│ reports/*            │               │ report-reader        │
└──────────────────────┘               └──────────────────────┘
````

The identity-based statement, attached to the role:

````json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::reports/*"
}
````

The resource-based statement, attached to the bucket:

````json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::111122223333:role/report-reader" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::reports/*"
}
````

Whether one allow is enough or both are needed depends on whether the instance and the bucket are in the same account:

| Where | Role's identity policy | Bucket policy | Result |
| --- | --- | --- | --- |
| Same account | Allow | Nothing about the role | **Allowed** |
| Same account | Nothing about the bucket | Allow, naming the role | **Allowed** |
| Same account | Allow | Allow | **Allowed** |
| Same account | Allow | **Deny** | **Denied**: an explicit deny wins |
| Same account | Nothing | Nothing | **Denied**: nothing allows it |
| Different accounts | Allow | Nothing about the role | **Denied**: the bucket's account hasn't allowed it |
| Different accounts | Allow | Allow | **Allowed**: both sides allow it |

- **Same account:** one allow is enough, from either policy.
- **Different accounts:** both policies must allow it, as in the cross-account diagram in [iam.md](../aws-services/aws-identity/iam.md#Identity-based%20vs%20resource-based%20policies).
- **Either way:** an explicit deny in any policy blocks the request.

## IAM roles for workloads

A workload that runs on AWS (EC2, Lambda, Glue) gets a **role**, not a user. The role hands out temporary credentials, so nothing long-term is stored. Its **trust policy** says who may assume it, and its **permissions policy** says what it can do. [STS](../aws-services/aws-identity/sts.md) issues the credentials when the role is assumed: a key ID, a secret, a session token and an expiration. A user's access keys are the fallback for a service outside AWS. The trust policy, its `Principal` and the caller's side of the rule are in [iam.md](../aws-services/aws-identity/iam.md#Roles%20who%20can%20assume%20them).

## Secrets Manager and Parameter Store

[Secrets Manager](../aws-services/aws-security/secrets-manager.md) stores secrets such as database credentials and rotates them automatically. [Parameter Store](../aws-services/aws-monitoring/systems-manager.md#Parameter%20Store) holds configuration values, and secrets that don't need rotation, at no cost on the standard tier. A workload reads either at run time with its role, so the value never sits in code or on the instance. AWS access keys go in neither: the workload gets a role. Which one to pick, and the "if the question says… pick" rules, are in [choosing-secrets-and-configuration-services.md](choosing-secrets-and-configuration-services.md).

## Example: granting least-privilege access

The role below may do exactly two things: read one secret and decrypt it with its key. Nothing else.

### An EC2 instance reading a database password

An application on an EC2 instance needs the password of an RDS database. The password is stored in [Secrets Manager](../aws-services/aws-security/secrets-manager.md) as the secret `booking/prod/db`, so it is never in the code or on the instance. The instance runs as the role `booking-app-role`, through an instance profile.

````
 EC2 instance (role "booking-app-role", through an instance profile)
 │
 │ 1. EC2 takes the role. STS issues temporary credentials:
 │    key ID, secret, session token, expiration
 │
 │ 2. The app calls GetSecretValue. The SDK signs it with those
 │    credentials, read from the instance metadata service
 ▼
 Secrets Manager ── checks the role's permissions ──▶ DB password
 │
 │ 3. The app logs in to RDS with that password
 ▼
 RDS
````

#### The role's two policies

The role carries two policies, as described under [Roles: who can assume them](../aws-services/aws-identity/iam.md#Roles%20who%20can%20assume%20them):

- **Trust policy:** names `ec2.amazonaws.com`, so [STS](../aws-services/aws-identity/sts.md) lets the EC2 service take the role. This is the policy shown in that section.
- **Permissions policy:** allows the two reads the app needs and nothing else:

````json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:us-east-1:111122223333:secret:booking/prod/db-AbCdEf"
    },
    {
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:us-east-1:111122223333:key/<secret-key-id>"
    }
  ]
}
````

The `kms:Decrypt` statement is needed only when the secret is encrypted with a customer managed key. With the AWS managed key for Secrets Manager it can be left out.

#### Where the credentials come from

Two different things provide them, at two different steps, and **nothing in the app's code asks for them**:

| | What it is | Role here |
| --- | --- | --- |
| [STS](../aws-services/aws-identity/sts.md) | The AWS service that issues the credentials | EC2 gets them when it takes the role, and again before each expiration. The app never sees this. |
| Instance metadata service | A local endpoint on the instance, at `169.254.169.254` | Serves the current credentials to whatever runs on the instance. This is what the SDK reads. |

What STS returns (a key ID, a secret, a session token and an expiration), the calls it offers and how an assumption works are in [sts.md](../aws-services/aws-identity/sts.md).

#### What happens when the app reads the secret

The app's code is short, and nothing in it mentions credentials (Node, with the AWS SDK for JavaScript v3):

````js
import {
  SecretsManagerClient,
  GetSecretValueCommand,
} from "@aws-sdk/client-secrets-manager";

const client = new SecretsManagerClient({ region: "us-east-1" });

const response = await client.send(
  new GetSecretValueCommand({ SecretId: "booking/prod/db" })
);

const { username, password } = JSON.parse(response.SecretString);
// username and password are what the app uses to log in to RDS
````

The call to follow is `client.send(GetSecretValueCommand)`:

````
 Before the command (EC2 and the SDK, not the command)
   EC2 ── assumes the role ──▶ STS ──▶ temporary credentials
   The credentials are served by the instance metadata service.

 During client.send(GetSecretValueCommand)
   1. The SDK gets the credentials from the instance metadata service
      (not from STS), and caches them until they near expiry.
   2. It signs the GetSecretValue request with them.
   3. The request goes to Secrets Manager, which:
        - verifies the signature and the session token
        - checks the role's permissions policy (and the secret's own
          policy, and KMS if the key is a customer managed one)
        - returns the secret's value
````

The `GetSecretValue` call makes one request, to Secrets Manager, signed with those credentials. **Secrets Manager checks the role's permissions policy, not STS,** before it returns the secret. Once the credentials are issued, STS is not in the request path again: it stands in front of the role when the role is assumed, and never between the role and the target service.

#### Two separate logins

The app holds two logins, each with its own lifetime:

| | Gets the app into | Issued by | Refreshed by |
| --- | --- | --- | --- |
| Role credentials | AWS APIs, such as Secrets Manager | [STS](../aws-services/aws-identity/sts.md) | EC2, with STS, before they expire. The SDK re-reads them. |
| Database password | The [RDS](../aws-services/aws-databases/rds.md) database | Stored in Secrets Manager | The rotation function, on the schedule set for the secret |

The role credentials never reach the database, and the password never calls AWS. Without the role, the instance would need an access key stored on it to authenticate to Secrets Manager, which is the long-term secret the setup was meant to remove.

## Related

- [iam.md](../aws-services/aws-identity/iam.md): the policy logic and the trust policy that the evaluation and roles sections summarize.
- [sts.md](../aws-services/aws-identity/sts.md): what an assumed role hands back, and why STS stands in front of the role but never between the role and the target service.
- [secrets-manager.md](../aws-services/aws-security/secrets-manager.md): the service behind the secret in the example, with its rotation, caching and resource policy.
- [systems-manager.md](../aws-services/aws-monitoring/systems-manager.md): Parameter Store's types, tiers and hierarchy.
- [choosing-secrets-and-configuration-services.md](choosing-secrets-and-configuration-services.md): the pick-rules for where a secret, a configuration value or a key lives.
- [kms.md](../aws-services/aws-security/kms.md): the key the secret is encrypted with, which the role needs `kms:Decrypt` on when it is a customer managed key.
- [rds.md](../aws-services/aws-databases/rds.md): the database the app logs in to with the password from the secret.
- [architecting-on-aws.md](architecting-on-aws.md): the Secure domain this topic belongs to, where security is never traded away.
