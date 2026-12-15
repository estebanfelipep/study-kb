# AWS Identity and Access Management (IAM)

- Resources
	- https://www.youtube.com/watch?v=hAk-7ImN6iM

This file covers IAM: identities, policies, least privilege, and its role in securing a data pipeline.

## What it is

IAM manages **fine-grained access and permissions** for human users, software users, other services and microservices. It is the main service for **access management**, one of the five security areas, and applies **granular permissions per user or group using policies**. In a data pipeline, every job, function and analyst reaches AWS services through IAM.

- AWS turns each request into the **request context**: who's asking, which action, on which resource.
- Before it reads a single policy, the answer is no. Nothing said yes, so it's an **implicit deny**.
- An **identity-based policy** sits on whoever asks; a **resource-based policy**, like a bucket policy, sits on the resource.
- Inside one account, an Allow in either one, or both, lets the request in. Across two accounts, both sides must allow.

## Characteristics

- Used in **every stage** of the pipeline; a security service rather than a governance one.
- Grants access to AWS **services and API actions**, such as `s3:GetObject` on a bucket. Granularity is bucket, prefix or object. Column, row and cell access to data is [Lake Formation](../aws-analytics/lake-formation.md)'s job; the two work together.
- Also used for **data access** monitoring, through permissions and access logs, alongside [CloudTrail](../aws-monitoring/cloudtrail.md) and [GuardDuty](../aws-security/guardduty.md).

### Identities: who is asking

An identity is whoever (or whatever) sends a request to AWS. IAM has four kinds:

````
AWS account
│
├── Root user          owner of the account, unlimited power
│                      → lock it away, don't use it day to day
│
└── IAM
    │
    ├── Group "data-engineers"    ◀── policy: read the raw bucket
    │   ├── User alice                (every member gets it)
    │   └── User bob
    │
    ├── User "onprem-app"         ◀── policy attached directly
    │
    └── Role "glue-sales-etl"     ◀── policy: raw in, cleaned out
            ▲
            └── assumed by a Glue job, a Lambda function or a
                federated user, with temporary credentials
````

| Identity | What it is | Credentials | Typical use |
| --- | --- | --- | --- |
| **Root user** | The identity created with the account, with unrestricted access to everything in it | Long-term | Almost nothing. See the best practices below |
| **User** | One person or one application | Long-term | Software users, as a fallback when a role can't be used. People are better served by IAM Identity Center |
| **Group** | A set of users | None: you can't sign in as a group | Attach a policy once and every member gets it |
| **Role** | An identity that whoever needs it **assumes** | Temporary | AWS services (a Glue job), applications and federated users. An EC2 instance gets its role through an instance profile, so no keys are stored on it |

Not any entity can assume a role: the role's **trust policy** names who may (see [Roles: who can assume them](#Roles%20who%20can%20assume%20them)).

**A service that needs permissions: user or role?** Where it runs decides:

| The service runs… | It gets permissions through |
| --- | --- |
| **On AWS** (EC2, Lambda, Glue) | A **role**. Temporary credentials, nothing stored |
| **In another AWS account** | A **role** it assumes, or a resource-based policy that names its account as the `Principal` (see below). No user is created |
| **Outside AWS** (on-premises, another cloud, a SaaS tool) | Usually a **user's access keys**, because nothing hands it a role automatically. Federating an identity it already has is the alternative |

A user for a service is therefore the **fallback for services outside AWS**, not the default. Its access keys are long-term credentials: whoever holds them has the user's permissions, so keep that user's policy as small as possible.

### Policies: what is allowed

A **policy** is a JSON document that **allows or denies actions on resources**. It does nothing until it is attached to an identity (or a resource, see the next section). Each statement in it is built from these elements:

| Element | Meaning | Example |
| --- | --- | --- |
| `Effect` | Allow or deny | `"Allow"` |
| `Action` | The API call or calls | `"s3:GetObject"` |
| `Resource` | What the action applies to, as an ARN | `"arn:aws:s3:::raw/sales/*"` |
| `Principal` | Who the statement applies to. Only in resource-based policies | `{ "AWS": "arn:aws:iam::444455556666:root" }` |
| `Condition` | An extra requirement, optional | `aws:PrincipalOrgID` equals the organization's ID |

**Explicit deny always wins** over any allow.

### Identity-based vs resource-based policies

|  | **Identity-based** | **Resource-based** |
| --- | --- | --- |
| Attached to | A user, group or role | The resource itself, such as an S3 bucket |
| Answers | "What can this identity do?" | "Who can reach this resource?" |
| `Principal` | Not written: the identity it is attached to is the principal | **Required**: the statement must say who it applies to |
| Example | A Glue job role may read `raw/sales/*` | A bucket policy lets another account read `curated/sales/*` |

