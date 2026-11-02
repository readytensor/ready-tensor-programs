<!-- Generated from Ready Tensor lesson wjL1lk4G. Edit the converter, not this file. -->

# LLM Training: Techniques to Reduce GPU Memory Requirements

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 4 - Distributed (Multi-GPU) Training](./README.md) · Lesson 3 of 9  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk4-l2-Memory-Optimization-Techniques.jpeg](./images/03-llmed-wk4-l2-memory-optimization-techniques.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - LLM Memory Requirements](./02-llm-memory-requirements-how-much-gpu-vram-you-need.md)

➡️ [Next - Distributed Training Fundamentals](./04-distributed-training-fundamentals-how-gpus-communicate-and.md)

---

<br>

> [!NOTE]
>
> **Before You Scale Up, Master the Tools That Make Models Fit**
>
> In the last lesson, you learned where GPU memory actually goes during training — and why it disappears so quickly once you move beyond small models. That's why you need to learn how to reduce memory requirements before scaling to multiple devices.
>
> </br>
>
> You already know the biggest levers in the toolbox:\
> **mixed precision, quantization, and PEFT approaches like LoRA and QLoRA.**\
> These are the techniques that make fine-tuning even _possible_ on consumer GPUs.
>
> But they aren’t the _whole_ story.\
> </br>
>
> When you need to full fine-tune a model, or when you’re pushing into the 7B–13B range, you still have other meaningful ways to reduce memory pressure:\
> gradient accumulation, gradient checkpointing, 8-bit optimizers, sequence packing, dynamic padding, and efficient attention kernels.
>
> </br>
>
> Each one may save a smaller slice of memory on its own. But together, they often mean the difference between a training run that crashes and a training run that fits cleanly on a single GPU.
>
> </br>
>
> By the end of this lesson, you’ll know how to stack these techniques thoughtfully, squeeze more out of the hardware you have, and delay the need for multi-GPU setups until you truly need them.

---

# Introduction: Making the Most of Your Single GPU

By now you’ve seen the full breakdown of where memory goes during training — parameters, gradients, optimizer states, and activations all competing for space. You also know the biggest memory-saving tools already: mixed precision, quantization, and PEFT techniques like LoRA and QLoRA. Those are the foundations. They’re the techniques that make 1B–3B fine-tuning possible on everyday hardware.

But once you move beyond that comfort zone — when you want to full fine-tune, push into 7B or 13B models, or simply be more frugal with the GPU you’re renting — you still have meaningful levers left. They aren’t as dramatic as quantization, but they add up. The difference between “almost fits” and “actually fits” is often a handful of smaller optimizations working together.

This lesson is about those smaller levers. They don’t change the model; they change _how_ you train it. And that is where a surprising amount of memory can be recovered.

By the end, you’ll understand how to stack these techniques to extend the life of a single-GPU workflow — and when it’s time to admit you’ve squeezed everything you can and move to multi-GPU training.

---

![memory-optimization-techniques.png](./images/03-memory-optimization-techniques.png)

# Reducing Memory with Activation Management

When you train an LLM, the activations from the forward pass are often the silent memory killer. They scale with batch size, sequence length, and architecture depth. Two techniques work directly on this part of the footprint.

## Gradient accumulation

Big batches help training stability, but big batches don’t fit in memory. Gradient accumulation solves this by letting you simulate a large batch without holding it all at once.

Instead of loading a batch of, say, 256 samples, you break it into microbatches:

- Run microbatch 1 → compute gradients → accumulate
- Run microbatch 2 → compute gradients → accumulate
- After N microbatches → take one optimizer step

The peak memory stays the same as a single microbatch, but the optimizer still sees a large batch overall.

It slows training a little — more forward/backward passes per optimizer step — but it keeps memory nearly flat. For many LLMs, this is one of the simplest and most effective techniques you can use.

## Gradient checkpointing

Transformer models keep a lot of intermediate tensors around for backprop. Gradient checkpointing trades storage for compute:

- Save only a handful of “checkpoints” during the forward pass
- Throw away the rest
- Recompute missing activations on the backward pass

It increases compute, sometimes by 20–30%, but reduces activation memory substantially depending on the checkpointing ratio. For example, a 3B model with batch size 1, gradient checkpointing can reduce activation memory from \~8GB to \~2GB — a 4× reduction. That's often the difference between fitting and crashing on a 40GB GPU.

---

# Reducing Memory with Precision Choices

You already know mixed precision is table stakes. But the optimizer, not the weights, is often the largest chunk of memory during training, especially with Adam.

## Mixed precision (recap)

Weights and gradients stored in FP16/BF16 cut memory in half compared to FP32. This is a standard practice and usually something you turn on and never think about again.

## 8-bit optimizers

Adam keeps two FP32 moment tensors (“m” and “v”) for every parameter. That’s eight bytes per parameter _just_ for the optimizer. For large models, this quickly becomes the largest memory consumer in training.

8-bit optimizers store these states in low precision while keeping computations stable. The savings are immediate and significant, often reducing optimizer memory by 60–70%.

