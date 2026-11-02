<!-- Generated from Ready Tensor lesson ZYK0SD7p. Edit the converter, not this file. -->

# How LLM Inference Works: Prefill, Decode, and Bottlenecks

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 7 - LLM Inference Fundamentals & Optimization](./README.md) · Lesson 2 of 10  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-U7L2 How LLM Inference Works.webp](./images/02-llmed-u7l2-how-llm-inference-works.webp)

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Unit 7 Overview](./01-unit-7-overview-llm-inference-fundamentals-and-optimization.md)

➡️ [Next - Measuring Inference Performance](./03-llm-inference-metrics-benchmarking-performance-correctly.md)

---

</br>

> [!NOTE]
>
> # How LLM Inference Works
>
> Before you can optimize LLM inference, you need to understand what actually happens when you send a prompt to a model.<br><br>
>
> This lesson breaks down the inference pipeline: the two distinct phases that every request goes through, why they behave differently, and where the performance bottlenecks are.<br><br>
>
> By the end, you'll have a mental model of where time goes during generation — the foundation for everything else in this unit.

---

# Autoregressive Generation

At the core of LLM inference is a simple but restrictive rule:

**Language models generate one token at a time.**

When you send a prompt to an LLM, the model does not compute the entire response in one go. Instead, it predicts the _next_ token, appends it to the context, then predicts the next one, and so on.

Each prediction depends on **all previous tokens** — both the prompt and everything the model has already generated.

This is called **autoregressive generation**, and it fundamentally shapes inference performance.

<h2> Why This Matters </h2>

Because tokens depend on each other, generation is **inherently sequential**:

- Token 2 cannot be generated before token 1
- Token 50 cannot be generated before token 49
- There is no way to parallelize generation across time

This is very different from many other ML workloads:

- Image classification → one forward pass
- Many vision models → heavy parallelism
- LLMs → hundreds or thousands of strictly ordered steps

This sequential dependency is why inference latency grows with output length and why inference optimization is fundamentally harder than many other ML problems.

However, _sequential generation alone_ doesn’t explain where time is actually spent. To understand that, we need to briefly look inside the GPU.

---

# Inside the GPU: Compute and Data Movement

When an LLM runs inference, all of the work happens on the GPU. At a high level, GPUs do only two kinds of work:

1. **They move data to where computation can happen**
2. **They perform computation on that data**

Understanding inference performance requires understanding both.

---

## Compute: The Math of Inference

For LLM inference, _compute_ refers to the tensor operations required to produce the next token.

In practice, this work is dominated by:

- Matrix multiplications inside transformer layers
- Attention-related tensor operations
- Other linear algebra operations involved in the forward pass

We are explicitly talking about **inference compute**, not training. There are no backward passes here — only the calculations needed to produce outputs.

If inference were limited only by compute, then faster arithmetic units would directly reduce latency.

But computation is only half the story.

---

## Data Movement: Getting Data Where Compute Can Use It

Computation can only happen on data that is close to the GPU’s compute units.

To make this possible, GPUs use a memory hierarchy:

- **High-Bandwidth Memory (HBM)**: large, off-chip memory that stores model weights and activations
- **On-chip memory (often called SRAM)**: much smaller, much faster memory located near the compute units

![sram-vs-hbm-memory-v2.webp](./images/02-sram-vs-hbm-memory-v2.webp)

Model weights live in HBM because they are far too large to fit on-chip. Before any computation can occur, the required data must be transferred from HBM into on-chip memory.

Because on-chip memory is limited:

- Only a fraction of the model’s weights can be used at a time
- Data must be continuously streamed from HBM into on-chip memory as inference runs

This repeated movement of data is unavoidable — and it has a cost.

---

## Memory Bandwidth: The Cost of Moving Data

The speed at which data can be transferred from HBM to on-chip memory is called **memory bandwidth**.

If data arrives slowly, the compute units sit idle, waiting. Even a very powerful GPU cannot compute on data it does not yet have.

When inference performance is dominated by this waiting, we say it is **memory-bandwidth limited**.

With compute and data movement defined, we can now explain what it means for inference to be “bound” by one or the other.

---

# What “Bound” Really Means

At a high level, there are only two meaningful bottlenecks to optimize for:

- **Compute**
- **Memory bandwidth**

The two activities — moving data and computing on it — can overlap. As a result, overall performance is determined by **whichever one takes longer**.

When we say a workload is compute-bound or memory-bandwidth-bound, we are describing **which resource dominates the time it takes to complete that workload**, not how much compute or memory it uses in total.

- A workload is **compute-bound** if giving it more memory bandwidth would not make it faster.
- A workload is **memory-bandwidth-bound** if giving it more compute would not make it faster.

Which bottleneck dominates depends entirely on the workload.

With this framing in place, we’re now ready to look at how different stages of LLM inference stress the GPU in different ways.

---

# The Two Phases of LLM Inference

Now let's return to what actually happens during inference.

A user sends a prompt to an LLM. The model needs to generate a response. This inference process — from receiving the prompt to producing the final token — happens in **two distinct phases**:

![prefill-decode.png](./images/02-prefill-decode.png)

**Prefill** includes everything the model does from the moment it receives the input prompt up to the moment it produces the **first output token**.

**Decode** includes everything that happens after that — each subsequent forward pass where the previously generated token is fed back into the model to produce the next one, until generation stops.

These two phases stress the GPU’s compute and memory resources in very different ways.

Now that we’ve defined where each phase begins and ends, let’s look more closely at what happens inside each one.

---

## Prefill: From Prompt to First Token

The **prefill phase** happens first. This is when the model processes your entire input prompt.

Key characteristics of prefill:

- All prompt tokens already exist
- The model can process them **in parallel**
- Attention is computed across the full prompt
- Internal state is initialized for generation

If your prompt is 1,000 tokens long, the model processes all 1,000 tokens in a single forward pass.

Prefill produces two things:

- A prediction for the **first output token**
- A populated **KV cache**, which stores intermediate attention information used later

We will explain the KV cache later in this unit.

The cost of prefill scales primarily with **prompt length**. A 100-token prompt is fast. A very long prompt with a large context window is where this delay becomes noticeable.

Because prefill involves large matrix multiplications and attention over many tokens, it is typically **compute-bound**. The GPU is actively doing math, and extra memory bandwidth would not significantly reduce latency.

---

## Decode: From First Token to Last

Once prefill completes, the model enters the **decode phase**.

Decode is where generation happens:

- One token is generated per step
- Each step depends on all previous tokens
- Steps must run sequentially

Each decode step:

1. Takes the previously generated token
2. Uses the stored KV cache from previous steps
3. Runs a forward pass
4. Produces the next token

<h3>The Good News: Decode Steps Are Cheaper</h3>

Here's an important point: each decode step is **much cheaper** than the initial prefill.

During prefill with 1,000 prompt tokens, the model computes attention across all 1,000×1,000 token pairs. That's over a million attention computations.

During decode, the new token only needs to attend to the existing tokens — not recompute attention among all the existing tokens with each other. If the context is 1,000 tokens, that's just 1,000 attention computations for the new token.

This dramatic reduction is possible because of the **KV cache** (which we'll explore in detail in Lesson 3). The cache stores intermediate attention information from previous tokens, so we don't need to recompute it.

A single decode step might be 10-50x cheaper computationally than the prefill that preceded it.

<h3>The Challenge: Memory Bandwidth Still Dominates</h3>

Despite being computationally cheaper, decode has a different bottleneck.

Decode cost scales with **output length** — how many tokens the model generates in response.

Although each decode step involves less computation than prefill, it still requires loading the **entire model's weights** from HBM into compute units. The amount of math per step is small relative to the amount of data that must be moved.

As a result, decode is usually **memory-bandwidth-bound**. The GPU spends much of its time waiting for weights to transfer rather than performing computation.

This is why reducing weight size (for example, using lower-precision representations like INT8 or INT4) has such a large impact on decode performance — smaller weights mean faster transfers.

---

# How the Bottlenecks Differ by Phase

Now that we’ve seen how prefill and decode work, we can summarize how each phase stresses the GPU.

During **prefill**, the model processes many tokens at once and performs large attention and matrix operations. The GPU spends most of its time doing math.

During **decode**, the model generates one token at a time. Each step requires access to the model’s weights, but involves relatively little computation. The GPU spends more time moving data than computing.

This leads to a clear split:

| Phase   | Dominant Workload         | What Dominates the Time |
| ------- | ------------------------- | ----------------------- |
| Prefill | Processing long prompts   | Compute                 |
| Decode  | Token-by-token generation | Memory bandwidth        |

This distinction is crucial. Optimizations that help one phase often do very little for the other. Understanding which phase dominates your workload tells you where optimization effort actually matters.

---

# Prefill vs Decode in LLM Inference 🎥

In this video, you’ll learn how large language models generate text step by step, what happens before the first token appears, and how different inference stages impact latency and optimization decisions.

[![Watch on YouTube: Prefill vs Decode in LLM Inference](https://img.youtube.com/vi/HRKFa8LIAQg/hqdefault.jpg)](https://www.youtube.com/watch?v=HRKFa8LIAQg)

---

# Common Misconceptions

**"Bigger models are always slower"**

Not proportionally. A 70B model isn't 10x slower than a 7B model. Memory bandwidth is often the bottleneck, and loading 70B weights isn't 10x slower than 7B weights — memory bandwidth scales sub-linearly with model size. Larger models also benefit more from batching.

**"GPU utilization shows efficiency"**

High GPU utilization doesn't mean efficient inference. The GPU might be "busy" loading weights from memory while compute units sit idle. Memory bandwidth utilization is often the better metric for decode-heavy workloads.

**"Longer context = slower generation"**

Context length affects prefill significantly (O(n²) attention), but decode ITL only grows slowly with context. Each decode step attends to more tokens, but the KV cache (Lesson 3) keeps this manageable. A 10K context decode step isn't 10x slower than a 1K context decode step.

---

# Key Takeaways and What’s Next

By now, you should have a clear mental model of how LLM inference works:

- LLMs generate tokens **sequentially**
- Inference unfolds in two phases: **prefill** and **decode**
- “Bound” describes which resource dominates execution time, not total usage
- Prefill is typically **compute-bound**
- Decode is typically **memory-bandwidth-bound**

With this foundation in place, we can move from intuition to evidence.

In the next lesson, you’ll learn the key **inference performance metrics** and how to **measure them correctly**. You’ll build a benchmarking harness that you’ll use throughout the rest of this unit to evaluate inference behavior and optimization techniques.

Understanding comes first. Measurement comes next.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Unit 7 Overview](./01-unit-7-overview-llm-inference-fundamentals-and-optimization.md)

➡️ [Next - Measuring Inference Performance](./03-llm-inference-metrics-benchmarking-performance-correctly.md)

---

## Resources

- [Week 7 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week7)

---

[⬅️ Previous: Unit 7 Overview: LLM Inference Fundamentals and Optimization](./01-unit-7-overview-llm-inference-fundamentals-and-optimization.md) · [📚 Contents](../README.md) · [Next: LLM Inference Metrics: Benchmarking Performance Correctly ➡️](./03-llm-inference-metrics-benchmarking-performance-correctly.md)
