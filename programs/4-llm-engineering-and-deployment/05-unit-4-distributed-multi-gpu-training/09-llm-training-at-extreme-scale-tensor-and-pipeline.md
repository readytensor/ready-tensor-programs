<!-- Generated from Ready Tensor lesson 7J4tCi8e. Edit the converter, not this file. -->

# LLM Training at Extreme Scale: Tensor and Pipeline Parallelism

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 4 - Distributed (Multi-GPU) Training](./README.md) · Lesson 9 of 9  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk4-L8-Advanced-Parallelism-v2.jpeg](./images/09-llmed-wk4-l8-advanced-parallelism-v2.jpeg)

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous -Axolotl for Reproducible LLM Training](./08-axolotl-for-reproducible-llm-training-configuration-driven.md)

➡️ [Next - Week 5 Overview](../06-unit-5-model-evaluation-and-testing/01-unit-5-overview-evaluating-and-publishing-fine-tuned-llms.md)

---

<br>

> [!NOTE]
>
> **The Final Piece: Scaling Beyond FSDP and ZeRO**
>
> You've learned Data Parallelism with DDP, and Model Parallelism with FSDP and DeepSpeed ZeRO. These techniques can efficiently train models up to 70B parameters across multiple GPUs.
>
> </br>
>
> But what happens when you need to go bigger? How did Meta train LLaMA-2 70B across hundreds of GPUs? How did OpenAI train GPT-3 with 175 billion parameters?
>
> </br>
>
> This lesson introduces **Tensor Parallelism** and **Pipeline Parallelism**—the final strategies in the parallelism toolkit. You'll understand how they work, when they're needed, and how they combine with data and model parallelism to create **3D Parallelism** for extreme-scale training.
>
> </br>
>
> This is awareness-level knowledge—you probably won't implement these techniques for training or fine-tuning LLMs unless you are working at one of the leading AI research labs or large-scale AI companies, but understanding them completes your mental model of how massive models are actually trained.

---

> [!NOTE]
>
> **Building on What You've Learned**
>
> If you completed the optional lesson on [Distributed Training Fundamentals](./04-distributed-training-fundamentals-how-gpus-communicate-and.md) earlier this week, you'll recognize the communication patterns we discuss here—all-gather, reduce-scatter, and the importance of NVLink vs InfiniBand. If you skipped it, don't worry—we'll explain what you need to know as we go.

---

# The Limits of Data and Model Sharding

By this point in Week 4, you've seen how far **data parallelism** (DDP) and **model sharding techniques** (FSDP, ZeRO) can take you. They let you train models that are far too big for a single GPU by slicing parameters, gradients, and optimizer states across multiple devices.

But even these strategies eventually hit a wall—and it's not just about model size.

## The Communication Bottleneck

Here's what happens with FSDP and ZeRO: before computing each layer, all GPUs must **gather** the full parameters for that layer (all-gather operation). After computation, gradients are **scattered** back (reduce-scatter operation).

This pattern happens on **every forward and backward pass**, and it works beautifully within a single node where GPUs communicate via **NVLink** at 600+ GB/s.

But when you scale across **multiple nodes**, that communication happens over **InfiniBand** at \~200 GB/s—a **3x slowdown minimum** that compounds as you add more nodes.

## Where FSDP and ZeRO Hit Their Limits

As you scale to dozens or hundreds of nodes:

**Communication time dominates**: The all-gather and reduce-scatter operations take longer than the actual computation. You spend more time moving data than training.

**Network becomes the bottleneck**: Cross-node bandwidth is fundamentally slower than intra-node. Adding more nodes amplifies the problem rather than solving it.

**Scaling efficiency collapses**: Training on 64 GPUs might only be 2x faster than 32 GPUs, not the 4x you'd expect. The returns diminish rapidly.

**Individual layers can still be too large**: Even with sharding, if a single layer's parameters or activations are enormous, you hit memory limits.

You can't just throw a thousand GPUs running FSDP at a 405B parameter model and expect linear scaling. The communication patterns aren't designed for that.

This is where **Pipeline Parallelism** and **Tensor Parallelism** come in—they use **different communication patterns** optimized for multi-node clusters and extreme scale.

---

# Pipeline Parallelism: Layer-Wise Model Splitting

Imagine the Transformer not as a block of dense computation but as a tall stack of layers:

```txt

Layer 1
Layer 2
Layer 3
...
Layer N

```

Pipeline parallelism simply says:

> “Let’s give a different slice of these layers to different GPUs.”

For example:

```txt

GPU0 → Layers 1–6
GPU1 → Layers 7–12
GPU2 → Layers 13–18
GPU3 → Layers 19–24

```

During a forward pass, the activations flow from GPU0 → GPU1 → GPU2 → GPU3 using **point-to-point send/recv operations**.

During the backward pass, gradients flow in reverse using the same pattern.

