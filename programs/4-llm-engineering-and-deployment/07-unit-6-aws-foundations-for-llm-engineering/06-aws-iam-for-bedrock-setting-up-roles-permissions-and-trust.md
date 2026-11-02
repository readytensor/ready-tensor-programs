<!-- Generated from Ready Tensor lesson wrc5NcRZ. Edit the converter, not this file. -->

# AWS IAM for Bedrock: Setting Up Roles, Permissions, and Trust Policies

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 6 - AWS Foundations for LLM Engineering](./README.md) · Lesson 6 of 9  
**Authors:** Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk7-L5-Iam-for-Bedrock.jpeg](./images/06-llmed-wk7-l5-iam-for-bedrock.jpeg)

</br>

</br>
---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - IAM Introduction](./05-identity-and-access-management-iam-aws-permissions.md)

➡️ [Next - Amazon Bedrock](./07-amazon-bedrock-for-llm-engineering-a-guide-to-managed.md)

---

<br>

> [!NOTE]
>
> # When AWS Asks for IAM
>
> All you want to do is run an LLM.
>
> </br>
>
> Maybe it’s a simple inference call. Maybe it’s a batch job over a JSONL file. You upload some inputs, click “Create job,” and expect the model to run.
>
> </br>
>
> Instead, AWS stops you.
>
> </br>
>
> Suddenly it’s asking for **IAM roles**, **trust policies**, **permissions**, and **S3 access**—none of which feel directly related to generating text.
>
> </br>
>
> This lesson slows that moment down.
>
> </br>
>
> Rather than memorizing IAM terminology or copying policies from docs, you’ll walk through a **real LLM inference workflow** and derive the permissions step by step. You’ll see who is acting, who needs access to what, and why AWS insists on an execution role before anything can run.
>
> </br>
>
> By the end, IAM won’t feel like a gatekeeper.\
> It will feel like a system you can reason about—and reuse across Bedrock, SageMaker, and other managed AWS services.

---

# The Goal of This Lesson

This lesson does two very specific things.

First, it prepares the IAM setup required for Bedrock batch inference, which you’ll run in the next lesson. You’ll create the role and permissions that allow AWS to read inputs from S3, run inference, and write outputs back to S3.

Second—and more importantly—it teaches you how IAM actually works in practice.

Our goal with this lesson is _NOT_ to teach Bedrock APIs, walk through every IAM policy field, or turn you into an IAM specialist. The goal isn’t mastery of AWS jargon or IAM policy syntax. The goal is clarity and thinking in first principles.

If you finish this lesson understanding _why_ AWS asks for certain permissions—and how to reason your way to the right setup—you’re exactly where you need to be.

---

# The Use Case We’re Preparing For

Before we talk about IAM, let’s be clear about the task itself.

This is a **simple prompt-completion task**.

We give an LLM some input text and ask it to produce a response. In practice, this looks like summarization, extraction, or classification—exactly the kind of single-turn tasks you’ve already done earlier in the program.

The only difference? Instead of sending one prompt at a time, we’re going to run this as a **batch inference job**. We’ll upload a file containing many prompts, ask AWS to process them all, and retrieve the results when the job finishes.

A few important constraints to keep in mind:

- We’re using a **pretrained model**, not a fine-tuned one
- We’re not deploying any infrastructure ourselves
- We’re not managing GPUs, servers, or inference code
- We’re just asking AWS to run inference for us

In other words, this is about as simple as an LLM workload gets.

And yet—even for this straightforward use case—AWS requires you to think about users, roles, permissions, and access control.

That’s not accidental. It’s the default.

AWS starts in a **locked-down state**, where nothing can access anything unless you explicitly allow it. This lesson shows you how to reason through that setup, starting from the task itself.

---

> [!NOTE]
>
> **Code and Policies in the Repository**
>
> This lesson focuses on understanding **why** IAM is set up the way it is—not on memorizing policy syntax.
>
> </br>
>
> All the IAM policies, S3 configurations, and setup code are available in the **lesson repository**. The video walkthrough demonstrates the complete setup process, and you can reference the repo for the exact JSON policies and CLI commands.

---

# Deriving Permissions from the Process Flow

Instead of starting with IAM concepts and terminology, we’ll start with the workflow and work backward.

This is the mental model that makes IAM predictable instead of mysterious.

## The Process Flow

Here’s what actually happens when you start a Bedrock batch inference job.

![batch-inference-flow-v5.jpeg](./images/06-batch-inference-flow-v5.jpeg)

You submit a request. Amazon Bedrock service accepts it and starts the job. The service reads input data from S3, runs inference using the selected model, and writes output data back to S3.

