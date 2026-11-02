<!-- Generated from Ready Tensor lesson xAhIoH8k. Edit the converter, not this file. -->

# LLM Memory Requirements: How Much GPU VRAM You Need

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 4 - Distributed (Multi-GPU) Training](./README.md) · Lesson 2 of 9  
**Authors:** Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk4-L2-How-Much-Memory.jpeg](./images/02-llmed-wk4-l2-how-much-memory.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Week 4 Overview](./01-unit-4-overview-scaling-llm-training-beyond-a-single-gpu.md)

➡️ [Next - LLM Training:](./03-llm-training-techniques-to-reduce-gpu-memory-requirements.md)

---

<br>

> [!NOTE]
>
> **Can Your GPU Handle It?**
>
> Last week, you fine-tuned a 1B-parameter model using QLoRA — and it comfortably ran on a single GPU with around 16–24GB of VRAM.
>
> </br>
>
> But what if you wanted **full fine-tuning** of the LLaMA 3.1 1B model instead of LoRA?\
> What if you used **full precision** instead of 4-bit quantization?\
> What if you wanted to scale up to a **7B or 13B parameter model**?\
> </br>
>
> Would a consumer-grade RTX 3090 with 24GB VRAM be enough? Do you need a 40GB A100? An 80GB H100?\
> </br>
>
> This lesson answers those questions. You'll learn to calculate exactly how much GPU memory training requires—and understand the four components that determine whether your model fits or crashes with "CUDA out of memory."\
> </br>
>
> By the end, you'll know how to estimate training memory for any model, any batch size, any precision—**before you even hit run.**\
> </br>

---

# Why Memory Is Your First Scaling Problem

Training a language model isn't just computationally expensive—it's **memory expensive**.

You can run a 13B parameter model on a consumer GPU for inference. But try to fine-tune it? You might run out of memory before the first batch completes.

This asymmetry creates a fundamental challenge: the models you want to fine-tune often won't fit on the hardware you have access to. And unlike compute (which you can buy by the hour), **GPU memory is a hard limit**. Once you hit it, training stops.

That's why understanding memory requirements isn't optional—it's the first step in any serious LLM training project.

Before you choose a model, before you configure hyperparameters, before you rent cloud GPUs, you need to answer one question:

**"Will this fit?"**

This lesson gives you the tools to answer that question with confidence. You'll learn the four components that consume GPU memory during training, how to calculate requirements for any model configuration, and why full training costs roughly **10× more memory** than inference.

We'll walk through concrete examples—from simple MLPs to BERT to real models like LLaMA 3.1 8B—and show you exactly where the memory goes.

By the end, you'll understand why your Week 3 fine-tuning worked on Colab, what would happen if you changed the setup, and how to plan for larger models.

Let's start with the framework.

---

# The Four Components of Memory Consumption

When you train or inference a language model, four things compete for space in your GPU's memory. Understanding each one is essential—because together, they determine whether your training run fits or fails.

![training-vs-inference-memory-v3.png](./images/02-training-vs-inference-memory-v3.png)

For the rest of this lesson, we’ll focus on training/fine-tuning, because that’s where memory pressure actually comes from.

---

## 1. Model Parameters (The Weights)

These are the learned numbers inside your network, i.e., the parameters that define the model.

For a model with **N parameters** stored in a given precision:

- **FP32** (32-bit floating point): 4 bytes per parameter
- **FP16 / BF16** (16-bit): 2 bytes per parameter
- **INT8** (8-bit integer): 1 byte per parameter

**Example:** A 1B parameter model in FP32 requires:\
1,000,000,000 parameters × 4 bytes = **4GB**

Simple enough. But this is just the beginning.

---

## 2. Gradients (Backpropagation's Working Memory)

During backpropagation, the model calculates gradients. These define the adjustments needed for each parameter during training.

These gradients are stored in the **same precision** as your model parameters.

If you freeze the model (like with LoRA), gradients for most layers disappear.\
Otherwise, this doubles the memory cost of parameters.

So if you choose full fine-tuning instead of LoRA for that same 1B parameter model in FP32 :\
Gradients = **another 4GB**

---

## 3. Optimizer States (Adam's Hidden Cost)

Most modern training uses the **Adam optimizer**, which tracks two additional values for each parameter:

- **Momentum** (first moment estimate)
- **Variance** (second moment estimate)

These are typically stored in **FP32**, even if you're training in FP16 or BF16 (for numerical stability).

For a 1B parameter model:\
Optimizer states = 1B params × 2 states × 4 bytes = **8GB**

This is often the **largest memory consumer** during training.

