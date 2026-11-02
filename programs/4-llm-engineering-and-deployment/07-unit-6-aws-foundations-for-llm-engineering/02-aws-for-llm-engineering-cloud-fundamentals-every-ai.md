<!-- Generated from Ready Tensor lesson nHHt64V8. Edit the converter, not this file. -->

# AWS for LLM Engineering: Cloud Fundamentals Every AI Developer Needs

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 6 - AWS Foundations for LLM Engineering](./README.md) · Lesson 2 of 9  
**Authors:** Ready Tensor, Wasif Mehmood · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk7-L1-AWS-Foundations-for-LLM-Engineers.jpeg](./images/02-llmed-wk7-l1-aws-foundations-for-llm-engineers.jpeg)

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Week 7 Overview](./01-unit-6-overview-aws-for-llm-engineers.md)

➡️ [Next - AWS Account Setup](./03-aws-account-setup-secure-configuration-and-access-methods.md)

---

<br>

> [!NOTE]
>
> **Start Here: Enterprise Infrastructure for LLM Engineering**
>
> You've trained models in Colab and scaled up to RunPod—both great for experimentation and focused GPU work.\
> </br>
>
> Now we’re stepping into enterprise-grade platforms: the infrastructure organizations use when they need managed services, security controls, compliance, and integration with existing systems.\
> </br>
>
> This week covers AWS because it's widely used and representative of how modern cloud platforms operate. The mental model you build here—**how compute, storage, and permissions fit together**—applies whether you're on AWS, GCP, or Azure.\
> </br>
>
> By the end, you’ll understand the pattern behind every training job, deployment, and API call. Once you see it, cloud infrastructure stops feeling overwhelming and starts feeling predictable.

---

# Why AWS for LLM Work?

You've already been working in the cloud—first with Colab's free GPUs, then scaling up to RunPod for dedicated training instances.

Both work well for what they're designed for: Colab for quick experiments, RunPod for straightforward GPU access at good prices.

AWS is different. It's a full enterprise cloud platform—not just GPU rentals, but managed services that handle training pipelines, model deployment, security, monitoring, and integration with organizational infrastructure.

<h2>What AWS Brings to LLM Engineering</h2>

**Managed services that handle infrastructure complexity**

Instead of manually spinning up instances, installing dependencies, and managing storage, services like SageMaker and Bedrock handle the orchestration. You submit a job, AWS runs it, and saves the outputs.

**Enterprise-grade security and compliance**

Organizations with regulatory requirements (healthcare, finance, government) need fine-grained access control, audit logging, data encryption, and compliance certifications. AWS provides this through services like IAM, CloudWatch, and VPC isolation.

**Integration with existing systems**

Most large organizations already use AWS for databases, data pipelines, APIs, and applications. Building LLM workflows on AWS means easy integration with existing infrastructure—no data migration across platforms.

**Scalable deployment options**

From serverless APIs (Bedrock) to auto-scaling endpoints (SageMaker) to custom inference servers (EC2 + vLLM), AWS gives you deployment flexibility that matches production requirements.

<h2>AWS Is More Than AI/ML</h2>

AWS is a full cloud platform with hundreds of services spanning compute, storage, databases, networking, analytics, security, and more.

This program focuses on the subset relevant to LLM engineering—the services you'll actually use to train and deploy models. But understanding how they fit into the broader AWS ecosystem helps you make better architectural decisions and collaborate with platform teams.

Throughout this week, you'll learn the core services for LLM work and the patterns that tie them together.

---

# On-Prem vs Cloud: Where Your Infrastructure Actually Lives

![on-prem-vs-cloud.jpeg](./images/02-on-prem-vs-cloud.jpeg)

Before we talk about the cloud, let’s start with the baseline: **hosting everything yourself**.\
From there, we’ll build up to the different ways organizations use cloud platforms—public, private, and hybrid—and where concepts like VPC fit into the picture.

## On-Premise ("On-Prem"): Everything Stays in Your Own Data Center

This is the traditional model. You buy servers, install them in your racks, manage cooling and networking, and maintain everything yourself.\
Some industries still operate this way because of strict data residency or compliance requirements.

It offers full control—but also full responsibility.

---

## Private Cloud: Cloud-Like Infrastructure for a Single Organization

A private cloud is cloud infrastructure dedicated to one organization, but not necessarily inside its own building.\
It still provides cloud characteristics—on-demand provisioning, elasticity, resource pooling—but the hardware is not shared with other customers.

Examples include Rackspace-managed environments or large enterprises running cloud platforms in their own data centers.

Private cloud is often chosen when:

- workloads involve highly sensitive data
- strict compliance or data residency rules apply
- the organization wants cloud flexibility without multi-tenancy

---

## Public Cloud: AWS, GCP, Azure, and Others

Public cloud is what most engineers think of today: compute and storage owned by a cloud provider and delivered over the internet.\
AWS doesn’t give you “your own server”; you get elastic infrastructure that can scale instantly and is shared across millions of customers—but isolated at the software level.

Public cloud offers:

- on-demand provisioning
- massive elasticity
- pay-as-you-go pricing
- no upfront hardware costs
- global reach

This is where most modern LLM engineering happens, and it’s the model we’ll use throughout this program.

---

## Hybrid Cloud: Blending On-Premise and Cloud

Hybrid cloud combines on-premise infrastructure with public or private cloud environments.

A common example:

- Sensitive data stays on-prem
- Anonymized or derived datasets go to S3
- Training jobs run on SageMaker
- Models are deployed back into a private environment

Hybrid setups allow organizations to keep tight control over certain assets while still benefiting from the flexibility and scale of cloud compute.

---

## Where VPC Fits In

A **Virtual Private Cloud (VPC)** is the isolation layer _inside a public cloud_.\
Think of it as your organization’s private network carved out of AWS infrastructure—you control IP ranges, subnets, routing, and firewall rules, even though you don’t control the underlying hardware.

It gives you many of the control benefits of a private cloud, while still running on top of AWS’s global infrastructure.

Every EC2 instance, SageMaker training job, and Bedrock endpoint runs inside a VPC.

---

> [!NOTE]
>
> **Why These Models Matter for LLM Engineers**
>
> These deployment models explain why AWS feels so different from Colab or RunPod. In enterprise environments, data and compute sit inside controlled boundaries, and access is governed by fine-grained permissions for security and compliance. That’s why AWS uses IAM roles, VPCs, Regions, and tightly scoped resource access everywhere.
>
> It can feel like extra overhead at first, but this structure is what allows organizations to run LLM workloads safely and predictably at scale. Once you understand this context, the rest of AWS starts to make sense.

---

# Cloud Service Models: How Services Are Delivered

Now that you know where infrastructure lives, let's talk about how it's delivered.

Cloud platforms offer services at different levels of abstraction. Some give you raw compute and let you manage everything. Others handle most of the complexity and just expose an API.

Understanding this spectrum helps you choose the right tool for each task.

## Infrastructure as a Service (IaaS)

With IaaS, AWS gives you a virtual machine—and you manage everything on top of it.

You choose the OS, install libraries, configure networking, set up monitoring, and handle updates. It's like having your own server, except you don't own the physical hardware.

**Example: EC2**

When you launch an EC2 instance, you get:

- A virtual machine with CPU, GPU, memory, and storage
- SSH access to install whatever you want
- Full control over the environment

You're responsible for:

- Installing PyTorch, Transformers, and training scripts
- Managing dependencies and updates
- Monitoring resource usage
- Shutting down instances to avoid unnecessary charges

**When to use IaaS:**

- You need full control over the training environment
- You're running custom workflows that don't fit managed services
- You want to use specific tools or frameworks not supported elsewhere
- You're deploying inference with vLLM or other self-hosted solutions

## Platform as a Service (PaaS)

With PaaS, AWS manages the infrastructure and gives you a higher-level interface. You focus on your code and data—AWS handles the rest.

**Example: SageMaker**

When you run a SageMaker training job, you provide:

- A training script
- Dataset location in S3
- Instance type and hyperparameters

SageMaker handles:

- Spinning up instances
- Loading data from S3
- Running your script
- Saving outputs back to S3
- Shutting down instances when done

You don't SSH into machines or manage OS updates. You just submit a job and monitor progress.

**When to use PaaS:**

- You want to focus on model development, not infrastructure
- You need built-in experiment tracking and model versioning
- You're collaborating with a team and need reproducible workflows
- You want AWS to handle scaling, logging, and teardown automatically

## Software as a Service (SaaS)

With SaaS, you don't manage infrastructure or model training. You just call an API with input and get output.

**Examples: AWS Polly, AWS Transcribe**

AWS offers several SaaS services that are relevant to AI/ML engineers. Polly converts text to speech. Transcribe converts audio to text. You send a request, AWS returns the result. No instances, no models to manage, no configuration beyond basic API parameters.

These are pure consumption services—you use them, you don't train or customize them.

**When to use SaaS:**

- You need a specific capability immediately with zero setup
- The service does exactly what you need out of the box
- You want automatic scaling to handle variable traffic
- You're okay with no customization in exchange for simplicity

