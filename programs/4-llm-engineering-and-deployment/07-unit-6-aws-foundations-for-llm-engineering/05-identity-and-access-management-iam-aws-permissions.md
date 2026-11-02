<!-- Generated from Ready Tensor lesson CELINbeP. Edit the converter, not this file. -->

# Identity and Access Management (IAM): AWS Permissions Explained Clearly

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 6 - AWS Foundations for LLM Engineering](./README.md) · Lesson 5 of 9  
**Authors:** Ready Tensor, Wasif Mehmood · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk7-L4-IAM.jpeg](./images/05-llmed-wk7-l4-iam.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - EC2 and S3 Essentials](./04-ec2-and-s3-essentials-core-aws-building-blocks-for-llm.md)

➡️ [Next - AWS IAM for Bedrock](./06-aws-iam-for-bedrock-setting-up-roles-permissions-and-trust.md)

---

<br>

> [!NOTE]
>
> # From Colab to Production: Why IAM Matters
>
> When you move from Colab or Runpod to AWS, you're making a fundamental shift.
>
> </br>
>
> Colab and Runpod give you a sandbox where everything just works—upload data, run scripts, save checkpoints. It's built for experimentation.
>
> </br>
>
> AWS is built for production. That means access is controlled, every action is logged, and nothing happens unless permissions allow it.
>
> </br>
>
> **Identity and Access Management (IAM) is the system that makes this possible.**
>
> </br>
>
> This lesson gives you the IAM foundation you'll use throughout SageMaker, Bedrock, and EC2. Once you understand the core patterns, AWS stops feeling locked down — and starts feeling predictable.

---

# Enterprise-Grade Security With IAM

In traditional ML workflows, the hardest parts are often data cleaning, modeling, or optimization.

In AWS-based ML workflows, the hardest part — at least at first — is **getting permissions right**. AWS assumes you're running production systems handling sensitive data, where every action needs to be:

- **Authorized** — who's allowed to do this?
- **Auditable** — who actually did it?
- **Contained** — can they only access what they need?

This is not AWS being annoying — it’s AWS taking security seriously. It's how you prevent accidental data leaks, enforce compliance requirements, and keep cloud costs from spiraling out of control.

This lesson gives you the IAM foundation you'll rely on for SageMaker, Bedrock, EC2, and CloudWatch throughout this week. Once you understand the core patterns, most IAM behavior becomes predictable—and you'll spend less time debugging "Access Denied" errors and more time actually training models.

---

# What IAM Actually Is

**IAM (Identity and Access Management)** controls **every** action in AWS. Every API call you make — manually or through a service — must pass two checks:

1. **Who are you?** (user or role)
2. **Are you allowed to do this?** (policy evaluation)

A clean mental model for IAM has just four ideas:

![what-IAM-is-v4.jpeg](./images/05-what-iam-is-v4.jpeg)

<h2>Identities</h2>

These represent **who** you are:

- users (humans) and user groups
- roles (machines / services)

<h2>Resources</h2>

These are the nouns of AWS:

- S3 buckets
- SageMaker jobs
- Bedrock models
- EC2 instances
- CloudWatch log groups

<h2>Policies</h2>

These specify **what** an identity can do on a resource.\
A policy is just structured JSON saying:

- Effect: allow or deny
- Action: specific API operations
- Resource: which ARN(s) they apply to

<h2>Trust</h2>

This tells AWS **who is allowed to assume a role**.\
For example, SageMaker can assume a role, but only if the trust policy says so.

Understand these four pieces, and IAM stops feeling complicated and starts feeling obvious.

---

# Users: Human Identities in AWS

Users represent real human beings.\
You log into the AWS Console as a user. You run CLI commands as a user.\
Users have:

- a console password
- MFA
- optionally, access keys for CLI/SDK use

But here’s the crucial insight:

**Users do NOT run ML jobs.**

AWS services do — and services use **roles**, not users.

# User Groups: Shared Permissions for Teams

Groups are permission buckets.\
You attach policies to a group, and every user in that group inherits those permissions.

A typical setup:

- `Administrators` group — full access for platform engineers
- `ML-Engineers` group — permissions for SageMaker, S3, and CloudWatch
- `Data-Scientists` group — access primarily for training/inference workflows

Groups allow companies to manage hundreds of engineers without configuring each person manually.

---

# Policies: JSON Rules That Control Access

Policies in AWS are objects that define what actions are allowed or denied on what resources.

<h2>Policy Anatomy — Only the 20% You Need</h2>

A minimal IAM policy looks like this:

