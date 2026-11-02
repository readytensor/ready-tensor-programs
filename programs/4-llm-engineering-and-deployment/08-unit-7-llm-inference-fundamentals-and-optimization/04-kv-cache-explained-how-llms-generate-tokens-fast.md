<!-- Generated from Ready Tensor lesson DT6dL754. Edit the converter, not this file. -->

# KV Cache Explained: How LLMs Generate Tokens Fast

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 7 - LLM Inference Fundamentals & Optimization](./README.md) · Lesson 4 of 10  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-U7L4 KV Cache Explained.webp](./images/04-llmed-u7l4-kv-cache-explained.webp)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Setting Up a Benchmarking Harness](./03-llm-inference-metrics-benchmarking-performance-correctly.md)

➡️ [**Next** - Flash Attention and Paged Attention](./05-flash-attention-explained-how-attention-becomes-fast-on-gpus.md)

---

> [!NOTE]
>
> **The Big Idea Behind Fast Decoding**
>
> Large language models generate text one token at a time — yet they do it fast enough to feel interactive.
>
> </br>
>
> In this lesson, you’ll learn the key trick that makes this fast decoding work: the **KV cache**. We’ll introduce it as the clever optimization it is, show how it dramatically speeds up inference, and then uncover the trade-offs it introduces — especially around memory.\
> </br>
>
> By the end, you’ll learn why the KV cache is one of the core ideas in LLM inference.\
> Understanding the KV cache is essential for everything that follows: Flash Attention, Paged Attention, and continuous batching all interact with it.

---

# Why the KV Cache Exists

In Lesson 1, you learned that LLM inference has two distinct phases:

- **Prefill**: process the entire prompt at once
- **Decode**: generate output tokens one at a time

These two phases behave very differently on modern hardware.

Prefill is **highly parallelizable**. The model processes all prompt tokens simultaneously, and GPUs are extremely good at this kind of dense, parallel computation. As a result, prefill is usually fast and efficient — even for long prompts.

Decode is a different story.

During decode, the model generates **one token at a time**, and each new token depends on everything generated so far. This sequential dependency makes decode much harder to optimize — and it’s where most inference latency comes from.

More importantly, each new token must attend to **all tokens generated so far**.

That means:

- Token 101 attends to tokens 1–100
- Token 102 attends to tokens 1–101
- Token 103 attends to tokens 1–102

As the sequence grows, the amount of work required for attention grows with it.

If the model recomputed everything from scratch at every step, decode would become slower and slower. Long generations would be completely impractical. This is effectively **quadratic work** in sequence length.

Yet in practice, models generate text quickly and consistently.

So something else must be happening.

---

# An Important Observation About Causal Attention

To see what’s going on, we need just a bit of intuition about attention.

![qkv-computations.jpeg](./images/04-qkv-computations.jpeg)

As tokens pass through a transformer layer, each token vector is projected into three vectors:

- **Query (Q)** — what this token is looking for
- **Key (K)** — what this token offers for others to attend to
- **Value (V)** — the information to retrieve if attended

Attention works by comparing the **query of the current token** against the **keys of all tokens seen so far**, and using the resulting weights to combine the corresponding **values**.

At decode step _t_, this means the model needs the query for the current token, along with the keys and values for **all tokens seen so far** — including both the prompt tokens and any previously generated tokens.

Once attention is computed for that step, the query is no longer useful — it answered a one-time question.\
The keys and values are different. Future tokens will continue to attend to them.

In other words, a large part of the work done at each step doesn’t actually change.

---

# The Simple Solution: The KV Cache

At decode step _t_, the model already computed the keys and values for all previous tokens. Those values don’t change, and future tokens will keep needing them.

Once you notice this, the solution is almost obvious.

Instead of recomputing keys and values again and again, we can simply **store them once and reuse them**.

That’s the KV cache.

The KV cache stores exactly what its name suggests: a cache of **Keys and Values**.

