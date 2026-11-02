<!-- Generated from Ready Tensor lesson wwxldpXE. Edit the converter, not this file. -->

# vLLM for Optimized Inference

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 8 - LLM Inference Tools & Frameworks](./README.md) · Lesson 3 of 5  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-U8L3 nan.jpg](./images/03-llmed-u8l3-nan.jpg)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Establishing the Baseline with Hugging Face](./02-establishing-the-baseline-with-hugging-face.md)

➡️ [**Next** - SGLang: The Framework for Constrained LLM Generation\
](./04-sglang-the-framework-for-constrained-llm-generation.md)

---

> [!NOTE]
>
> **Lesson 2: vLLM for Optimized Inference**
>
> You've learned the theory. PagedAttention, continuous batching, speculative decoding — you understand why they matter. Now it's time to see them in action.<br><br>
>
> vLLM is the most popular open-source LLM serving framework, and it implements everything you learned in Module A. This lesson gets you from zero to serving a model in production, with real metrics to prove it works.<br><br>
>
> By the end, you'll have a running inference server that handles concurrent requests efficiently — and you'll know how to measure its performance.

---

# What Is vLLM?

vLLM started as a research project at UC Berkeley in 2023. The paper introduced PagedAttention — a way to manage KV cache memory that eliminates fragmentation and dramatically improves throughput. The researchers open-sourced their implementation, and it quickly became the default choice for LLM serving.

Today, vLLM powers inference at companies ranging from startups to major cloud providers. It's battle-tested, actively maintained, and has a large community.

<h2>Why vLLM Won</h2>

vLLM isn't the only LLM serving framework. TGI, SGLang, TensorRT-LLM, and others exist. But vLLM became dominant because it hit the sweet spot:

**Fast enough**: PagedAttention and continuous batching deliver state-of-the-art throughput. For most use cases, vLLM is as fast as anything else.

**Easy enough**: Install with pip, run one command, get an OpenAI-compatible API. You can be serving in minutes.

**Flexible enough**: Supports most popular models, multiple quantization formats, tensor parallelism, speculative decoding. It grows with your needs.

**Open enough**: Apache 2.0 license, active GitHub, responsive maintainers. No vendor lock-in.

When in doubt, start with vLLM. You can always switch later, but you probably won't need to.

---

# How vLLM Implements Last Unit's Concepts

Everything you learned in Module A is running inside vLLM. Let's connect the theory to the implementation.

<h2>PagedAttention</h2>

Remember the KV cache fragmentation problem? Requests have different lengths, memory becomes fragmented, you can't fit as many concurrent requests as your GPU should handle.

vLLM's PagedAttention solves this by dividing KV cache into fixed-size blocks. Each request gets as many blocks as it needs, allocated on demand. When a request finishes, its blocks return to a free pool. No fragmentation, near-perfect memory utilization.

The result: vLLM typically handles 2-4x more concurrent requests than naive implementations.

<h2>Continuous Batching</h2>

Remember the lockstep batching problem? Short requests finish but wait for long requests. GPU sits idle. New requests queue even though there's capacity.

vLLM's continuous batching lets requests join and leave the batch at every decode step. A request finishes? Its slot immediately goes to a waiting request. No wasted compute, no artificial queuing.

The result: Much higher GPU utilization, lower latency for short requests, higher overall throughput.

<h2>Speculative Decoding</h2>

Remember the idea of using a small draft model to predict tokens, then verifying with the main model? vLLM supports this too. Configure a draft model, and vLLM handles the speculation and verification automatically.

The result: 1.5-2x speedup on tasks where the draft model predicts well (code completion, structured output).

<h2>Quantization Support</h2>

vLLM loads GPTQ and AWQ quantized models natively. Smaller weights mean faster memory transfers and more room for KV cache. You get the speed benefits without changing your serving code.

<h2>Prefix Caching</h2>

When multiple requests share the same prompt prefix (like a system prompt), why recompute the KV cache for that prefix every time?

vLLM's prefix caching stores and reuses KV cache for shared prefixes. This is huge for RAG pipelines where every request starts with the same retrieval template, or for chat applications with long system prompts.

The result: Significant TTFT reduction for requests with shared prefixes.

---

# Key Features

<h2>OpenAI-Compatible API</h2>

vLLM exposes an API that matches OpenAI's. Your existing code that calls GPT-4 can point at vLLM with minimal changes:

```python
# Works with both OpenAI and vLLM
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",  # vLLM server
    api_key="not-needed"  # vLLM doesn't require auth by default
)

response = client.chat.completions.create(
    model="meta-llama/Llama-3.2-1B-Instruct",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

This compatibility means you can swap between OpenAI and self-hosted models without rewriting your application.

<h2>Streaming</h2>

vLLM supports server-sent events (SSE) for token streaming. Users see text appear as it's generated, not after the full response completes. Essential for chat applications.

<h2>Multi-GPU Support</h2>

For models too large for one GPU, vLLM supports tensor parallelism. Split the model across 2, 4, or 8 GPUs and serve it as a single endpoint. Configuration is straightforward — just specify the number of GPUs.

<h2>Structured Output</h2>

Need JSON output that matches a schema? vLLM integrates with constrained decoding libraries. The model is forced to produce valid JSON, eliminating parsing failures.

<h2>Multi-LoRA Support</h2>

vLLM can serve multiple LoRA adapters on the same base model simultaneously. This is powerful for multi-tenant systems — each customer gets their fine-tuned model without duplicating the base weights.

Load different LoRA adapters per request, and vLLM handles the parameter switching efficiently.

---

# Supported Models

vLLM supports a wide range of model architectures:

| Category               | Examples                         |
| ---------------------- | -------------------------------- |
| **Transformer LLMs**   | Llama, Qwen, Mistral, Gemma, Phi |
| **Mixture of Experts** | Mixtral, DeepSeek V2/V3          |
| **Embedding Models**   | E5, GTE, BGE                     |
| **Multimodal Models**  | LLaVA, Qwen-VL, Pixtral          |

If it's a popular open model, vLLM probably supports it. Check the official documentation for the complete list.

---

# Getting Started

<h2>Installation</h2>

vLLM requires an NVIDIA GPU with CUDA support. Install with pip:

```bash
pip install vllm
```

That's it. No Docker required (though Docker images are available). No complex build process.

<h2>Running the Server</h2>

Start serving a model with one command:

```bash
vllm serve meta-llama/Llama-3.2-1B-Instruct
```

vLLM downloads the model from Hugging Face (if not cached), loads it onto your GPU, and starts an HTTP server on port 8000.

You now have an OpenAI-compatible API running locally.

<h2>Key Configuration Options</h2>

vLLM has sensible defaults, but you'll often want to tune these:

| Option                     | What It Does                              | When to Change                   |
| -------------------------- | ----------------------------------------- | -------------------------------- |
| `--tensor-parallel-size`   | Number of GPUs to use                     | Model doesn't fit on one GPU     |
| `--gpu-memory-utilization` | Fraction of GPU memory to use             | Default 0.9, lower if OOM errors |
| `--max-model-len`          | Maximum context length                    | Reduce to save memory            |
| `--quantization`           | Load quantized model (awq, gptq)          | Using pre-quantized models       |
| `--dtype`                  | Model precision (auto, float16, bfloat16) | Usually leave as auto            |
| `--port`                   | HTTP server port                          | Default 8000, change if needed   |

Example with options:

```bash
vllm serve meta-llama/Llama-3.2-1B-Instruct \
    --gpu-memory-utilization 0.85 \
    --max-model-len 4096 \
    --port 8080
```

> [!NOTE]
>
> **Note: Generation Config**
>
> By default, vLLM applies `generation_config.json` from the Hugging Face model repository if it exists. This means sampling parameters (temperature, top_p, etc.) may be overridden by the model creator's recommendations. To disable this and use vLLM's defaults, pass `--generation-config vllm` when starting the server.

<h2>Verifying It Works</h2>

Once the server starts, test it:

```bash
curl http://localhost:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "meta-llama/Llama-3.2-1B-Instruct",
        "messages": [{"role": "user", "content": "Say hello!"}]
    }'
```

You should get a JSON response with the model's output.

<h2>Supported APIs</h2>

vLLM implements these OpenAI-compatible endpoints:

| Endpoint                   | Use Case                    |
| -------------------------- | --------------------------- |
| `/v1/completions`          | Text completion (legacy)    |
| `/v1/chat/completions`     | Chat with messages API      |
| `/v1/embeddings`           | Embedding models            |
| `/v1/audio/transcriptions` | Speech-to-text (ASR models) |

For vLLM-specific parameters not in the OpenAI spec (like `top_k`), use the `extra_body` parameter in your requests.

<h2>Offline Batch Inference</h2>

Not everything needs a server. For batch processing jobs — dataset generation, bulk classification, offline analytics — use vLLM's Python API directly:

```python
from vllm import LLM, SamplingParams

