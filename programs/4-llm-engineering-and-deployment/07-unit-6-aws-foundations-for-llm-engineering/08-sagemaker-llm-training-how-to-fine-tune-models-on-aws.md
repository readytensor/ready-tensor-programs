<!-- Generated from Ready Tensor lesson 6vqnJZHd. Edit the converter, not this file. -->

# SageMaker LLM Training: How to Fine-Tune Models on AWS

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 6 - AWS Foundations for LLM Engineering](./README.md) · Lesson 8 of 9  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk7-L5-Sagemaker.jpeg](./images/08-llmed-wk7-l5-sagemaker.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Amazon Bedrock](./07-amazon-bedrock-for-llm-engineering-a-guide-to-managed.md)

➡️ [Next - Amazon CloudWatch](./09-cloudwatch-for-llm-engineers-debugging-training-and.md)

---

> [!NOTE]
>
> **From Ad-Hoc GPUs to Managed Training**
>
> In Week 3, you SSH'd into RunPod, installed dependencies, and ran training scripts directly on the machine.
>
> </br>
>
> That workflow is perfectly valid—but most enterprises need something different: audit logs, IAM-governed access, S3 integration, and reproducible job submissions.
>
> </br>
>
> This lesson introduces **SageMaker training jobs**—AWS's managed approach. You'll submit the same Week 3 fine-tuning code, but this time SageMaker handles provisioning, execution, monitoring, and teardown automatically.
>
> </br>
>
> By the end, you'll understand how enterprise ML teams run governed training workflows—and you'll have launched your first managed LLM training job.

---

# The SageMaker Landscape

AWS has built an extensive ML platform called Amazon SageMaker. It includes dozens of services—from no-code tools like Canvas to notebooks like Colab to full MLOps pipelines and automated model monitoring.

For LLM engineering, we focus on a narrow but critical slice called **Amazon SageMaker AI**. This service is specifically designed for managing the full life-cycle of AI/ML models. We will use this service for 2 of its main components: **training jobs** and **inference endpoints**.

Training jobs let you submit code to AWS, provision GPU instances, run your training script, save outputs to S3, and automatically tear everything down when finished. Inference endpoints let you deploy trained models for real-time predictions.

Everything else—Studio notebooks, automated pipelines, feature stores—is useful in enterprise contexts but not essential for understanding how to fine-tune and deploy LLMs.

> [!NOTE]
>
> **Why enterprises use SageMaker**
>
> If RunPod is a rented workshop where you tinker with the tools yourself, SageMaker is the factory floor where the process is standardized and governed.\
> </br>
>
> Companies rely on SageMaker because:
>
> - their data lives in **S3**, not on someone’s temporary VM
> - they need **permissions**, **audit logs**, and **reproducibility**
> - ML workloads must be **governed**, not improvised
> - training → deployment → monitoring must live in **one place**
>
> For you, SageMaker fluency is table stakes for professional LLM engineering. Even if you prefer local GPUs personally, the job market expects you to know this platform.

---

> [!TIP]
>
> **If You Ever Work in Google Cloud or Azure**
>
> Everything you’re learning here applies far beyond AWS.
>
> Google Cloud and Microsoft Azure offer **nearly identical services** for managed training and deployment:
>
> - **Google Cloud Vertex AI Training** → analogous to SageMaker Training Jobs
> - **Vertex AI Prediction** → analogous to SageMaker Endpoints
> - **Azure Machine Learning Jobs** → another managed training service
> - **Azure ML Endpoints** → deployment and inference, same mental model
>
> The names differ, but the underlying workflow is the same:
>
> ```txt
>
> submit job → cloud provisions GPU → run training script → save artifacts → tear down
>
> ```
>
> That’s why the goal of this lesson isn’t to memorize AWS vocabulary.\
> It’s to build the _general mental model_ of how managed LLM training works across any cloud platform.
>
> Once you understand the pattern, switching clouds becomes a matter of swapping APIs — not relearning the concepts.

---

# The _sagemaker_ Python SDK

Before we dive into how training jobs work, it’s worth pausing to clarify **what tool you’re actually using to control SageMaker**.

