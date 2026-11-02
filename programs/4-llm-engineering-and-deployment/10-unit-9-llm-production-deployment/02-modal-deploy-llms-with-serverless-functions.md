<!-- Generated from Ready Tensor lesson zRmy8xUi. Edit the converter, not this file. -->

# Modal: Deploy LLMs With Serverless Functions

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 9 - LLM Production Deployment](./README.md) · Lesson 2 of 6  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![modal-hero.png](./images/02-modal-hero.png)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Unit Overview](./01-unit-9-overview-llm-production-deployment.md)

## ➡️ [**Next** - Runpod Serverless](./03-runpod-serverless-deploy-vllm-endpoints-without-code.md)

> [!NOTE]
>
> **Lesson 1: Modal — Serverless GPU Functions**
>
> You know how to serve LLMs efficiently with vLLM and SGLang. You've quantized models for faster inference. But where do you actually run these things in production?<br><br>
>
> Modal is a serverless platform that gives you GPU compute without the infrastructure headaches. No Kubernetes. No EC2 instances. No Docker registries. Just Python code that runs on GPUs in the cloud.<br><br>
>
> By the end of this lesson, you'll deploy a vLLM-powered inference endpoint on Modal — with autoscaling, persistent model storage, and pay-per-second billing.

---

# What Is Modal?

Modal is a serverless compute platform designed for ML workloads. Founded in 2021, it lets you run Python functions on cloud GPUs without managing infrastructure. You write code, Modal handles the rest — containers, scaling, networking, all of it.

Think of it as AWS Lambda, but with GPU support and developer experience that doesn't make you want to quit tech.

<h2>Why Modal for LLM Deployment</h2>

Deploying LLMs traditionally means:

- Provisioning GPU instances (and waiting for availability)
- Installing CUDA, drivers, dependencies
- Building and pushing Docker images
- Configuring load balancers and health checks
- Managing scaling policies
- Paying for idle time

Modal eliminates most of this. Here's why it's become popular for LLM serving:

**No infrastructure management**: You never SSH into a machine. You never write Dockerfiles. You never configure VPCs. Modal abstracts all of it.

**Pay-per-second GPU billing**: You pay only when your code runs. No paying for idle GPUs waiting for traffic. For bursty workloads, this can cut costs dramatically.

**Fast iteration**: Change your code, run a command, it's deployed. No 20-minute CI/CD pipelines. No waiting for containers to build.

**Python-native**: Everything is defined in Python. Your deployment configuration lives with your code. No YAML manifests, no Terraform, no CloudFormation.

**GPU availability**: Modal manages GPU capacity across multiple cloud providers. You request an A100, you get an A100. They handle the procurement.

---

# How Modal Works

Understanding Modal's execution model helps you deploy efficiently.

<h2>Functions and Apps</h2>

Modal's core abstraction is the **function**. You decorate a Python function with `@app.function()`, and Modal runs it in the cloud:

```python
import modal

app = modal.App("hello-gpu")

@app.function(gpu="A10G")
def generate():
    # This runs on a cloud GPU
    return "Hello from A10G!"
```

Functions are grouped into **Apps**. An app is a deployable unit — one or more functions that share configuration and resources.

<h2>Containers and Images</h2>

Every Modal function runs in a container. You define the container image using Modal's Python API:

```python
image = (
    modal.Image.debian_slim(python_version="3.11")
    .pip_install("vllm", "torch")
)

@app.function(gpu="A10G", image=image)
def generate():
    ...
```

Modal builds and caches these images. First run takes longer (building the image), subsequent runs are fast (image is cached).

<h2>Cold Starts and Warm Pools</h2>

When a request arrives and no container is running, Modal spins one up. This is a **cold start**. For LLMs, cold starts hurt because you need to:

1. Start the container
2. Load the model into GPU memory
3. Warm up CUDA kernels

This can take 30-60 seconds for large models. Modal provides several mechanisms to minimize cold starts — we'll cover these in detail.

<h2>Scaling</h2>

Modal automatically scales your functions:

- **Scale to zero**: No traffic? No containers running. No cost.
- **Scale up**: Traffic spike? Modal launches more containers.
- **Scale down**: Traffic drops? Containers terminate after idle timeout.

You control the bounds: minimum containers, maximum containers, and how aggressively to scale.

---

# Key Features for LLM Serving

<h2>GPU Selection</h2>

Modal supports various GPU types:

| GPU         | VRAM | Best For                          |
| ----------- | ---- | --------------------------------- |
| `T4`        | 16GB | Small models, testing, low cost   |
| `L4`        | 24GB | Inference, good price/performance |
| `A10G`      | 24GB | Inference, widely available       |
| `A100-40GB` | 40GB | Large models, high throughput     |
| `A100-80GB` | 80GB | 70B+ models, large batches        |
| `H100`      | 80GB | Maximum performance               |

Choose based on your model size and performance requirements. For a 7B model, A10G or L4 is plenty. For 70B, you need A100-80GB or H100.

<h2>Persistent Volumes</h2>

Downloading a 14GB model on every cold start is wasteful. Modal's **Volumes** let you persist data across function invocations:

```python
volume = modal.Volume.from_name("model-cache", create_if_missing=True)

@app.function(
    gpu="A10G",
    volumes={"/models": volume}
)
def generate():
    # Model is cached in /models
    # First run downloads, subsequent runs load from cache
    ...
```

Volumes are fast network-attached storage. Model downloads happen once, then persist across cold starts and deployments.

<h2>Secrets Management</h2>

Need Hugging Face tokens for gated models? Modal handles secrets securely:

```python
@app.function(
    gpu="A10G",
    secrets=[modal.Secret.from_name("huggingface")]
)
def generate():
    # HF_TOKEN is available as environment variable
    ...
```

Store secrets in Modal's dashboard, reference them in code. They're injected at runtime, never stored in your repository.

<h2>Web Endpoints</h2>

Turn any function into an HTTP endpoint:

```python
@app.function(gpu="A10G")
@modal.web_endpoint(method="POST")
def generate(request: dict):
    prompt = request["prompt"]
    # Generate response
    return {"response": output}
```

Modal provisions a URL, handles HTTPS, and routes requests to your function. For more control, you can run a full ASGI server.

<h2>Concurrency and Container Lifecycle</h2>

Two parameters are critical for LLM serving:

```python
@app.cls(
    gpu="L4",
    container_idle_timeout=300,   # Keep container warm for 5 minutes
    allow_concurrent_inputs=100,  # Accept 100 concurrent requests per container
)
class Model:
    ...
```

**`container_idle_timeout=300`**: After the last request completes, the container stays alive for 300 seconds (5 minutes) waiting for new requests. This prevents cold starts for users who arrive within that window. Set it higher for steadier traffic, lower for cost optimization.

**`allow_concurrent_inputs=100`**: This tells Modal to route up to 100 concurrent requests to the same container. This is crucial for vLLM — without it, Modal would launch a new container for every concurrent request, wasting GPU resources and defeating vLLM's continuous batching.

Why does this matter? vLLM's `AsyncLLMEngine` batches concurrent requests together on the GPU. If Modal launches separate containers for each request, you lose this efficiency. By setting `allow_concurrent_inputs=100`, you let vLLM batch requests internally, maximizing GPU utilization.

---

# Deploying vLLM on Modal

Let's build a production-ready vLLM deployment step by step.

<h2>The Complete Application</h2>

Here's a production vLLM deployment on Modal with async support for continuous batching:

```python
import uuid
import modal

MODEL_ID = "meta-llama/Llama-3.2-1B-Instruct"

app = modal.App("vllm-inference")

image = modal.Image.debian_slim(python_version="3.11").pip_install(
    "vllm==0.6.6", "transformers"
)

volume = modal.Volume.from_name("llm-models", create_if_missing=True)

@app.cls(
    gpu="L4",
    image=image,
    volumes={"/models": volume},
    secrets=[modal.Secret.from_name("huggingface-secret")],
    container_idle_timeout=300,
    allow_concurrent_inputs=100,
)
class Model:
    @modal.enter()
    def load(self):
        from vllm.engine.arg_utils import AsyncEngineArgs
        from vllm.engine.async_llm_engine import AsyncLLMEngine
        from transformers import AutoTokenizer

        engine_args = AsyncEngineArgs(
            model=MODEL_ID,
            download_dir="/models",
            gpu_memory_utilization=0.9,
        )
        self.engine = AsyncLLMEngine.from_engine_args(engine_args)
        self.tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
        volume.commit()

    async def _generate(
        self,
        messages: list[dict],
        max_tokens: int = 256,
        temperature: float = 0.7,
    ) -> str:
        from vllm import SamplingParams

        prompt = self.tokenizer.apply_chat_template(
            messages, tokenize=False, add_generation_prompt=True
        )

        request_id = str(uuid.uuid4())
        params = SamplingParams(max_tokens=max_tokens, temperature=temperature)

        results = self.engine.generate(prompt, params, request_id)
        async for result in results:
            final = result
        return final.outputs[0].text

    @modal.web_endpoint(method="POST")
    async def api(self, request: dict) -> dict:
        if "prompt" not in request:
            return {"error": "prompt is required"}

        output = await self._generate(
            [{"role": "user", "content": request["prompt"]}],
            request.get("max_tokens", 256),
            request.get("temperature", 0.7),
        )
        return {"response": output}
```

<h2>Key Design Decisions</h2>

**Using `@app.cls` instead of `@app.function`**: Classes let you separate model loading (expensive, runs once) from inference (fast, runs per-request). The `@modal.enter()` method runs when the container starts, perfect for loading models.

**Using `AsyncLLMEngine` instead of `LLM`**: The async engine enables true continuous batching for concurrent requests. When multiple HTTP requests arrive simultaneously, they get batched together on the GPU — this is what makes vLLM efficient. The synchronous `LLM` class processes one request at a time.

**`allow_concurrent_inputs=100`**: This tells Modal to route up to 100 concurrent requests to the same container. Combined with `AsyncLLMEngine`, this enables vLLM's continuous batching to work across HTTP requests. Without this, Modal would spawn separate containers for concurrent requests, defeating the purpose.

**`container_idle_timeout=300`**: Keep containers warm for 5 minutes after the last request. Balances cost (idle containers cost money) against latency (cold starts are slow). For LLMs, the cold start penalty is high enough that keeping containers warm usually makes sense.

**Applying the chat template**: We use `tokenizer.apply_chat_template()` to format messages correctly for instruction-tuned models. This ensures the prompt follows the model's expected format.

**Volume for model caching**: First deployment downloads the model and saves it to the volume. Subsequent cold starts load from cache — much faster.

<h2>Deploying</h2>

Deploy with one command:

```bash
modal deploy app.py
```

Modal builds the image, uploads your code, and provisions the endpoint. You'll get a URL like:

```
https://your-workspace--vllm-inference-model-api.modal.run
```

<h2>Testing the Endpoint</h2>

```bash
curl -X POST https://your-workspace--vllm-inference-model-api.modal.run \
    -H "Content-Type: application/json" \
    -d '{"prompt": "Explain quantum computing in simple terms:", "max_tokens": 200}'
```

> [!NOTE]
>
> **Redeploying After Code Changes**
>
> If your code changes aren't reflected after redeploying, stop the existing app first to ensure a fresh deployment:
>
> ```bash
> modal app stop vllm-inference
> modal deploy app.py
> ```
>
> This terminates all running containers and forces Modal to use your updated code on the next request.

---

# Cold Start Optimization

Cold starts are the main latency challenge with serverless LLMs. Here's how to minimize them.

<h2>The Cold Start Breakdown</h2>

A typical cold start includes:

| Phase           | Time       | What's Happening                           |
| --------------- | ---------- | ------------------------------------------ |
| Container start | 2-5s       | Modal provisions container                 |
| Image pull      | 0-30s      | Pull image layers (cached after first run) |
| Model load      | 20-60s     | Load weights into GPU memory               |
| CUDA warmup     | 2-5s       | Compile kernels, allocate memory           |
| **Total**       | **30-90s** | First request latency                      |

<h2>Optimization Strategies</h2>

**1. Use Volumes for Model Caching**

Without volumes, every cold start downloads the model from Hugging Face. With volumes, it loads from fast network storage:

```python
volume = modal.Volume.from_name("llm-models", create_if_missing=True)

@app.cls(volumes={"/models": volume})
class Model:
    @modal.enter()
    def load_model(self):
        self.llm = LLM(
            model=MODEL_ID,
            download_dir="/models",  # Load from volume
        )
        volume.commit()  # Save any new files
```

This cuts cold starts by 30-60 seconds for large models.

**2. Keep Containers Warm**

Set `container_idle_timeout` to keep containers running between requests:

```python
@app.cls(
    container_idle_timeout=300,  # 5 minutes
)
```

Trade-off: You pay for idle time, but subsequent requests are fast.

**3. Minimum Containers**

For production workloads, keep minimum containers warm:

```python
@app.cls(
    min_containers=1,  # Always keep one container warm
)
```

You pay for one container 24/7, but you eliminate cold starts for initial requests.

**4. Prewarming with Scheduled Functions**

Run a periodic function to keep containers warm:

```python
@app.function(schedule=modal.Cron("*/5 * * * *"))  # Every 5 minutes
def keep_warm():
    Model().generate.remote("warmup")
```

<h2>Measuring Cold Starts</h2>

Modal's dashboard shows container lifecycle events. You can also log timestamps:

```python
import time

@modal.enter()
def load_model(self):
    start = time.time()
    self.llm = LLM(model=MODEL_ID, download_dir="/models")
    print(f"Model loaded in {time.time() - start:.1f}s")
```

---

# Autoscaling Configuration

Modal's autoscaling is automatic, but you can tune it.

<h2>Key Parameters</h2>

```python
@app.cls(
    # Container limits
    min_containers=0,           # Scale to zero when idle
    max_containers=10,          # Maximum concurrent containers
    
    # Request handling
    allow_concurrent_inputs=100, # Requests per container
    container_idle_timeout=300,  # Seconds before idle container terminates
    
    # Timeouts
    timeout=600,                # Max request duration
)
```

<h2>Scaling Behavior</h2>

Modal scales based on pending requests:

1. Request arrives
2. If a container has capacity (`allow_concurrent_inputs` not reached), route to it
3. If all containers are full and under `max_containers`, launch new container
4. If at `max_containers`, queue the request

<h2>Tuning for LLMs</h2>

For vLLM with continuous batching:

- **High `allow_concurrent_inputs`**: vLLM's `AsyncLLMEngine` batches concurrent requests efficiently. Let it handle many requests per container (100-200 is typical).
- **Lower `max_containers`**: Fewer containers, each handling more requests, means better GPU utilization and more efficient batching.
- **Longer `container_idle_timeout`**: LLM containers are expensive to start. A 5-10 minute timeout keeps them warm between request bursts.

Example production config:

```python
@app.cls(
    gpu="L4",
    min_containers=1,           # Always warm
    max_containers=5,           # Scale for peak load
    allow_concurrent_inputs=100, # vLLM handles batching
    container_idle_timeout=300,  # 5 minutes
)
```

**Why these values matter together**: If you set `allow_concurrent_inputs=1` (the default), Modal would launch a new container for every concurrent request. With 10 simultaneous users, you'd have 10 containers — each with a cold model load. With `allow_concurrent_inputs=100`, those 10 users share one container, and vLLM batches their requests for efficient GPU use.

---

# Cost Optimization

Modal's pay-per-second billing is powerful, but you need to understand the cost model.

<h2>Understanding Modal Pricing</h2>

You pay for:

- **GPU time**: Per-second while your function runs
- **CPU/memory**: Typically included with GPU
- **Storage**: Volumes billed per GB-month

