<!-- Generated from Ready Tensor lesson dgieOADN. Edit the converter, not this file. -->

# Amazon Bedrock: The Easiest Path from Hugging Face to Production

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 9 - LLM Production Deployment](./README.md) · Lesson 5 of 6  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![bedrock.png](./images/05-bedrock.png)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - SageMaker](./04-sagemaker-llm-inference-deploy-vllm-endpoints-on-aws.md)

➡️ **Next** - Coming Soon

---

> [!NOTE]
>
> **Lesson 4: Amazon Bedrock — Import and Deploy Custom Models**
>
> You've deployed models on Modal, Runpod, and SageMaker. Each required some infrastructure work — containers, endpoints, scaling configuration.<br><br>
>
> Bedrock is different. It's AWS's fully managed foundation model service. Import your fine-tuned model, and AWS handles everything else. No servers, no GPUs to configure, no endpoints to manage.<br><br>
>
> By the end of this lesson, you'll import your fine-tuned model into Bedrock and query it through the API — one of the easiest deployment paths we've covered.

---

# What Is Amazon Bedrock?

Amazon Bedrock is AWS's managed service for interacting with LLMs. It offers several capabilities:

**Deploy pre-trained models instantly.** Pick an open-source model that Bedrock supports — Llama 1B, 3B, 7B, Claude, Mistral — and deploy it without any fine-tuning. Start interacting immediately.

**Fine-tune models on the platform.** Bedrock supports fine-tuning for some models, though availability varies by region. Some models and features may be restricted depending on where you're deploying.

**Import your own fine-tuned models.** This is what we'll focus on today. Take a model you've fine-tuned elsewhere (like our summarizer from Hugging Face), import it into Bedrock, and let AWS handle the hosting.

**Agents and guardrails.** Bedrock also offers agent frameworks and content guardrails, though we won't cover those in this lesson.

---

# Why Bedrock for Custom Models?

We've seen several deployment options now. Here's where Bedrock fits:

| Platform    | Infrastructure Work            | Your Responsibilities     |
| ----------- | ------------------------------ | ------------------------- |
| Modal       | Write Python code              | Define container, scaling |
| Runpod      | Configure via UI               | Choose template, settings |
| SageMaker   | Create model, config, endpoint | Manage scaling policies   |
| **Bedrock** | Upload to S3, import           | Nothing else              |

Bedrock is the simplest option when your model fits the supported architectures. You upload your model files to S3, run an import job, and that's it. No endpoints to create, no instances to configure, no scaling policies to define.

The trade-off? Less control. You can't choose your inference engine. You can't configure continuous batching. You're limited to Bedrock's supported model architectures. But for many use cases, that simplicity is worth it.

---

# Supported Architectures

Not every model works with Bedrock. Your model must match one of these architectures:

| Architecture | Supported Variants                |
| ------------ | --------------------------------- |
| **Llama**    | Llama 2, 3, 3.1, 3.2, 3.3, Mllama |
| **Mistral**  | Mistral, Mixtral                  |
| **Qwen**     | Qwen2, Qwen2.5, Qwen3             |
| **Flan**     | Flan-T5                           |
| **GPT**      | GPTBigCode, GPT-OSS               |

Our `Llama-3.2-1B-Summarizer-merged` model is Llama 3.2 architecture, so it qualifies.

> [!NOTE]
>
> **Note**
>
> <h1>Merged Models Only</h1>
> Bedrock currently doesn't support deploying LoRA adapters separately. You need to merge your adapters into the base model weights before importing. That's why we're using the merged model from Hugging Face.

For full details on requirements and file formats, see the [AWS Custom Model Import documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/model-customization-import-model.html).

---

# The Import Process

The video walkthrough covers the complete import process step by step. Here's what you'll do:

1. **Download your model from Hugging Face** — Use `huggingface-cli download` or download files manually from the web interface

2. **Upload to S3** — Create an S3 bucket and upload all model files (you can use the AWS console or CLI)

3. **Import in Bedrock** — Navigate to Foundation Models → Imported Models, click Import, select your S3 bucket, and create an IAM role

4. **Wait for completion** — The import job takes several minutes. Status changes from "Importing" to "Completed"

5. **Copy the model ARN** — This is the identifier you'll use to invoke the model

That's it. No endpoints to create, no instances to configure. The model is ready to query.

---

<h1> 🎥 Import Your Fine-Tuned Model to Amazon Bedrock </h1>

Watch the complete walkthrough of importing a fine-tuned model to Bedrock — from downloading the model, uploading to S3, running the import job, and testing with the client.