Now let’s identify who’s involved.

---

## The Actors Involved

There are three actors in this workflow.

First, there’s you. You’re an IAM user. You authenticate, make API calls, and submit the batch job request.

Second, there’s the AWS service. In this case, that service is Bedrock. Once the job begins, Bedrock is the thing doing the work—reading data, invoking models, and writing results.

Third, there’s S3. S3 stores the inputs before the job runs and the outputs after it completes.

That’s the entire system.

Now ask the most important IAM question: who needs permission to do what?

---

## Reasoning Through Permissions

The actors section ends with the only question that matters:

Who needs what permission?

Let’s answer it in the same order the workflow happens.

### 1) You need permission to call Bedrock

The first step is obvious: if _you_ are going to submit a batch inference job, your IAM identity needs permission to use Bedrock.

In AWS, that means your IAM user needs permissions for the Bedrock actions you’ll use (like starting a batch job).

But here’s the best practice: you typically don’t attach permissions directly to individual users.

Instead, you put users into a group, attach permissions to the group, and manage access at the group level.

> [!NOTE]
>
> **User Groups to Centralize Permissions**
>
> You might wonder - why this added layer of user groups?\
> </br>
>
> In real AWS environments, the person _running jobs_ is often not the person _managing IAM_.
>
> </br>
>
> Typically, an admin, platform team, or IT owner controls permissions. User groups let those admins centralize permissions.
>
> </br>
>
> Imagine a team of AI engineers who all need the same Bedrock access. Instead of attaching permissions to each user individually, an admin creates an `ai-engineer` group and assigns the required permissions once to that group. Then all engineers can be added to the user group and they will inherit the permissions.
>
> </br>
>
> When a new engineer joins, they’re added to the group and immediately get the right access. When access needs to change later, the admin updates the group—not every user.
>
> </br>
>
> This is how AWS keeps permissions manageable as teams grow.

---

So far, we’ve handled the “you → Bedrock” part.

Now comes the part most people miss at first.

---

### 2) Bedrock needs permission to access S3

The batch job doesn’t work unless Bedrock can:

- read the input file from S3
- write the output file back to S3

But Bedrock doesn’t automatically get access to your S3 buckets.

In AWS, services get access to other services through something called an execution role.

You create a role, attach permissions to that role (like S3 read/write), and then allow Bedrock to use it.

This is a key IAM mental model:

Users are for humans.\
Roles are for services.

Bedrock runs the job. So Bedrock needs a role.

---

### 3) The execution role is how Bedrock “borrows” permissions

So what goes into this role?

At minimum: permissions to read from the input location in S3 and write to the output location in S3.

You _can_ make this extremely granular (one bucket, one prefix, even one file). That’s what least-privilege looks like in mature systems.

For this lesson, we’ll keep it simpler: one role that can read/write the buckets we use for the batch job.

> [!NOTE]
>
> **Why does AWS use execution roles at all?**
>
> A natural question is: why isn’t it enough that _you_ have permission to use Bedrock and permission to use S3?
>
> Why can’t AWS just “connect the dots” and let Bedrock access S3 because you started the job?
>
> Because that would blur accountability and explode the blast radius.
>
> If services automatically inherited the full set of permissions of whoever clicked the button:
>
> - a service could accidentally access far more data than intended
> - you’d lose a clean record of “what did the service do vs what did the human do?”
> - privilege boundaries would become unpredictable (especially in team settings)
>
> Execution roles keep the boundary crisp:
>
> - your permissions control what you can _request_
> - the role’s permissions control what the service can _do_

---

### 4) Do you (the IAM user) also need S3 permissions?

Strictly speaking, Bedrock needs S3 access to read and write during the job.

But _you_ might also need S3 access depending on your workflow.

If you’re the one uploading the input file to S3 and downloading the outputs later, then yes—you’ll need S3 read/write permissions too.

If another system or teammate handles the S3 data movement, then you may not need S3 permissions for this job at all.

> [!NOTE]
>
> **Quick mental check**
>
> Bedrock needs S3 permissions to run the job.
>
> You need S3 permissions only if you personally move the inputs/outputs in and out of S3.

---

### 5) One more important detail: assign role vs assume role

At this point, the setup is conceptually complete:

- you can call Bedrock
- Bedrock can access S3 through an execution role

But there’s one last IAM layer that AWS enforces.

Two things must be true:

- You (the IAM user) must be allowed to _pass_ the role to Bedrock
- Bedrock (the service) must be allowed to _assume_ the role

This is where trust policies show up.

