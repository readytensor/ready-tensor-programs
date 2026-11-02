<!-- Generated from Ready Tensor lesson MMx5Ff62. Edit the converter, not this file. -->

# Runpod Serverless: Deploy vLLM Endpoints Without Code

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 9 - LLM Production Deployment](./README.md) · Lesson 3 of 6  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![runpod-serverless.png](./images/03-runpod-serverless.png)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Modal](./02-modal-deploy-llms-with-serverless-functions.md)

➡️ [**Next** - SageMaker](./04-sagemaker-llm-inference-deploy-vllm-endpoints-on-aws.md)

---

> [!NOTE]
>
> **Lesson 2: Runpod Serverless — Deploy vLLM in Minutes**
>
> You've deployed LLMs on Modal. Now let's use Runpod for inference.<br><br>
>
> You already know Runpod from the fine-tuning unit — you used Pods to train models on dedicated GPUs. Now we'll use their **Serverless** product to deploy those models as auto-scaling inference endpoints.<br><br>
>
> By the end of this lesson, you'll deploy your fine-tuned model on Runpod Serverless and test it with an OpenAI-compatible client.

---

# From Pods to Serverless

In a previous unit, you used [Runpod Pods for fine-tuning](../04-unit-3-llm-fine-tuning-in-practice/05-fine-tuning-llms-on-runpod-your-cloud-gpu-training-setup.md). Pods gave you dedicated GPU machines you could SSH into — perfect for training.

**Serverless** is different. Instead of managing instances, you deploy an endpoint that:

- Scales automatically based on traffic
- Charges per-second only when processing requests
- Provides pre-built templates for vLLM, TGI, and more

Think of it this way:

- **Pods** = Your own GPU workstation (for training)
- **Serverless** = Auto-scaling API endpoint (for inference)

---

# Serverless vs Modal

You've used Modal in the previous lesson. Here's how Runpod Serverless compares:

| Aspect             | Modal                      | Runpod Serverless                     |
| ------------------ | -------------------------- | ------------------------------------- |
| **Setup**          | Write Python code          | Configure via UI                      |
| **Flexibility**    | Full control over code     | Limited to template options           |
| **Learning curve** | Requires coding            | Point-and-click                       |
| **Customization**  | Unlimited                  | Template parameters only              |
| **Best for**       | Custom logic, complex apps | Quick deployments, standard inference |

**Choose Runpod Serverless when** you want the fastest path to a working endpoint without writing code.

**Choose Modal when** you need custom preprocessing, multiple endpoints, or coxmplex application logic.

