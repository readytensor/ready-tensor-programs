<!-- Generated from Ready Tensor lesson 0nnncrlm. Edit the converter, not this file. -->

# AWS Account Setup: Secure Configuration and Access Methods

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 6 - AWS Foundations for LLM Engineering](./README.md) · Lesson 3 of 9  
**Authors:** Mohamed Abdelhamid, Wasif Mehmood · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk7-l2-AWS-account-setup.jpeg](./images/03-llmed-wk7-l2-aws-account-setup.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - AWS for LLM Engineering](./02-aws-for-llm-engineering-cloud-fundamentals-every-ai.md)

➡️ [Next - EC2 and S3 Essentials](./04-ec2-and-s3-essentials-core-aws-building-blocks-for-llm.md)

---

<br>

> [!NOTE]
>
> **Start Here: Preparing Your AWS Environment**
>
> Before we can launch EC2 instances, move datasets into S3, or run training jobs on SageMaker, we need a **clean, properly configured AWS environment** to work in.
>
> </br>
>
> In most companies, this setup is handled for you. A platform team secures the root account, creates your IAM identity, and hands you a login with everything ready to go.
>
> </br>
>
> For this program, you’ll walk through that setup yourself. You’ll **secure the root account, create your admin IAM user, and configure access** through the console, CLI, and SDK so everything behaves predictably in the lessons that follow.
>
> </br>
>
> By the end of this short setup, you’ll have an AWS environment that’s safe, consistent, and ready for real LLM engineering workflows.

---

# Creating Your AWS Account

If you don't already have an AWS account, let's create one now. The process is straightforward, but there are a few things to know upfront.