Only some services support resource-based policies, such as S3 buckets and KMS keys.

#### Identity-based example

This policy is attached to the role `glue-sales-etl`. It names no principal, because the role is the principal:

````json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::raw/sales/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::cleaned/sales/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:us-east-1:111122223333:key/<raw-key-id>"
    },
    {
      "Effect": "Deny",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::hr",
        "arn:aws:s3:::hr/*"
      ]
    }
  ]
}
````

The `Condition` on the `PutObject` statement shows the structure: **operator** (`StringEquals`), then the **condition key** (`s3:x-amz-server-side-encryption`), then the **value** it must have (`aws:kms`). The write is allowed only when the request asks for KMS encryption.

The last statement is a **deny** rule: whatever else the role is ever granted, it can't touch the `hr` bucket. Allow and deny statements sit side by side in one policy. When both apply to the same request, the explicit deny wins.

#### Resource-based example

This bucket policy is attached to the bucket `curated`. It must say who it grants access to, so it names the other account as the `Principal`:

````json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:root" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::curated/sales/*",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "true"
        }
      }
    }
  ]
}
````

Same structure here: operator (`Bool`), condition key (`aws:SecureTransport`), value (`"true"`). The other account can read the objects only over HTTPS.

A `Principal` can be:

- an account
- a role
- an AWS service, such as `cloudfront.amazonaws.com`, usually with a condition such as `AWS:SourceArn`
- `"*"` (anyone), but only with a condition such as `aws:PrincipalOrgID`, or in a `Deny` statement

**Cross-account access** needs both sides to allow it: the resource-based policy on the resource **and** an IAM policy on the caller.

````
Account B (the caller)            Account A (owns the bucket)
┌─────────────────────────┐       ┌─────────────────────────┐
│ role "analyst"          │       │ bucket "curated"        │
│ identity policy:        │ ────▶ │ bucket policy:          │
│ allow s3:GetObject  ✔   │       │ allow account B     ✔   │
└─────────────────────────┘       └─────────────────────────┘
      Both must allow it, or the request is denied.
````

### Roles: who can assume them

A role is both an **identity** (it has permissions) and a **resource** (someone has to be allowed to become it). So it carries both kinds of policy:

|  | **Permissions policy** | **Trust policy** |
| --- | --- | --- |
| Kind | Identity-based | **Resource-based**, attached to the role itself |
| Answers | "What can this role do once it is assumed?" | "**Who may assume this role?**" |
| `Principal` | Not written: the role is the principal | **Required**: an account, user, role, AWS service or federated identity |
| `Action` | `s3:GetObject` and so on | `sts:AssumeRole` (`sts:AssumeRoleWithSAML` or `sts:AssumeRoleWithWebIdentity` for federated identities) |
| Required | For the role to be able to do anything | Always: every role has one, and a role can't be created without it |

**Any entity can't assume a role.** Only the principals named in its trust policy can. This trust policy lets the EC2 service take on the role `report-reader` (this is how an instance gets its role through an instance profile), and no other service:

````json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
````

There is no `Resource` element, because the resource is the role the policy is attached to. A `Condition` is optional, for example to require MFA.

**There is only one kind of trust policy.** "Trust policy" always means this resource-based policy attached to a role. Only roles have one, because only roles are assumed: users and groups have identity-based policies only. What varies from role to role is the `Principal`, and the `Action` that goes with it:

| Who assumes the role | `Principal` | `Action` |
| --- | --- | --- |
| An AWS service (EC2, Lambda, Glue) | `{ "Service": "ec2.amazonaws.com" }` | `sts:AssumeRole` |
| A user or role in the same account | The user or role ARN, or the account `root` | `sts:AssumeRole` |
| Another AWS account | The other account's ARN | `sts:AssumeRole` |
| A person signing in through SAML (corporate SSO) | `{ "Federated": "arn:aws:iam::…:saml-provider/…" }` | `sts:AssumeRoleWithSAML` |
| An application using a web identity (OIDC, such as GitHub Actions) | `{ "Federated": "arn:aws:iam::…:oidc-provider/…" }` | `sts:AssumeRoleWithWebIdentity` |

A **group can't be a `Principal`**, in a trust policy or any other resource-based policy. To let a group's members assume a role, name the account in the trust policy and attach a policy that allows `sts:AssumeRole` to the group.

## Example

