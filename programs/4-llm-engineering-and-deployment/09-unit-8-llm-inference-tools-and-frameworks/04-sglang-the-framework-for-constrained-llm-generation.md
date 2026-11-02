<!-- Generated from Ready Tensor lesson 9106PIkJ. Edit the converter, not this file. -->

# SGLang: The Framework for Constrained LLM Generation

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 8 - LLM Inference Tools & Frameworks](./README.md) · Lesson 4 of 5  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![sglang-hero.png](./images/04-sglang-hero.png)

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - vLLM](./03-vllm-for-optimized-inference.md)

➡️ [**Next** - GGUF & llama.cpp](./05-gguf-and-llama-cpp-run-llms-locally-without-a-gpu.md)

---

> [!NOTE]
>
> **Lesson 3: SGLang**
>
> You've seen vLLM — a solid, general-purpose inference server. Now let's look at something different.<br><br>
>
> SGLang isn't just another serving framework. It's a **co-designed language and runtime** built specifically for complex LLM applications. If you're building agents, multi-turn pipelines, or anything that generates structured output, SGLang might be exactly what you need.<br><br>
>
> By the end of this lesson, you'll understand when SGLang's unique features justify choosing it over vLLM — and when they don't.

---

# What Is SGLang?

SGLang (Structured Generation Language) started as a research project at UC Berkeley in 2024 — the same lab that created vLLM. But where vLLM focused on raw serving efficiency, SGLang focused on a different question: **what if we designed the programming model and the runtime together?**

The insight: modern LLM applications aren't just "send prompt, get response." They involve branching logic, structured outputs, shared context across requests, and complex multi-step workflows. Traditional inference servers treat these as afterthoughts. SGLang makes them first-class citizens.

<h2>The Key Idea: Co-Design</h2>

Most inference frameworks separate concerns:

- **Frontend**: Your application code (Python, JavaScript, etc.)
- **Backend**: The inference server (vLLM, etc.)

You write code, it makes HTTP calls, the server runs inference. Simple, but limited. The server doesn't understand your application's structure, so it can't optimize across requests.

SGLang takes a different approach. It provides:

1. **A frontend DSL** (Domain-Specific Language) embedded in Python for expressing complex generation patterns
2. **A runtime** that understands these patterns and optimizes execution

When you write SGLang code, the runtime sees the full picture — which requests share context, where you need structured output, how branches relate. It uses this information to optimize in ways traditional servers can't.

---

# What Makes SGLang Different

Let's be concrete about what SGLang does that vLLM doesn't.

<h2>RadixAttention: Smarter KV Cache Reuse</h2>

Remember prefix caching from the vLLM lesson? If multiple requests share the same prompt prefix, you can reuse the KV cache for that prefix instead of recomputing it.

vLLM supports this, but it's manual — you need to structure your requests to take advantage of it. SGLang's **RadixAttention** makes it automatic and more powerful.

RadixAttention uses a **radix tree** (also called a prefix tree) to organize all KV cache entries by their token sequences. When a new request arrives, SGLang automatically finds the longest matching prefix in the tree and reuses that cache.

**Why this matters**:

- **Automatic**: No special configuration needed. SGLang finds shared prefixes across all requests automatically.
- **Partial matching**: Even if requests don't share the exact same prefix, SGLang reuses whatever overlaps.
- **Multi-turn conversations**: Each turn automatically reuses cache from previous turns.
- **Agentic workloads**: Tool calls, chain-of-thought, tree-of-thought — all benefit from shared prefixes.

In benchmarks, RadixAttention can deliver **3-5x speedup** for workloads with shared prefixes compared to serving without prefix caching.

<h2>Native Structured Generation</h2>

Need JSON output that matches a schema? A response that follows a regex pattern? SGLang handles this natively and fast.

vLLM supports constrained decoding through external libraries (like Outlines). SGLang builds it directly into the runtime with heavy optimization.

<h2>The Frontend Language</h2>

Here's where SGLang gets interesting. Instead of just making API calls, you write programs that describe your generation logic:

```python
import sglang as sgl

@sgl.function
def analyze_sentiment(s, text):
    s += sgl.system("You are a sentiment analyzer.")
    s += sgl.user(f"Analyze: {text}")
    s += sgl.assistant(sgl.gen("analysis", max_tokens=100))
    s += sgl.user("What is the overall sentiment?")
    s += sgl.assistant(sgl.select("sentiment", ["positive", "negative", "neutral"]))
    return s

# Run it
state = analyze_sentiment.run(text="I love this product!")
print(state["analysis"])   # The model's analysis
print(state["sentiment"])  # "positive"
```

This isn't just syntactic sugar. The runtime sees the entire program structure and optimizes:

- Parallel branches execute concurrently
- Shared prefixes are automatically cached
- Constraints are compiled once and reused

<h2>Zero-Overhead Scheduling</h2>

SGLang's scheduler is designed to minimize CPU overhead:

- **Prefill/decode disaggregation**: Separates long context ingestion (prefill) from token generation (decode) so short interactive requests aren't delayed behind long inputs
- **Chunked prefill**: Slices large inputs into controllable segments, giving fine-grained control to interleave work and maintain predictable latency
- **Continuous batching**: Dynamically aggregates compatible work across concurrent requests without costly CPU coordination

This architecture keeps GPUs saturated while controlling tail latency — critical for production serving.

<h2>Multi-LoRA Batching</h2>

SGLang can serve multiple LoRA adapters on a single base model simultaneously. Different requests can use different fine-tunes without recompiling or swapping weights.

This is ideal for:

- Multi-tenant serving (each customer's fine-tune)
- A/B testing different adapters
- Rapid iteration during fine-tuning

<h2>Multi-Modal Support</h2>

SGLang supports vision-language models (LLaVA, Qwen-VL, etc.) with the same optimization benefits. Image inputs get cached and reused just like text prefixes.

---

# Hardware Support

A major SGLang differentiator: **it runs on more than just NVIDIA GPUs**.

| Hardware              | Support Level                              |
| --------------------- | ------------------------------------------ |
| **NVIDIA**            | Full (H100, A100, A40, RTX series, V100)   |
| **AMD**               | Full (MI300, MI355 via ROCm)               |
| **Intel CPU**         | Supported (useful for edge/low-throughput) |
| **Google TPU**        | Experimental                               |
| **Huawei Ascend NPU** | Supported                                  |

A single codebase and API surface works across all platforms. Migrating from NVIDIA to AMD, or from datacenter to edge, requires minimal code changes.

This matters for:

- Organizations with mixed hardware fleets
- Cost optimization across vendors
- Regional compliance (Ascend for China deployments)

---

# SGLang vs vLLM

Let's be direct about when to use each.

| Aspect                   | SGLang                                     | vLLM                    |
| ------------------------ | ------------------------------------------ | ----------------------- |
| **Best for**             | Agents, structured output, shared prefixes | General-purpose serving |
| **Prefix caching**       | Automatic (RadixAttention)                 | Manual configuration    |
| **Structured output**    | Native, highly optimized                   | Via Outlines (slower)   |
| **Speculative decoding** | ✅ Built-in                                 | ✅ Available             |
| **Frontend DSL**         | Yes (Python-embedded)                      | No                      |
| **Setup**                | pip install                                | pip install             |
| **Hardware**             | NVIDIA/AMD/CPU/TPU/NPU                     | NVIDIA/AMD              |
| **Quantization**         | FP8, FP4, AWQ, GPTQ                        | AWQ, GPTQ, FP8          |
| **Multi-LoRA**           | ✅                                          | ✅                       |
| **Maturity**             | Newer (2024)                               | Established (2023)      |

---

# Getting Started

<h2>Installation</h2>

SGLang installs via pip:

```bash
pip install "sglang[all]"
```

This installs both the runtime and the frontend language. Requires CUDA-capable GPU.

<h2>Running the Server</h2>

Start SGLang as an OpenAI-compatible server:

```bash
python -m sglang.launch_server \
    --model-path meta-llama/Llama-3.2-1B-Instruct \
    --port 30000
```

That's it. You now have an OpenAI-compatible API at `http://localhost:30000`.

<h2>Running with LoRA Adapters</h2>

To serve LoRA adapters alongside the base model:

```bash
python -m sglang.launch_server \
    --model-path meta-llama/Llama-3.2-1B-Instruct \
    --port 30000 \
    --lora-paths summarizer=your-username/your-lora-adapter \
    --max-loras-per-batch 2
```

Key options:

- `--lora-paths name=path` — Register adapters with a name
- `--max-loras-per-batch` — How many adapters can run concurrently (minimum 2: one for base, one for adapter)

<h2>Key Server Options</h2>

| Option                   | Description                               |
| ------------------------ | ----------------------------------------- |
| `--model-path`           | Hugging Face model ID or local path       |
| `--port`                 | Server port (default 30000)               |
| `--tp`                   | Tensor parallelism (number of GPUs)       |
| `--mem-fraction-static`  | GPU memory fraction for KV cache          |
| `--quantization`         | Quantization method (awq, gptq, fp8, fp4) |
| `--chunked-prefill-size` | Chunk size for prefill (controls latency) |
| `--disable-radix-cache`  | Disable RadixAttention (for debugging)    |
| `--lora-paths`           | LoRA adapters in `name=path` format       |
| `--max-loras-per-batch`  | Max concurrent adapters per batch         |

<h2>Using the OpenAI API</h2>

Once the server is running, use it like any OpenAI-compatible endpoint:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:30000/v1",
    api_key="not-needed"
)