Go to [aws.amazon.com](https://aws.amazon.com) and click **"Create an AWS Account"**.

The process is straightforward: AWS asks for an email, a password, some contact information, and a payment method. The small verification charge on your card is temporary.

The important thing is what happens next: when you log in for the first time, you’re using the **root user**. That identity has complete authority over the entire account. It’s not what engineers use for daily work, so the first order of business is securing it and then creating the identity you _will_ use moving forward.

---

# Securing the Root Account

AWS treats the root account like the master key to your environment. It can modify billing, close the account, change security settings—operations that IAM users can’t always perform.

Before creating your IAM user, take a moment to secure it:

1. **Enable MFA.**\
   This is the single most important protection you can add.

2. **Verify that no root access keys exist.**\
   Root keys should never be created. If you see any, delete them now.

That’s all we need from root at this stage. You’ll keep using it just long enough to create your IAM admin user in the next section. After that, root stays in the background, used only for rare account-level tasks.

---

# Creating Your Admin IAM User

Next, you'll create the identity that handles all of your engineering work. This is the user you’ll use for the rest of the program.

The pattern is simple: create a group with administrative permissions, then place your user in that group.

Start by navigating to the IAM Dashboard and clicking on "Groups". Then click on "Create group". Name the group "Administrators" and attach the AWS-managed `AdministratorAccess` policy. Then create your IAM user, attach it to the "Administrators" group.

AWS will show you a dedicated sign-in URL for IAM users. Bookmark it. This is where you’ll log in from now on.

Once the user is created, sign out of the root account and sign back in using your new IAM user. You should be able to access the console normally. You can also enable MFA for this user—it’s optional, but recommended.

From this point on, this IAM user is your daily identity.

---

# Accessing AWS: Console, CLI, and SDK

Now that you have a proper IAM identity, let’s connect it to the tools you’ll use in the rest of this module.

You’ll interact with AWS in three ways:

- through the **Management Console**
- through the **AWS CLI**
- through the **Python SDK (boto3)**

Each serves a different purpose, and you’ll use all three this week.

---

## Using the Management Console

The console is the visual interface—the place you go to browse EC2 instances, explore S3 buckets, inspect SageMaker jobs, and read CloudWatch logs.

It’s perfect for exploration and debugging. But anything you need to automate or repeat belongs in the CLI or SDK.

---

## AWS CLI (Command-Line Interface)

The AWS CLI lets you interact with AWS services directly from your terminal. It's faster than clicking through the console and essential for scripting and automation.

You can download the CLI from the AWS website here: [Installing the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

Once the CLI is installed, you’ll create an access key for your IAM user. For this,\
go back to the AWS Console and navigate to: **IAM Dashboard → Users → \[Your User] → Security credentials → Access keys**

Follow the instructions to create a new access key. You can specify the purpose of the key as "Command Line Interface".

After creating the key pair, run:

```bash
aws configure
```

You’ll enter your key, choose a default region (we’ll use `us-east-1` throughout this week), and set the output format to `json`.

A quick test confirms everything is working:

```bash
aws sts get-caller-identity
```

If you see your user’s ARN, your CLI is ready.

---

## AWS SDKs (Python, JavaScript, Java, etc.)

Most ML workflows eventually use the Python SDK, especially when interacting with S3 or launching SageMaker jobs.

For machine learning work, there are two main Python SDKs you should know about:

**boto3** - The foundational AWS SDK for Python that provides access to all AWS services. It's low-level and gives you complete control, but requires more verbose configuration.

**SageMaker SDK** - A higher-level convenience library built specifically for machine learning workflows. It provides cleaner abstractions for training, deployment, and inference. Recent versions (2.231.0+) include SageMaker Core, which offers object-oriented interfaces instead of lengthy JSON dictionaries.

Both SDKs use the exact same credential configuration. Once you set up your credentials for boto3, the SageMaker SDK will automatically use them too.

Installation is easy, just run:

```bash
pip install boto3
```

Then test it:

```python
import boto3
print(boto3.client("sts").get_caller_identity())
```

`boto3` automatically picks up the same credentials you configured for the CLI—no additional setup required.

When you install the SageMaker SDK later (with `pip install sagemaker`), it will use this same credential chain—no additional configuration needed.

---

# Access Key Best Practices

Now that you have access keys, let's talk about how to use them safely.

## Never Use Root Access Keys

We covered this earlier, but it's worth repeating: **never create access keys for the root user**. If you have them, delete them. Always use IAM user keys instead.

## Rotate Keys Regularly

Access keys don't expire automatically. If they're compromised, they stay valid until you manually delete them.

Best practice: rotate your access keys every 90 days. You can create a second key, update your configuration to use the new key, then delete the old one.

## Delete Unused Keys

If you're not actively using a key, delete it. Go to:

**IAM Dashboard → Users → \[Your User] → Security credentials → Access keys**

If you see keys marked "Last used: Never" or from months ago, remove them.

## Prefer IAM Roles When Inside AWS

Here's an important concept we'll revisit in the IAM deep-dive lesson: when your code runs **inside AWS** (on an EC2 instance, in a Lambda function, or as part of a SageMaker training job), you should use **IAM roles** instead of access keys.

Roles provide temporary credentials automatically—no keys to manage, no keys to leak. This is the gold standard for production systems.

For now, access keys are fine for your local development work. But as you move to deploying models on SageMaker and Bedrock, you'll shift to role-based access.

---

# Your Next Step

You now have a properly configured AWS account with:

- A secured root user (MFA enabled, no access keys)
- An admin IAM user for daily work
- Access through the Console, CLI, and SDK (boto3)

This foundation will carry you through every lesson in this module. You'll use the Console to explore services, the CLI to run quick commands, and boto3 to build training and deployment scripts.

In the next lesson, we'll dive into the two fundamental AWS services that power every ML workflow: **EC2** (compute) and **S3** (storage). You'll see how training jobs move data, where model checkpoints live, and why region alignment matters more than you'd think.

Let's keep building.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - AWS for LLM Engineering](./02-aws-for-llm-engineering-cloud-fundamentals-every-ai.md)

➡️ [Next - EC2 and S3 Essentials](./04-ec2-and-s3-essentials-core-aws-building-blocks-for-llm.md)

---

## Resources

- [Week 6 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week6)

---

[⬅️ Previous: AWS for LLM Engineering: Cloud Fundamentals Every AI Developer Needs](./02-aws-for-llm-engineering-cloud-fundamentals-every-ai.md) · [📚 Contents](../README.md) · [Next: EC2 and S3 Essentials: Core AWS Building Blocks for LLM Engineers ➡️](./04-ec2-and-s3-essentials-core-aws-building-blocks-for-llm.md)
