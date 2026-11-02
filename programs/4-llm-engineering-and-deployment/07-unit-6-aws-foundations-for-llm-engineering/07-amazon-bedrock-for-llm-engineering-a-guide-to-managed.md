<!-- Generated from Ready Tensor lesson IuBBnXI1. Edit the converter, not this file. -->

# Amazon Bedrock for LLM Engineering: A Guide to Managed Inference

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 6 - AWS Foundations for LLM Engineering](./README.md) · Lesson 7 of 9  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk7-L6-Amazon-Bedrock-v2.jpeg](./images/07-llmed-wk7-l6-amazon-bedrock-v2.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - AWS IAM for Bedrock](./06-aws-iam-for-bedrock-setting-up-roles-permissions-and-trust.md)

➡️ [Next - Amazon SageMaker](./08-sagemaker-llm-training-how-to-fine-tune-models-on-aws.md)

---

> [!NOTE]
>
> **Bedrock: Inference Without Infrastructure**
>
> Up until now, you've been running models in environments you manage directly—Colab, RunPod, local machines. You handle the GPU, the dependencies, the inference code, everything.\
> </br>
>
> **Bedrock flips that model entirely.**\
> </br>
>
> Instead of deploying models yourself, you get instant API access to foundation models from Anthropic (Claude), Meta (Llama), Cohere, Amazon (Titan), and others. No servers, endpoints, or GPU instances to manage.
>
> </br>
>
> This lesson shows you how to use Bedrock for both **single-request inference** (calling models through the API) and **batch inference** (processing thousands of inputs efficiently). You'll understand when Bedrock makes sense versus managing your own infrastructure, and how pricing works across the three inference pricing models: on-demand, batch, and provisioned throughput.
>
> </br>
>
> By the end, you'll know how to invoke models through the API, run batch evaluation jobs, and decide whether managed inference or self-hosted deployment is right for your use case.

---

> [!NOTE]
>
> **Prerequisite: IAM Setup**
>
> This lesson assumes you’ve completed the previous IAM setup lesson.
>
> In that lesson, you created the IAM roles, trust policies, and S3 permissions that allow Bedrock to run inference jobs on your behalf. We won’t repeat that setup here.
>
> If you haven’t completed the IAM setup yet, pause here and finish that lesson first—Bedrock inference won’t work without it.

---

# What is Amazon Bedrock?

Amazon Bedrock is AWS’s fully managed foundation model platform.

At a high level, Bedrock provides a single interface for four capabilities:

**1. Access foundation models through a unified API**\
Claude, Llama, Titan, Cohere, and others. You don't download weights, manage GPUs, or deploy servers. You send a prompt and get a response.

**2. Run inference at scale**\
Bedrock automatically provisions and scales compute. For production workloads, provisioned throughput gives you dedicated capacity with guaranteed performance.

**3. Build end-to-end AI applications**\
Bedrock includes tools for retrieval-augmented generation (RAG), knowledge bases, agent frameworks, and model-graded evaluations—a full application layer on top of the core model APIs.

**4. Fine-tune select foundation models**\
Bedrock supports supervised fine-tuning for a limited set of models (primarily Amazon Titan and Meta Llama in specific regions). AWS manages the training workflow end-to-end.

In this lesson we'll focus on the two capabilities you'll actually use as an LLM engineer:

- **Single-request inference** — calling pretrained models from code
- **Batch inference** — processing thousands of inputs efficiently for evaluation and production workflows

---

> [!IMPORTANT]
>
> **Why This Program Doesn't Use Bedrock Fine-Tuning**
>
> Bedrock does offer fine-tuning, but it comes with constraints that matter for LLM engineers:
>
> - **Limited model availability by region** — many popular models aren't supported for fine-tuning
> - **No parameter-efficient methods** — standard full fine-tuning only, no LoRA/QLoRA
> - **No weight downloads** — you can't export or reuse your fine-tuned weights outside Bedrock
>
> For these reasons, all fine-tuning in this program uses **SageMaker**, where you control the model, the training process, and the resulting artifacts.
>
> Bedrock is powerful for what it's designed to do: **managed inference**. That's what this lesson focuses on.

---

# Bedrock vs. SageMaker: Inference Decisions

You’ll learn SageMaker in the next lesson. It offers full control over training and deployment—but that control comes with operational complexity, like managing instances, scaling, and model servers.

Bedrock takes the opposite approach.

Instead of thinking about GPUs, instances, and scaling policies, you think about **inputs and outputs**.\
Instead of deploying endpoints, you invoke managed capacity.

This section focuses on **inference only**, since fine-tuning decisions are handled separately in this program.

---

## When Bedrock Is the Right Choice for Inference

Bedrock is a strong default when:

- you want to use a pretrained foundation model
- you don’t want to deploy or manage endpoints
- you don’t want to reason about instance types or autoscaling
- infrastructure simplicity matters more than low-level control

This makes Bedrock a good fit for:

- chatbots built on frontier or open-weight models
- summarization and extraction pipelines
- batch scoring and evaluation workloads
- early-stage or production systems where speed of iteration matters