llm = LLM("meta-llama/Llama-3.2-1B-Instruct")
params = SamplingParams(max_tokens=100, temperature=0.7)

prompts = [
    "Summarize this article: ...",
    "Classify this text: ...",
    "Translate to French: ..."
]

outputs = llm.generate(prompts, params)
for output in outputs:
    print(output.outputs[0].text)
```

This bypasses HTTP overhead entirely. vLLM batches the prompts efficiently and returns all results. Ideal for processing thousands of examples.

---

# Understanding vLLM Metrics

vLLM exposes metrics that tell you how your server is performing. Understanding these is crucial for production deployment.

<h2>Metrics Endpoint</h2>

vLLM serves Prometheus-format metrics at `/metrics`:

```bash
curl http://localhost:8000/metrics
```

<h2>Key Metrics to Watch</h2>

**Request throughput:**

- `vllm:request_success_total` — Completed requests
- `vllm:request_prompt_tokens_total` — Total input tokens processed
- `vllm:request_generation_tokens_total` — Total output tokens generated

**Latency:**

- `vllm:time_to_first_token_seconds` — TTFT distribution
- `vllm:time_per_output_token_seconds` — ITL distribution
- `vllm:e2e_request_latency_seconds` — End-to-end latency

**System state:**

- `vllm:num_requests_running` — Concurrent requests in batch
- `vllm:num_requests_waiting` — Requests queued
- `vllm:gpu_cache_usage_perc` — KV cache utilization

<h2>What Good Looks Like</h2>

For a healthy vLLM deployment:

- **TTFT p50** should be low (50-200ms for short prompts)
- **ITL p50** should be consistent (20-50ms per token typical)
- **Waiting queue** should be near zero under normal load
- **GPU cache usage** should be high (70-90%) but not 100%

If your waiting queue is always long, you need more capacity (bigger GPU, more GPUs, or quantization). If GPU cache is at 100%, reduce `--max-model-len` or `--gpu-memory-utilization`.

---

# Benchmarking vLLM

To understand your deployment's actual performance, you need to benchmark it properly.

<h2>What to Measure</h2>

From Module A, you know the key metrics:

- **TTFT**: Time to first token (prefill + scheduling)
- **ITL**: Inter-token latency (decode efficiency)
- **Throughput**: Tokens per second, requests per second

<h2>Load Testing Approach</h2>

1. **Single request baseline**: What's the best-case latency with no contention?
2. **Concurrent load**: How does performance change with 4, 16, 64 concurrent requests?
3. **Sustained throughput**: What's the maximum RPS before latency degrades?

<h2>Tools for Benchmarking</h2>

vLLM includes a benchmarking script:

```bash
python -m vllm.entrypoints.openai.api_server_benchmark \
    --model meta-llama/Llama-3.2-1B-Instruct \
    --num-prompts 100 \
    --request-rate 10