[![Watch on YouTube: Bedrock Import](https://img.youtube.com/vi/r0YCm8XWO7I/hqdefault.jpg)](https://www.youtube.com/watch?v=r0YCm8XWO7I)

---

# The Client Code

Once your model is imported, you interact with it through the Bedrock Runtime API. Here's the client we use:

```python
import os
import boto3
import json
from dotenv import load_dotenv
from transformers import AutoTokenizer

load_dotenv(override=True)

tokenizer = AutoTokenizer.from_pretrained("moo3030/Llama-3.2-1B-Summarizer-merged")

bedrock = boto3.client(
    "bedrock-runtime",
    aws_access_key_id=os.environ.get("AWS_ACCESS_KEY_ID"),
    aws_secret_access_key=os.environ.get("AWS_SECRET_ACCESS_KEY"),
    aws_session_token=os.environ.get("AWS_SESSION_TOKEN"),
)

dialogue = """Victoria: God I'm really broke, I spent way to much this month 
Victoria: At least we get paid soon..
Magda: Yeah, don't remind me, I know the feeling
Magda: I just paid my car insurance, I feel robbed 
Victoria: Thankfully mine is paid for the rest of the year"""

prompt = f"Summarize this dialogue:\n{dialogue}"

prompt_template = tokenizer.apply_chat_template(
    [
        {"role": "system", "content": "You are a helpful assistant that summarizes dialogues."},
        {"role": "user", "content": prompt},
    ],
    tokenize=False,
)

response = bedrock.invoke_model(
    modelId="YOUR_MODEL_ARN_HERE",
    contentType="application/json",
    body=json.dumps({
        "prompt": prompt_template,
        "max_tokens": 200,
        "temperature": 0.01,
    }),
)

result = json.loads(response["body"].read())
print(result["choices"][0]["text"])
```

<h2>Key Points</h2>

**Load the tokenizer locally.** We apply the chat template on the client side using the same tokenizer the model was trained with. This gives you full control over prompt formatting.

**AWS credentials from .env.** Store your `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in a `.env` file. The `AWS_SESSION_TOKEN` is optional — you only need it if you're using temporary credentials. For permanent IAM user keys, leave it out.

**Model ARN as identifier.** Replace `YOUR_MODEL_ARN_HERE` with the ARN you copied from the Bedrock console after import. This is how Bedrock knows which model to invoke.

---

# Setup

Create a `.env` file in the `code/bedrock` directory:

```bash
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
# AWS_SESSION_TOKEN=only-if-using-temporary-credentials
```

Install dependencies:

```bash
pip install boto3 python-dotenv transformers
```

Run the client:

```bash
python bedrock_client.py
```

---

# Cold Starts

Like other serverless platforms, Bedrock has cold starts. When your model sits idle, AWS unloads it. Your first request may fail with:

```
ModelNotReadyException: Model is not ready for inference.
```

This is normal. Wait a minute or two and try again. Once the model is warm, subsequent requests are fast.

For production workloads with consistent traffic, you can provision dedicated throughput to keep the model warm — but that costs money continuously.

---

# When You Need More Than Bedrock

Bedrock handles hosting, but your application architecture may need more. Consider this scenario: you want some users to access your LLM, but not others. Maybe it's a paid service, or internal-only.

Bedrock requires AWS credentials to invoke. Your end users won't have those. You'll need an intermediate layer — a server that:

- Handles user authentication
- Checks permissions
- Calls Bedrock on behalf of authorized users
- Returns responses (or denies access)

This is typical for any backend service. Bedrock handles the LLM hosting; you handle the application logic around it.

---

# Bedrock vs SageMaker

Both are AWS services for hosting models. Here's how to choose:

| Aspect               | Bedrock               | SageMaker                      |
| -------------------- | --------------------- | ------------------------------ |
| **Setup complexity** | Upload to S3, import  | Create model, config, endpoint |
| **Infrastructure**   | Fully managed         | You manage endpoints           |
| **Model support**    | Limited architectures | Any model                      |
| **Inference engine** | AWS-managed           | Your choice (vLLM, etc.)       |
| **LoRA adapters**    | Must merge first      | Can serve separately           |
| **Cold starts**      | Yes                   | Configurable                   |

**Choose Bedrock when** your model fits supported architectures and you want zero infrastructure work.

**Choose SageMaker when** you need unsupported architectures, custom inference engines, or fine-grained control over serving configuration.

---

# Key Takeaways

Bedrock is the easiest deployment path we've covered. Upload your model to S3, import it, and you're done. No servers, no GPUs, no endpoints to manage. AWS handles all of it.

The constraints are real — supported architectures only, merged weights required, no custom inference engines. But when your model fits, Bedrock lets you go from fine-tuned weights to production API with minimal effort.

For our summarizer model, it works perfectly. Import, copy the ARN, invoke. That's the whole workflow.

---

# What's Next

You've now deployed LLMs across four platforms:

- **Modal** — Serverless with code-based deployment
- **Runpod** — Serverless with template-based deployment
- **SageMaker** — Enterprise endpoints with vLLM containers
- **Bedrock** — Fully managed with zero infrastructure

Each makes different trade-offs. Modal and Runpod offer serverless simplicity with pay-per-second billing. SageMaker gives you full control over inference configuration. Bedrock eliminates infrastructure entirely at the cost of flexibility.

The right choice depends on your model, traffic patterns, and how much infrastructure you want to manage.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - SageMaker](./04-sagemaker-llm-inference-deploy-vllm-endpoints-on-aws.md)

➡️ **Next** - Coming Soon

## Resources

- [Unit 9 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week9)

---

[⬅️ Previous: SageMaker LLM Inference: Deploy vLLM Endpoints on AWS](./04-sagemaker-llm-inference-deploy-vllm-endpoints-on-aws.md) · [📚 Contents](../README.md) · [Next: On-Premise & Private Cloud: Full Control Over Your LLM Stack ➡️](./06-on-premise-and-private-cloud-full-control-over-your-llm.md)