response = client.chat.completions.create(
    model="meta-llama/Llama-3.2-1B-Instruct",
    messages=[{"role": "user", "content": "Hello!"}],
    max_tokens=100
)
print(response.choices[0].message.content)
```

You get RadixAttention benefits automatically — no code changes needed.

<h2>Using LoRA Adapters with Native API</h2>

For reliable LoRA adapter switching, use the native `/generate` endpoint with `lora_path`:

```python
import requests
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-1B-Instruct")

messages = [
    {"role": "system", "content": "Summarize conversations concisely."},
    {"role": "user", "content": "Alice: Hi! Bob: Hello!"}
]

# Apply chat template
prompt = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)

# Base model (no lora_path)
base_response = requests.post(
    "http://localhost:30000/generate",
    json={
        "text": [prompt],
        "sampling_params": {"max_new_tokens": 100, "temperature": 0.01},
    }
)

# With LoRA adapter
lora_response = requests.post(
    "http://localhost:30000/generate",
    json={
        "text": [prompt],
        "sampling_params": {"max_new_tokens": 100, "temperature": 0.01},
        "lora_path": ["summarizer"],  # Adapter name from --lora-paths
    }
)

print("Base:", base_response.json()[0]["text"])
print("LoRA:", lora_response.json()[0]["text"])
```

> [!NOTE]
>
> **Note on LoRA with OpenAI API**
>
> While you can specify adapter names via `model="adapter_name"` in the OpenAI-compatible API, the native `/generate` endpoint with explicit `lora_path` is more reliable for LoRA switching.

---

# Structured Output with SGLang

This is where SGLang really shines. Let's look at the different ways to get structured output.

<h2>JSON Mode</h2>

Force the model to output valid JSON matching a schema:

```python
from pydantic import BaseModel

class Person(BaseModel):
    name: str
    age: int
    city: str

response = client.chat.completions.create(
    model="meta-llama/Llama-3.2-1B-Instruct",
    messages=[{"role": "user", "content": "Generate a random person"}],
    response_format={
        "type": "json_schema",
        "json_schema": {"schema": Person.model_json_schema()}
    }
)
# Guaranteed valid JSON matching the schema
```

<h2>Regex Constraints</h2>

Constrain output to match a regex pattern:

```python
response = client.chat.completions.create(
    model="meta-llama/Llama-3.2-1B-Instruct",
    messages=[{"role": "user", "content": "Generate a US phone number"}],
    extra_body={"regex": r"\(\d{3}\) \d{3}-\d{4}"}
)
# Output: "(555) 123-4567"
```

<h2>Choice Selection</h2>

Force the model to choose from specific options:

```python
response = client.chat.completions.create(
    model="meta-llama/Llama-3.2-1B-Instruct",
    messages=[{"role": "user", "content": "Is the sky blue? Answer yes or no."}],
    extra_body={"choices": ["yes", "no"]}
)
# Output: "yes" (guaranteed to be exactly one of the choices)
```

---

# Using the SGLang Frontend

The OpenAI API is convenient, but the SGLang frontend language unlocks more power.

<h2>Basic Program</h2>

```python
import sglang as sgl