You call an API, get a response, and move on.

---

## When SageMaker Makes More Sense for Inference

SageMaker inference is a better fit when:

- you need custom containers or serving stacks
- you want to use vLLM or other optimized inference engines
- you need fine-grained latency or cost control
- you want portability beyond Bedrock’s managed environment

In short:

- **Bedrock** optimizes for simplicity and speed
- **SageMaker** optimizes for control and flexibility

In this program, you’ll use both—each where it makes sense.

---

> [!NOTE]
>
> **Bedrock vs. SageMaker**
>
> If SageMaker feels like renting a GPU-powered kitchen where you cook your own meal, Bedrock is the restaurant: you describe what you want, and AWS handles the rest.

---

# Prerequisites: Before You Can Use Bedrock

Before running any Bedrock code, a few prerequisites must be in place. If you completed the **IAM setup lesson earlier this week**, most of this is already done—use this section as a quick verification checklist.

## 1. Region Availability

Not all AWS Regions support all Bedrock models.

For example:

- Claude models are available in `us-east-1` and `us-west-2`
- Other models may be limited to specific regions

Always check the Bedrock console to confirm which models are available in your selected region before starting.

## 2. Model Access

Some models require explicit approval before they can be used.

Make sure you’ve requested and received access to the model family you plan to invoke. This is a one-time step per model family (for example, one request covers all Claude versions).

## 3. IAM Permissions

IAM setup is covered in the previous lesson, so it won’t be repeated here. At a high level, the following must already be true:

**Your IAM user must be able to:**

- call Bedrock APIs (such as `InvokeModel` and batch job creation)
- access S3 for uploading inputs and downloading outputs (if you handle data movement)

**The Bedrock execution role must be able to:**

- be assumed by the Bedrock service (trust policy)
- read input data from S3
- write output data back to S3
- invoke the selected Bedrock model

If any of these pieces are missing, return to the IAM setup lesson and complete that configuration before continuing.

---

# Inference with Bedrock: The Mental Model

When you call a model through Bedrock, you're not invoking a server you deployed or an endpoint you're managing.\
You're invoking a **shared pool of capacity** that AWS provisions and scales automatically.

The basic flow looks like this:

> your prompt → Bedrock endpoint → routed to model backend → generated output → returned as JSON

This works the same whether you’re calling Titan, Cohere, or Llama.

## A simple request

When you need a simple LLM API call, you can use the Bedrock API directly.\
The shape of the API call is always the same: model ID, input text, inference parameters.\
Bedrock normalizes these so you don't need per-vendor SDKs.

```python
import boto3
import json

# Create client
client = boto3.client('bedrock-runtime', region_name='us-east-1')

# Prepare request
body = json.dumps({
    "inputText": "Summarize: Alice and Bob discussed plans for lunch.",
    "textGenerationConfig": {
        "maxTokenCount": 128,
        "temperature": 0.7
    }
})

# Invoke model
response = client.invoke_model(
    modelId='amazon.titan-text-express-v1',
    body=body
)

# Parse response
result = json.loads(response['body'].read())
print(result['results'][0]['outputText'])
```

This use-case is perfect for agentic workflows where you need to call a model from code.

---

## Batch inference

Batch inference is one of Bedrock’s underrated features.\
Instead of looping prompts in Python one API call at a time, you:

1. create an S3 bucket
2. upload a JSONL file of inputs
3. start a batch job
4. wait
5. download results from S3 and run evaluation

Running batch inference is cheaper, faster, and more reliable for large workloads.\
Think model evals, nightly batch scoring, or processing tens of thousands of customer messages.

```python
import boto3

# Create client
bedrock = boto3.client('bedrock', region_name='us-east-1')

# Start batch job
response = bedrock.create_model_invocation_job(
    jobName='my-batch-job',
    modelId='amazon.titan-text-express-v1',
    roleArn='arn:aws:iam::123456789012:role/BedrockRole',
    inputDataConfig={
        's3InputDataConfig': {
            's3Uri': 's3://my-bucket/inputs.jsonl'
        }
    },
    outputDataConfig={
        's3OutputDataConfig': {
            's3Uri': 's3://my-bucket/outputs/'
        }
    }
)

job_arn = response['jobArn']

# Check status
status = bedrock.get_model_invocation_job(jobIdentifier=job_arn)
print(status['status'])  # InProgress, Completed, or Failed
```

**Input format** (`inputs.jsonl`):

```json
{"prompt": "Summarize: Alice called Bob about the meeting."}
{"prompt": "Summarize: Carol emailed Dave about the report."}
```

**Output format** (from S3 after completion):

```json
{"recordId": "1", "modelOutput": {"generation": "Alice updated Bob on meeting details."}}
{"recordId": "2", "modelOutput": {"generation": "Carol sent Dave the report status."}}
```

Batch inference is useful for workloads that need to process a large number of inputs in a single call, such as:

- Offline batched predictions
- Data processing tasks

---

# Video Walkthrough 🎥: Amazon Bedrock for LLM Inference

