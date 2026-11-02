<!-- Generated from Ready Tensor lesson 3T9RbcIN. Edit the converter, not this file. -->

# Paged Attention for LLM Inference: Efficient KV Cache Memory Management

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 7 - LLM Inference Fundamentals & Optimization](./README.md) · Lesson 6 of 10  
**Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-U7L6 Paged Attention for LLM Inference.webp](./images/06-llmed-u7l6-paged-attention-for-llm-inference.webp)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Flash Attention Explained](./05-flash-attention-explained-how-attention-becomes-fast-on-gpus.md)

➡️ [**Next** - Post Training Quantization](./07-post-training-quantization.md)

---

> [!NOTE]
>
> **Why Paged Attention Exists**
>
> Techniques like the KV cache and Flash Attention make single-request inference fast — but they don’t solve what happens when **many requests share the same GPU**.\
> </br>
>
> In production, each active request holds its own KV cache, grows to a different length, and finishes at a different time. Over time, GPU memory becomes fragmented and inefficient, even when plenty of memory appears to be free.\
> </br>
>
> Paged Attention fixes this by changing **how KV cache memory is allocated**. Instead of reserving large contiguous regions up front, it allocates fixed-size blocks on demand, allowing memory to be reused efficiently across many active requests.\
> </br>
>
> In this lesson, you’ll learn why naive KV cache allocation fails in serving systems and how Paged Attention enables efficient, high-throughput LLM inference.

---

# Why KV Cache Becomes a Bottleneck in Serving

Up to this point, it’s been reasonable to think about inference one request at a time. You send a prompt, the model runs prefill, then decode generates tokens until the answer is done.

That mental model breaks down in production.

Real systems serve **many users at once**. At any moment, a GPU might be holding active conversations from dozens of requests — each at a different stage of generation, each with a different context length.

The KV cache makes decode fast, but it also introduces a new constraint:\
**every active request needs its own KV cache memory, and that memory grows over time**.

At scale, the limiting factor is no longer compute or attention math. It’s whether you can **fit all those KV caches into GPU memory efficiently**.

---

# The Naive KV Cache Allocation Model

Most straightforward implementations allocate KV cache like this:

- When a request starts, reserve memory for its maximum allowed context
- Store all keys and values contiguously
- Free the entire region when the request finishes

This works fine when you’re running a single request. It even works for a handful of concurrent requests.

But real serving traffic is messy.

Some requests end quickly. Others generate thousands of tokens. You don’t know in advance how long a conversation will be — so systems often reserve space for the **worst case**.

To see why this becomes a problem, let’s use a realistic model.

Suppose we’re serving **LLaMA 3 8B**.

Because LLaMA 3 uses **grouped-query attention (GQA)**, its KV cache is smaller than older models — but it’s still large. With FP16 or BF16 KV cache:

- KV cache per token ≈ **128 KB**
- Maximum context length = **8,192 tokens**
- KV cache per request ≈ **1 GB**

That’s _one gigabyte_ of KV cache for a single worst-case request.

Now imagine four active requests:

| Request | Tokens Used | KV Used  | KV Reserved |
| ------- | ----------- | -------- | ----------- |
| A       | 600         | \~75 MB  | \~1 GB      |
| B       | 1,200       | \~150 MB | \~1 GB      |
| C       | 7,900       | \~990 MB | \~1 GB      |
| D       | 2,000       | \~250 MB | \~1 GB      |

Even though only about **1.4 GB** of KV cache is actually in use, the system has reserved **4 GB**.

Most of that memory is empty — but it’s unavailable to other requests.

![naive_kv_cache_allocation.jpeg](./images/06-naive-kv-cache-allocation.jpeg)

As requests finish and new ones arrive, this leads to **fragmentation**: free memory exists, but not in the right shape or size to be reused efficiently. Over time, GPU memory utilization drops, concurrency is capped, and throughput suffers — even though plenty of memory appears to be free.

This is the core problem Paged Attention addresses.

---

# The Core Insight: Non-Contiguous KV Cache

The breakthrough behind Paged Attention is surprisingly simple.

**Attention does not require KV cache to be stored contiguously in memory.**

What attention needs is:

- The keys and values for all previous tokens
- Accessed in the correct logical order

How those tokens are laid out physically in memory doesn’t matter.

This mirrors a classic idea from operating systems: **virtual memory**.

Programs think they have a contiguous address space, but under the hood, memory is broken into fixed-size pages scattered across physical RAM. A page table keeps track of where everything actually lives.

Paged Attention applies the same idea to KV cache.

---

# How Paged Attention Works