# Connect to running server
sgl.set_default_backend(sgl.RuntimeEndpoint("http://localhost:30000"))

@sgl.function
def chat(s, question):
    s += sgl.system("You are a helpful assistant.")
    s += sgl.user(question)
    s += sgl.assistant(sgl.gen("response", max_tokens=200))
    return s

# Run
state = chat.run(question="What is the capital of France?")
print(state["response"])

# Run with LoRA adapter
state = chat.run(question="What is the capital of France?", lora_path="summarizer")
print(state["response"])
```

<h2>Parallel Generation</h2>

Generate multiple responses in parallel:

```python
@sgl.function
def parallel_ideas(s, topic):
    s += sgl.user(f"Give me one creative idea about {topic}")
    
    # Fork into 3 parallel branches
    forks = s.fork(3)
    for i, f in enumerate(forks):
        f += sgl.assistant(sgl.gen(f"idea_{i}", max_tokens=100))
    
    # All 3 run in parallel, sharing the same prefix cache
    return forks

states = parallel_ideas.run(topic="renewable energy")
for i in range(3):
    print(f"Idea {i}: {states[i][f'idea_{i}']}")
```

<h2>Branching Logic</h2>

```python
@sgl.function
def classify_and_respond(s, text):
    s += sgl.user(f"Classify this text as question or statement: {text}")
    s += sgl.assistant(sgl.gen("classification", choices=["question", "statement"]))
    
    if s["classification"] == "question":
        s += sgl.user("Now answer the question.")
        s += sgl.assistant(sgl.gen("answer", max_tokens=200))
    else:
        s += sgl.user("Now elaborate on the statement.")
        s += sgl.assistant(sgl.gen("elaboration", max_tokens=200))
    
    return s