## The Pipeline Problem: Bubbles

There’s a catch.\
If the batch has only one sample, only one GPU is working at a time:

- GPU0 starts processing layer 1
- GPU1 is idle
- GPU2 is idle
- GPU3 is idle

This is painfully inefficient.

## Microbatching to the Rescue

To keep all GPUs busy, you split the batch into many **microbatches**, so while GPU0 processes microbatch 4, GPU1 processes microbatch 3, GPU2 processes microbatch 2, and GPU3 works on microbatch 1.

This creates a “pipeline” where each GPU is busy almost all the time.

<h3> Pros </h3>

- Allows layers that don't fit on one GPU to be distributed
- Scales well in depth-heavy models
- Conceptually straightforward

<h3> Cons </h3>

- Pipeline bubbles reduce efficiency
- Microbatching increases memory pressure
- Model must be divisible into chunkable stages

Pipeline parallelism solves the “**the model is too tall**” problem.

But what if the problem isn’t height—it’s width?

---

# Tensor Parallelism: Intra-Layer Computation Splitting

Sometimes a single layer is so large that **even one Transformer block** doesn’t fit on a single GPU.

This happens when:

- the FFN matrices are enormous
- the attention projections are huge
- the hidden dimensions are extremely wide

Tensor parallelism splits computation _inside_ a layer.

---

<h3> Example: Splitting a Feed-Forward Layer </h3>
Consider this simple example: 

![tp-example.png](./images/09-tp-example.png)

We would like to achieve the required matrix multiplication between X and Y using tensor parallelism.

We can achieve it by partitioning by rows or columns.

Here's how to perform column-based tensor parallelism over 2 GPUs.

![tp-column-parallelism-example.png](./images/09-tp-column-parallelism-example.png)

We partition matrix Y by its columns, perform the partial matrix multiplication, and then concatenate the results.

We can achieve the same result by partitioning along the rows of Y as follows:

![tp-row-parallelism-example.png](./images/09-tp-row-parallelism-example.png)

In this method, we partition both X and Y as shown, perform partial matrix multiplications, and then sum the resulting matrices element-wise.

<h3> Why This Works </h3>

Transformer blocks are naturally modular:

- Attention heads can be distributed across GPUs
- FFN layers can be partitioned by columns or rows
- Softmax and normalization operations are lightweight
- The communication pattern is repetitive and predictable

## The Catch: High-Speed Interconnect Required

Tensor parallelism requires **extremely fast GPU-to-GPU communication**—specifically, the NVLink/NVSwitch speeds you get within a single node.

Why? Because all-reduce and all-gather operations happen **inside every matrix multiply**—hundreds of times per forward and backward pass. Even small communication latencies compound quickly at that frequency.

This is why tensor parallelism almost always stays within a single node, where GPUs can communicate at 600-900 GB/s via NVLink. Cross-node communication via InfiniBand (\~200 GB/s) simply isn't fast enough.

---

Tensor parallelism solves the “**the layer is too wide**” problem.

But in frontier models, both problems exist—layers are too tall _and_ too wide.

That leads to the final form of parallelism used by GPT-3 scale systems.

---

# 3D Parallelism: Combining Data, Pipeline, and Tensor

Once you're in the hundreds-of-billions-parameter regime, no single strategy is enough. At this scale, your training setup must satisfy:

- **Memory limits** → shard weights, activations, and optimizer states
- **Compute limits** → distribute matrix multiplies
- **Network limits** → coordinate data across nodes
- **Throughput targets** → keep thousands of GPUs busy

You need to combine:

- **Data parallelism** → replicate across nodes
- **Pipeline parallelism** → split layers vertically
- **Tensor parallelism** → split layers horizontally

This gives you **3D parallelism**—a powerful grid that looks like:

```
Data Parallel Group
   ├── Pipeline Stage 0
   │      ├── Tensor Shard 0
   │      ├── Tensor Shard 1
   │      └── Tensor Shard 2
   └── Pipeline Stage 1
          ├── Tensor Shard 0
          ├── Tensor Shard 1
          └── Tensor Shard 2

```

This is how GPT-3, PaLM, and LLaMA pretraining work.

---

# Real-World Examples

**GPT-3 (175B parameters)**:

- Trained using a combination of model parallelism and data parallelism
- Used specialized infrastructure with high-bandwidth interconnects

**LLaMA-2 70B**:

- Meta used a cluster of A100 GPUs with 3D parallelism
- Tensor parallelism within nodes, pipeline across nodes, data parallelism for throughput

**Megatron-Turing NLG (530B parameters)**:

- Microsoft and NVIDIA's collaboration
- Used Megatron-LM framework with full 3D parallelism
- Trained on thousands of GPUs

These aren't just academic exercises—this is how frontier models are actually built.

---