A Glue ETL job runs as the role `glue-sales-etl`, with the identity-based policy shown above: read `s3://raw/sales/*`, write `s3://cleaned/sales/*` (only with KMS encryption), and `kms:Decrypt` on the raw bucket's key. Nothing else. If the job is compromised, it can't touch HR data. A partner account then reads the curated sales data through the resource-based bucket policy above, with no IAM user created in this account.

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
- **Different accounts:** both policies must allow it, as in the cross-account diagram above.
- **Either way:** an explicit deny in any policy blocks the request.

### An EC2 instance reading a database password

An application on an EC2 instance needs the password of an RDS database. The password is stored in [Secrets Manager](../aws-security/secrets-manager.md) as the secret `booking/prod/db`, so it is never in the code or on the instance. The instance runs as the role `booking-app-role`, through an instance profile.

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

The role carries two policies, as described under [Roles: who can assume them](#Roles%20who%20can%20assume%20them):

- **Trust policy:** names `ec2.amazonaws.com`, so [STS](sts.md) lets the EC2 service take the role. This is the policy shown in that section.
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
| [STS](sts.md) | The AWS service that issues the credentials | EC2 gets them when it takes the role, and again before each expiration. The app never sees this. |
| Instance metadata service | A local endpoint on the instance, at `169.254.169.254` | Serves the current credentials to whatever runs on the instance. This is what the SDK reads. |

What STS returns (a key ID, a secret, a session token and an expiration), the calls it offers and how an assumption works are in [sts.md](sts.md).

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
| Role credentials | AWS APIs, such as Secrets Manager | [STS](sts.md) | EC2, with STS, before they expire. The SDK re-reads them. |
| Database password | The [RDS](../aws-databases/rds.md) database | Stored in Secrets Manager | The rotation function, on the schedule set for the secret |

The role credentials never reach the database, and the password never calls AWS. Without the role, the instance would need an access key stored on it to authenticate to Secrets Manager, which is the long-term secret the setup was meant to remove.

### Best practices

- **Don't use the root user for daily operations.** It has unlimited power over the account, so if it is attacked the damage is total. Create an identity with only the permissions the daily work needs, and use that instead.
- **Least privilege:** grant only what's needed. A Glue job role should read one bucket prefix and write another, not `s3:*`.
- **People sign in through IAM Identity Center** (SSO) rather than as IAM users, so nobody carries long-term credentials. This is also the best way to give the daily-operations identity above.
- **Give services and applications a role**, not a user. The role hands out temporary credentials. The exception is a service outside AWS, as described under identities.
- **Implement robust access control** by creating roles and policies that control who can access which resources.
## Related

- [choosing-security-and-monitoring-services.md](../../aws-data-engineering/choosing-security-and-monitoring-services.md): compares IAM with Lake Formation (service actions on buckets vs columns, rows and cells of data) and with resource policies (attached to identities vs to the resource, for cross-account access).
- [security-and-monitoring-on-aws.md](../../aws-data-engineering/security-and-monitoring-on-aws.md): IAM is the course service for access management and for monitoring data access, and implements the "robust access control" best practice.
- [data-security-and-monitoring.md](../../../data-engineering/data-security-and-monitoring.md): IAM implements access management, one of the five security areas, with granular permissions per user or group using policies.
- [lake-formation.md](../aws-analytics/lake-formation.md): IAM lets a user reach the services, and Lake Formation decides which data (columns, rows, cells) they see. They work together.
- [s3.md](../aws-general-services/s3.md): a bucket policy is the main example of a resource-based policy, and S3 adds its own rules on top, such as the bucket vs object ARNs.
- [kms.md](../aws-security/kms.md): a Glue job role's IAM policy includes `kms:Decrypt` on the raw bucket's key so it can read encrypted data.
- [cloudtrail.md](../aws-monitoring/cloudtrail.md): for data access monitoring, IAM sets the permissions and CloudTrail logs how they're used, including denied calls.
- [glue.md](../aws-analytics/glue.md): each Glue job runs as its own IAM role, scoped to the bucket prefixes it reads and writes (least privilege), and each Glue crawler runs with an IAM role that grants it read access to the data it scans.
- [bedrock-poc.md](../../aws-ai-engineering/bedrock-poc.md): a Bedrock PoC grants Bedrock access through least-privilege IAM roles and policies from day one.
- [sts.md](sts.md): STS checks a role's trust policy and returns the temporary credentials that carry the role's permissions.
- [secrets-manager.md](../aws-security/secrets-manager.md): a role needs `secretsmanager:GetSecretValue` on a secret to read it, as in the EC2 example above, where the secret holds an RDS password.
- [rds.md](../aws-databases/rds.md): the database in the EC2 example. The app logs in to it with the password from the secret, not with its role's credentials.