> **Note:** Simpler optimizers like SGD only store momentum, cutting this in half. But Adam's superior convergence usually makes it worth the cost.

---

## 4. Activations (The Forward Pass Footprint)

During the forward pass, the model saves intermediate tensors — **activations** — so the backward pass can compute gradients.

The model needs to keep these in memory for backpropagation.\
For transformer models used in LLMs, activation memory depends on:

- Batch size
- Sequence length
- Model architecture (i.e. number of layers, number of attention heads, hidden dimension, etc.)

Unlike other components, activations **grow linearly with batch size**\
and **grow quadratically with sequence length** (due to attention). This is one of the surprising causes of "CUDA out of memory" errors.

---

## Putting It Together: The Memory Formula

Here's the mental model you'll use throughout this lesson:

**Total GPU Memory ≈ Trainable Params + Gradients + Optimizer States + Activations**

Let's make this concrete. Recall we worked with LLaMA 3.1 1B in the previous week using QLoRA. Now imagine if we wanted to **full fine-tune** the entire model with full precision instead. Here's what we'd need:

- Model parameters: 1B × 4 bytes = 4GB
- Gradients: 1B × 4 bytes = 4GB
- Optimizer states: 1B × 8 bytes = 8GB
- Activations: \~1 GB (_assumes optimizations such as gradient checkpointing and grad accumulation_)

**Subtotal: \~17–18GB**

There are also additional overheads from CUDA kernels, framework buffers, and memory fragmentation that can add another 1–2GB, bringing the practical total to around **18–20GB**.

**Total: \~18–19GB**

This is what surprises most newcomers: **a 1B parameter model that loads in 4GB needs nearly 5× that memory to train.**

The parameters themselves are just the beginning. During training, you need separate storage for gradients, optimizer states, and activations—and together, these dominate your memory budget.

This is exactly why we used QLoRA last week instead of full fine-tuning. And it's why understanding this formula matters: before you configure any training run, you need to know whether it will fit.

---

# Video Walkthrough - LLaMA 3.1 8B Training Memory

In this walkthrough, we compare four fine-tuning scenarios for an 8B model — from the maximum-memory full-precision setup to the lowest-memory QLoRA configuration.\
You’ll see how precision, PEFT methods, and memory optimizations push requirements from well over 100GB down to under 10GB.

[![Watch on YouTube: Title](https://img.youtube.com/vi/Mp1RJRXE4o4/hqdefault.jpg)](https://www.youtube.com/watch?v=Mp1RJRXE4o4)

---

# What Comes Next: Tools That Alleviate the Memory Bottleneck

At this point, the pattern is clear: memory is the real constraint, not compute. Training footprints grow fast, and GPUs haven't kept pace.

So the community built a toolkit to stretch GPU memory far beyond its physical limits. This week, you'll learn the techniques that make training possible when models exceed single-GPU capacity.

Some reduce memory directly:

**Activation Checkpointing** trades compute for memory—store fewer activations during the forward pass, recompute them during backprop.

**Gradient Accumulation** simulates large batch sizes using many small microbatches, keeping memory constant while effective batch size grows.

**FSDP and ZeRO** shard parameters, gradients, and optimizer states across GPUs so each device holds only a slice of the model. This is how teams fine-tune 70B+ models without needing 80GB cards everywhere.

Others focus on speed once you go multi-GPU:

**Distributed Data Parallelism (DDP)** splits batches across GPUs to speed up training. It doesn't reduce per-GPU memory, but it's part of the distributed ecosystem you'll work with.

And at extreme scale:

**Tensor and Pipeline Parallelism** split individual layers or execution stages across GPUs—required when even a single layer exceeds GPU memory.

By the end of the week, you'll understand exactly how labs train models with hundreds of billions of parameters—and have the tools to do it yourself.

Let's start with the techniques you can apply immediately: activation checkpointing and gradient accumulation.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Week 4 Overview](./01-unit-4-overview-scaling-llm-training-beyond-a-single-gpu.md)

➡️ [Next - LLM Training:](./03-llm-training-techniques-to-reduce-gpu-memory-requirements.md)

---

<br>

## Resources

- [LLMED Week 4 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week4)

---

[⬅️ Previous: Unit 4 Overview: Scaling LLM Training Beyond a Single GPU](./01-unit-4-overview-scaling-llm-training-beyond-a-single-gpu.md) · [📚 Contents](../README.md) · [Next: LLM Training: Techniques to Reduce GPU Memory Requirements ➡️](./03-llm-training-techniques-to-reduce-gpu-memory-requirements.md)
