<!-- Generated from Ready Tensor lesson 8cV834Dq. Edit the converter, not this file. -->

# LLM Inference Metrics: Benchmarking Performance Correctly

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 7 - LLM Inference Fundamentals & Optimization](./README.md) · Lesson 3 of 10  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-U7L3 LLM Inference Metrics.webp](./images/03-llmed-u7l3-llm-inference-metrics.webp)

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - How LLM Inference Works](./02-how-llm-inference-works-prefill-decode-and-bottlenecks.md)

➡️ [Next - KV Cache: The Memory-Speed Tradeoff](./04-kv-cache-explained-how-llms-generate-tokens-fast.md)

---

> [!NOTE]
>
> # Measuring Inference Performance
>
> In the previous lesson, you built a mental model of how LLM inference works: prefill vs decode, compute vs memory bandwidth, and where latency comes from.
>
> </br>
>
> This lesson focuses on the next step: **measuring inference performance correctly**. You’ll learn the core metrics used to evaluate LLM inference, what each one captures, and how to design benchmarks that produce results you can trust.
>
> </br>
>
> The measurement framework you build here will be used throughout this unit to evaluate and compare inference optimizations.

---

# What Performance Means for LLM Inference

It’s easy to jump straight into inference optimization.

Flash Attention. Quantization. Faster kernels. New serving frameworks.

But before changing anything, you need to answer a basic question:

> What are we optimizing for?

In LLM systems, “performance” can mean several different things. Sometimes it’s about how quickly the first token appears. Sometimes it’s about smooth streaming. Sometimes it’s about serving more users per GPU or reducing cost per request.

Those goals aren’t interchangeable — and they can’t be evaluated with a single number.

Because LLM inference is both **computationally expensive** and **central to real-world systems**, small performance differences matter. But optimization without clear measurement quickly turns into guesswork.

This lesson is about building the measurement foundation. Once you know how to measure inference performance correctly, the optimization techniques you’ll learn later in this unit have a clear target and a way to prove they work.

---

# The Core Inference Performance Metrics

Let’s define the core metrics you’ll use throughout this unit for measuring inference performance.

![inference-performance-metrics.jpeg](./images/03-inference-performance-metrics.jpeg)

Each metric captures a different aspect of inference behavior. None of them is “the best” on its own.

---

## Time to First Token (TTFT)

TTFT measures how long it takes for the **first output token** to appear after a request is sent.

This includes:

- request handling
- prefill computation
- any setup required before generation begins

From a user’s perspective, TTFT largely determines **perceived responsiveness**. Humans notice the delay before anything happens.

If you’ve ever felt that a chatbot was “slow to respond,” you were noticing TTFT.

When measuring TTFT, start the timer when the request is sent and stop it when the first token (or first streamed chunk) arrives.

One thing to be explicit about: decide whether you include network latency. Both approaches are valid — just be clear about which one you’re using.

> [!NOTE]
>
> **TTFT Measures Prefill**
>
> TTFT primarily measures prefill performance — the compute-bound phase from Lesson 1 where the model processes your entire prompt. If you're evaluating prefill optimizations like Flash Attention, TTFT is your key metric.

---

## Inter-Token Latency (ITL)

Once the first token is generated, the model enters the decode phase. ITL measures the time **between consecutive tokens** during that phase.

This metric captures how smoothly tokens are produced during streaming.

If ITL is inconsistent, users experience jittery output — even if TTFT is low.

To measure ITL, record timestamps for every generated token and compute the differences between them.

A key detail: the first token is not part of ITL. That’s TTFT.

ITL varies throughout generation, especially as context grows. That’s why averages are misleading here — **percentiles like p50, p95, and p99 tell a much clearer story**.

> [!NOTE]
>
> **ITL Measures Decode**
>
> ITL measures decode performance — the memory-bandwidth-bound phase where tokens generate sequentially. If you're testing decode optimizations like quantization, ITL reveals their impact.

---

## End-to-End Latency (E2E)

End-to-end latency measures total time (i.e. the wall-clock time) from request submission to the final token.

This is the simplest metric to measure, but also the easiest to misinterpret.

E2E latency depends heavily on output length. A long response will always take longer than a short one.

For comparisons, normalize E2E latency by output tokens. That gives you a per-token time that’s easier to reason about.

---

## Tokens Per Second (TPS)

Tokens per second measures how many tokens your system generates **across all requests** per unit time.

This is a system-level throughput metric. It tells you how efficiently your GPU is being used.

TPS only makes sense under sustained load. Measuring it with a single request doesn’t tell you much.

This metric becomes especially important for cost analysis and capacity planning.

---

## Requests Per Second (RPS)

Requests per second measures how many requests complete per unit time.

This is the metric you care about when asking:

- How many users can this system support?
- When does it start falling behind?

RPS is heavily influenced by output length, so it must always be reported alongside request characteristics.

---

# LLM Inference Performance Metrics Explained 🎥

In this video, you’ll learn how to evaluate the performance of an LLM inference pipeline using practical latency and throughput metrics, and how to benchmark different prompt and output scenarios to ensure a smooth user experience in production.