In this lesson, you'll interact with AWS through the **`sagemaker` Python package** — the official SDK for creating and managing SageMaker resources. Installation is done via pip:

```bash
pip install sagemaker
```

When you run training jobs, deploy models, or configure endpoints, you’re doing it through this SDK, not by clicking around the AWS console.

This distinction matters because:

- you never manually spin up EC2 instances
- you don’t SSH into machines or install dependencies
- you don’t manage networking or containers directly

You write Python code that _describes_ the job, and the SDK turns that into the actual SageMaker API calls.

At the heart of this workflow is the **Estimator** — a Python object that tells SageMaker everything it needs to know to run your training job. For Hugging Face models, AWS provides a purpose-built `HuggingFace` estimator that already knows which container to use and how to pass environment variables into your script.

You’ll use it in this lesson to submit your first fully managed QLoRA training job.

---

# How SageMaker Training Jobs Work

Let's break down the mechanics of a SageMaker training job so you understand what happens behind the scenes.

## The Mental Model

Here is what a SageMaker training job really is:

```txt
Your Notebook (SDK)
→ Submit Training Job
→ SageMaker provisions a GPU instance
→ Pulls a prebuilt ML container
→ Copies your training script inside it
→ Runs your entry point
→ Saves outputs to /opt/ml/model/
→ Uploads model.tar.gz to S3
→ Shuts down the instance

```

The machine exists only while your job runs. No SSH. No state.\
It’s a disposable worker with a single purpose: run your script.

---

## The SDK is Your Interface

The SageMaker Python SDK is how you interact with training jobs. You don't provision instances manually or configure networking—you declare what you want, and the SDK translates that into API calls.

The core object is the **Estimator**. For Hugging Face-based training, AWS provides a specialized `HuggingFace` estimator that comes preconfigured with the right deep learning container, environment variables, and dependencies.

Here's what a minimal estimator looks like:

```python
from sagemaker.huggingface import HuggingFace

huggingface_estimator = HuggingFace(
    entry_point="train_qlora.py",
    source_dir="./code",
    instance_type="ml.g5.xlarge",
    role=role_arn,
    transformers_version="4.36",
    pytorch_version="2.1",
    py_version="py310",
    output_path="s3://my-bucket/output",
)

huggingface_estimator.fit()
```

When you call `.fit()`, SageMaker submits the training job. Behind the scenes, it provisions the instance, uploads your code, runs the entry point script, and handles cleanup.

## Prebuilt Deep Learning Containers

You don't install dependencies manually in SageMaker. AWS maintains a set of **deep learning containers** that come preloaded with PyTorch, CUDA, Transformers, and common ML libraries. You simply specify the version you want, and SageMaker will use the appropriate container.

When you specify `transformers_version="4.36"` and `pytorch_version="2.1"`, SageMaker selects the appropriate container. Your training script gets placed inside `/opt/ml/code/` and executed in that environment.

This means you don't write Dockerfiles for basic training jobs. The tradeoff is less flexibility—if you need cutting-edge library versions or exotic dependencies, you may need custom containers (which we won't cover here).

## The `/opt/ml` Directory Structure

Inside the training container, SageMaker organizes everything under `/opt/ml/`:

```txt
/opt/ml/
├── code/          # Your training script lives here
├── input/data/    # Input datasets (if you pass them via channels)
├── model/         # Save your trained model here
└── output/        # Logs and failure metadata
```

Your training script should save the final model to `/opt/ml/model/`. After training completes, SageMaker tarballs that directory and uploads it to S3 as `model.tar.gz`.

If your job fails, SageMaker writes error details to `/opt/ml/output/failure`, which helps with debugging.

## Environment Variables and Hugging Face Tokens

If your training code needs to download models from Hugging Face Hub, you'll need to pass your HF token as an environment variable.

The `HuggingFace` estimator accepts an `environment` parameter where you can set variables like `HF_TOKEN`:

```python
huggingface_estimator = HuggingFace(
    entry_point="train_qlora.py",
    # ... other params ...
    environment={
        "HF_TOKEN": os.getenv("HF_TOKEN"),
        "HF_HOME": "/tmp/.cache/huggingface",
    }
)
```

This ensures your script can authenticate and download gated models.

