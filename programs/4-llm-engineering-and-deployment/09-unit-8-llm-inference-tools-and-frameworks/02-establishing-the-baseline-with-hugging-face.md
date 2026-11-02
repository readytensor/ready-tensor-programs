<!-- Generated from Ready Tensor lesson ClNlK1CX. Edit the converter, not this file. -->

# Establishing the Baseline with Hugging Face

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 8 - LLM Inference Tools & Frameworks](./README.md) · Lesson 2 of 5  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-U8L2 nan.jpg](./images/02-llmed-u8l2-nan.jpg)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️  **Previous** - Continuous Batching and Speculative Decoding

➡️ [**Next** - vLLM for Optimized Inference](./03-vllm-for-optimized-inference.md)

---

> [!NOTE]
>
> **Lesson 1: Establishing the Baseline with Hugging Face**
>
> Before you optimize anything, you need to know what you're optimizing from. A baseline gives you a reference point — the "naive" approach against which every framework and technique will be measured.<br><br>
>
> In this lesson, you'll build a simple inference server using Hugging Face Transformers and FastAPI. No tricks, no optimizations. Just a working endpoint that generates text.<br><br>
>
> By the end, you'll have baseline metrics for TTFT, ITL, and throughput — numbers you'll beat repeatedly throughout this module.

---

# Why Start With a Baseline?

You can't claim "2x faster" without knowing what you're comparing to. A baseline serves three purposes:

**1. Reference point for comparison**

When you deploy vLLM and see TTFT drop from 800ms to 200ms, that's meaningful because you measured 800ms first. Without the baseline, you're guessing.

**2. Understanding the naive approach**

Hugging Face Transformers is designed for simplicity and flexibility, not maximum throughput. Understanding its limitations helps you appreciate why specialized inference frameworks exist.

**3. Sanity check**

Sometimes the "optimized" version is slower for your specific workload. The baseline tells you if your optimization actually helped.

## What Makes This "Naive"?

The Hugging Face approach we're building has real limitations:

- **No PagedAttention**: KV cache memory is allocated statically, leading to fragmentation
- **No continuous batching**: Requests wait for each other, even if some finish early
- **Python overhead**: The generation loop runs in Python, adding latency
- **Single-request focus**: The `generate()` API wasn't designed for high-concurrency serving

These aren't criticisms — Transformers is meant for research and prototyping. But they explain why production systems use specialized frameworks.

---

# Simple Inference with Hugging Face

At its core, running inference with Hugging Face is straightforward: load a model, tokenize input, generate output.

<h2>Loading the Model</h2>

```python
from transformers import AutoTokenizer, AutoModelForCausalLM

model_id = "meta-llama/Llama-3.2-1B-Instruct"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, torch_dtype=torch.float16)
```

This downloads the model from Hugging Face Hub (if not cached) and loads it into memory. For GPU inference, the model moves to CUDA automatically with `device_map="auto"`.

<h2>Generating Text</h2>

```python
inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
output_ids = model.generate(**inputs, max_new_tokens=256)
response = tokenizer.decode(output_ids[0], skip_special_tokens=True)
```

That's it. Three lines to go from prompt to response. The simplicity is why Hugging Face is so popular for experimentation.

<h2>Generation Parameters</h2>

The `generate()` method accepts parameters that control output:

| Parameter        | What It Does                                         |
| ---------------- | ---------------------------------------------------- |
| `max_new_tokens` | Maximum tokens to generate                           |
| `temperature`    | Randomness (0 = deterministic, higher = more random) |
| `top_p`          | Nucleus sampling threshold                           |
| `do_sample`      | Whether to sample or use greedy decoding             |

For benchmarking, use `do_sample=False` (greedy decoding) to get reproducible results.

---

# Serving with FastAPI

A model in a notebook is useful for testing. A model behind an API is useful for applications. FastAPI makes this transition easy.

<h2>The Basic Pattern</h2>

Wrap the generation logic in an endpoint:

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class GenerateRequest(BaseModel):
    prompt: str
    max_new_tokens: int = 256

@app.post("/generate")
def generate(req: GenerateRequest):
    inputs = tokenizer(req.prompt, return_tensors="pt").to(model.device)
    output_ids = model.generate(**inputs, max_new_tokens=req.max_new_tokens)
    response = tokenizer.decode(output_ids[0], skip_special_tokens=True)
    return {"response": response}
```

Run with `uvicorn` and you have a working inference API.

## Streaming Responses

Users don't want to wait for the entire response. They want to see text appear as it's generated. Hugging Face provides `TextIteratorStreamer` for this:

```python
from transformers import TextIteratorStreamer
from fastapi.responses import StreamingResponse

@app.post("/generate_stream")
def generate_stream(req: GenerateRequest):
    def token_stream():
        streamer = TextIteratorStreamer(tokenizer, skip_prompt=True)
        # Run generation in a thread, yield tokens as they arrive
        for token in streamer:
            yield token
    return StreamingResponse(token_stream(), media_type="text/plain")