```

For more control, use tools like:

- **`hey`** or **`wrk`** for HTTP load testing
- **Custom Python scripts** with async clients
- **`locust`** for realistic user simulation

The video walkthrough demonstrates a complete benchmarking setup.

---

# Common Issues

**"CUDA out of memory"**

The model + KV cache doesn't fit. Solutions:

- Lower `--gpu-memory-utilization` (default 0.9)
- Reduce `--max-model-len`
- Use a quantized model
- Use a smaller model

**"Model not found"**

The Hugging Face model ID is wrong, or you need to authenticate:

```bash
huggingface-cli login
```

Some models (like Llama) require accepting a license on the HF website first.

**"Slow first request"**

Normal. First request triggers CUDA kernel compilation and memory allocation. Subsequent requests are faster. This is why benchmarks use warmup runs.

**"High latency under load"**

Your GPU is saturated. Options:

- Accept the latency (might be fine for your use case)
- Use quantization to reduce memory pressure
- Add more GPUs with tensor parallelism
- Deploy multiple replicas behind a load balancer

**"Requests timing out"**

The request queue is too deep. Check `vllm:num_requests_waiting`. If consistently high, you need more capacity.

---

# Best Practices

**Use quantization for production.** FP8 or INT8 on H100s, AWQ/GPTQ 4-bit on older GPUs. You'll serve more requests with minimal quality loss.

**Enable prefix caching for RAG.** If your requests share system prompts or retrieval templates, prefix caching dramatically reduces TTFT.

**Preload models to reduce cold starts.** Use `vllm serve` to keep models loaded. Container orchestration should keep replicas warm.

**Match tensor parallelism to model size.** Use 2 GPUs for 13B models, 4 for 70B, 8 for 140B+. Don't over-parallelize small models — the communication overhead isn't worth it.

**Tune `--max-model-len` to your workload.** If you know your requests never exceed 4K tokens, don't reserve memory for 128K. Lower limits mean more room for concurrent requests.

**Use streaming for interactive applications.** Users perceive streaming responses as faster even when total latency is the same.

**Monitor the waiting queue.** If `num_requests_waiting` is consistently high, you need more capacity — not configuration tuning.

---

<h1> 🎥 Serve LLMs at Scale with vLLM </h1>

In this video, you’ll learn how to use vLLM to serve large language models efficiently using paged attention, continuous batching, and LoRA adapters, while benchmarking and comparing performance against general-purpose serving frameworks.

[![Watch on YouTube: Title](https://img.youtube.com/vi/WBqjB4UMXXE/hqdefault.jpg)](https://www.youtube.com/watch?v=WBqjB4UMXXE)

---

# Performance Comparison: Baseline vs vLLM

Here are the benchmark results comparing the Hugging Face baseline to vLLM, both running 50 prompts with concurrency of 4:

## Time to First Token (TTFT)

| Metric | Baseline  | vLLM     | Improvement     |
| ------ | --------- | -------- | --------------- |
| Mean   | 170.59 ms | 68.85 ms | **2.5x faster** |
| Median | 138.00 ms | 73.37 ms | **1.9x faster** |
| P99    | 594.03 ms | 82.89 ms | **7.2x faster** |

## Inter-Token Latency (ITL)

| Metric | Baseline  | vLLM     | Improvement     |
| ------ | --------- | -------- | --------------- |
| Mean   | 85.46 ms  | 12.77 ms | **6.7x faster** |
| Median | 90.78 ms  | 12.74 ms | **7.1x faster** |
| P99    | 134.24 ms | 13.37 ms | **10x faster**  |

## Throughput

| Metric                       | vLLM         |
| ---------------------------- | ------------ |
| Request throughput           | 1.16 req/s   |
| Output token throughput      | 296.31 tok/s |
| Peak output token throughput | 316.00 tok/s |
| Total token throughput       | 887.76 tok/s |

---

# Key Takeaways

**vLLM is the default choice for LLM serving.** It implements PagedAttention, continuous batching, and other optimizations you learned in Module A. Start here unless you have a specific reason not to.

**OpenAI-compatible API makes migration easy.** Your existing code works with minimal changes. Swap base URLs and you're serving locally.

**Configuration matters.** `--gpu-memory-utilization`, `--max-model-len`, and `--tensor-parallel-size` are the knobs you'll tune most often.

**Metrics tell the story.** TTFT, ITL, queue depth, and cache utilization tell you if your deployment is healthy. Monitor them.

**Benchmark before production.** Single-request latency is very different from latency under load. Test with realistic concurrency.

---

# What's Next

You now have a working vLLM deployment. It's fast, but it could be faster.

In Lesson 2, we'll cover GPU quantization — GPTQ, AWQ, and bitsandbytes. You'll learn how to load quantized models in vLLM and measure the speed/quality tradeoff. Quantization can double your throughput with minimal quality loss.

Time to optimize.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Establishing the Baseline with Hugging Face](./02-establishing-the-baseline-with-hugging-face.md)

➡️ [**Next** - SGLang: The Framework for Constrained LLM Generation\
](./04-sglang-the-framework-for-constrained-llm-generation.md)

---

## Resources

- [Unit 8 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week8)

---

[⬅️ Previous: Establishing the Baseline with Hugging Face](./02-establishing-the-baseline-with-hugging-face.md) · [📚 Contents](../README.md) · [Next: SGLang: The Framework for Constrained LLM Generation ➡️](./04-sglang-the-framework-for-constrained-llm-generation.md)