For a single prompt and its generated output:

- Each transformer layer maintains its own K cache and V cache
- These caches hold information for all tokens generated so far
- The cache grows as new tokens are produced

Understanding _when_ the cache is populated matters.

<h2>Prefill: Creating the Cache</h2>

When a prompt first enters the model (the prefill phase):

1. All prompt tokens are processed together
2. For each token and each layer, K and V are computed
3. These K and V tensors are stored in the cache

At the end of prefill, the cache already contains entries for the entire prompt.

<h2>Decode: Growing the Cache</h2>

During generation:

1. The model processes **one new token**
2. K and V for that token are computed
3. They are appended to the cache

This repeats one token at a time.

> [!IMPORTANT]
>
> **Append-Only Cache**
>
> An important detail:
>
> **The KV cache is append-only.**\
> Past entries are never modified or recomputed. Attention reads from the full cache, but each decode step writes exactly one new position.

---

# How the KV Cache Changes Decode Performance

Now we can see why the KV cache is such a big deal.

![benefit-of-kv-cache.jpg](./images/04-benefit-of-kv-cache.jpg)

Without caching, generating token _n_ would require recomputing K and V for all _n−1_ previous tokens — at every layer. That's quadratic work in sequence length.

Here's what that means concretely: to generate a 1000-token response, you'd compute the first token's K and V 1000 times, the second token 999 times, the third token 998 times, and so on. Across the entire sequence, that's roughly 500,000 redundant K and V computations — per layer. For a 32-layer model, that's 16 million wasted operations.

With the KV cache:

- K and V are computed once per token
- Future decode steps reuse them via memory reads
- Each step only computes projections for the new token

That same 1000-token generation now requires exactly 1000 K and V computations per layer — a 500x reduction.

This transforms decode from a compute-heavy operation into a much lighter one dominated by **memory access**.

In practice, this is the difference between inference being unusable and inference feeling instant.

The KV cache doesn't just make inference faster — it makes autoregressive generation feasible at all.

---

# The Memory Cost of the KV Cache

Of course, this speedup comes with a trade-off.

The KV cache replaces computation with **memory usage**.

Every generated token adds more data to the cache, and that data lives on the GPU.

A simplified way to think about KV cache memory per token is:

```txt

2 × num_layers × num_kv_heads × head_dim × bytes_per_element

```

The factor of 2 comes from storing both K and V.

Let’s ground this with a real example.

<h2> Example: A Decoder-Only LLM </h2>

Consider a decoder-only model with:

- Layers: 32
- KV heads: 32
- Head dimension: 128
- Precision: FP16 (2 bytes)

```txt
cache_size_per_token = 2 × 32 × 32 × 128 × 2 = 524,288 bytes ≈ 0.5 MB
```

A 4K context would require about 0.5 MB \* 4096 = **2 GB of KV cache** for a single generation.

---

> [!NOTE]
>
> **A Note on Grouped-Query Attention**
>
> In practice, many modern models — including **Llama 3** — use **Grouped-Query Attention (GQA)**, where the number of key–value heads is smaller than the number of attention heads. This can reduce the size of the KV cache, sometimes significantly.

---

# Context Length and the Scaling Wall

Modern models advertise long context lengths — 32K, 128K, even more. Architecturally, they can handle them.

But serving long context in production is expensive.

Consider the decoder-only model from the previous example:

| Context Length | Cache Size (8B model) |
| -------------- | --------------------- |
| 1K             | 0.5 GB                |
| 4K             | 2 GB                  |
| 8K             | 4 GB                  |
| 32K            | 16 GB                 |
| 128K           | 64 GB                 |

As seen above, a single long-context request can consume tens of gigabytes of GPU memory just for the cache.

So while long context is possible, it directly competes with throughput. This tension shows up everywhere in real inference systems.

---

# Effect of Batching on KV Cache Memory