```

The streamer yields tokens as they're generated, and FastAPI streams them to the client. This gives users the perception of faster responses, even though total latency is unchanged.

## Handling Concurrent Requests

Here's where the naive approach shows its weakness. When multiple requests arrive:

1. Each request competes for GPU access
2. Python's GIL limits true parallelism
3. No batching — each request runs its own `generate()` call
4. Memory isn't shared efficiently

With 10 concurrent requests, you won't get 10x throughput. You might get 1.5x — if you're lucky. This is exactly what vLLM and other frameworks fix.

---

# Baseline Metrics Collection

Now for the important part: measuring performance. You need numbers to compare against.

## What to Measure

From Module A, you know the key metrics:

- **TTFT (Time To First Token)**: How long until the first token appears
- **ITL (Inter-Token Latency)**: Time between consecutive tokens
- **TPOT (Time Per Output Token)**: Average time per generated token
- **Throughput**: Tokens per second, requests per second

## Measuring TTFT and ITL

The streamer makes this possible. Track timestamps as tokens arrive:

```python
start_time = time.perf_counter()
first_token_time = None

for token in streamer:
    now = time.perf_counter()
    if first_token_time is None:
        first_token_time = now
    token_times.append(now)

ttft_ms = (first_token_time - start_time) * 1000
```

Inter-token latency is the difference between consecutive token timestamps.

<h2>Reporting Statistics</h2>

Single measurements are noisy. Run multiple iterations and report:

- **Mean**: Average performance
- **Median**: Typical performance (less affected by outliers)
- **P99**: Worst-case performance (99th percentile)

For production SLAs, P99 often matters more than mean. Users notice the slow requests.

<h2>Baseline Numbers to Expect</h2>

On a typical GPU (e.g., A10, RTX 4090), with a 1B parameter model:

| Metric     | Single Request | 4 Concurrent |
| ---------- | -------------- | ------------ |
| TTFT       | 50-150ms       | 200-500ms    |
| ITL        | 20-40ms        | 40-100ms     |
| Throughput | 30-50 tok/s    | 50-80 tok/s  |

These are rough guides. Your numbers will vary based on model size, prompt length, hardware, and generation settings.

The important thing: write them down. You'll compare against these throughout the module.

---

# Running the Baseline Server

The complete baseline implementation is in `code/deploy_baseline.py`. It includes:

- Model loading with optional LoRA adapters
- Non-streaming `/generate` endpoint
- Streaming `/generate_stream` endpoint
- Metrics endpoint `/ttft_itl_batched` for benchmarking

<h2>Starting the Server</h2>

```bash
uvicorn deploy_baseline:app --host 0.0.0.0 --port 8000
```

<h2>Testing Generation</h2>

```bash
curl -X POST http://localhost:8000/generate \
    -H "Content-Type: application/json" \
    -d '{"prompt": "Summarize: The quick brown fox...", "max_new_tokens": 100}'
```

<h2>Running Benchmarks</h2>

The `/ttft_itl_batched` endpoint runs controlled benchmarks:

```bash
curl -X POST http://localhost:8000/ttft_itl_batched \
    -H "Content-Type: application/json" \
    -d '{"input_tokens": 100, "generated_tokens": 50, "num_prompts": 10, "batch_size": 2}'
```

This generates random prompts, measures latency for each, and returns statistics. Use it to establish your baseline numbers.

---

# Key Takeaways

**Baselines are essential.** You can't optimize what you can't measure. Document your baseline numbers before trying any framework.

**Hugging Face is simple but limited.** Great for prototyping, not optimized for production throughput. That's okay — it's not meant to be.

**The naive approach has clear bottlenecks.** No batching, no memory optimization, Python overhead. These limitations explain why specialized inference frameworks exist.

**Concurrency reveals weaknesses.** Single-request latency looks fine. Add concurrent load and the cracks appear.

**Your baseline numbers are your baseline.** Different hardware, different models, different prompts — everyone's baseline is different. Measure yours.

---

<h1> 🎥 Baseline LLM Inference with FastAPI </h1>

In this lesson, you’ll build a simple FastAPI server to serve a fine-tuned LLM and benchmark its inference latency. You’ll establish baseline TTFT and ITL metrics that will later be compared against specialized LLM serving frameworks.

[![Watch on YouTube: Title](https://img.youtube.com/vi/lZwGIS2F4cs/hqdefault.jpg)](https://www.youtube.com/watch?v=lZwGIS2F4cs)

---

# Baseline Performance Results

Here are the actual benchmark results from running the baseline server with 50 prompts in batches of 4:

| Metric   | Mean      | Median    | P99       |
| -------- | --------- | --------- | --------- |
| **TTFT** | 170.59 ms | 138.00 ms | 594.03 ms |
| **ITL**  | 85.46 ms  | 90.78 ms  | 134.24 ms |

**Test Configuration:**

- Prompts: 50
- Batch size: 4
- Total batches: 13

Notice the P99 TTFT of \~594ms — under concurrent load, some requests wait significantly longer for their first token. This is exactly the behavior that vLLM's continuous batching eliminates.

---

# What's Next

You now have a working baseline: a Hugging Face model served via FastAPI, with measured performance metrics.

In Lesson 2, you'll deploy the same model with vLLM — and watch those numbers improve dramatically. PagedAttention, continuous batching, and all the optimizations from Module A, working together in production.

Time to see what real inference infrastructure looks like.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️  **Previous** - Continuous Batching and Speculative Decoding

➡️ [**Next** - vLLM for Optimized Inference](./03-vllm-for-optimized-inference.md)

---

## Resources

- [Week 8 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week8)

---

[⬅️ Previous: Unit 8 Overview:  LLM Inference Tools & Frameworks](./01-unit-8-overview-llm-inference-tools-and-frameworks.md) · [📚 Contents](../README.md) · [Next: vLLM for Optimized Inference ➡️](./03-vllm-for-optimized-inference.md)