# Frameworks for Extreme Scale: Megatron-LM, DeepSpeed, and Beyond

Two dominant frameworks implement advanced parallelism:

## Megatron-LM

Developed by NVIDIA. Famous for:

- Tensor parallelism
- Pipeline parallelism
- Highly optimized fused kernels
- Training large models like Megatron-Turing NLG

## DeepSpeed (and DeepSpeed-Megatron)

Developed by Microsoft. Known for:

- ZeRO (memory-efficient data parallelism)
- Pipeline parallelism
- Integration with Megatron for full 3D parallelism
- Used in BLOOM (176B), GPT-NeoX, and others

These frameworks are powerful—but also complex.

They involve:

- Multi-node launch systems
- Custom kernels
- Tight hardware coupling
- Very careful configuration
- Deep debugging and distributed traces

This is **not** everyday engineering work.\
But it _is_ essential to understand how modern foundation models are trained.

---

> [!WARNING]
>
> **Configuration Complexity**
>
> Fair warning: these frameworks are not plug-and-play.
>
> Setting up 3D parallelism requires:
>
> - Careful cluster configuration (node topology, interconnects)
> - Extensive hyperparameter tuning (micro-batch sizes, pipeline schedules)
> - Deep understanding of memory vs communication trade-offs
> - Significant engineering effort
>
> This is why most organizations don't use these techniques unless they're training models at truly extreme scales.

---

# When Do You Actually Need Advanced Parallelism?

Let's be direct: for most LLM fine-tuning scenarios, you **don't need Pipeline or Tensor Parallelism**.

Here's a practical decision tree:

<h2> You Probably Don't Need It If: </h2>

- You're fine-tuning models ≤13B parameters with LoRA or QLoRA
- You're doing full fine-tuning on models ≤7B with FSDP or ZeRO
- You have 4-8 high-end GPUs (A100s, H100s) on a single node
- You're working on applied projects, not model pre-training

**What to use instead**: DDP for small models, FSDP or ZeRO-2/3 for larger ones.

---

<h2> You Might Need It If: </h2>

- You're doing **full fine-tuning** on models **70B+** parameters
- You're training across **multiple nodes** (16+ GPUs distributed across machines)
- You're working in a research lab pushing the boundaries of model scale
- You're pre-training models from scratch at large scales

**What to use**: Start with FSDP or ZeRO-3, then add Pipeline Parallelism if needed. Only add Tensor Parallelism if layers are too large even with model parallelism.

---

<h2> You Definitely Need It If: </h2>

- You're pre-training models **100B+ parameters**
- You have access to hundreds or thousands of GPUs
- You're working at companies like Meta, OpenAI, Anthropic, Google
- You're conducting frontier research requiring extreme-scale experimentation

**What to use**: Full 3D Parallelism with Megatron-LM or Megatron-DeepSpeed.

---

> [!NOTE]
>
> **Reality Check: Most Engineers Don't Touch This**
>
> The vast majority of LLM engineering work happens at smaller scales where FSDP and ZeRO are more than sufficient.
>
> Pipeline and Tensor Parallelism are specialized tools for specialized scenarios. Understanding how they work makes you a more knowledgeable engineer—but you won't necessarily implement them unless you're working on frontier-scale training.
>
> That's perfectly fine. Knowing when _not_ to use a tool is just as valuable as knowing how to use it.

---

# Your Next Step

That's Week 4 complete.

You've covered the full spectrum of scaling strategies: from single-GPU memory optimization to multi-GPU data parallelism to model parallelism with FSDP and ZeRO, all the way to advanced pipeline and tensor parallelism for extreme scales.

Next week, we shift focus to **model evaluation**—the critical process of measuring whether your fine-tuning actually worked.

You'll learn how to:

- Track basic metrics during training (loss, perplexity)
- Run standardized benchmarks with `lm-evaluation-harness`
- Build custom evaluation frameworks for domain-specific tasks
- Detect when models fail in unexpected ways

Evaluation is where theory meets reality. Let's go see how your models actually perform.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous -Axolotl for Reproducible LLM Training](./08-axolotl-for-reproducible-llm-training-configuration-driven.md)

➡️ [Next - Week 5 Overview](../06-unit-5-model-evaluation-and-testing/01-unit-5-overview-evaluating-and-publishing-fine-tuned-llms.md)

---

<br>

## Resources

- [LLMED Week 4 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week4)

---

[⬅️ Previous: Axolotl for Reproducible LLM Training: Configuration-Driven Fine-Tuning at Scale](./08-axolotl-for-reproducible-llm-training-configuration-driven.md) · [📚 Contents](../README.md) · [Next: Unit 5 Overview: Evaluating and Publishing Fine-Tuned LLMs ➡️](../06-unit-5-model-evaluation-and-testing/01-unit-5-overview-evaluating-and-publishing-fine-tuned-llms.md)