```

The runtime optimizes this — if many requests hit the same branch, they share KV cache.

---

# Performance Characteristics

<h2>Latency</h2>

SGLang's latency is comparable to vLLM for simple requests. The wins come from:

- **Shared prefixes**: RadixAttention can reduce TTFT by 50-80% for repeated prefixes
- **Structured output**: 2-3x faster than vLLM+Outlines for JSON generation
- **Multi-turn**: Automatic cache reuse across conversation turns

<h2>Throughput</h2>

For general serving, SGLang and vLLM achieve similar throughput. SGLang pulls ahead when:

- Workloads have prefix overlap (RadixAttention shines)
- Heavy structured output requirements
- Agentic patterns with shared context

<h2>Memory</h2>

RadixAttention's radix tree adds some memory overhead compared to PagedAttention. For most workloads, this is negligible. For extremely high concurrency with no prefix sharing, vLLM may have a slight edge.

---

# Best Practices

**Use the OpenAI API for simple cases.** You get RadixAttention benefits automatically. Only use the frontend DSL when you need its unique features (parallelism, branching, complex multi-step logic).

**Let RadixAttention do its job.** Don't manually concatenate prompts trying to force prefix sharing. SGLang handles this automatically.

**Use chunked prefill for latency control.** If long prompts are inflating tail latency for short requests, tune `--chunked-prefill-size` to slice large inputs into smaller segments.

**Use quantization early.** FP8 is a safe default with near-baseline quality. Use INT4/AWQ for aggressive cost targets after quality validation.

**Compile schemas once.** If you're using the same JSON schema repeatedly, the runtime caches the compiled constraint. Don't recreate schema objects per-request.

**Batch related requests.** Requests with shared prefixes benefit from being processed together. If you have control over request timing, group similar requests.

**Profile before optimizing.** SGLang's `--enable-metrics` flag exposes detailed timing. Track queue times, prefill vs decode latency, and KV cache hit rates.

---

# SGLang Video

Watch this video for a complete hands-on walkthrough:

- Installing SGLang and launching the server
- Using the OpenAI-compatible API
- Structured output with JSON schemas and regex
- Writing SGLang frontend programs

[![Watch on YouTube: Title](https://img.youtube.com/vi/ZLB_KrX9dNU/hqdefault.jpg)](https://www.youtube.com/watch?v=ZLB_KrX9dNU)

---

# Performance Comparison: Baseline vs SGLang

Here are the benchmark results comparing the Hugging Face baseline to SGLang, running 50 prompts:

## Time to First Token (TTFT)

| Metric | Baseline  | vLLM     | SGLang   | SGLang vs Baseline |
| ------ | --------- | -------- | -------- | ------------------ |
| Mean   | 170.59 ms | 68.85 ms | 39.80 ms | **4.3x faster**    |
| Median | 138.00 ms | 73.37 ms | 38.72 ms | **3.6x faster**    |
| P99    | 594.03 ms | 82.89 ms | 66.13 ms | **9.0x faster**    |

## Inter-Token Latency (ITL)

| Metric | Baseline  | vLLM     | SGLang   | SGLang vs Baseline |
| ------ | --------- | -------- | -------- | ------------------ |
| Mean   | 85.46 ms  | 12.77 ms | 11.84 ms | **7.2x faster**    |
| Median | 90.78 ms  | 12.74 ms | 11.10 ms | **8.2x faster**    |
| P99    | 134.24 ms | 13.37 ms | 26.83 ms | **5.0x faster**    |

## Throughput

| Metric                       | SGLang        |
| ---------------------------- | ------------- |
| Request throughput           | 3.69 req/s    |
| Output token throughput      | 419.35 tok/s  |
| Peak output token throughput | 821.00 tok/s  |
| Total token throughput       | 1463.32 tok/s |

**Key observations:**

- **TTFT is dramatically better** — RadixAttention's automatic prefix caching helps requests start faster. P99 improved from 594ms to 66ms.
- **ITL is 7-8x faster** — Optimized CUDA kernels and efficient scheduling reduce per-token generation time significantly.
- **High throughput** — 3.69 requests/second and 1463 total tokens/second on production workloads.

SGLang's performance advantage comes from RadixAttention (automatic KV cache reuse) and zero-overhead scheduling. For workloads with shared prefixes or structured generation, the improvements are even more significant.

---

# Key Takeaways

**SGLang is purpose-built for complex LLM applications.** If you're building agents, pipelines, or anything with structured output, SGLang offers purpose-built optimizations.

**RadixAttention automatically reuses KV cache across requests.** No configuration needed. Requests with shared prefixes (system prompts, RAG templates, conversation history) see significant speedups.

**Structured output is a first-class feature.** JSON schemas, regex constraints, choice selection — all optimized at the runtime level via compressed finite state machines, not bolted on.

**Speculative decoding and zero-overhead scheduling are built in.** Long generations get 1.5-2x speedup with draft models. Chunked prefill keeps tail latency predictable.

**The frontend DSL enables patterns that APIs can't express.** Parallel generation, branching, multi-step workflows — if you need these, SGLang is the only framework that optimizes them.

**Hardware flexibility is a differentiator.** SGLang runs on NVIDIA, AMD, Intel CPUs, TPUs, and Ascend NPUs with a single codebase. No other framework matches this breadth.

**Multi-LoRA support is built in.** Serve multiple fine-tuned adapters on a single base model. Use the native `/generate` API with `lora_path` for reliable adapter switching.

**It's still an OpenAI-compatible server.** You can use SGLang as a drop-in replacement for vLLM. Start simple, adopt advanced features as needed.

**Know when NOT to use it.** For simple, high-throughput serving without prefix sharing or structured output, vLLM is more mature.

---

# What's Next

You now have two inference frameworks in your toolkit:

- **vLLM**: General-purpose, maximum compatibility, production-proven
- **SGLang**: Complex applications, structured output, automatic prefix caching, multi-LoRA

In Lesson 4, we'll explore GGUF and llama.cpp — how to run LLMs on CPUs and consumer hardware without a GPU. You'll learn about quantization levels, when CPU inference makes sense, and how to serve models locally.

Time to go local.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - vLLM](./03-vllm-for-optimized-inference.md)

➡️ [**Next** - GGUF & llama.cpp](./05-gguf-and-llama-cpp-run-llms-locally-without-a-gpu.md)

## Resources

- [Week 8 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week8)

---

[⬅️ Previous: vLLM for Optimized Inference](./03-vllm-for-optimized-inference.md) · [📚 Contents](../README.md) · [Next: GGUF & llama.cpp: Run LLMs Locally Without a GPU ➡️](./05-gguf-and-llama-cpp-run-llms-locally-without-a-gpu.md)