This is why 8-bit AdamW from `bitsandbytes` became a default in many fine-tuning setups. It directly attacks the biggest hidden contributor to GPU usage.

**The memory impact:**

For a 1B parameter model:

- Standard Adam (FP32): 1B params × 8 bytes = **8GB** for optimizer states alone
- 8-bit Adam: 1B params × 2 bytes = **2GB** for optimizer states

That's a **6GB savings** just from switching optimizer precision.

---

# Reducing Memory with Sequence-Level Efficiency

Transformers charge memory rent per token — even padding tokens that carry no information. That makes sequence-level efficiency one of the easiest ways to reclaim memory.

## Dynamic padding

Dynamic padding means each batch is padded only to the length of the longest sequence _in that batch_, instead of padding everything to a fixed global maximum. This avoids wasting memory on large amounts of unnecessary padding.

In Hugging Face workflows, this is handled by the **data collator**, which pads at batch time based on the samples it receives during training. It’s a small detail, but on datasets with lots of variable-length examples, it reduces activation memory and makes training noticeably more efficient.

## Sequence packing

Packing goes a step further. Instead of each sample becoming its own sequence (with padding), you combine multiple shorter examples into long, contiguous segments.

The model sees the same number of tokens, but far fewer of them are padding. This not only reduces memory but also increases throughput.

Packing is especially powerful for conversational datasets like SAMSum, where most conversations are short and irregularly sized. Instead of padding them all to length 512 or 1024, you pack several into a single context window.

The result: fewer wasted tokens, fewer wasted activations, and a training run that behaves as if you had much more GPU memory than you do.

**Example:** Imagine training on a conversational dataset where samples vary widely:

Without packing:

- Sample 1: 120 tokens → padded to 512 → 392 wasted tokens
- Sample 2: 180 tokens → padded to 512 → 332 wasted tokens
- Sample 3: 200 tokens → padded to 512 → 312 wasted tokens

With packing:

- Combined: 120 + 180 + 200 = 500 tokens in a single 512-token sequence → only 12 padding tokens

You've gone from 1,036 wasted tokens (across 3 sequences) to just 12 — a massive reduction in activation memory per batch.

---

# Attention-Level Optimizations

Even attention can be optimized without changing the model.

## FlashAttention and efficient attention kernels

Standard attention computes a full attention matrix — every token attending to every other token. For a sequence of length 1024, that's a 1024 × 1024 matrix of attention scores that needs to be stored in GPU memory during the forward pass.

This scales quadratically: double your sequence length, and the attention memory grows 4×. At 4096 tokens, you're storing a 4096 × 4096 matrix. That's where a lot of activation memory goes.

**FlashAttention changes the game by never materializing that full matrix.** Instead of computing and storing all attention scores at once, it breaks the computation into smaller blocks (called **tiles**), processes them one at a time, and fuses operations together. The result is mathematically identical to standard attention, but the memory footprint drops from quadratic to linear in sequence length.

The impact: for long sequences (2048+ tokens), FlashAttention can reduce attention-related activation memory by 5–10×, while also running faster due to better GPU memory access patterns.

Many modern training libraries automatically enable FlashAttention if your GPU supports it (Ampere architecture or newer). You don't need to change your code — the framework detects support and switches to the efficient kernel behind the scenes.

Think of this as a "free" optimization: better algorithms, same results, much less memory.

> [!NOTE]
>
> **The Softmax Challenge and Online Softmax**
>
> You might wonder: how can you compute attention in tiles without materializing the full attention matrix, when softmax requires normalizing across an entire row of attention scores? That's the clever part.
>
> </br>
>
> FlashAttention uses **online softmax** (also called **incremental softmax**) — an algorithm that updates the softmax statistics as each tile is processed, without ever needing the full attention matrix in memory. It's a beautiful piece of algorithmic engineering that makes tiled computation mathematically sound.
>
> </br>
>
> If you're curious about the details, the [FlashAttention paper](https://arxiv.org/abs/2205.14135) walks through the math. For this lesson, just know: it works, it's fast, and it saves significant amounts of memory.

---

# How to Enable These in Practice

Most modern training frameworks make these optimizations straightforward to enable. Here's what it looks like in Hugging Face Transformers:

```python
from transformers import TrainingArguments

training_args = TrainingArguments(
    output_dir="./results",
    
    # Mixed precision
    bf16=True,  # or fp16=True
    
    # Gradient accumulation
    per_device_train_batch_size=2,
    gradient_accumulation_steps=8,  # effective batch = 16
    
    # Gradient checkpointing
    gradient_checkpointing=True,
    
    # 8-bit optimizer (requires bitsandbytes)
    optim="paged_adamw_8bit",
    
    # Other memory optimizations happen automatically:
    # - Dynamic padding via DataCollatorWithPadding
    # - FlashAttention (if available on your GPU)
)
```

> [!TIP]
>
> **LLM Fine-Tuning Frameworks**
>
> <h2>Convenience of Specialized Frameworks</h2>
>
> Tools like **Axolotl** and **Unsloth** go further by bundling many of these optimizations into sensible defaults.\
> </br>
>
> With Axolotl, you configure everything through a YAML file, and it handles gradient checkpointing, 8-bit optimizers, sequence packing, and FlashAttention automatically based on your model and hardware. Unsloth takes a similar approach, optimizing for speed and memory efficiency out of the box.\
> </br>
>
> You'll work with Axolotl extensively in later lessons — it's designed specifically for production LLM fine-tuning workflows and makes memory optimization feel invisible.

