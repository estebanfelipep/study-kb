# AWS Security Token Service (STS)

This file covers STS: the service that issues temporary credentials when a role is assumed, and the calls it offers.

## What it is

STS issues **temporary credentials**. Whenever a user, application, AWS service or another account assumes an IAM role, STS checks the request against the role's trust policy and returns credentials that carry the role's permissions and expire on their own.

### The problem it solves

Long-term access keys are a standing risk: they sit in files and environment variables, they leak, and they stay valid until someone notices and rotates them. STS replaces them with credentials that expire, so a leaked set stops working by itself and nothing long-term has to be stored.

| Without STS | With STS |
| --- | --- |
| An access key is created once and used for months | Credentials are issued on request and expire in minutes or hours |
| A leaked key works until someone rotates it | A leaked credential stops working when it expires |
| Every application stores its own keys | The application is handed credentials at run time, and stores none |
| Access to another account means creating a user there | A role in that account is assumed, and no user is created |

## Characteristics

- **Four fields:** an access key ID, a secret access key, a **session token** and an **expiration** (the time the credentials stop working). A long-term IAM user's keys have no session token and no expiration. Temporary key IDs start with `ASIA`, long-term ones with `AKIA`.
- **Lifetime:** 15 minutes to 12 hours. The default for `AssumeRole` is 1 hour.
- **Permissions:** the permissions policy of the role that was assumed. The caller's own permissions don't apply while the credentials are used.
- **Main calls:**

| Call | Used when |
| --- | --- |
| `AssumeRole` | A user, role, service or another account takes on a role |
| `AssumeRoleWithSAML` | A person signs in through corporate SSO (SAML) and gets a role |
| `AssumeRoleWithWebIdentity` | An application with an OIDC token, such as one from GitHub Actions, gets a role |
| `GetSessionToken` | An IAM user gets temporary credentials, often to use MFA with the API |
| `GetCallerIdentity` | Returns the account and ARN of whoever is calling. It needs no permissions. |

- **Endpoints:** STS has a global endpoint and Regional ones. Using the Regional endpoint is the better practice, for lower latency and resilience.
- **Called for you:** an EC2 instance, Lambda function or Glue job running as a role never calls STS by hand. The service does it and refreshes the credentials before they expire.
- **Audit:** STS calls are recorded in CloudTrail.

## How an assumption works

```
 caller ── AssumeRole ──▶ STS ── checks the role's trust policy
                           │
                           ├─ caller not named ──▶ denied
                           └─ caller named ──▶ temporary credentials
                                                with the role's
                                                permissions policy
```

The **trust policy** decides who STS lets assume the role, and the **permissions policy** decides what the credentials can do. Both are on the role. See [iam.md](iam.md#Roles%20who%20can%20assume%20them) for the trust policy, its `Principal` and the caller's side of the rule.

## What STS hands back when EC2 takes on a role

**Temporary credentials: an access key ID, a secret access key, a session token and an expiration.**

An EC2 instance gets its role through an **instance profile**. The role's trust policy names `ec2.amazonaws.com`, so STS lets the EC2 service take it on, and the credentials reach the instance through the instance metadata service. Applications on the instance read them from there. The SDKs do it automatically, and refresh them before they expire.

What comes back looks like this (the values are made up):

| Field | Sample | What it is |
| --- | --- | --- |
| Access key ID | `ASIAXAMPLE7EXAMPLE` | Identifies the credentials. `ASIA` marks it as temporary. |
| Secret access key | `wJalr…EXAMPLEKEY` | Signs each request. Never sent. |
| Session token | `IQoJb3JpZ2luX2Vj…` | Proves the credentials were issued by STS. Required on every request. |
| Expiration | `2026-12-15T19:00:00Z` | When the credentials stop working. |

The credentials carry the permissions of the instance's role, and nothing is stored on the instance's disk or in its code.

## Example

See [An EC2 instance reading a database password](../../aws-solutions-architect/access-control-and-secrets.md#An%20EC2%20instance%20reading%20a%20database%20password) in the access control and secrets file. An instance takes a role through STS, the SDK reads the credentials STS issued, and the app uses them to read a database password from Secrets Manager. The example covers the role's two policies, where the credentials come from, the code, and what the call does step by step.

## Related

- [iam.md](iam.md): a role's trust policy decides who STS lets assume it, and its permissions policy decides what the returned credentials can do.
- [choosing-secrets-and-configuration-services.md](../../aws-solutions-architect/choosing-secrets-and-configuration-services.md): the rule that an application gets an IAM role, and so STS credentials, and not stored AWS access keys.
- [cloudtrail.md](../aws-monitoring/cloudtrail.md): records every STS call, so you can see who assumed which role and when.
- [lambda.md](../aws-compute/lambda.md): a Lambda function runs with its execution role's temporary credentials, issued through STS.
- [access-control-and-secrets.md](../../aws-solutions-architect/access-control-and-secrets.md): covers STS with IAM and secrets for the exam, and holds the EC2 example of an instance using STS credentials to read a database password.