In this video, you'll learn how to use Amazon Bedrock for both single-request and batch LLM inference, understanding when managed inference makes sense for establishing baselines and running production workloads.

[![Watch on YouTube: Bedrock for Inference](https://img.youtube.com/vi/9uBL1xM7h6Y/hqdefault.jpg)](https://www.youtube.com/watch?v=9uBL1xM7h6Y)

---

# Provisioned Throughput for Production Inference

When you call models through Bedrock's standard API, you're using **on-demand inference**—you pay per token, AWS handles capacity, and you share compute resources with other users.

For production workloads with consistent traffic, Bedrock offers **Provisioned Throughput**: reserved capacity dedicated to your use case.

Think of it like this:

- **On-demand** = pay-as-you-go, shared infrastructure
- **Provisioned Throughput** = reserved capacity, guaranteed performance

With Provisioned Throughput:

- You reserve a specific number of "model units" (AWS's capacity measure)
- That capacity is available 24/7 for your API calls
- You get **guaranteed throughput and lower latency**
- You pay **hourly** while it's active, regardless of actual usage

This makes sense for:

- Production chatbots with steady traffic
- Real-time applications needing guaranteed response times
- Workloads where per-token costs would exceed reservation costs

---

> [!WARNING]
>
> **Provisioned Throughput Billing Is Continuous**
>
> Provisioned Throughput bills **every hour it exists**, whether you use it or not.
>
> There is no pause button.
>
> If you provision capacity for testing and forget to delete it, you'll be charged continuously until you manually remove it.
>
> Always delete test provisioned throughput immediately after use.

---

# Pricing and Cost Management

Bedrock pricing has two main components:

## On-Demand Inference

You pay per token processed (input + output).

**Example (illustrative only):**\
An application processes \~6K input tokens and generates \~2K output tokens.\
If a model charges **\$0.0015 per 1K input tokens** and **\$0.0020 per 1K output tokens**, the total cost would be:

- Input: 6 × $0.0015 = $0.009
- Output: 2 × $0.0020 = $0.004
- **Total ≈ \$0.013**

Actual pricing varies by model and region—always verify current rates in the AWS pricing documentation.

For experimentation and moderate-scale production workloads, on-demand inference is typically **predictable and easy to control**.

## Provisioned Throughput

You pay a fixed price per hour for a specific number of model units. Model units are a measure of capacity that AWS uses to provision and scale your inference workload. The larger the LLM is sized, the more model units you need. Also, if you need higher throughput, you can provision more model units.

**Example (illustrative only):**\
Suppose AWS charges \$40 per hour for one model unit. If you need 3 model units of provisioned throughput, you would pay \$120 per hour. This would amount to \$40/hour x 24 hours/day x 30 days/month = \$28,800 per month.

## When to Use Provisioned vs On-Demand

| Use Case                                    | Recommendation                 |
| ------------------------------------------- | ------------------------------ |
| Development and testing                     | On-demand                      |
| Batch evaluation jobs                       | On-demand (or batch inference) |
| Prototype applications                      | On-demand                      |
| Production with <1000 requests/day          | On-demand                      |
| Production with steady, predictable traffic | Consider provisioned           |
| Real-time apps needing guaranteed latency   | Provisioned                    |

Start with on-demand. Graduate to provisioned only when you have real production traffic and cost/performance data to justify it.

---

# Summary: Bedrock's Role in Your LLM Stack

By now you understand what Bedrock is and isn't:

**What Bedrock is great for:**

- Instant API access to frontier and open-weight models
- Inference without managing infrastructure
- Batch processing at scale
- Prototyping and validating use cases quickly

**What Bedrock doesn't do:**

- Let you run custom or fine-tuned models you control
- Give you infrastructure-level control over inference
- Support models outside its catalog
- Allow true cost optimization through instance selection

For many production applications—especially those using Claude, Llama, or Cohere for standard inference—Bedrock is the fastest path from idea to working system.

But when you need more control, you'll reach for the tools you'll learn next: **SageMaker for managed training and deployment**, and **vLLM for optimized self-hosted inference**.

Each tool has its place. Bedrock is powerful precisely because it's simple—and that simplicity is exactly what many production systems need.

---

In the next lesson, you'll move to **SageMaker**—where you get full control over training, deployment, and infrastructure. That's where LLM engineering gets real.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - AWS IAM for Bedrock](./06-aws-iam-for-bedrock-setting-up-roles-permissions-and-trust.md)

➡️ [Next - Amazon SageMaker](./08-sagemaker-llm-training-how-to-fine-tune-models-on-aws.md)

---

## Resources

- [Week 6 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week6)

---

[⬅️ Previous: AWS IAM for Bedrock: Setting Up Roles, Permissions, and Trust Policies](./06-aws-iam-for-bedrock-setting-up-roles-permissions-and-trust.md) · [📚 Contents](../README.md) · [Next: SageMaker LLM Training: How to Fine-Tune Models on AWS ➡️](./08-sagemaker-llm-training-how-to-fine-tune-models-on-aws.md)