---

> [!NOTE]
>
> **The Principle of Parsimony**
>
> <h2>Optimize Even When You Can Afford Not To</h2>
>
> You might be thinking: "If I'm renting an A100 with 80GB, why do I care about saving 10GB here and there?"
>
> </br>
>
> Three reasons:
>
> </br>
>
> **Cost efficiency:** An A100 40GB costs roughly $2/hour. An A100 80GB costs $3–4/hour. If your optimized run fits on the 40GB tier, you've cut costs by 40–50% per training run.
>
> </br>
>
> **Faster iteration:** Lower memory usage often means you can run larger batch sizes, which improves convergence and shortens training time. Smaller models also load faster between experiments.
>
> </br>
>
> **Headroom for experimentation:** Memory saved is memory you can spend elsewhere — longer sequences, different hyperparameters, or running multiple jobs on the same GPU.
>
> </br>
>
> Even when memory isn't the hard constraint, efficiency still matters.

---

# Two Paths Forward (and One for Extreme Scale)

You've now learned every practical technique for squeezing more training capacity out of a single GPU. You're using mixed precision, gradient accumulation, gradient checkpointing, 8-bit optimizers, and efficient sequence packing. The model loads, training starts, and everything fits cleanly in memory.

That's a good place to be. But now you face a choice, and it depends on what problem you're actually trying to solve.

## Path 1: Your Model Fits — Now Make It Faster

If your model fits comfortably on one GPU and training runs without crashes, your next move isn't about memory anymore. It's about **throughput**.

Training a 1B or 3B model on a single GPU can take hours or days depending on your dataset size. If you have access to multiple GPUs, you can cut that time dramatically by running the same model on all of them simultaneously — each processing a different slice of your data.

This is **Distributed Data Parallelism (DDP)**. It replicates your model across GPUs, splits your dataset, and lets every GPU train in parallel. Done right, 2 GPUs give you nearly 2× the speed. 4 GPUs get you close to 4× throughput.

The catch: your model must **fully fit on each GPU**. DDP doesn't help with memory — it helps with time.

**If this is your situation, the next lesson is for you.**

## Path 2: Your Model Still Doesn't Fit

Maybe you've applied every optimization in this lesson and the model still won't load. Or it loads, but crashes during training. Or you're trying to full fine-tune a 7B or 13B model and even quantization isn't enough.

In that case, the solution isn't replication — it's **sharding**. Instead of putting a full copy of the model on each GPU, you split the model itself across devices. Parameters, gradients, and optimizer states get divided up so no single GPU has to hold everything.

This is **Fully Sharded Data Parallelism (FSDP)** and **ZeRO** (from DeepSpeed). They're memory-scaling strategies that let you train models that would otherwise be impossible on your hardware.

They're more complex than DDP, involve some communication overhead, and require careful configuration — but they unlock training runs that simply can't happen any other way.

**If this is your situation, you'll want to skip ahead to Lesson 4: Sharded Training with FSDP & ZeRO.**

## Path 3: Extreme Scale (Optional)

There's a third scenario, though most practitioners won't encounter it: you're working with models so large that even FSDP and ZeRO aren't enough. Think 70B+ parameter models, or training runs that need to span dozens of GPUs across multiple nodes.

At that scale, you need **tensor parallelism** (splitting individual layers across GPUs) and **pipeline parallelism** (splitting the model vertically across stages). These are specialized techniques used in large-scale research and frontier model training.

We'll cover these at a high level later in the week — not because you'll necessarily use them, but because understanding how they work rounds out your mental model of distributed training. They also show up in frameworks like Megatron-LM and DeepSpeed, so it's worth knowing what they are.

**Most fine-tuning workflows won't need this level of parallelism**, but if you're curious about how companies train 100B+ parameter models, that lesson will give you the foundations.

---

All three paths are forms of multi-GPU training, but they solve different problems:

- **DDP** is about speed
- **FSDP/ZeRO** is about memory
- **Tensor/Pipeline parallelism** is about extreme scale

The next lessons cover all three paths. Whichever one you need, you'll have the tools to scale your training beyond a single device.

Let's keep going.

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - LLM Memory Requirements](./02-llm-memory-requirements-how-much-gpu-vram-you-need.md)

➡️ [Next - Distributed Training Fundamentals](./04-distributed-training-fundamentals-how-gpus-communicate-and.md)

---

<br>

## Resources

- [LLMED Week 4 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week4)

---

[⬅️ Previous: LLM Memory Requirements: How Much GPU VRAM You Need](./02-llm-memory-requirements-how-much-gpu-vram-you-need.md) · [📚 Contents](../README.md) · [Next: Distributed Training Fundamentals: How GPUs Communicate and Coordinate ➡️](./04-distributed-training-fundamentals-how-gpus-communicate-and.md)