> [!NOTE]
>
> **Note**
>
> <h1>Custom Docker Images</h1>
> Runpod Serverless also supports custom Docker images — you can build your own handler with full control over the inference logic. This gives you Modal-like flexibility while staying on Runpod's infrastructure.
>
> We won't cover custom handlers in this lesson since the vLLM template handles most use cases. But if you need custom preprocessing, multiple models, or specialized logic, check out [Runpod's custom handler documentation](https://docs.runpod.io/serverless/workers/handlers/overview).

---

# Deploying Your Model

Let's deploy the fine-tuned summarizer model we've been using throughout this course.

<h2>Step 1: Create a New Endpoint</h2>

1. Go to **Serverless** → **Endpoints**
2. Click **New Endpoint**
3. Select **vLLM** from the template options

<h2>Step 2: Configure the Endpoint</h2>

Fill in the configuration:

| Setting            | Value                                              |
| ------------------ | -------------------------------------------------- |
| **Endpoint Name**  | `llama-summarizer` (or any name you like)          |
| **Model Name**     | `moo3030/Llama-3.2-1B-Summarizer-merged`           |
| **Tokenizer Name** | `moo3030/Llama-3.2-1B-Summarizer-merged`           |
| **GPU**            | 24GB (sufficient for 1B model)                     |
| **Max Workers**    | 1 (for testing)                                    |
| **Idle Timeout**   | 5 seconds (scale to zero quickly for cost savings) |

> [!NOTE]
>
> **Note**
>
> <h1>Why a Merged Model?</h1>
> We're deploying `Llama-3.2-1B-Summarizer-merged` — a model where the LoRA adapters have been merged into the base weights. This is the simplest approach with the pre-built vLLM template.
>
> If you want to serve LoRA adapters separately (for multi-adapter switching or smaller storage), you'll need to build a custom Docker image with the `--enable-lora` and `--lora-modules` flags. We covered this approach in the Modal lesson.
>
> For most use cases, deploying the merged model is simpler and performs identically.

<h2>Step 3: Set Environment Variables</h2>

If your model is gated (requires Hugging Face authentication), add:

| Variable                 | Value         |
| ------------------------ | ------------- |
| `HUGGING_FACE_HUB_TOKEN` | Your HF token |

For our merged model, this isn't required since it's public.

<h2>Step 4: Deploy</h2>

Click **Deploy**. Runpod will:

1. Provision a GPU worker
2. Pull the vLLM container
3. Download your model from Hugging Face
4. Start the inference server

First deployment takes a few minutes while the model downloads. Subsequent cold starts are faster since the model is cached.

---

# Testing Your Endpoint

Once deployed, you'll see your endpoint in the dashboard with:

- **Endpoint ID**: A unique identifier (e.g., `h4bzvcgvmu4xs8`)
- **Status**: Ready, Idle, or Scaling

<h2>Get Your API Key</h2>

1. Go to **Settings** → **API Keys**
2. Create a new API key or copy an existing one
3. Save it somewhere safe — you'll need it for authentication

<h2>Test with curl</h2>

The vLLM template exposes an OpenAI-compatible API. Test it with curl:

```bash
curl https://api.runpod.ai/v2/YOUR_ENDPOINT_ID/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "moo3030/Llama-3.2-1B-Summarizer-merged",
    "messages": [
      {"role": "user", "content": "Hello, how are you?"}
    ],
    "max_tokens": 100
  }'
```

Replace `YOUR_ENDPOINT_ID` and `YOUR_API_KEY` with your actual values.

<h2>List Available Models</h2>

```bash
curl https://api.runpod.ai/v2/YOUR_ENDPOINT_ID/openai/v1/models \
  -H "Authorization: Bearer YOUR_API_KEY"
```

---

# Using the Python Client

We've provided a Python client that makes testing easier. It uses the OpenAI SDK under the hood.

<h2>Setup</h2>

1. Create a `.env` file in the `code/runpod` directory:

```bash
RUNPOD_API_KEY=your-api-key-here
RUNPOD_ENDPOINT_ID=your-endpoint-id-here
```

2. Install dependencies:

```bash
pip install openai python-dotenv transformers
```

<h2>Usage</h2>

**List models:**

```bash
python client_openai.py --list-models
```

**Chat with the model:**

```bash
python client_openai.py --prompt "What is machine learning?"
```

**Streaming response:**

```bash
python client_openai.py --stream --prompt "Write a short poem about coding"
```

**Apply chat template locally:**

If the server doesn't apply the chat template correctly, you can apply it locally:

```bash
python client_openai.py --apply-chat-template --prompt "Summarize: The quick brown fox..."
```

<h2>Example: Summarization</h2>

Test the summarizer with a dialogue:

```bash
python client_openai.py --apply-chat-template --stream --prompt "Summarize the following dialogue:
Victoria: God I'm really broke, I spent way too much this month
Victoria: At least we get paid soon..
Magda: Yeah, don't remind me, I know the feeling
Magda: I just paid my car insurance, I feel robbed
Victoria: Thankfully mine is paid for the rest of the year"
```

---

# Cold Starts and Scaling

Here's what happens when a request hits your endpoint: If a worker is already warm and waiting, it handles the request immediately — fast response, happy user. But if no workers are running? Runpod spins one up from scratch. That's a cold start, and for LLMs, it's not instant.

<h2>The Cold Start Tax</h2>

The first time you deploy, expect a 2-5 minute wait. Runpod needs to pull the container, download your model from Hugging Face, and load it into GPU memory. That's a one-time cost — after that, your model is cached on Runpod's network storage.

Subsequent cold starts are faster: 30-60 seconds. Still not great for user experience, but manageable.

<h2>The Idle Timeout Tradeoff</h2>

This is where you make a choice. The **Idle Timeout** setting determines how long a worker stays alive after its last request.

Set it to **5 seconds** and your worker shuts down almost immediately when traffic stops. Great for your wallet during testing — you're not paying for idle GPUs. But every new request after a gap triggers a cold start.

Set it to **5 minutes** and your worker hangs around, ready for the next request. Fewer cold starts, better user experience, but you're paying for that idle time.

For development, keep it short. For production with real users, find the balance that matches your traffic patterns. Steady traffic? Longer timeout. Sporadic requests? Shorter timeout and accept the occasional cold start.

---

# Cost Optimization

Serverless billing is beautifully simple: you pay per second of GPU time. When your worker is processing a request, the meter runs. When it's idle (within the timeout window), the meter runs. When no workers exist? The meter stops.

This is the magic of serverless — during a traffic lull at 3am, you're paying nothing. Try getting that deal with a dedicated instance.

<h2>Keeping Costs Down</h2>

The biggest mistake? Over-provisioning. A 1B parameter model doesn't need 48GB of VRAM. A 24GB GPU handles it comfortably and costs half as much.

During development, be aggressive with that idle timeout. Set it to 5 seconds. Yes, you'll wait for cold starts, but you're experimenting — that's fine. Save the longer timeouts for when real users are involved.

And check the dashboard occasionally. Runpod shows you exactly where your credits are going. If something looks off, you'll catch it before it becomes expensive.

---

<h1> 🎥 Deploy a Fine-Tuned LLM on RunPod Serverless </h1>

In this lesson, you’ll learn how to deploy a Hugging Face LLM to a RunPod Serverless endpoint using the vLLM inference engine, configure cost-efficient scaling, and query it through an OpenAI-compatible API using Python.

[![Watch on YouTube: Title](https://img.youtube.com/vi/1Fn94BMzXNk/hqdefault.jpg)](https://www.youtube.com/watch?v=1Fn94BMzXNk)

---

# Key Takeaways

Runpod Serverless is the fastest path from "I have a model" to "I have an API." Select vLLM from the template menu, paste your model name, click deploy. Five minutes later, you're serving inference requests through an OpenAI-compatible endpoint.

The tradeoff is flexibility. You're working within the template's constraints — no custom preprocessing, no multi-model routing, no complex application logic. For that, use Modal or build a custom Runpod handler.

But for straightforward inference? For demos, testing, or simple production endpoints? Runpod gets you there with zero code and minimal configuration. Sometimes the fastest solution is the right one.

---

# What's Next

You've now deployed LLMs on two serverless platforms — Modal for custom deployments and Runpod for quick template-based deployments. Both charge per-second and scale automatically. Both abstract away the infrastructure headaches.

But what if you're in an enterprise environment? What if you need IAM policies, VPC isolation, and compliance certifications?

In Lesson 3, we'll move to AWS SageMaker — enterprise ML infrastructure with all the security and governance features that large organizations require. Same vLLM under the hood, very different deployment experience.

Time to go enterprise.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Modal](./02-modal-deploy-llms-with-serverless-functions.md)

➡️ [**Next** - SageMaker](./04-sagemaker-llm-inference-deploy-vllm-endpoints-on-aws.md)

## Resources

- [Unit 9 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week9)

---

[⬅️ Previous: Modal: Deploy LLMs With Serverless Functions](./02-modal-deploy-llms-with-serverless-functions.md) · [📚 Contents](../README.md) · [Next: SageMaker LLM Inference: Deploy vLLM Endpoints on AWS ➡️](./04-sagemaker-llm-inference-deploy-vllm-endpoints-on-aws.md)