```json
{
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

Here’s the simple interpretation:

- **Action** — the verb (what you’re trying to do)
- **Resource** — the noun (what you’re trying to do it to)
- **Effect** — allow or deny

Everything else — conditions, matching patterns, advanced structure — is helpful later, but unnecessary to understand 95% of LLM workflows.

---

# IAM Roles: How AWS Services Get Permissions

Now we get to the part that actually powers ML workloads: roles.

Roles are AWS’s mechanism for:

- giving services temporary credentials
- rotating keys automatically
- running jobs securely
- avoiding hardcoded credentials entirely

Every SageMaker training job you run, every Bedrock customization you launch, every EC2 instance you deploy — **all of them act through roles**.

Roles have two halves:

<h2>1. Trust Policy</h2>

Who is allowed to assume this role?

Examples:

```json
"Service": "sagemaker.amazonaws.com"
```

```json
"Service": "bedrock.amazonaws.com"
```

```json
"Service": "ec2.amazonaws.com"
```

<h2>2. Permission Policy</h2>

Once assumed, what is the role allowed to do?

For example:

- read from S3
- write training outputs
- push logs to CloudWatch
- call SageMaker APIs

<h2>The Rule of Thumb</h2>

Users are humans and roles are for machines.

This one sentence will save you hours of headache.

---

# Identity Policies vs Resource Policies

![identity-vs-resource-policies.jpeg](./images/05-identity-vs-resource-policies.jpeg)

AWS checks two things independently:

<h2>Identity-based policy</h2>

This is a policy that is attached to a user or group. It answers the question for an identity:\
“What can _I_ do?”

Example:\
Your role allows `s3:GetObject` on all buckets.

<h2>Resource-based policy</h2>

This is a policy that is attached to a resource. It answers the question for a resource:\
“Who can access _me_?”

Example:\
An S3 bucket has a policy that only allows reads from a specific IAM role.

<h2>Both must say YES</h2>

Even if your identity allows `GetObject`, the bucket can still deny it.

So the request fails if:

- the identity says “allow” but the bucket says “deny,” or
- the bucket allows access but the identity doesn’t.

This is why S3 errors are so common:\
a role may be allowed to read S3 **in general**, but a specific bucket can still block that access.

IAM is a two-handed lock.

---

# Creating IAM Roles: A Reusable 5-Step Workflow

Here’s the workflow you’ll use again and again as you create roles for SageMaker, Bedrock, EC2, and other services.\
It’s simple, repeatable, and — when combined with the debugging trick you’ll see in a moment — helps you avoid giving more permissions than you need.

1. Open IAM → **Create Role**
2. Select the AWS service (SageMaker, Bedrock, EC2)
3. AWS generates the **trust policy** automatically
4. Attach the initial permission policies (managed or minimal custom)
5. Save and copy the role ARN

This gives you a starting role — good enough to run, not perfect.

And that’s intentional.

---

# A Practical Workflow: Let AWS Tell You What’s Missing

A common beginner mistake is trying to predict every permission a role will need.

A better approach — used widely by production teams — is:

1. Give the role a minimal, reasonable starting set of permissions
2. Run the job (SageMaker / Bedrock / EC2)
3. Let it fail with `AccessDenied`
4. Read the exact permission AWS says is missing
5. Add only that permission
6. Re-run the job

IAM error messages are surprisingly helpful when you read them carefully.\
They almost always look like:

```txt

AccessDenied: User: arn:aws:sts::<acct>:assumed-role/MySageMakerRole/...
is not authorized to perform: s3:GetObject on resource arn:aws:s3:::my-bucket/path/file.json

```

This message gives you everything you need:

- **which action** is missing (`s3:GetObject`)
- **on which resource** (`my-bucket/path/*`)
- **which role** attempted the action

Instead of guessing, you just copy that action into your policy and re-run.

Over time, your role becomes _exactly_ as permissive as it needs to be — no more, no less.

---

> [!TIP]
>
> **Trial and Error with IAM**
>
> LLM workflows touch many services:
>
> - S3
> - ECR
> - CloudWatch Logs
> - SageMaker Training
> - Bedrock Customization
> - EC2 Metadata Service
>
> Trying to enumerate all required permissions ahead of time is error-prone and leads to one of two bad outcomes:
>
> - **overprovisioned roles** (security risk)
> - **excessive time reading documentation** (productivity loss)
>
> The “run and read the AccessDenied message” pattern gives you a very AWS-native form of least privilege.
>
> It’s not sloppy — it’s iterative, auditable, and safe.

---

# IAM Best Practices for LLM Engineers

![iam-best-practices.jpeg](./images/05-iam-best-practices.jpeg)

A concise and high-impact checklist:

- use least privilege
- avoid wildcards (“\*”) in Actions and Resources
- avoid public S3 buckets and unnecessary public EC2 exposure
- never hardcode credentials
- use roles inside AWS
- enable MFA for all users
- rotate access keys regularly (local dev only)
- prefer AWS-managed policies when learning
- separate dev / staging / prod IAM boundaries
- use CloudTrail + Access Analyzer for auditing

Following these practices dramatically reduces both security risk and debugging time.

---

# What’s Next

You now understand **how IAM works conceptually**.

You’ve seen the core building blocks—users, groups, roles, policies, and trust relationships—and how they fit into real AWS workflows. You know why AWS asks for permissions, and how to reason about them instead of guessing.

In the next lesson, we’ll make this concrete.

You’ll walk through a **hands-on IAM setup** for a real LLM workflow: preparing the execution role, permissions, and S3 access that Bedrock needs for batch inference.

Nothing new conceptually—just turning the ideas you’ve learned into something you can actually apply in a real-world scenario.

Let's keep going!

---

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - EC2 and S3 Essentials](./04-ec2-and-s3-essentials-core-aws-building-blocks-for-llm.md)

➡️ [Next - AWS IAM for Bedrock](./06-aws-iam-for-bedrock-setting-up-roles-permissions-and-trust.md)

---

## Resources

- [Week 6 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week6)

---

[⬅️ Previous: EC2 and S3 Essentials: Core AWS Building Blocks for LLM Engineers](./04-ec2-and-s3-essentials-core-aws-building-blocks-for-llm.md) · [📚 Contents](../README.md) · [Next: AWS IAM for Bedrock: Setting Up Roles, Permissions, and Trust Policies ➡️](./06-aws-iam-for-bedrock-setting-up-roles-permissions-and-trust.md)