[![Watch on YouTube: LLM Inference Performance Metrics Explained](https://img.youtube.com/vi/DW-mo65DJ-Q/hqdefault.jpg)](https://www.youtube.com/watch?v=DW-mo65DJ-Q)

---

# Which Metric Should You Care About?

Different questions require different metrics.

**"Is this model/optimization faster?"**\
→ Single-request benchmarks, controlled prompt/output\
→ Metrics: TTFT (prefill), ITL (decode), E2E (overall)

**"What's the user experience?"**\
→ TTFT + ITL distributions (p50, p95, p99)\
→ Users notice: delay before first token + streaming jitter

**"Can I serve N users?"**\
→ Concurrent load tests at realistic traffic\
→ Metrics: RPS with latency SLA (e.g., "100 RPS, p95 < 2s")

**"How efficiently am I using GPU resources?"**\
→ TPS under sustained load\
→ Reveals: cost per token, GPU utilization

**"What will this cost?"**\
→ TPS (determines GPU count) + RPS (request volume)\
→ Combined: requests per GPU-hour, cost per 1M tokens

There is no single number that answers all of these questions.

The mistake many teams make is optimizing one metric while assuming it improves everything else. It rarely does.

---

# Why Benchmarking LLM Inference Is Hard

Now that we’ve defined the metrics, we can talk about why benchmarking them correctly is harder than it looks.

For example, consider End-to-End Latency. At first glance, measurement seems straightforward. Start a timer, send a request, stop it when the response finishes.

Unfortunately, that approach almost always produces misleading results.

Let’s look at where things go wrong.

![llm-inference-benchmarking-challenges-v3.jpeg](./images/03-llm-inference-benchmarking-challenges-v3.jpeg)

<h2>Cold Start Effects</h2>

The first few inference requests on a system are almost always slower than the rest.

This happens because the system is still “waking up”:

- memory gets allocated
- caches populate
- execution paths stabilize

If you measure those first requests and treat them as representative, you’re measuring **cold-start behavior**, not steady-state inference.

In most production systems, users experience steady-state performance — not the one-time cost paid when a server boots.

That distinction matters.

---

<h2>JIT Compilation</h2>

Modern ML frameworks rely heavily on **just-in-time (JIT) compilation**.

When a model runs for the first time, the system doesn’t just execute precompiled code. Instead, it often compiles and specializes parts of the execution on the fly, based on the exact tensor shapes and execution paths it sees.

That first request may trigger CUDA kernel compilation, graph optimizations, and kernel specialization for the specific prompt and model configuration. Once those artifacts are compiled, they’re cached and reused.

The result is a familiar pattern: early requests are noticeably slower, and later requests are much faster.

This is why including the first few requests in your benchmarks can be misleading. If you don’t account for JIT effects, you’re not really measuring inference performance — you’re measuring how long it takes the system to prepare itself to run.

> [!NOTE]
>
> **What Is JIT Compilation?**
>
> JIT (Just-In-Time) compilation means that parts of a system are compiled **at runtime**, not ahead of time.
>
> In LLM inference, this can happen at multiple layers. Frameworks like PyTorch may compile or optimize execution graphs once they see real inputs. CUDA kernels may also be compiled or specialized the first time they encounter specific tensor shapes.
>
> The key idea is that the system doesn’t fully know how it will execute until it actually runs. Once these execution paths are compiled and cached, later inference calls can reuse them efficiently.

---

<h2>Memory Initialization</h2>

JIT compilation isn’t the only reason early requests behave differently.

The first few inference calls also force the system to establish a stable memory state. GPU memory pools are created, buffers are allocated, and internal caches — including the KV cache — are initialized.

During this phase, memory allocation and fragmentation can add overhead that disappears once the system settles into steady state.

As a result, latency often improves after a few requests even if nothing else changes. Measuring too early captures this transient behavior rather than the performance users will actually experience.

---

<h2>Input & Configuration Sensitivity</h2>

Inference performance depends on many factors, and small differences matter.

Prompt length, output length, concurrency, model size, precision, hardware, and software versions all influence latency. If these variables aren’t controlled, comparisons quickly become meaningless.

A system generating 20 tokens will always look “faster” than one generating 500. That doesn’t mean it’s better — it just means it did less work.

Good benchmarks control these variables so that when numbers change, you know _why_ they changed.

---

<h2>Latency Variability</h2>

Even after warmup, inference latency is not constant.

Two identical requests can take different amounts of time, simply because the GPU is a shared, stateful system. Scheduling decisions, memory contention, batch composition, and even thermal behavior can all influence execution time.

This variability isn’t a bug — it’s the natural behavior of real systems.

That’s why single measurements are almost useless for inference benchmarking. To understand performance, you need to look at **distributions**, not individual numbers.

---

# Designing Reproducible Benchmarks

Once you know what to measure and where measurements go wrong, the next step is building benchmarks you can trust.

Here's how to do it.

![reproducible-benchmarking-v2.jpg](./images/03-reproducible-benchmarking-v2.jpg)

## Fixed Prompt Sets

Benchmarks should use **fixed prompts**, not random ones.

Create prompt sets that represent your real workloads: short queries, medium-length questions, long documents, and long-context inputs if applicable.

Use the same prompts across experiments and version-control them. That’s the only way to make comparisons meaningful over time.

---

## Fixed Output Lengths

Control output length using parameters like `max_new_tokens`.

A system generating 50 tokens behaves very differently from one generating 500. If you don’t control this, your benchmarks won’t be interpretable.

---

## Warmup Runs

Always discard the first few requests.

Those early runs pay the cost of JIT compilation, memory initialization, and cache population. They do not represent steady-state inference.

There’s no universal number, but discarding 3–10 requests is a common starting point.

---

## Sample Size and Distributions

Single measurements are noise.

For reliable results:

- medians need dozens of samples
- tail latencies need hundreds or more

Always report distributions — median, p95, and p99 at a minimum. Mean latency hides problems.

---

## Environment Control

Finally, document everything.

Hardware (GPU model, memory, CPU), software versions (framework, CUDA, driver, etc.), model ID, precision, batch size, sequence limits, sampling parameters.

If someone else can’t reproduce your benchmark later — including you — it’s not very useful.

---

# Single-Request vs Concurrent Load

You need both types of benchmarks because they answer different questions about inference performance.

<h2>Single-Request Benchmarks</h2>

Single-request benchmarks measure best-case latency with no contention. You run one request at a time, sequentially, with nothing else competing for resources.

These benchmarks are useful for understanding baseline behavior, debugging latency issues, and comparing models or configurations under ideal conditions. They tell you what’s possible when the system isn’t under load.

<h2>Concurrent-Load Benchmarks</h2>

Concurrent-load benchmarks measure what happens when multiple requests are in flight at the same time.

This is where throughput, queueing, and tail latency start to matter. These benchmarks are essential for capacity planning, production readiness checks, and comparing serving frameworks.

They tell you what performance looks like under realistic conditions — not just in isolation.

In practice, fixed concurrency tests at a few levels (for example, 1, 4, 16, 32 requests in flight) are often enough to reveal how performance scales and where bottlenecks appear.

---

# A Minimal Benchmarking Workflow

At a high level, a good benchmarking loop looks like this:

**1. Define test scenario**

- Prompt length: 100, 500, 2000 tokens
- Output length: 50, 200, 500 tokens
- Concurrency: 1, 4, 16, 32

**2. Prepare fixed test sets**

- Create representative prompts
- Version control them
- Use identical prompts across experiments

**3. Run warmup**

- 5-10 requests
- Discard all results
- Purpose: JIT, memory init, cache warmup

**4. Run measurement**

- Minimum 100 requests (500+ for p99)
- Record: TTFT, ITL, E2E, TPS, RPS

**5. Compute distributions**

- p50, p95, p99 (not mean alone)
- Note min/max for outliers

**6. Document environment**

- Hardware, software, config, date

**7. Interpret results**

- Compare to baseline/requirements
- Check if distributions acceptable
- Identify dominant phase (prefill vs decode)

Nothing complicated here. Just discipline.

---

> [!TIP]
>
> **Benchmarking Beyond the Standard Path**
>
> # Your Use Case, Your Benchmark
>
> The metrics and practices in this lesson are intentionally general. They give you a solid baseline for measuring LLM inference performance.\
> </br>
>
> In practice, good benchmarking follows the same principles as testing any production system. We don’t load-test APIs with unrealistic traffic patterns, and we don’t performance-test systems using inputs they’ll never see.\
> </br>
>
> LLM inference is no different.\
> </br>
>
> Benchmarks should reflect your actual use case. A chat assistant, a summarization pipeline, and a long-context RAG system place very different demands on the inference stack. The same metrics apply, but how you measure and interpret them should be customized to the workload.\
> </br>
>
> It’s also important to test edge cases. Exceptionally long prompts, unusually large outputs, or bursts of concurrent requests often expose bottlenecks that don’t appear in average-case tests.\
> </br>
>
> Use the methodology in this lesson as a foundation — then adapt it. The most useful benchmarks are the ones that resemble the real systems you’re building.

---

# What’s Next

You now have a reliable way to **measure** inference performance.

In the next lesson, we’ll look at the **KV cache** — what it stores, why it exists, and why it’s the foundation for most inference optimizations.

Measurement tells you _what_ is happening.\
The KV cache will show you _why_ — and where to intervene.

Let’s keep going.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - How LLM Inference Works](./02-how-llm-inference-works-prefill-decode-and-bottlenecks.md)

➡️ [Next - KV Cache: The Memory-Speed Tradeoff](./04-kv-cache-explained-how-llms-generate-tokens-fast.md)

---

## Resources

- [Week 7 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week7)

---

[⬅️ Previous: How LLM Inference Works: Prefill, Decode, and Bottlenecks](./02-how-llm-inference-works-prefill-decode-and-bottlenecks.md) · [📚 Contents](../README.md) · [Next: KV Cache Explained: How LLMs Generate Tokens Fast ➡️](./04-kv-cache-explained-how-llms-generate-tokens-fast.md)