So far, we've looked at KV cache memory for a single request. But production inference systems typically process multiple requests simultaneously through batching.

For KV cache memory, what matters is straightforward: **each request in the batch needs its own cache**.

If you're processing 16 requests simultaneously, you need 16 separate KV caches.

Here's how memory scales:

| Batch Size | KV Cache Memory (4K context, 8B model) |
| ---------- | -------------------------------------- |
| 1          | 2 GB                                   |
| 4          | 8 GB                                   |
| 8          | 16 GB                                  |
| 16         | 32 GB                                  |
| 32         | 64 GB                                  |

The memory required for the KV cache grows linearly with batch size.

For a 40GB GPU running an 8B model, the model weights might take 16GB (in FP16), leaving around 24GB for KV cache. That's enough for about 12 concurrent requests at 4K context - and the KV cache, not the model size, is what limits your capacity.

> [!NOTE]
>
> **A Note on Inference Batching**
>
> Batching in inference works differently than batching in training. In training, a batch is a fixed set of samples that start together and finish together. In inference, requests arrive independently and complete at different times - but while they're active, they're processed together for efficiency.
>
> We'll cover the mechanics of continuous batching in detail in Lesson 6. For now, just understand that multiple requests can be processed concurrently.

---

# Fragmentation and the Need for Smarter Cache Management

Up to this point, we’ve assumed KV cache memory is clean and contiguous.

In reality, requests arrive at different times, have different prompt lengths, and finish at different moments. KV cache memory is constantly being allocated and freed.

Over time, this leads to **fragmentation**:

- You may have plenty of free memory overall
- But not in usable contiguous blocks

At that point, new requests can’t be served — even though the GPU technically has space.

This is one of the biggest practical challenges of KV cache usage, and it’s exactly the problem that **Paged Attention** is designed to solve. We cover it in Lesson 5 in this unit.

---

# Video Walkthrough 🎥: KV Cache in Practice

This video walks through how the KV cache works in practice. You’ll see why the first generated token is slow, how prefill and decode differ, and how caching past key–value tensors avoids recomputing attention at every step.

The walkthrough includes a concrete PyTorch + Transformers example comparing inference **with and without KV cache**, showing real runtime and GPU memory behavior as context length grows.

[![Watch on YouTube: KV Cache Explained](https://img.youtube.com/vi/hafEw3bEu8E/hqdefault.jpg)](https://www.youtube.com/watch?v=hafEw3bEu8E)

---

# KV Cache Lifecycle and What Comes Next

It helps to think of the KV cache as a living object tied to each generation:

- Created during prefill
- Grows token by token during decode
- Freed when generation completes
- Sometimes moved or saved if execution is paused or preempted

Understanding this lifecycle is essential for everything that follows.

With the KV cache in place, the next question is how to make attention itself faster and more scalable.

In the next lesson, we’ll cover **Flash Attention** — kernel-level optimizations that dramatically speed up attention, especially during prefill.

After that, we’ll return to the KV cache problem with **Paged Attention**, which fixes fragmentation and unlocks scalable batching. Later, we’ll see how **continuous batching** uses the KV cache to keep GPUs busy across many concurrent generations.

All of these techniques build on the foundation you now have.

Let’s keep going.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Setting Up a Benchmarking Harness](./03-llm-inference-metrics-benchmarking-performance-correctly.md)

➡️ [**Next** - Flash Attention and Paged Attention](./05-flash-attention-explained-how-attention-becomes-fast-on-gpus.md)

---

## Resources

- [Week 7 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week7)

---

[⬅️ Previous: LLM Inference Metrics: Benchmarking Performance Correctly](./03-llm-inference-metrics-benchmarking-performance-correctly.md) · [📚 Contents](../README.md) · [Next: Flash Attention Explained: How Attention Becomes Fast on GPUs ➡️](./05-flash-attention-explained-how-attention-becomes-fast-on-gpus.md)
