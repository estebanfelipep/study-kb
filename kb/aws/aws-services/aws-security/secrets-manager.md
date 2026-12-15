# AWS Secrets Manager

- Resources
	- https://www.youtube.com/watch?v=ItzzgWe7elE
	- https://infinite.academind.com/courses/aws-solutions-architect-associate/562ec500-b9ed-4acf-ab75-10eca33a7117

This file covers Secrets Manager: storing, retrieving and automatically rotating secrets such as database credentials and API keys.

## What it is

Secrets Manager stores **secrets** (database credentials, API keys, tokens), encrypts them with [KMS](kms.md) and gives them to an application at runtime through an API call. No password sits in code or in a config file.

### The problem it solves

Applications need credentials (a database password, a third-party API key), and the easy places to put them are the worst ones: 
- source code
- config files
- environment variables. 

They leak through Git history, logs and container images, they get copied between environments, and changing one means editing and redeploying every application that uses it. 

So in practice they are never changed.

| Without Secrets Manager                                                       | With Secrets Manager                                                       |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| The password is written in code, a config file or an environment variable     | The application fetches it at runtime with an API call, using its IAM role |
| It leaks through Git, logs and images                                         | It is stored encrypted with KMS and never sits in the application          |
| Rotating it means editing and redeploying every application, so it is skipped | It rotates on a schedule, and applications read the current version        |
| Nobody can tell who read it                                                   | Every read and change is recorded in CloudTrail                            |
| It is shared by copying it                                                    | Access is granted through IAM, or a resource policy for another account    |

### Benefits

- **Security first.** The credential leaves the code, the settings file, the repository, the build and the server. It is stored encrypted, only the identities you allow can read it, every read is audited, and it rotates on a schedule.
- **No redeploy or restart to change a credential.** With a settings file, changing the database password locks the application out until someone edits the file and deploys again. With a secret, the application's next read gets the new value, so a manual change or a rotation touches no file and deploys nothing.
- **One place for a credential,** read by every application that needs it, instead of a copy in each one.

## Characteristics

- **Named value:** a secret is named after what it is for, such as `booking/prod/db` (app, stage, database). Its value holds key-value pairs, such as a username and a password. The application reads it with the `GetSecretValue` call.
- **Automatic rotation:** changes a secret and the password it protects together, on a schedule, using a Lambda function (see [Rotation and caching](#Rotation%20and%20caching)). For RDS, Aurora, Redshift and DocumentDB credentials AWS provides the function; for any other secret you write it. For the **master user password of an RDS database**, **managed rotation** needs no function of yours.
- **Versions and staging labels:** a secret keeps versions labeled `AWSPENDING` (the new one, while it is being set and tested), `AWSCURRENT` and `AWSPREVIOUS`, so rotation switches over without downtime.
- **Always encrypted with KMS:** with the AWS managed key by default, or a customer managed key.
- **Size:** up to about 64 KB per secret.
- **Access control:** IAM policies, plus a **resource policy** on the secret to share it with another account.
  - **Same-account trap:** a resource policy that only *allows* the application's role keeps nobody out, because any identity whose own IAM policy allows `GetSecretValue` can still read the secret. To lock it down, the resource policy **denies** `GetSecretValue` to every principal except the application's role and the rotation function's role.
  - **The Deny only shuts others out.** The application's role still needs its own Allow in its permissions policy.
- **Cross-Region replication:** copies a secret to other Regions for multi-Region applications and disaster recovery.
- **Audit:** every read and change is recorded in CloudTrail.
- **Pricing:** billed per secret per month and per API calls.

## Rotation and caching

When a rotation is due, Secrets Manager runs the rotation Lambda function, which updates the secret and the database login together:

```
 1. create   new password saved as a new secret version
                                      -> labeled AWSPENDING
 2. set      the database login is changed to the new password
 3. test     a login with the new password is tried and must work
 4. finish   the new version           -> AWSCURRENT
             the old version           -> AWSPREVIOUS
```

Only after the test passes does the new version become `AWSCURRENT`, so the application never reads a password that doesn't work.

**Applications usually cache the secret,** because a cached read is faster and saves paid API calls. The rotation function only touches the secret and the database. It runs inside Secrets Manager, so it can't clear a cache inside the application. The **application** has to refresh its own cache:

| Moment | Secret | Application cache | Login |
| --- | --- | --- | --- |
| Before rotation | old version is `AWSCURRENT` | old password | works |
| Rotation finishes | new version is `AWSCURRENT` | **still the old password** | **refused** |
| Application retries with a fresh read | unchanged | new password | works |

So the application should retry a refused login with a fresh read of the secret, instead of reusing its cached copy.


## Related

- [kms.md](kms.md): encrypts every secret. KMS manages the key, and Secrets Manager manages the value.
- [systems-manager.md](../aws-monitoring/systems-manager.md): Parameter Store is the cheaper alternative with no built-in rotation, and can read a Secrets Manager secret by path.
- [choosing-secrets-and-configuration-services.md](../../aws-solutions-architect/choosing-secrets-and-configuration-services.md): the side-by-side comparison with Parameter Store and the "if the question says… pick" rules.
- [choosing-security-and-monitoring-services.md](../../aws-data-engineering/choosing-security-and-monitoring-services.md): compares Secrets Manager with KMS and CloudHSM.
- [iam.md](../aws-identity/iam.md): a role needs `secretsmanager:GetSecretValue` (and `kms:Decrypt` for a customer managed key) to read a secret. The [EC2 example](../../aws-solutions-architect/access-control-and-secrets.md#An%20EC2%20instance%20reading%20a%20database%20password) in access-control-and-secrets.md shows the whole flow, from the role's credentials to the database login.
- [cloudtrail.md](../aws-monitoring/cloudtrail.md): records who read or changed each secret.
- [lambda.md](../aws-compute/lambda.md): runs the rotation function, and is a typical consumer of a secret.
- [rds.md](../aws-databases/rds.md): RDS credentials are the standard case for built-in rotation.