> [!NOTE]
>
> **Where Does Bedrock Fit?**
>
> Bedrock is interesting—it sits between PaaS and SaaS depending on how you use it.
>
> For **inference-only** use cases (calling Claude or Llama via API), it feels like SaaS—you just send prompts and get responses.
>
> But Bedrock also supports **fine-tuning and customization jobs**, which makes it more PaaS-like since you're managing workflows and model versions.
>
> We'll cover Bedrock in detail later this week as a **managed inference and customization platform**.

## The Control ↔ Convenience Spectrum

The key difference between these service models comes down to a simple question: **who manages what?**

As you move from on-premise to IaaS to PaaS to SaaS, you hand over more responsibility to AWS—and gain more convenience in return.

Here's exactly how that breaks down for LLM and ML workloads:

![cloud-responsibility.jpeg](./images/02-cloud-responsibility.jpeg)

Reading this table top to bottom shows the technology stack from application layer (your models and code) down to infrastructure (servers and networking).

Reading left to right shows the progressive handoff of responsibility:

- **On-Prem**: You manage everything
- **IaaS**: AWS handles infrastructure; you handle everything else
- **PaaS**: AWS handles infrastructure, compute, and orchestration; you focus on code and data
- **SaaS**: AWS handles everything; you just use the API

There's no "best" choice—it depends on your use case:

- Building a custom inference server? → EC2 (IaaS)
- Fine-tuning with standard workflows? → SageMaker (PaaS)
- Need a simple, pre-built capability? → SaaS services like Polly

Throughout this week, you'll work primarily with IaaS (EC2) and PaaS (SageMaker, Bedrock) since those are most relevant for LLM engineering.

---

# AWS Global Infrastructure: Regions & Availability Zones

Before you can launch a training job or deploy a model, you need to understand where your workload will actually run.

AWS organizes its infrastructure into **Regions** and **Availability Zones**. This isn't just geography—it affects cost, latency, compliance, and which services you can use.

## Regions: Geographic Clusters of Data Centers

A **Region** is a geographic area where AWS operates multiple data centers.

Examples:

- `us-east-1` → North Virginia
- `us-west-2` → Oregon
- `eu-west-1` → Ireland
- `ap-southeast-1` → Singapore

Each Region is completely independent. When you launch an EC2 instance in `us-east-1`, it doesn't interact with instances in `eu-west-1` unless you explicitly connect them.

## Availability Zones: Isolated Facilities Inside a Region

Each Region contains multiple **Availability Zones (AZs)**—physically separate data centers with independent power, cooling, and networking.

For example, `us-east-1` has six AZs:

- `us-east-1a`
- `us-east-1b`
- `us-east-1c`
- (and so on)

AZs are designed for fault tolerance. If one AZ goes down due to power failure or network issues, workloads in other AZs keep running.

For LLM engineering, you typically don't need to think much about AZs—AWS handles distribution automatically for managed services like SageMaker and Bedrock.

## Why Region Choice Matters

Choosing the wrong Region can cost you time, money, and compliance headaches.

![why-regions-matter.jpeg](./images/02-why-regions-matter.jpeg)

<h3>Cost</h3>

GPU pricing can vary significantly by Region. In fact, the difference can sometimes exceed 50% between Regions. Over a week-long training run, that difference adds up.

