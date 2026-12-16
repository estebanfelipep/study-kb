# Security checks: from the edge to the data

This file maps every security check a request can meet on AWS, from the organization down to the data, and says which level each one sits at, what it does and what it does by default.

## Two kinds of check

A request has to pass **both** kinds.
- Identity checks
- Networks checks

A role that allows `s3:GetObject` still can't read a bucket it has no network path to, and a network path doesn't help a caller whose policy says no.

| | **Identity checks** | **Network checks** |
| --- | --- | --- |
| Question | Who may call which AWS API, or open which resource? | Which traffic may reach what? |
| Tools | IAM, SCPs, resource policies, key policies | Gateways, route tables, NACLs, security groups |
| Blind to | Where the caller is, unless a condition checks it (`aws:SourceIp`, `aws:SourceVpce`) | Who the caller is |

A third group, **detect and audit**, doesn't block anything. It records what happened.

The network checks are described level by level, with diagrams, in [network-levels.md](network-levels.md). This file keeps the identity and detect-and-audit checks and shows how all three work together.

## Where each check sits

Each level contains the next. A check at one level applies to everything inside it. Under each level, a **Note** explains the level, and the bullets after it are the levels it contains.

- **Global and edge:** checks that apply before a request reaches any Region, or to every account at once.
	- **Note:** global services such as IAM, Route 53 and CloudFront aren't tied to a Region.
	- **Organizations:** SCPs and RCPs set the ceiling for every account.
		- **Note:** an organization groups many AWS accounts under one management account, so policies, billing and audit are set once. Accounts are usually split by purpose (business unit, environment or workload), not by Region, because every account can use any Region. Accounts sit in organizational units (OUs), folders that pass SCPs down to the accounts inside them.
			- **SCP (service control policy):** caps what the users and roles in an account can do.
			- **RCP (resource control policy):** caps what can be done to the resources in an account, by anyone.
	- **IAM and Identity Center:** who may call which API.
	- **Edge services:** Route 53, CloudFront, WAF and Shield filter traffic on its way in.
- **Account:** the main security and billing boundary. Root user, CloudTrail, Config, GuardDuty.
	- **Note:** an AWS account is a container for resources and identities, with its own root user, IAM users and roles, and bill. It isn't tied to a Region. It is the strongest isolation boundary on AWS: nothing is shared with another account unless you allow it, so a breach in a dev account can't reach prod.
	- **Region:** where the regional services live. KMS, Secrets Manager, API Gateway, S3, DynamoDB.
		- **Note:** API Gateway is a regional service outside any VPC, with no security group. It touches the VPC in two places: a **private API** is reachable only through an `execute-api` interface endpoint, and a **VPC link** lets it reach backends in private subnets.
		- **VPC:** your private network. It spans every AZ in the Region. Endpoints, Network Firewall, Flow Logs, the Route 53 Resolver.
			- **Subnet:** lives in exactly one AZ. Route table, NACL, NAT gateway.
				- **Load balancer:** its own security group, TLS and, on an ALB, WAF.
				- **Network interface (ENI):** where the security group attaches.
					- **Note:** a security group belongs to the ENI, not the instance. Anything with an ENI in your VPC can have one: EC2, a Fargate task, a Lambda function attached to a VPC, RDS, interface endpoints and load balancers. S3, DynamoDB, SQS and SNS have none, so IAM and resource policies protect them.
					- **Instance, task or function:** IAM role, IMDSv2, Session Manager.
						- **Application:** API Gateway authorizers, Cognito.
							- **Data:** bucket and key policies, KMS, TLS.

## Checks by level

Each section lists the checks at one level, grouped as **Identity** and **Detect and audit**. A group is left out when the level has nothing of that kind. The **Network** checks of each level are in [network-levels.md](network-levels.md), and each section here points to its part of that file.

### Organization