You don't pay for:

- Idle time (when containers are terminated)
- Failed builds
- Networking

<h2>GPU Pricing</h2>

Modal charges per-second for GPU usage. Pricing varies by GPU type — smaller GPUs like T4 and L4 are cheaper, while A100s and H100s cost more but offer higher performance.

For current pricing, see [Modal's Pricing Page](https://modal.com/pricing).

<h2>Cost Optimization Strategies</h2>

**1. Right-size your GPU**

Don't use an A100 for a 3B model. An A10G or L4 is cheaper and likely sufficient.

**2. Scale to zero for dev/staging**

Use `min_containers=0` for non-production environments. You only pay when testing.

**3. Use quantized models**

Quantized models (AWQ, GPTQ) need less VRAM. A 70B model that requires A100-80GB in FP16 might fit on A100-40GB when quantized — cutting GPU cost by 30%+.

**4. Optimize `container_idle_timeout`**

Too short: More cold starts, worse latency.\
Too long: Paying for idle containers.

Analyze your traffic patterns. Bursty traffic with gaps? Shorter timeout. Steady traffic? Longer timeout or `min_containers=1`.

**5. Batch requests when possible**

If your use case allows, batch multiple prompts into single requests. vLLM handles batches efficiently, and you pay for fewer total seconds.

<h2>Cost Estimation</h2>

To estimate costs for your deployment:

1. Check [Modal's Pricing Page](https://modal.com/pricing) for current GPU rates
2. Multiply by expected usage hours
3. Add baseline cost if using `min_containers=1` (container runs 24/7)

Modal typically costs slightly more per-hour than raw EC2/GCP instances, but you're paying for the managed platform — no infrastructure to maintain, automatic scaling, and pay-per-second billing that can save money on bursty workloads.

---

<h1> 🎥 Deploy Fine-Tuned LLMs on Modal with vLLM </h1>

In this lesson, you’ll learn how to deploy a fine-tuned large language model using Modal and vLLM, expose scalable inference endpoints, and efficiently serve both base and LoRA-adapted models in production.

- Optimizing cold starts and scaling behavior

[![Watch on YouTube: Title](https://img.youtube.com/vi/ABF5WRPeaEE/hqdefault.jpg)](https://www.youtube.com/watch?v=ABF5WRPeaEE)

---

# Key Takeaways

**Modal is the fastest path to production.** No Docker, no Kubernetes, no infrastructure management. Python code to GPU endpoint in minutes.

**Pay-per-second is powerful but requires thought.** You can optimize costs dramatically — or waste money on idle containers. Understand your traffic patterns.

**Cold starts are the main challenge.** Use volumes, warm containers, and minimum replicas to minimize user-facing latency.

**vLLM + Modal is a great combination.** vLLM handles efficient inference, Modal handles everything else. Together, you get production-quality serving with minimal ops burden.

**Start here for new projects.** Modal's developer experience is unmatched. Once you outgrow it (very high traffic, compliance requirements, cost optimization at scale), you can migrate to more complex platforms.

---

# What's Next

You've deployed an LLM on Modal with serverless scaling. But Modal isn't the only serverless GPU platform.

In Lesson 2, we'll explore Runpod Serverless — another pay-per-second GPU platform with different tradeoffs. You'll see how to build custom Docker handlers, configure worker scaling, and optimize for cost-sensitive workloads.

Time to expand your deployment options.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Unit Overview](./01-unit-9-overview-llm-production-deployment.md)

➡️ [**Next** - Runpod Serverless](./03-runpod-serverless-deploy-vllm-endpoints-without-code.md)

## Resources

- [Unit 9 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week9)

---

[⬅️ Previous: Unit 9 Overview: LLM Production Deployment](./01-unit-9-overview-llm-production-deployment.md) · [📚 Contents](../README.md) · [Next: Runpod Serverless: Deploy vLLM Endpoints Without Code ➡️](./03-runpod-serverless-deploy-vllm-endpoints-without-code.md)