> [!NOTE]
>
> **Why set HF_HOME to /tmp?**
>
> SageMaker instances come with limited root volume space. Hugging Face caches models in `~/.cache/huggingface` by default, which can fill up quickly with large models.
>
> Setting `HF_HOME=/tmp/.cache/huggingface` uses the larger temporary storage available on the instance, avoiding out-of-disk errors during model downloads.

## What SageMaker Does Not Do

SageMaker is managed, not magical. It will not:

- prevent out-of-memory errors
- tune your hyperparameters
- rewrite your code
- install missing dependencies
- persist your instance after training
- increase storage unless you configure it
- upload models larger than **5GB** (endpoint limit)

You still need solid training code — SageMaker just runs it conveniently.

---

# Important: Credentials vs Execution Role

Before we go any further, it’s worth clearing up a common point of confusion:\
who is actually “running” a SageMaker job?

There are two identities involved, and both matter.

<h2>1. Your local AWS credentials: The Identity Submitting the Job</h2>

When you run your training launcher script on your laptop or notebook, AWS must first authenticate **you**.

This happens through your configured AWS credentials using the AWS CLI or environment variables.

These credentials belong to your IAM user, and that user must have permission to:

- create a SageMaker training job
- pass a role to SageMaker (`iam:PassRole`)
- upload code artifacts
- read/write to S3 from your local machine

If your IAM user lacks these permissions, the job will never start — AWS blocks the request before SageMaker sees it.

<h2>2. The SageMaker execution role: The Identity Running the Job</h2>

Once the job has been created, SageMaker switches to the **execution role** you provided in the Estimator:

role=execution_role_arn

This role determines what the **training job** itself can do inside AWS:

- read training data from S3
- write model artifacts back to S3
- pull the training container from ECR
- send logs to CloudWatch

Your IAM user is no longer involved at this stage.

---

> [!NOTE]
>
> **&#x20;Understanding SageMaker Identities**
>
> You authenticate as your IAM user → SageMaker accepts the request →\
> SageMaker assumes the execution role → the job runs under that role’s permissions.
>
> Both identities must be configured correctly:
>
> - the user must be allowed to create the job
> - the role must be allowed to execute it

---

# Video Walkthroughs 🎥: Fine-Tuning and Deploying LLMs on SageMaker

Before you launch your own training job, watch these short walkthroughs.\
They show the full workflow end-to-end — from preparing your AWS environment, to running the training job, to deploying the trained model as an inference endpoint.

These three videos together give you the complete mental model of how SageMaker handles training, artifacts, and deployment.

---

<h2>  SageMaker Setup: Configure S3 and IAM for Training </h2>

In this video, you’ll learn how to prepare the two AWS components SageMaker needs before any training job can run: an S3 bucket for storing artifacts and a properly scoped IAM execution role. These steps ensure SageMaker can launch containers, access data, write logs, and save your trained model.