**Network:** see [Above the network](network-levels.md#Above%20the%20network).

**Identity**

- **SCP:** sets the maximum permissions for every user and role in the accounts below it, **including each member account's root user**. It grants nothing. It is inherited down the OU tree, so every level must allow. It doesn't apply to the management account or to service-linked roles. **Default:** `FullAWSAccess` is attached everywhere, so nothing is blocked until you add a deny, or replace it with allows.
- **RCP:** sets the maximum that **resources** in the accounts allow, for example "no access from outside the organization". **Default:** none.
- **Control Tower controls:** **preventive** (SCPs), **detective** (Config rules) and **proactive** (CloudFormation hooks).

**Detect and audit**

- **Organization trail:** one CloudTrail trail for every account, delivered to a central log-archive account. Member accounts can't turn it off.
- **Delegated administrator:** GuardDuty, Security Hub and Config can each have one account that sees every account.

### Account

**Network:** see [Above the network](network-levels.md#Above%20the%20network).

**Identity**

- **Root user:** full access that IAM can't restrict, only an SCP in member accounts. Turn on MFA, create no access keys, and use it only for root-only tasks. There is one per account.
- **IAM users and roles:** the evaluation order is explicit deny, then explicit allow, then implicit deny. A role's **trust policy** says who may assume it. A **permissions boundary** caps one user or role and grants nothing. A group can't be a `Principal`. **Default:** a new user or role has **no permissions**.

**Detect and audit**

- **CloudTrail:** records API calls, who did what and when. **Default:** **Event history** keeps 90 days of management events, free. Create a trail to keep them longer.
- **Config:** records configuration changes and checks them against rules. **Default:** **off**.
- **GuardDuty and Security Hub:** threat findings, and findings gathered from many services. **Default:** **off**.
- **IAM Access Analyzer:** finds resources shared outside the account, and unused access.

### Edge

**Network:** see [Edge](network-levels.md#Edge).

**Identity**

- **CloudFront OAC:** CloudFront signs each request to an S3 origin, so the bucket stays private (Block Public Access on) and users can't skip CloudFront, WAF and geo restriction by calling S3 directly. The bucket policy allows `cloudfront.amazonaws.com` with an `AWS:SourceArn` condition for your distribution. With SSE-KMS, the **key policy** must also let CloudFront decrypt. **Default:** none until you create it and add the bucket policy.
- **Signed URLs and cookies:** only users your app signed a link for can download private content.
- **Field-level encryption:** encrypts sensitive form fields at the edge.

**Detect and audit**

- **WAF logs:** requests, sent to CloudWatch Logs, S3 or Firehose, plus sampled requests. **Default:** off.
- **CloudFront logs:** standard and real-time logs. **Default:** **off**.
- **Shield Advanced:** attack metrics.

### Region

**Network:** see [Region](network-levels.md#Region).

**Identity**

- **KMS key policy:** the gatekeeper. Nobody uses a key unless its key policy allows it. **Default:** the default key policy trusts the account, which lets IAM policies grant access. Keys stay in their Region, except multi-Region keys.
- **Secrets Manager:** IAM plus an optional resource policy. Secrets are encrypted with KMS.
- **STS:** use regional endpoints.
- **Region restriction:** an SCP condition on `aws:RequestedRegion`.

**Detect and audit**

- **GuardDuty, Config and Security Hub are per Region.** Enable them in **every** Region, even unused ones, because attackers launch resources where nobody looks. Use a **multi-Region** CloudTrail trail.

### VPC

**Network:** see [VPC](network-levels.md#VPC).

**Identity**

- **Endpoint policy:** filters what can go through the endpoint. Pair it with a bucket condition on `aws:SourceVpce` so the bucket is reachable **only** through that endpoint. **Default:** **full access** to the service.

**Detect and audit**

- **VPC Flow Logs:** source and destination IP, port, protocol, bytes and ACCEPT or REJECT, **not the contents**. Delivered to CloudWatch Logs, S3 or Firehose. They can be set per VPC, subnet or ENI. **Default:** **off**.
- **Traffic Mirroring:** copies the actual packets for deep inspection.
- **Reachability Analyzer:** tests whether a path exists and shows what blocks it.

### Subnet and Availability Zone

**Network:** see [Subnet and Availability Zone](network-levels.md#Subnet%20and%20Availability%20Zone).

**Detect and audit**

- **AWS Health Dashboard:** shows AZ-level events.

### Load balancer

**Network:** see [Load balancer](network-levels.md#Load%20balancer).

**Identity**

- **ALB authentication action:** signs users in with Cognito or an OIDC provider **before** forwarding the request, so the app gets only logged-in users.

**Detect and audit**

- **Access logs:** each request, delivered to S3. ALBs also have connection logs. **Default:** **off**.

### Network interface (ENI)

**Network:** see [Network interface](network-levels.md#Network%20interface).

### Instance and OS

**Network:** see [Instance and OS](network-levels.md#Instance%20and%20OS).

**Identity**

- **IAM role:** an EC2 instance profile (one role per instance), an ECS **task role** (the app) and **execution role** (pull the image, write logs), a Lambda execution role, or EKS Pod Identity or IRSA. Credentials come from STS and rotate automatically. **Default:** no role, so the code can't call any AWS API.
- **IMDSv2:** requires a session token (a `PUT` first), which blocks SSRF attacks from stealing the role's credentials. Enforce it with `HttpTokens=required`. Hop limit 1 stops containers from reaching it. **Default:** v1 and v2 are both allowed on older instances.
- **Session Manager:** access controlled by IAM, with no SSH keys, no bastion host and no public IP. It needs the SSM agent and a role with `AmazonSSMManagedInstanceCore`.
- **EC2 Instance Connect, key pairs, Patch Manager:** Instance Connect pushes a 60-second SSH key through IAM, and port 22 stays open. A key pair is what SSH authenticates with. Patch Manager keeps the OS patched.

**Detect and audit**

- **Inspector:** scans EC2 (through the SSM agent), ECR images and Lambda for known vulnerabilities.
- **GuardDuty runtime monitoring:** watches behavior on EC2, ECS and EKS.
- **CloudWatch agent and Session Manager logs:** OS logs, memory and disk. Session logs go to S3 or CloudWatch Logs.

### Application

**Network:** see [Application](network-levels.md#Application).

**Identity**

- **API Gateway authorizer:** **IAM** (SigV4), a **Cognito user pool** (checks the JWT) or a **Lambda authorizer** (custom logic). **Default:** **none, so the method is open to anyone with the URL.**
- **Cognito:** user pools sign users in and issue JWTs. Identity pools give them scoped AWS credentials.
- **Inside the app:** which user may see which record is still your code.

**Detect and audit**

- **App logs, X-Ray and API Gateway logs:** application behavior and traces, plus API Gateway **access and execution logs**. **Default:** **off** for API Gateway.

### Data

**Network:** see [Data](network-levels.md#Data).

**Identity**

- **Bucket policy:** same account, an allow in IAM **or** the bucket policy is enough when the policy names the principal. Cross-account, **both** must allow. **Default:** a new bucket is **private**, with Block Public Access on and ACLs off.
- **KMS:** reading an SSE-KMS object also needs `kms:Decrypt` on the key. **Default:** new objects get SSE-S3 encryption.
- **Deletion protection:** **Object Lock**, versioning and **MFA Delete**.
- **RDS:** encryption is chosen **at creation**. Passwords come from Secrets Manager, or use IAM database authentication.
- **EBS:** **encryption by default** is an account-and-Region setting. **Default:** **off** until you turn it on.

**Detect and audit**

- **Macie:** finds PII and sensitive data in S3.
- **CloudTrail data events:** object-level calls such as `GetObject` and `PutObject`. They tell you who read which file. **Default:** **off**, extra cost.
- **S3 server access logs, RDS logs, Config rules:** bucket requests, database logs, and checks such as "buckets must be encrypted".

## Defaults to remember

Exam traps often hide in the defaults.

| Control | Default | What you do |
| --- | --- | --- |
| New **security group** | All inbound **denied**, all outbound **allowed** | Add inbound allow rules per source and port |
| VPC's **default security group** | Created with every VPC, **can't be deleted**. Inbound from the same group, all outbound | Edit its rules (best practice: remove them all) and create your own groups |
| **Default NACL** | All inbound and outbound **allowed** | Add deny rules if needed |
| **Custom NACL** | All inbound and outbound **denied** | Allow the port **and** the ephemeral ports for return traffic |
| **Custom VPC** | No internet gateway. All subnets reach each other (local route) | Attach an internet gateway and route only the public subnets to it |
| **Default VPC** | Public subnets, internet gateway attached, public IPs on | Avoid for production |
| New **IAM user or role** | No permissions | Attach least-privilege policies |
| **SCPs** | `FullAWSAccess` attached | Add denies, or replace it with allows |
| **VPC endpoint policy** | Full access | Restrict it to your resources |
| **KMS key** | Only what the key policy allows | The default key policy delegates to IAM |
| New **S3 bucket** | Private, Block Public Access on, ACLs off, SSE-S3 encryption | A bucket policy for any other access |
| **EBS encryption by default** | Off | Turn it on in each Region |
| **API Gateway method** | No authorizer (open) | Add IAM, Cognito or a Lambda authorizer |
| **Shield Standard** | On, free | Buy Advanced for layer 7 and the response team |
| **Flow Logs, Config, GuardDuty, CloudTrail data events, ALB and CloudFront access logs** | Off | Turn them on |
| **CloudTrail Event history** | On: 90 days of management events | Create a trail for longer retention |
| **IMDS** on older instances | v1 and v2 both allowed | Require IMDSv2 (`HttpTokens=required`) |

## Following a request through the checks

### A customer's browser loads the app

```
Browser
  │ 1  Route 53 (public DNS) resolves the name to CloudFront
  ▼
CloudFront
  │ 2  TLS ends here. Shield absorbs DDoS. WAF blocks injection
  ▼
Internet gateway
  │ 3  The VPC has an internet path
  ▼
Public subnet
  │ 4  Route table sends it on. NACL allows 443 in, ephemeral
  │    ports out
  ▼
ALB
  │ 5  Its security group allows 443
  ▼
Private subnet
  │ 6  NACL allows the ALB's subnet in
  ▼
App instance or task
  │ 7  App security group allows only the ALB's security group
  ▼
Application
    8  Cognito checks the user's login token
```

### The same customer calls an API through API Gateway

```
Browser
  │ 1  Route 53 resolves api.example.com (to CloudFront if the
  │    endpoint is edge-optimized)
  ▼
WAF and Shield, then API Gateway    (outside your VPC)
  │ 2  Resource policy, throttling, authorizer (e.g. Cognito JWT)
  │
  ├──► Lambda not in a VPC: invoked directly. The request never
  │    meets your internet gateway or a security group
  │
  └──► VPC link ──► internal NLB or ALB in a private subnet
       3  From here the security groups apply as usual
```

### The app reads an object from S3

The app's role gets temporary credentials from STS. The call then passes identity checks, network checks and resource checks, and ends in the audit log.

| Step | Layer | Check |
| --- | --- | --- |
| 1 | Identity | The **SCP** allows S3 in this Region, and so does the **permissions boundary**, if any |
| 2 | Identity | The role's **identity policy** allows `s3:GetObject` on that bucket |
| 3 | Network | The private subnet's **route table** sends S3 traffic to the **gateway endpoint** |
| 4 | Network | The **endpoint policy** allows that bucket |
| 5 | Resource | The **bucket policy** doesn't deny it (same account: an allow in step 2 or here is enough) |
| 6 | Resource | The **KMS key policy** lets the role decrypt the object, if it uses SSE-KMS |
| 7 | Audit | **CloudTrail** records the call |

## Which check for the job

| The question says | Check |
| --- | --- |
| Block one IP address or range | **NACL** deny rule. Security groups can't deny |
| Only the app tier reaches the database | **Security group** whose source is the app tier's security group |
| Prevent even admins in member accounts from doing something | **SCP** |
| Only CloudFront may read the bucket | **OAC** and a bucket policy |
| Only one VPC endpoint may reach the bucket | Bucket policy condition `aws:SourceVpce`, plus an endpoint policy |
| Shell access with no open port, no SSH keys, audited | **Session Manager** |
| Block SQL injection or bad bots | **WAF** on CloudFront, an ALB or API Gateway |
| Know who read which S3 object | **CloudTrail data events** |
| See rejected traffic, without the contents | **VPC Flow Logs** |
| Find PII in S3 | **Macie** |

## Key rules

- **Traffic must pass every network level, and an API call must pass every identity layer.** An explicit deny anywhere stops it.
- **Gateways decide whether a path exists. Route tables decide where traffic goes. NACLs and security groups filter it.**
- **NACLs work on the subnet and are stateless. Security groups work on the ENI and are stateful.** Security groups are the main tool, and NACLs are for explicit denies.
- **Identity controls ignore network location** unless a condition checks it, and **network controls ignore identity**. You need both.
- **A network gateway moves packets into or out of a VPC.** API Gateway handles HTTP requests and lives outside the VPC. The ALB is the entry point that sits inside it.
- **Public Route 53 is how the world finds you.** The Route 53 Resolver is how your workloads find other names.

## Related

- [network-levels.md](network-levels.md): holds the network checks of every level, with diagrams of what sits where. This file points to its sections and keeps the identity and detect-and-audit checks.
- [vpc.md](../aws-services/aws-networking/vpc.md): defines the subnet, security group, NACL and endpoint behind the network checks, and the Region, AZ and subnet map the nested list follows.
- [iam.md](../aws-services/aws-identity/iam.md): defines the identity-based, resource-based and trust policies that most identity checks above are made of.
- [sts.md](../aws-services/aws-identity/sts.md): issues the temporary credentials a role hands to an instance, task or function.
- [access-control-and-secrets.md](access-control-and-secrets.md): works one request through the identity checks in detail: policy evaluation and a policy on each side.
- [kms.md](../aws-services/aws-security/kms.md): the key policy at the Region level and encryption at rest at the data level.
- [cloudfront.md](../aws-services/aws-networking/cloudfront.md): the edge service that carries OAC, which lets only your distribution read a private bucket.
- [api-gateway.md](../aws-services/aws-apis/api-gateway.md): the regional front door whose authorizers are the identity checks at the Application level.
- [control-tower.md](../aws-services/aws-security/control-tower.md): applies the preventive and detective controls at the organization level.
- [systems-manager.md](../aws-services/aws-monitoring/systems-manager.md): holds Session Manager and Patch Manager, the OS-level checks.
- [cloudtrail.md](../aws-services/aws-monitoring/cloudtrail.md): the audit log for the identity checks: event history, trails and data events.
- [config.md](../aws-services/aws-monitoring/config.md): records configuration changes and checks them against rules, the detective half of the account level.
- [guardduty.md](../aws-services/aws-security/guardduty.md): analyzes CloudTrail events, Flow Logs and DNS logs for threats.
- [macie.md](../aws-services/aws-security/macie.md): finds sensitive data in S3, the data-level detect check.
- [s3.md](../aws-services/aws-general-services/s3.md): the bucket policy, Block Public Access and encryption defaults used at the data level.
- [architecting-on-aws.md](architecting-on-aws.md): the Secure domain, where security is the one concern that is never traded away.
