<!-- Generated from Ready Tensor lesson j5URthTG. Edit the converter, not this file. -->

# EC2 and S3 Essentials: Core AWS Building Blocks for LLM Engineers

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 6 - AWS Foundations for LLM Engineering](./README.md) · Lesson 4 of 9  
**Authors:** Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk7-L2-EC2-and-S3.jpeg](./images/04-llmed-wk7-l2-ec2-and-s3.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - AWS Account Setup](./03-aws-account-setup-secure-configuration-and-access-methods.md)

➡️ [Next - Identity and Access Management (IAM)](./05-identity-and-access-management-iam-aws-permissions.md)

---

<br>

> [!NOTE]
>
> # The Foundation of All AWS LLM Work
>
> Much of what you’ll do on AWS this week builds on two core services: **EC2 for compute** and **S3 for storage**.
>
> </br>
>
> Before SageMaker or Bedrock can run a single job, they rely on these two building blocks to fetch data, run workloads, and save results.
>
> </br>
>
> This lesson gives you a practical grasp of how EC2 and S3 actually work together—so the rest of AWS starts to feel predictable instead of mysterious.

---

# EC2 and S3: Two Core Primitives

In this lesson, we’ll get hands-on with two services you’ll use constantly throughout AWS-based LLM work: **EC2 for compute** and **S3 for storage**. They’re not the only services involved in ML workflows, but they are the two most common building blocks you’ll interact with—directly or indirectly—as you train, fine-tune, or deploy models on AWS.

EC2 gives you a machine in the cloud to run your code. S3 gives you durable, region-wide storage for datasets, checkpoints, and artifacts. Even when you later use managed services like SageMaker or Bedrock, these two services sit underneath many of the operations happening behind the scenes.

Once you understand how EC2 and S3 work—and how they fit into the broader AWS workflow—the rest of the week becomes far more intuitive.

Let’s begin with EC2, AWS’s raw compute layer.

---

# EC2: AWS’s Raw Compute Layer

EC2 is AWS’s simplest idea: a machine in the cloud that you control end to end. CPU, GPU, memory, storage—all of it behaves like a Linux server you could run locally. You can SSH into it, install packages, configure drivers, start training scripts, or host an inference server.

If you’ve used Colab or RunPod, the concept is familiar: you’re renting compute. The difference is scope. EC2 gives you full control over the environment—the operating system, networking, CUDA drivers, and lifecycle of the machine. Nothing is preconfigured unless you choose an AMI that bundles the tools you want.

This level of control is also why many higher-level AWS services rely on EC2 underneath. SageMaker training jobs, inference endpoints, and even parts of Bedrock ultimately run on EC2 hardware. Once you understand EC2, those managed services feel far more predictable.

A few mechanics matter when launching an instance:

- EC2 instances are usually **virtualized** via a hypervisor, though some families offer **bare metal** variants with direct hardware access.
- Every instance starts from an **AMI** (Amazon Machine Image), which defines your base environment. Picking the right AMI—especially for GPU work—avoids common pitfalls like mismatched CUDA or driver versions.

With this foundation in place, we can now look at the key choices you make when provisioning an EC2 instance, starting with pricing models and GPU families.

---

## EC2 Pricing Models

EC2 offers three main pricing models, and you’ll see all of them in real ML workflows.

![ec2-pricing-models.jpeg](./images/04-ec2-pricing-models.jpeg)

<h3>On-demand</h3>  

This is the default: you launch an instance and pay by the hour or second.\
No commitments, no discounts, predictable behavior.\
If you just need a GPU for a few hours, this is what you use.