[![Watch on YouTube: Setting Up SageMaker Role, S3, and Environment](https://img.youtube.com/vi/EM_m1UE0E1M/hqdefault.jpg)](https://www.youtube.com/watch?v=EM_m1UE0E1M)

---

<h2> 🎥 Launch Your First LLM Training Job on SageMaker </h2>

This video shows how to run your existing Hugging Face training script on SageMaker using the HuggingFace estimator, monitor the job in CloudWatch, and download the trained model artifacts from S3.

[![Watch on YouTube: SageMaker Training: Your First LLM Fine-Tuning Job](https://img.youtube.com/vi/9o12b2OX1J8/hqdefault.jpg)](https://www.youtube.com/watch?v=9o12b2OX1J8)

---

<h2> 🎥 Deploy and Test Your SageMaker Endpoint </h2>

Watch this video to see how to deploy your trained model as a SageMaker endpoint, run inference, and evaluate the results. You’ll also learn how to delete the endpoint — an essential step to avoid unnecessary billing.

[![Watch on YouTube: Deploying and Testing SageMaker Endpoints](https://img.youtube.com/vi/cu7rmigS4s4/hqdefault.jpg)](https://www.youtube.com/watch?v=cu7rmigS4s4)

---

# Exercise: Fine-Tune Llama 3 on SageMaker

Now let's take the QLoRA training code from Week 3 and run it as a SageMaker job.

The training logic stays the same—we're using the same dataset, same LoRA configuration, same loss function. The difference is in how we launch the job and where artifacts get saved.

## Prerequisites and Setup

Before running the training job, you need three things:

1. An S3 bucket for storing outputs
2. A SageMaker execution role with permissions to access S3 and CloudWatch
3. Environment variables for your AWS credentials and Hugging Face token

We've provided scripts to handle all of this.

---

## Configuring AWS Credentials

Before you can submit SageMaker jobs, AWS needs to know who you are.

You have two options:

**Option 1: AWS CLI configuration (recommended)**

Run this command and provide your IAM user's access keys:

```bash
aws configure
```

You'll be prompted for:

- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., `us-west-2`)
- Default output format (just press Enter)

This creates `~/.aws/credentials` and `~/.aws/config` files that the SageMaker SDK reads automatically.

**Option 2: Environment variables**

Add to your `.env` file:

```txt
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_DEFAULT_REGION=us-west-2
```

Then load the environment variables into your shell.

---

> [!NOTE]
>
> **Where do I get access keys?**
>
> In Lesson 2 earlier this week, you created an IAM user. To get access keys:
>
> 1. Go to IAM → Users → \[your-user]
> 2. Security credentials tab
> 3. Create access key → CLI
> 4. Save both the Access Key ID and Secret Access Key

---

## Understanding the code structure

The repository includes three main components:

**1. create_s3_bucket.py** — bucket creation helper (covered in the first video above)

This script handles S3 bucket creation, including the region-specific quirks that often trip up newcomers:

```python
import boto3

s3_client = boto3.client('s3', region_name=region)

if region == 'us-east-1':
    s3_client.create_bucket(Bucket=bucket_name)
else:
    s3_client.create_bucket(
        Bucket=bucket_name,
        CreateBucketConfiguration={'LocationConstraint': region}
    )
```

The reason for this conditional? S3's API requires a `LocationConstraint` for all regions except `us-east-1`, which is the default.

**2. train_qlora.py** — your training script

This is nearly identical to the Week 3 code. It loads a base model, applies QLoRA, trains on SAMSum, and saves the adapter weights.

The key difference is where it saves outputs. Instead of saving locally, it writes everything to `/opt/ml/model/`:

```python
# Save adapter weights
model.save_pretrained("/opt/ml/model/adapter")
tokenizer.save_pretrained("/opt/ml/model/adapter")

# Save merged model (optional)
merged_model.save_pretrained("/opt/ml/model/merged")
```

SageMaker automatically uploads everything in `/opt/ml/model/` to S3 when training completes.

**3. train_sagemaker.py** — the job launcher

This script creates the `HuggingFace` estimator and submits the training job:

```python
from sagemaker.huggingface import HuggingFace

huggingface_estimator = HuggingFace(
    entry_point="train_qlora.py",
    source_dir="./code",
    instance_type="ml.g5.xlarge",
    instance_count=1,
    role=role_arn,
    transformers_version="4.36",
    pytorch_version="2.1",
    py_version="py310",
    environment={
        "HF_TOKEN": hf_token,
        "HF_HOME": "/tmp/.cache/huggingface",
    },
    output_path=f"s3://{bucket_name}/llm-training/output",
    volume_size=100,  # EBS volume in GB
)

huggingface_estimator.fit()
```

When you run `python train.py`, this code submits the job and streams CloudWatch logs to your terminal in real time.

## Launching your training job

Once your environment is configured, launching a training job is straightforward.

From your terminal, simply run:

```bash
python train_sagemaker.py
```

You'll see output like this:

```txt
2024-12-10 15:23:45 Starting - Preparing the instances for training
2024-12-10 15:24:12 Downloading - Downloading input data
2024-12-10 15:24:45 Training - Training image download completed
2024-12-10 15:25:10 Training - Running training script
...
Epoch 1/3: 100%|██████████| 450/450 [12:34<00:00, 1.68s/it, loss=1.234]
...
2024-12-10 15:42:30 Uploading - Uploading generated training model
2024-12-10 15:43:15 Completed - Training job completed
```

The job typically takes 15–20 minutes for this small dataset and model.

When it finishes, your model lives in S3 at:

```txt
s3://your-bucket/llm-training/output/sagemaker-huggingface-2024-12-10-15-23-45/model.tar.gz
```

---

> [!WARNING]
>
> **Be Very Mindful of Training Costs**
>
> SageMaker shuts down the instance as soon as your training script finishes — which is great for avoiding idle costs.\
> But this can create a false sense of safety.
>
> If your script runs longer than expected because of a mistake —\
> a missing `max_steps`, an accidentally long epoch count, a huge dataset, or an infinite loop —\
> SageMaker will keep the instance alive for **hours**, even **days**, until your code completes.
>
> This can become expensive fast.
>
> A simple rule of thumb:
>
> 1. Always run a **small test job** first: a few batches, a single epoch, or a tiny subset of the data.
> 2. Use that to estimate real training time.
> 3. Only launch the full job once you understand the runtime.
> 4. And even then, **monitor** the job in CloudWatch for the first several minutes or 1-2 hours to confirm it's running as expected.
>
> Treat SageMaker jobs like you treat production workloads: assume they will do exactly what you tell them — even if what you told them wasn’t what you meant.

## Retrieving your trained model

You can download the model locally for inference or evaluation:

```bash
aws s3 cp s3://your-bucket/llm-training/output/.../model.tar.gz .
tar -xzf model.tar.gz
```

Inside, you'll find the adapter weights and tokenizer, ready to load with Hugging Face Transformers.

---

# Optional: Deploy an Endpoint and Run Inference

Deployment is a single call if you want to test predictions.

Example:

```python
from sagemaker.huggingface import HuggingFaceModel

model = HuggingFaceModel(
    model_data=s3_path,
    role=role_arn,
    transformers_version="4.37",
    pytorch_version="2.1",
    py_version="py310",
)

predictor = model.deploy(instance_type="ml.g5.xlarge")
predictor.predict({"inputs": "Summarize this conversation..."})
```

When you're done:

```py
predictor.delete_endpoint()
```

⚠️Do not forget this step.\
Leaving an endpoint running is the fastest way to learn AWS billing the hard way.

---

# Common Debugging Patterns

These are the issues students hit most often — and how to think about them.

- **S3 permission errors** → your execution role is missing read/write access.
- **Bucket region mismatch** → the job cannot read/write across regions.
- **Job stuck in “Starting”** → role trust issue or no GPU capacity.
- **Import errors** → wrong container version.
- **`model.tar.gz` over 5GB** → endpoint deployment will fail.
- **Hanging job** → entry script missing the standard Python guard.
- **Disk full** → increase `volume_size` to 200–300 GB for large models.
- **Cache errors** → set HF cache to `/tmp` inside the environment vars.

SageMaker errors are noisy but logical. CloudWatch tells you exactly what broke.

---

# Recap and What’s Next

You’ve now crossed a key threshold: you know how to run **managed LLM training** on SageMaker.

You learned how to:

- submit training jobs without touching servers
- use the HuggingFace Estimator cleanly
- understand the container execution environment
- retrieve training artifacts from S3
- deploy, test, and delete inference endpoints
- debug the most common issues students face

This is the workflow enterprises use every day.

In the next lesson, you’ll learn **AWS Bedrock** — a different approach entirely.\
No containers, no GPU provisioning, no training scripts. Just a simple API for inference and for customizing foundation models with zero infrastructure management.

A very different feel, and a useful contrast.

Let’s continue.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Amazon Bedrock](./07-amazon-bedrock-for-llm-engineering-a-guide-to-managed.md)

➡️ [Next - Amazon CloudWatch](./09-cloudwatch-for-llm-engineers-debugging-training-and.md)

---

## Resources

- [Week 6 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week6)

---

[⬅️ Previous: Amazon Bedrock for LLM Engineering: A Guide to Managed Inference](./07-amazon-bedrock-for-llm-engineering-a-guide-to-managed.md) · [📚 Contents](../README.md) · [Next: CloudWatch for LLM Engineers: Debugging Training and Inference ➡️](./09-cloudwatch-for-llm-engineers-debugging-training-and.md)