The role has a trust relationship that says: “Bedrock is allowed to assume this role.”

And your IAM identity needs permission to pass that role when creating the job.

> [!WARNING]
>
> **Why are these Trust guardrails necessary?**
>
> If any user could pass any role to any service, it would be a privilege escalation machine.
>
> A user with limited permissions could simply attach an admin role to a service and get the service to perform actions they weren’t allowed to do themselves.
>
> And if services could assume roles without explicit trust policies, roles would become “public keys” to your most sensitive access.
>
> AWS separates these on purpose:
>
> - PassRole controls who can assign roles to services
> - Trust policies control which services can assume a given role
>
> This is one of AWS’s most important security guardrails.

---

## IAM Summary: What You’ll Set Up

Here’s the concrete setup we’re going to implement for the batch inference workflow:

| Step | You're setting up         | What it's for                                      |
| ---- | ------------------------- | -------------------------------------------------- |
| 1    | IAM user group            | Centralize Bedrock permissions for a team          |
| 2    | Group permission policy   | Allow users in the group to use Bedrock and S3     |
| 3    | IAM user                  | Your identity for making AWS requests              |
| 4    | Add user to group         | So the user inherits the Bedrock permissions       |
| 5    | S3 buckets (input/output) | Store the JSONL inputs and outputs                 |
| 6    | Execution role            | The role Bedrock uses to access S3                 |
| 7    | Role permission policy    | Allow read/write to the S3 locations               |
| 8    | Role trust policy         | Allow Bedrock to assume the role                   |
| 9    | PassRole permission       | Allow you to assign the role when creating the job |

Once these are in place, the next lesson becomes straightforward: upload inputs, start the job, download outputs.

---

## Video Walkthroughs 🎥: IAM Setup

We've prepared two videos to guide you through the IAM setup process.

The first video explains the reasoning behind each permission requirement. The second video shows you the actual console steps.

---

<h2> Video 1: Understanding IAM Requirements </h2>

In this video, you'll learn why AWS requires the specific IAM configuration for Bedrock batch inference. Rather than just following steps, you'll understand the reasoning behind users, roles, trust policies, and PassRole permissions so you can apply this pattern to any AWS service.

[![Watch on YouTube: IAM Setup for Bedrock: Understanding Permissions, Roles, and Trust Policies](https://img.youtube.com/vi/S18ceOmWFOU/hqdefault.jpg)](https://www.youtube.com/watch?v=S18ceOmWFOU)

---

<h2> Video 2: IAM Setup in Practice </h2>

This video shows you how to configure IAM roles and permissions for Bedrock batch inference. You'll see the actual console steps, learn what breaks when permissions are missing, and understand how to fix access errors iteratively.

[![Watch on YouTube: IAM Setup for Bedrock: Configuring Roles and Permissions for Batch Inference](https://img.youtube.com/vi/w__dzE1pEno/hqdefault.jpg)](https://www.youtube.com/watch?v=w__dzE1pEno)

---

# The Reusable IAM Pattern

What you just learned is not specific to Bedrock.

This exact pattern shows up everywhere in AWS. A user submits a request. A service assumes a role. That role defines what the service can access. Permissions map directly to actions in the workflow.

You’ll see this again when SageMaker runs training jobs, when batch transform jobs write predictions, when Lambda functions access DynamoDB, and when Step Functions orchestrate multi-step pipelines.

Once you internalize this pattern, IAM stops feeling random.

AWS isn’t asking for permissions to slow you down. It’s forcing you to make data access and responsibility explicit—and that’s what makes production systems auditable, secure, and predictable.

---

# What’s Next

You’ve now wired the system.

The execution role exists. The S3 buckets exist. The permissions make sense.

In the next lesson, you’ll actually turn it on.

You’ll use this exact role and these exact buckets to run Bedrock batch inference—uploading prompts, starting jobs, and retrieving results.

This lesson built the foundation.\
The next one runs the model.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - IAM Introduction](./05-identity-and-access-management-iam-aws-permissions.md)

➡️ [Next - Amazon Bedrock](./07-amazon-bedrock-for-llm-engineering-a-guide-to-managed.md)

---

<br>

## Resources

- [Week 6 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week6)

---

[⬅️ Previous: Identity and Access Management (IAM): AWS Permissions Explained Clearly](./05-identity-and-access-management-iam-aws-permissions.md) · [📚 Contents](../README.md) · [Next: Amazon Bedrock for LLM Engineering: A Guide to Managed Inference ➡️](./07-amazon-bedrock-for-llm-engineering-a-guide-to-managed.md)