You can find the pricing for on-demand instances [here](https://aws.amazon.com/ec2/pricing/on-demand/).

![on-demand-ec2-selection.gif](./images/04-on-demand-ec2-selection.gif)

---

<h3>Spot instances</h3>  

These are unused EC2 nodes that AWS offers at a steep discount—often 50–70% off.\
The catch: AWS can take them back at any time with a short interruption notice.\
Spot is great for experimentation, benchmarking, short training runs, or workloads that save progress frequently.\
For long fine-tuning jobs, spot is risky unless your workflow can resume cleanly. Also, avoid spot instances if you are running time-critical workloads due to the risk of interruption.

Spot pricing is available [here](https://aws.amazon.com/ec2/spot/pricing/).

---

<h3>Reserved instances</h3>  

If you know you’ll need EC2 long-term (e.g., an inference server running 24/7), AWS lets you commit to a 1–3 year term for a significant discount.\
Reserved instances are common in enterprise deployments that require steady, predictable compute—less common for ad hoc training, but foundational for production systems.

Check [here](https://aws.amazon.com/ec2/pricing/reserved-instances/) for reserved instance pricing.

A quick heuristic:

- Experimentation, notebooks, short runs → **On-demand**
- Cost-sensitive training that can resume after interruptions → **Spot**
- Always-on inference or long-term compute needs → **Reserved**

Now that you’ve seen the pricing models, let’s look at the part that matters most for LLM work: GPU instance families.

---

## GPU Instance Families for LLM Work

AWS offers many EC2 instance families, but LLM engineers mostly interact with a few GPU-focused ones. Each corresponds to a specific NVIDIA accelerator with different memory sizes and throughput characteristics.

Here’s a practical, LLM-oriented overview:

![aws-gpu-families.jpeg](./images/04-aws-gpu-families.jpeg)

<h3>A critical distinction: LoRA/QLoRA vs. Full Fine-Tuning</h3>

When we talk about what “fits” on a GPU, the method matters:

- **Full fine-tuning** trains _all_ model parameters.\
  Memory requirement ≈ 6–8× model size (weights + gradients + optimizer states).\
  A 7B full fine-tune typically needs **100GB+ VRAM** → requires multi-GPU A100/H100 setups.

- **LoRA / QLoRA** fine-tunes a _small_ set of adapter weights.\
  Memory requirement ≈ model weights + a tiny gradient overhead.\
  A 7B LoRA/QLoRA fine-tune fits comfortably on **a single g5 or g6 (24GB)**.

This distinction is why most real-world fine-tuning uses LoRA or QLoRA — it eliminates the memory explosion and makes training affordable.

<h3>When to pick what</h3>

A simple rule of thumb (assuming LoRA/QLoRA unless stated otherwise):

- **Small models (<10B)** → g5 / g6
- **Medium models (10B–30B)** → p4de (A100 80GB)
- **Large models (30B–70B)** → multi-GPU A100 (80GB) or H100
- **High-throughput distributed training / research** → p5 (H100)
- **Production inference** → L4 or A10G

Most decisions ultimately come down to two factors:\
**VRAM (does it fit?)** and **throughput (is it fast enough?)**.

---

EC2 gives you storage attached to your instance, but most ML workflows also need storage that persists beyond a single machine and works cleanly across different AWS services. S3 is the general-purpose option most teams use for this: it’s durable, scalable, and easy to integrate into training and deployment pipelines, which is why it shows up so often in LLM workflows.

---

# S3: The Storage Backbone of LLM Workflows

S3 is AWS’s general-purpose storage service. Instead of a traditional filesystem, it stores data as **objects** inside **buckets**, arranged by **prefixes** (which behave like folders). Even though S3 isn't the only storage option on AWS, it’s the one used most consistently in ML workflows because it’s durable, scalable, and accessible from nearly every service.

An S3 bucket lives at the **Region** level. If your bucket is in `us-east-1`, your SageMaker jobs and EC2 instances should also run in `us-east-1` to avoid slow or expensive cross-region transfers.

Why LLM engineers rely on S3:

- datasets live there
- training scripts load data from there
- checkpoints and model artifacts are saved there
- logs often end up there
- SageMaker and Bedrock both expect S3 inputs
- versioned storage is trivial to maintain

Think of S3 as the “source of truth” for your inputs and outputs.

---

## Common S3 Patterns in LLM Engineering

Most organizations organize their LLM storage in consistent, predictable structures. For example, a common structure is:

```txt
s3://my-org-bucket/my-llm-project/
    datasets/
        train.jsonl
        eval.jsonl
    checkpoints/
        run-001/
        run-002/
    model-artifacts/
        llm-7b-ft/
    logs/
        training/
        inference/
```

**datasets/** often holds JSONL or Parquet files.\
**checkpoints/** stores intermediate saved weights.\
**model-artifacts/** contains final exported models.\
**logs/** holds training logs, metrics, or debug outputs.

Prefixes behave like folders but don’t enforce structure. This flexibility makes S3 easy to adapt to the needs of each workload.

---

## S3 Pricing: Key Components & Considerations

S3 pricing relies on a "pay-for-what-you-use" model. While it looks simple, your final bill depends on a combination of four main factors:

![s3-pricing.jpeg](./images/04-s3-pricing.jpeg)

---

> > You can find details of pricing for S3 [here](https://aws.amazon.com/s3/pricing).

---

### 1. Storage Class (Where you keep it)

AWS offers different "tiers" of storage optimized for how often you need the data.

- **S3 Standard:** The default for frequently accessed data (like active datasets or model checkpoints). Highest cost per GB, but no retrieval fees.
- **S3 Intelligent-Tiering:** Automatically moves data between tiers based on usage to save money. Great for data with unknown access patterns.
- **S3 Standard-IA (Infrequent Access):** Cheaper storage for data accessed less than once a month, but you pay a fee to retrieve it.
- **S3 Glacier & Deep Archive:** Extremely cheap storage for backups or compliance data you rarely touch. Restoration takes time (minutes to hours).

### 2. Requests & Data Retrieval (How often you touch it)

- **Requests:** You pay a tiny amount for every interaction (PUT, GET, COPY, LIST). For most LLM workflows involving large files, this is negligible.
- **Retrievals:** For cooler storage tiers (IA, Glacier), you pay a fee per GB to "thaw" or read the data. This prevents you from using archive storage for active data.

### 3. Data Transfer (Moving it around)

- **Data In:** Moving data **into** S3 from the internet is generally free.
- **Data Out:** Moving data **out** of S3 (to the internet or a different AWS Region) costs money.
- **Region Locality:** Keeping your S3 bucket in the same Region as your compute (e.g., EC2 or SageMaker) avoids data transfer fees.

### 4. Management & Replication

You pay extra for features like S3 Replication (automatically copying data to another region) or S3 Object Lambda.

### Real-World Example: The Cost of 1 TB

To illustrate how storage classes affect your bill, here is an approximate monthly cost for storing **1 TB** of data in the US East (N. Virginia) region.

| Storage Scenario            | Use Case                                | Approx. Monthly Cost (Storage Only) |
| :-------------------------- | :-------------------------------------- | :---------------------------------- |
| **S3 Standard**             | Active model training & frequent access | **\~\$23.00**                       |
| **S3 Standard-IA**          | Logs or datasets accessed once/month    | **\~\$12.50** (+ retrieval fees)    |
| **S3 Glacier Deep Archive** | Long-term backup (rarely touched)       | **\~\$0.99**                        |

**The Takeaway:**\
If you need instant access to your data (like for training), stick to **Standard**. If you are archiving old checkpoints you might never need again, **Deep Archive** is over 20x cheaper—just remember that retrieving that 1 TB from Deep Archive will cost you time and retrieval fees.

---

## S3 Encryption At Rest

Everything stored in S3 is encrypted **by default**. AWS silently applies server-side encryption using AES-256 unless you specify a different method. This means checkpoints, datasets, and model artifacts are protected at rest without any configuration.

AWS supports a few encryption modes:

<h3>SSE-S3 (default)</h3>

AWS manages the encryption keys.\
No extra setup, no performance penalty, and secure for nearly all ML workloads.

<h3>SSE-KMS</h3>

You manage encryption keys via AWS KMS.\
Useful when compliance requirements mandate audit trails or key rotation policies.

<h3>SSE-C: Customer Provided Keys</h3>

You encrypt data before uploading and provide the key to AWS.\
Rarely needed for LLM workflows unless dealing with highly restricted datasets.

For most LLM engineering work, the default encryption (SSE-S3) is more than sufficient, and switching to KMS only becomes necessary in regulated environments.

---

## Common Pitfalls and How to Avoid Them

<h3>Region mismatches</h3>

One of the easiest mistakes to make. An S3 bucket in the wrong Region leads to confusing errors or slow transfers. Always confirm the Region before creating a resource.

<h3>Missing IAM permissions</h3>

If a job can’t read a dataset or write a checkpoint, IAM is usually the reason. EC2 instance roles and SageMaker execution roles must explicitly allow S3 access.

<h3>Large dataset transfer costs</h3>

Cross-Region or cross-AWS-account transfers can rack up charges quickly. Keep data close to compute.

<h3>Consistency expectations</h3>

S3 is eventually consistent for some operations. For most ML workloads this doesn’t matter, but rapidly writing and reading the same key can lead to surprises.

---

## The EC2 ↔ S3 Workflow Pattern

Before diving into each service, here's the pattern you'll see everywhere:

![ec2-s3-training.jpeg](./images/04-ec2-s3-training.jpeg)

1. Store training data in S3 bucket
2. Launch EC2 instance (or SageMaker job)
3. Instance downloads data from S3
4. Training runs on GPU
5. Checkpoints save back to S3
6. Instance terminates, but artifacts persist in S3

This pattern repeats whether you're using raw EC2, SageMaker, or Bedrock underneath.

---

# What's Next

You now have a working mental model of EC2 (compute) and S3 (storage)—the two services that underpin many of the LLM workflows you’ll build this week. In the next lesson, we’ll look at **IAM**, the permission system that controls how these services interact. IAM is the layer that decides who can read a dataset, launch a training job, or save model artifacts.

Once compute, storage, and permissions click, SageMaker will make much more sense.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - AWS Account Setup](./03-aws-account-setup-secure-configuration-and-access-methods.md)

➡️ [Next - Identity and Access Management (IAM)](./05-identity-and-access-management-iam-aws-permissions.md)

---

## Resources

- [Rt llm eng cert week6](https://github.com/readytensor/rt-llm-eng-cert-week6)

---

[⬅️ Previous: AWS Account Setup: Secure Configuration and Access Methods](./03-aws-account-setup-secure-configuration-and-access-methods.md) · [📚 Contents](../README.md) · [Next: Identity and Access Management (IAM): AWS Permissions Explained Clearly ➡️](./05-identity-and-access-management-iam-aws-permissions.md)