![paged-attention.jpeg](./images/06-paged-attention.jpeg)

Instead of allocating one large KV cache per request, Paged Attention:

- Divides KV cache into **fixed-size blocks** (pages)
- Allocates blocks **only when needed**
- Tracks block ownership with a **page table**
- Allows blocks to live anywhere in GPU memory

Let’s make that concrete.

Assume:

- Block size = 16 tokens
- Each block stores keys and values for those tokens

A request generating 100 tokens doesn’t need space for 8,000 tokens. It only needs 7 blocks.

A longer request simply allocates more blocks as it grows.

Here’s a simplified view of a page table:

```txt

Request A:
logical block 0 → physical block 17
logical block 1 → physical block 03
logical block 2 → physical block 81

```

Those physical blocks might be scattered across memory, but the **logical order is preserved by the page table**.

When attention runs, the kernel follows this mapping to gather the correct KV blocks. The attention math itself is unchanged.

---

<h2> A Conceptual Allocator</h2>

At a high level, allocation looks like this:

```python
BLOCK_SIZE = 16  # tokens per block

free_blocks = set(all_blocks)
page_table = {}  # (request_id, logical_block) -> physical_block

def allocate_token(request_id, token_index):
    logical_block = token_index // BLOCK_SIZE

    if (request_id, logical_block) not in page_table:
        block = free_blocks.pop()
        page_table[(request_id, logical_block)] = block

    return page_table[(request_id, logical_block)]
```

There’s no pre-reservation. Memory is allocated incrementally, exactly as tokens are generated.

When a request finishes, its blocks are returned to the free pool and can be reused immediately.

---

# Paged Attention Benefits and Trade-offs

Once KV cache is block-based and dynamically allocated, several problems disappear:

- **Minimal memory waste**: at most one partially filled block per request
- **No fragmentation**: all blocks are interchangeable
- **Stable memory usage** over long-running workloads
- **More simultaneous active requests** on the same GPU

Paged Attention turns KV cache from a liability into a manageable resource.

Yet, there are trade-offs.

Following a page table introduces a small amount of overhead compared to reading a single contiguous memory region. In isolation, this can slightly increase per-token latency.

In practice, the trade-off looks like this:

| Aspect                  | Without Paging | With Paging     |
| ----------------------- | -------------- | --------------- |
| Memory utilization      | Low            | Near optimal    |
| Max concurrent requests | Limited        | Much higher     |
| Per-token latency       | Baseline       | Slightly higher |
| Overall throughput      | Lower          | 2–4× higher     |

For serving systems, throughput and stability matter far more than tiny per-token differences. That’s why paging is almost always worth it.

---

# Paged Attention in Modern Serving Systems

Paged Attention is now a standard component of high-performance LLM servers.

Frameworks like **vLLM**, **TGI**, and **SGLang** rely on it to manage KV cache efficiently under real traffic.

It’s important to keep roles clear:

- **KV cache** avoids recomputation
- **Flash Attention** optimizes attention computation
- **Paged Attention** optimizes KV cache memory usage

Paged Attention doesn’t make attention faster. It makes **serving feasible at scale**.

---

> [!NOTE]
>
> **Beyond Basic Memory Management**
>
> Paged Attention's block-based architecture enables some additional optimizations used in production systems:
>
> - **Prefix caching**: Multiple requests can share KV blocks for identical prompt prefixes (like system prompts)
> - **Copy-on-write**: In beam search, candidate sequences can share blocks until they diverge
>
> These techniques push memory efficiency even further, but explaining them properly requires context beyond this lesson. If you're curious, they're worth looking up once you understand the core paging mechanism.

---

# Key Takeaways

Paged Attention is a **serving-time optimization**, not a training trick.

It solves the memory fragmentation and over-allocation problems that appear when many requests share a GPU. By allocating KV cache in fixed-size blocks and mapping them dynamically, it enables high utilization, stable performance, and significantly higher throughput.

If Flash Attention makes attention fast, Paged Attention makes it sustainable.

In the next lessons, we’ll build on this foundation and look at additional techniques that push serving efficiency even further.

---

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Flash Attention Explained](./05-flash-attention-explained-how-attention-becomes-fast-on-gpus.md)

➡️ [**Next** - Post Training Quantization](./07-post-training-quantization.md)

---

---

[⬅️ Previous: Flash Attention Explained: How Attention Becomes Fast on GPUs](./05-flash-attention-explained-how-attention-becomes-fast-on-gpus.md) · [📚 Contents](../README.md) · [Next: Post-Training Quantization ➡️](./07-post-training-quantization.md)
