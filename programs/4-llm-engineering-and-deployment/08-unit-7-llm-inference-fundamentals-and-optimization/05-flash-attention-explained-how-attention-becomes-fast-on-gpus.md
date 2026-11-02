<!-- Generated from Ready Tensor lesson YaSTNMMz. Edit the converter, not this file. -->

# Flash Attention Explained: How Attention Becomes Fast on GPUs

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 7 - LLM Inference Fundamentals & Optimization](./README.md) · Lesson 5 of 10  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-U7L5 Flash Attention Explained-v2.webp](./images/05-llmed-u7l5-flash-attention-explained-v2.webp)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - KV Cache](./04-kv-cache-explained-how-llms-generate-tokens-fast.md)

➡️ [**Next** - Paged Attention](./06-paged-attention-for-llm-inference-efficient-kv-cache-memory.md)

---

> [!NOTE]
>
> # Solving the Attention Bottleneck
>
> By now, you’ve seen that **attention** sits at the heart of transformer models — and that it often becomes the dominant bottleneck during inference, especially for long prompts.
>
> What’s not obvious yet is _why_.\
> </br>
>
> Attention isn’t slow because the math is hard.\
> It’s slow because **the way attention is usually computed clashes badly with how GPUs move data**.\
> </br>
>
> In this lesson, we’ll peel that apart step by step.\
> </br>
>
> We’ll start with how attention is defined mathematically. Then we’ll look at how that computation actually runs on a GPU. Once the bottleneck is obvious, Flash Attention will stop feeling like a clever trick and start feeling like the only reasonable solution.\
> </br>
>
> By the end, you’ll understand exactly what Flash Attention does, why it works, and why it became a default optimization in modern LLM systems.

---

# Attention, Step by Step

Let’s begin with the attention mechanism itself.

For a sequence of tokens, the model constructs three matrices:

- Queries ($Q$)
- Keys ($K$)
- Values ($V$)

If your sequence length is `n` and your embedding dimension is `d`, then $Q$, $K$, and $V$ all have shape `n × d`.

Attention is computed in three conceptual steps.

First, we compute attention scores:

$$
S = Q K^{\top}
$$

Each row of $S$ corresponds to one token. Each column corresponds to another token in the sequence. Every cell is a dot product between a query and a key.

Next, we normalize those scores using softmax:

$$
\quad A = \mathrm{softmax}(S)
$$

This turns raw scores into probabilities — attention weights that sum to 1 across each row.

Finally, we use those weights to compute a weighted sum of the value vectors:

$$
\quad O = A V
$$

That’s the attention output.

We’re intentionally leaving out a few details here — scaling, dropout, causal masking, multi-head attention — not because they’re unimportant, but because they don’t change the core performance story.

---

# Where the Problem Starts

The trouble begins with the matrix $S = Q K^{\top} $.

![attention-matrix.png](./images/05-attention-matrix.png)

If your sequence length is 8, $S$ is an 8 × 8 matrix. That’s easy to reason about.

But if your prompt is 4,096 tokens long, $S$ is a 4,096 × 4,096 matrix — over 16 million values.

This matrix:

- has to be computed,
- has to be stored,
- has to be read again for softmax,
- and has to be read yet again to compute the final output.

Even though each individual operation is cheap, the **amount of data involved grows quadratically with sequence length**.

This is why attention becomes expensive long before the rest of the model does.

---

# What This Looks Like on a GPU

Now let’s look at how this computation runs on real hardware.

From earlier lessons, you already know that GPUs have a memory hierarchy.

![sram-vs-hbm-memory-v2.webp](./images/05-sram-vs-hbm-memory-v2.webp)

Large tensors like $Q$, $K$, and $V$ live in **HBM**, the GPU’s main memory. HBM is large, but accessing it is relatively slow.

The GPU’s compute cores operate on data stored in **on-chip SRAM** — shared memory and registers that are extremely fast but very limited in size.

Here’s what a standard attention implementation does:

![standard-attention-3-passes.jpeg](./images/05-standard-attention-3-passes.jpeg)

First, blocks of $Q$ and $K$ are loaded from HBM into the compute cores. The dot products are computed, and the resulting attention scores are written back out to HBM as the matrix $S$.