You can find the latest pricing information for each Region on the [AWS EC2 Pricing](https://aws.amazon.com/ec2/pricing/on-demand/) page.

<h3>Latency</h3>

If your users are in Europe, deploying your model in `us-west-2` adds 150ms of round-trip latency.

For interactive applications, that's noticeable.

<h3>Compliance and Data Residency</h3>

Some regulations require data to stay within specific geographic boundaries.

GDPR in Europe, for example, often requires data to remain in EU Regions like `eu-west-1` or `eu-central-1`.

If you're handling sensitive data, check your compliance requirements before choosing a Region.

<h3>Service and Hardware Availability</h3>

When choosing a Region, remember that **availability is not uniform across AWS**—and this matters for LLM workloads.

1. **Services vary by Region.**\
   Some AWS services, including newer AI offerings like Bedrock, are available only in selected Regions and roll out gradually over time.

2. **GPU instance types vary by Region.**\
   Latest generation, high-performance compute instances are not offered everywhere, and capacity can differ significantly between Regions.

3. **LLM model availability varies by Region.**\
   Foundation models and features within Bedrock may appear in certain Regions first and expand later.

Before starting any LLM project, always verify that your target Region supports the **services**, **hardware**, and **models** you intend to use.

---

> [!NOTE]
>
> **How to Check Region Availability**
>
> AWS maintains an up-to-date list of services and instance types by Region:\
> <https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/>
>
> Check this before committing to a Region—it can save you from discovering limitations mid-project.

---

> [!TIP]
>
> **Be Careful With Region Selection**
>
> One of the most common beginner mistakes in AWS is accidentally working in the **wrong Region**.\
> You create an S3 bucket, launch a training job, or spin up a notebook instance—then later you can’t find it. Nothing is “missing”… it’s just sitting in a different Region.
>
> AWS resources are **Region-specific**, and the console doesn’t automatically switch to the Region where your resources live.
>
> This also affects workflows:\
> if your dataset is in `us-east-1` but your SageMaker job is running in `us-west-2`, you can run into missing-resource errors, slow data transfers, or unexpected costs.
>
> Before creating **any** resource, get into the habit of checking the Region in the top-right corner of the console.\
> It’s a small detail that prevents a lot of confusion.

---

# Your AWS Services Toolkit for LLM Engineering

AWS has over 200 services, but LLM engineers consistently work with a small, familiar set. Think of this section as a map: the purpose is not to teach each service in depth, but to give you an orientation so the rest of this week feels predictable.

Throughout Week 7, we’ll go deeper into each of these services in dedicated lessons. For now, here’s the landscape.

## EC2: Raw Compute in the Cloud

EC2 gives you virtual machines—CPUs, GPUs, memory, storage—that you control directly.\
Whenever you hear “GPU instance,” this is what people are talking about.

You decide the environment, install the libraries, and run your own training or inference code.

**We’ll explore EC2 in detail in the next lesson.**

## S3: Storage for Datasets, Checkpoints, and Artifacts

S3 is where almost all your LLM-related data lives: datasets, model artifacts, checkpoints, logs.\
Every training job or deployment pipeline interacts with S3 somewhere along the way.

**We’ll cover S3 alongside EC2, since they form the foundation of all AWS ML workflows.**

## SageMaker: Managed Training and Deployment

SageMaker is AWS’s managed ML platform. Instead of provisioning machines yourself, you submit a job and AWS handles the heavy lifting—provisioning, networking, logging, scaling, and teardown.

It’s one of the most widely used enterprise tools for fine-tuning and deploying LLMs.

**We’ll dedicate two lessons to SageMaker: one for getting started, one for fine-tuning.**

## Bedrock: Foundation Models as an API

Bedrock gives you access to models like Claude, Llama, Cohere, and others—through simple API calls.\
You can run inference immediately or fine-tune models without touching infrastructure.

**We’ll explore Bedrock’s inference and customization workflows later this week.**

## IAM: Who Can Do What

IAM controls permissions across AWS.\
Every EC2 instance, SageMaker job, S3 bucket, and Bedrock call depends on IAM roles and policies.

It’s the source of most AWS errors—and the key to building secure, reliable ML systems.

**IAM gets its own dedicated lesson, because you will use it constantly.**

## CloudWatch: Logs and Monitoring

When something goes wrong—or when you want to understand what’s happening—CloudWatch is where you look.\
It stores logs from SageMaker, metrics from EC2, and operational data from Bedrock.

It’s not glamorous, but it’s essential for debugging and running production systems.

**CloudWatch will have its own lesson later in Week 7.**

---

# Your Next Step

You now have the mental model that makes AWS predictable.

You understand:

- Why enterprise platforms like AWS matter for LLM work
- How deployment and service models work
- Where your workloads run (Regions and AZs)
- The core AWS services for training and deployment

In the next lesson, you'll **set up your AWS account the right way**: securing the root user, creating your admin IAM identity, and configuring access through the Console, CLI, and SDK. This foundation ensures that everything you build in the following lessons—from launching GPU instances to running training jobs—works smoothly and securely.

After that setup is complete, we'll get hands-on with **EC2 and S3**, where you'll see these concepts come to life with actual compute and storage workflows.

Let's keep building.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Week 7 Overview](./01-unit-6-overview-aws-for-llm-engineers.md)

➡️ [Next - AWS Account Setup](./03-aws-account-setup-secure-configuration-and-access-methods.md)

---

## Resources

- [Week 6 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week6)

---

[⬅️ Previous: Unit 6 Overview: AWS for LLM Engineers](./01-unit-6-overview-aws-for-llm-engineers.md) · [📚 Contents](../README.md) · [Next: AWS Account Setup: Secure Configuration and Access Methods ➡️](./03-aws-account-setup-secure-configuration-and-access-methods.md)