Next, the matrix $S$ is loaded back from HBM so that softmax can be applied row by row. The resulting attention weights $A$ are written back to HBM.

Finally, $A$ and $V$ are loaded from HBM, multiplied together, and the output $O$ is written back to memory.

The data travels back and forth between HBM and the compute cores multiple times.

This is the real bottleneck.

The GPU isn’t struggling to do the math — it’s **waiting on memory**.

---

# How GPUs Want to Compute: Tiling

GPUs are happiest when data stays close to the compute units. This is where tiling comes in.

Instead of operating on entire matrices at once, we break them into small blocks — tiles — that fit into on-chip SRAM. Those tiles are loaded once, reused many times, and then discarded.

Matrix multiplication works beautifully with tiling. If you split Q into row blocks and K into column blocks, you can compute each piece of S independently and place it in the right position—like assembling a puzzle. The partial products accumulate naturally, and the final result is mathematically identical to multiplying the full matrices at once.

By reusing small chunks of data locally, we dramatically reduce the number of expensive global memory accesses.

Since $S = Q K^{\top}$ is just matrix multiplication, it seems like tiling should solve our problem.

But there’s still a catch.

---

# Why Softmax Gets in the Way

Softmax looks innocent, but it hides a serious implementation challenge.

Softmax is defined as:

$$
\mathrm{softmax}(x_i) = \frac{\exp(x_i)}{\sum_j \exp(x_j)}
$$

In practice, we compute a numerically stable version by subtracting the maximum value in the row before exponentiating.

That means computing softmax requires three logical steps:

1. Find the maximum value
2. Compute the sum of exponentials after subtracting the maximum
3. Normalize each element

Each of these steps normally requires a full pass over the data.

For large attention matrices, that means more reads from HBM — exactly what we’re trying to avoid.

At first glance, softmax seems to require the _entire row_ of attention scores to be available at once.

---

# The Key Insight: Online Softmax

Here’s the insight that unlocks Flash Attention.

Softmax doesn’t actually need to see all values at once.

Instead, we can compute it **incrementally**.

As we process scores in chunks, we maintain two running quantities:

- the maximum value seen so far
- the running sum of exponentials (adjusted for numerical stability)

When a new chunk arrives, we update these values and continue.

This approach is called **online softmax**.

It reduces softmax from a multi-pass operation over a large matrix to a streaming computation that doesn’t require storing all intermediate results.

That single idea changes everything.

---

> [!NOTE]
>
> **A Simple Example**
>
> <h2> Online Softmax Through an Example </h2>
>
> The solution is to track two things as we process each chunk:
>
> 1. **The maximum value seen so far** — needed because we subtract the max from all scores before computing exp() (this prevents numerical overflow)
> 2. **A running sum of exp() values** — this will become our denominator
>
> Let's process `[2, 4, 3]` in two chunks: first `[2]`, then `[4, 3]`.
>
> **Step 1: Process first chunk `[2]`**
>
> - Max so far: 2
> - Running sum: exp(2 - 2) = exp(0) = 1
>
> **Step 2: Process second chunk `[4, 3]`**
>
> - New chunk max: 4
> - New overall max: max(2, 4) = 4
>
> Here's the trick: our old sum was computed with max=2, but now max=4. We need to adjust:
>
> - Old sum correction: 1 × exp(2 - 4) = 1 × exp(-2) = 0.135
> - Add new chunk: exp(4 - 4) + exp(3 - 4) = 1 + 0.368 = 1.368
> - Total sum: 0.135 + 1.368 = 1.503
>
> **Verify it's correct:**
>
> The normal way: exp(2-4) + exp(4-4) + exp(3-4) = 0.135 + 1 + 0.368 = 1.503 ✓
>
> We got the same total sum of exponentials without ever having all three numbers in memory at once.

---

# Flash Attention: Putting It All Together

Flash Attention combines two ideas:

- tiling to keep data in on-chip memory
- online softmax to avoid materializing large matrices

Instead of computing the full attention matrix, Flash Attention works like this:

For a small block of queries, we loop over blocks of keys and values. For each block, we compute partial dot products, update the online softmax state, and accumulate the weighted sum of values — all while the data stays on-chip.

At no point do we write the full $Q K^{\top}$ matrix to HBM.\
At no point do we store the full attention weight matrix.

The final output is **exactly the same** as standard attention. Nothing is approximated. Only the execution strategy changes.

This turns attention from a memory-bound operation into an efficient, GPU-friendly kernel.

---

# Flash Attention in Code Structure

Here's simplified pseudocode that shows how Flash Attention actually works.

The key insight to watch for: **we never create the full attention matrix**. Instead, we loop over small tiles and maintain running statistics.

```python
"""Flash Attention in Pseudocode Structure"""

# For each block of queries:
for Q_tile in split_into_tiles(Q):

    # Initialize running state for this query block
    max_score = -infinity
    sum_exp = 0
    output_accum = zeros

    # For each block of keys and values:
    for K_tile, V_tile in zip(split_into_tiles(K), split_into_tiles(V)):

        # Compute partial attention scores (this tile only)
        scores = Q_tile @ K_tile.T  # small matrix, fits on-chip

        # Update running maximum
        new_max = max(max_score, max(scores))

        # Rescale previous sum and add new exponentials
        sum_exp = sum_exp * exp(max_score - new_max) + sum(exp(scores - new_max))
        max_score = new_max

        # Accumulate weighted values (also rescaled)
        output_accum = output_accum * exp(old_max - new_max) + exp(scores - new_max) @ V_tile

    # Normalize the accumulated output
    output[Q_tile_idx] = output_accum / sum_exp
```

Notice what's happening:

- **One pass**: We compute scores, apply softmax, and multiply by values all in the same loop
- **No large matrices**: The `scores` matrix is tiny — just one tile's worth of dot products
- **Everything stays on-chip**: We never write intermediate results to HBM
- **Exact computation**: The final output is mathematically identical to standard attention

This is why Flash Attention is both **fast** and **memory-efficient**. By fusing three operations into one pass and keeping data on-chip, we eliminate the memory bandwidth bottleneck entirely — while computing exactly the same result.

---

# Why This Matters in Practice

Flash Attention dramatically reduces memory traffic:

Standard attention moves O(n²) data through memory.\
Flash Attention reduces this to O(n).

The result is:

- much faster prefill for long prompts
- lower memory usage
- better GPU utilization
- practical long-context models

This optimization is so effective that Flash Attention — and newer versions like FlashAttention-2 and FlashAttention-3 — are now standard in modern LLM frameworks.

---

> [!NOTE]
>
> **&#x20;Further Reading**
>
> Flash Attention was introduced in the paper:\
> </br>
>
> **FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness**\
> Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré (2022)\
> </br>
>
> The paper formalizes the ideas you saw in this lesson — tiling, online softmax, and IO-aware kernel design — and shows how they lead to large real-world speedups on modern GPUs.\
> </br>
>
> You don’t need to read the paper to use Flash Attention in practice, but it’s a great reference if you want to see the full technical details, proofs of correctness, and performance benchmarks.

---

# The Big Picture

Flash Attention exists because attention, as traditionally implemented, is fundamentally mismatched with GPU hardware.

By rethinking _how_ attention is computed — not _what_ it computes — Flash Attention eliminates unnecessary memory movement and unlocks performance that was always theoretically available.

In the next lesson, we’ll look at what happens once attention becomes fast — and why **managing the KV cache efficiently** becomes the next major bottleneck in large-scale inference systems.

Let’s keep going.

---

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - KV Cache](./04-kv-cache-explained-how-llms-generate-tokens-fast.md)

➡️ [**Next** - Paged Attention](./06-paged-attention-for-llm-inference-efficient-kv-cache-memory.md)

---

## Resources

- [Week 7 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week7)

---

[⬅️ Previous: KV Cache Explained: How LLMs Generate Tokens Fast](./04-kv-cache-explained-how-llms-generate-tokens-fast.md) · [📚 Contents](../README.md) · [Next: Paged Attention for LLM Inference: Efficient KV Cache Memory Management ➡️](./06-paged-attention-for-llm-inference-efficient-kv-cache-memory.md)
