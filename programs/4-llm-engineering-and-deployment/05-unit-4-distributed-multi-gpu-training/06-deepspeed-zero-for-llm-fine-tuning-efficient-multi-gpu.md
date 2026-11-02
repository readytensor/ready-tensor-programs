<!-- Generated from Ready Tensor lesson samVf7RA. Edit the converter, not this file. -->

# DeepSpeed ZeRO for LLM Fine-Tuning: Efficient Multi-GPU Memory Sharding

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 4 - Distributed (Multi-GPU) Training](./README.md) · Lesson 6 of 9  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk4-L5-DeepSpeed-Model-Parallelism.jpeg](./images/06-llmed-wk4-l5-deepspeed-model-parallelism.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous -Multi-GPU Training](./05-multi-gpu-training-faster-llm-fine-tuning-with-data.md)

➡️ [Next - FSDP for LLM Fine-Tuning](./07-fsdp-for-llm-fine-tuning-efficient-multi-gpu-model.md)

---

<br>

> [!NOTE]
>
> # Scaling Beyond Single-GPU Memory Limits
>
> You've learned to calculate GPU memory needs, optimize to fit more on one device, and speed up training with data parallelism.
>
> </br>
>
> But here's the scenario: you want to run full fine-tuning (not LoRA) on a 7B model. Even with mixed precision (BF16), gradient checkpointing, and every trick from Lesson 2 earlier this week, it still won't fit on a 40 GB GPU.
>
> </br>
>
> **DeepSpeed ZeRO** solves this by sharding model states across GPUs. Instead of replicating everything on every device, you split what you learned in Lesson 1: parameters, gradients, and optimizer states.
>
> </br>
>
> This lesson walks you through ZeRO's three stages—each progressively more aggressive—so you can choose the right trade-off between memory savings and communication overhead. By the end, you'll know exactly when to use ZeRO-1, ZeRO-2, or ZeRO-3, and how to integrate DeepSpeed with your existing Hugging Face training setup.
>
> </br>
>
> Let's break the single-GPU ceiling.

---

# Introduction: Scaling Beyond Single-GPU Limits

In the last lesson, you saw how **Distributed Data Parallelism** (DDP) speeds up training by processing different batches across multiple GPUs.

DDP is great for throughput. But it doesn't help with memory.

Why? Because DDP **replicates the entire model** on every GPU. Each device holds a complete copy of all parameters, gradients, and optimizer states. If your model doesn't fit on one GPU, it won't fit on four GPUs running DDP either.

That's the problem DeepSpeed ZeRO solves.

Instead of replicating everything, ZeRO **shards** model states across GPUs. Each device holds only a portion of the parameters, gradients, or optimizer states—and they coordinate during training to reconstruct what's needed when it's needed.

This is called **model parallelism**: distributing the model itself, not just the data.

The result? You can train models that would never fit on a single GPU—without buying more expensive hardware or dramatically changing your code.

---

# What Is DeepSpeed?

**DeepSpeed** is an **open-source optimization library** developed by Microsoft for training large-scale deep learning models. It's designed to make distributed training more efficient—both in terms of memory usage and training speed.

Think of it as a layer that sits between your training code and PyTorch, handling the complex coordination required for multi-GPU training.

DeepSpeed includes several optimization techniques designed to make training more efficient, but the one we care about most is **ZeRO (Zero Redundancy Optimizer)**—the memory sharding approach that lets you train models beyond single-GPU limits.

---

# The ZeRO Concept: Sharding Memory Across GPUs

The insight behind ZeRO is simple but powerful: **most of what we store during training doesn't need to be replicated on every GPU.**

Think back to [Lesson 1](./02-llm-memory-requirements-how-much-gpu-vram-you-need.md) from earlier this week. During training, your GPU holds:

- **Model parameters** — the weights and biases
- **Gradients** — the derivatives computed during backpropagation
- **Optimizer states** — momentum and variance terms (for Adam)
- **Activations** — intermediate outputs stored for backprop

In traditional training, all of this exists in full on every GPU. When we run DDP on 4 GPUs, we now have 4 copies of all these components (parameters, gradients, optimizer states, activations) on every GPU. That's massively redundant.

ZeRO eliminates that redundancy through **sharding**: splitting these components across devices so each GPU only stores part of them.

By with strategic sharding across GPUs, you can fit much larger models into the same amount of total memory—at the cost of some communication overhead between GPUs.

The question becomes: **how much do you shard?**

That's where ZeRO's three stages come in.

---

# ZeRO Stages: Understanding Memory Sharding

DeepSpeed ZeRO offers three progressively aggressive sharding strategies. Each stage shards more components—saving more memory but requiring more inter-GPU communication.

![deepspeed-sharding-strategy.png](./images/06-deepspeed-sharding-strategy.png)

The beauty of this staged approach is that **you choose your trade-off** based on your model size, hardware, and interconnect speed.

Let's work with a 7B model. For simplicity, let's assume we are training in FP16. This means we have 14GB of parameters, 14GB of gradients, and 28GB of optimizer states. Let's also assume we are running on 4 GPUs.

Now let's walk through each stage and see how much memory we save.

---

## ZeRO-1: Shard Optimizer States

This is the most conservative stage. ZeRO-1 shards **only the optimizer states**—things like momentum and variance terms that optimizers like Adam keep for each parameter.

Everything else—**parameters and gradients**—remains fully replicated on every GPU.

![zero-1-v2.png](./images/06-zero-1-v2.png)

Why start here?

Because optimizer states are often the **biggest single memory consumer** during training. For Adam, optimizer states take up roughly **twice as much memory as the model parameters themselves**. If you're training a 7B model (14GB of parameters in FP16), the optimizer states alone consume around 28GB.

By sharding optimizer states across 4 GPUs, each device only stores 7GB of optimizer memory instead of 28GB. That's a **4x reduction** in optimizer memory—while keeping the communication overhead minimal.

**When to use ZeRO-1:**

- Your model fits in memory, but optimizer states push you over the limit
- You're testing multi-GPU setups for the first time
- You have slower interconnects (like PCIe instead of NVLink)

---

## ZeRO-2: Shard Optimizer States + Gradients

ZeRO-2 builds on ZeRO-1 by also sharding **gradients**. Each GPU computes gradients for all parameters during backprop—but instead of keeping all gradients locally, it **distributes them** to the GPUs that own the corresponding optimizer states.

![zero-2-v3.png](./images/06-zero-2-v3.png)

So now we will divide up the 14 GB of gradients into 4 parts. Each GPU will now need 3.5 GB of VRAM to store the gradients.

This means we now need 14 GB for parameters, 3.5 GB for gradients, and 7 GB for optimizer states. That's 24.5 GB of VRAM. That's less than half of what we started with.

**Communication overhead:**

Slightly higher than ZeRO-1, but still manageable. During backprop, gradients are reduced and scattered to the appropriate GPUs. With modern interconnects, this overhead is minimal compared to the memory savings.

**When to use ZeRO-2:**

- **Most production fine-tuning scenarios**
- You need significant memory savings but want to keep communication reasonable
- You're working with models in the 7B-13B range on consumer or mid-tier GPUs

ZeRO-2 is the **sweet spot** for most users. It gives you substantial memory savings without the communication bottlenecks of ZeRO-3.

If ZeRO-2 still doesn't give you enough memory savings, there's one more option.

---

## ZeRO-3: Shard Everything

ZeRO-3 is the most aggressive stage. It shards **parameters, gradients, and optimizer states**—nothing is fully replicated.

![zero-3-v3.png](./images/06-zero-3-v3.png)

This means no single GPU holds the complete model. Instead, each GPU stores only a fraction of the parameters. During forward and backward passes, GPUs dynamically fetch the parameter shards they need from other devices.

**Memory savings:**

For a 7B model across 4 GPUs:

- Parameters: 14GB → \~3.5GB per GPU
- Gradients: 14GB → \~3.5GB per GPU
- Optimizer states: 28GB → \~7GB per GPU

That's **\~14GB per GPU** instead of **56GB**—a **4x reduction**. We have reduced the memory consumption by a massive 42 GB!

This unlocks the ability to train truly massive models on consumer hardware.

**The trade-off:**

Communication overhead increases significantly. Every time a GPU needs parameters it doesn't own, it must fetch them from another device. With slower interconnects (like PCIe), this can bottleneck training speed.

On fast interconnects like **NVLink** (found in A100/H100 setups), ZeRO-3 performs well. On consumer setups with PCIe, it can be noticeably slower than ZeRO-2.

**When to use ZeRO-3:**

- Your model won't fit even with ZeRO-2
- You have fast interconnects (NVLink or InfiniBand)
- Memory is your absolute bottleneck, and you're willing to trade speed

ZeRO-3 is powerful—but start with ZeRO-2 unless you absolutely need the extra memory savings.

---

<h2> 🎥 Full Fine-Tuning with DeepSpeed ZeRO </h2>

In this video, we fine-tune a 3B LLM using ZeRO-2 and ZeRO-3 across multiple GPUs. You’ll see how DeepSpeed handles optimizer, gradient, and parameter sharding—and why that’s essential when full fine-tuning doesn't fit in memory.

[![Watch on YouTube: Full Fine-Tuning with DeepSpeed ZeRO](https://img.youtube.com/vi/Zj4KiBdvK6s/hqdefault.jpg)](https://www.youtube.com/watch?v=Zj4KiBdvK6s)

---

# Implementing DeepSpeed ZeRO

To get started with DeepSpeed and use ZeRO for efficient multi-GPU memory sharding, you'll first need to install the DeepSpeed package. Here’s how to do it.

```bash
pip install deepspeed
```

## Integration with Hugging Face Trainer

The beauty of DeepSpeed is how seamlessly it integrates with Hugging Face's `Trainer`. You don't need to rewrite your training loop or change your model setup.

Here's what your training code looked like in Week 3:

```python
from transformers import TrainingArguments, Trainer

training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    learning_rate=2e-4,
    fp16=True,
    gradient_accumulation_steps=4,
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
)

trainer.train()
```

To enable DeepSpeed ZeRO, you add **one line**:

```python
training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    learning_rate=2e-4,
    fp16=True,
    gradient_accumulation_steps=4,
    deepspeed="ds_config_zero2.json",  # <-- That's it
)
```

Everything else stays the same—your model, dataset, LoRA configuration, preprocessing. DeepSpeed handles all the distributed coordination behind the scenes.

## The DeepSpeed Configuration File

The magic happens in the JSON config file. This is where you tell DeepSpeed which ZeRO stage to use and how to optimize communication.

Here's a typical ZeRO-2 configuration:

```json
{
  "train_batch_size": "auto",
  "gradient_accumulation_steps": "auto",
  "fp16": {
    "enabled": true
  },
  "zero_optimization": {
    "stage": 2,
    "allgather_partitions": true,
    "reduce_scatter": true,
    "contiguous_gradients": true,
    "overlap_comm": true
  }
}
```

**Key parameters:**

- `stage`: Choose 1, 2, or 3 based on your memory needs
- `fp16.enabled`: Use mixed precision (can also use `bf16` on newer GPUs)
- `allgather_partitions`: Efficiently gather parameter shards when needed
- `reduce_scatter`: Distribute reduced gradients to the GPUs that own them
- `overlap_comm`: Hide communication latency by overlapping with computation
- `contiguous_gradients`: Pack gradients in memory for faster transfers

For ZeRO-3, you'd simply change `"stage": 2` to `"stage": 3` and optionally add:

```json
"stage3_gather_16bit_weights_on_model_save": true
```

This ensures that when you save checkpoints, the full model is reconstructed in FP16 rather than saving shards separately.

The `"auto"` settings for `train_batch_size` and `gradient_accumulation_steps` let the `Trainer` automatically determine these values. You can also set them explicitly if you want more control.

**Where these configs live:**

You can create separate config files for each stage:

- `ds_config_zero1.json`
- `ds_config_zero2.json`
- `ds_config_zero3.json`

Then switch between them by changing which file you pass to `TrainingArguments`.

Complete config examples are available in the lesson repository, along with advanced options for tuning communication and memory trade-offs.

---

> [!NOTE]
>
> **DeepSpeed Config File: Want to Dive Deeper?**
>
> Getting the config file right is essential for **optimal performance**. If you're not sure about the settings or need further clarification, DeepSpeed's official documentation offers detailed guidance on how to fine-tune this file for your specific setup.
>
> Check out the official [DeepSpeed documentation on configuration](https://www.deepspeed.ai/) for more information on **advanced options**, **best practices**, and **troubleshooting tips**.

---

## Launching Multi-GPU Training

To launch training across multiple GPUs, use the `deepspeed` launcher:

```bash
deepspeed --num_gpus=4 train.py
```

Or if you're using Hugging Face's `accelerate`:

```bash
accelerate launch --config_file accelerate_config.yaml train.py
```

DeepSpeed automatically detects the number of GPUs and distributes the workload according to your configuration file.

That's it. Your model setup, dataset loading, and training loop remain unchanged. DeepSpeed handles the sharding, communication, and memory management automatically.

---

# 🎥 Video Walkthrough: Full Fine-Tuning a 3B Model with DeepSpeed

To see DeepSpeed ZeRO in action, watch the video below. We'll fine-tune a **3B parameter model** using full fine-tuning (not LoRA) across multiple GPUs—something that wouldn't fit on a single device.

\[video widget]

---

# DeepSpeed ZeRO in Context

You now understand how DeepSpeed ZeRO breaks through single-GPU memory limits by **sharding model states across devices**.

The staged approach gives you control:

- **ZeRO-1** shards optimizer states — conservative, low communication
- **ZeRO-2** adds gradient sharding — the sweet spot for most use cases
- **ZeRO-3** shards everything — maximum memory savings, highest communication

**Key takeaway:** ZeRO is about memory, not speed. If your model fits on one GPU, DDP (from Lesson 3) is simpler and often faster. But when memory becomes the bottleneck, ZeRO lets you scale up without buying more expensive hardware.

In practice, you'll often combine techniques:

- **QLoRA + ZeRO-2** for memory-efficient fine-tuning of massive models
- **Mixed precision + ZeRO-3** for full fine-tuning when every parameter counts
- **Gradient checkpointing + ZeRO-2** to push sequence lengths longer

The tools are flexible. Your job is to understand the trade-offs and pick the right combination for your constraints.

---

# Next Steps: PyTorch's Native Approach with FSDP

DeepSpeed ZeRO gives you fine-grained control through configuration files. It's powerful, well-supported, and battle-tested in production.

But it's an **external framework**—a dependency you add to your stack.

What if you want something **native to PyTorch**? Something that integrates directly with the framework without extra libraries or config files?

That's where **FSDP (Fully Sharded Data Parallel)** comes in.

FSDP is PyTorch's answer to model sharding. It provides similar memory-saving capabilities but takes a different philosophical approach: instead of configuration files, you **wrap model components** to control what gets sharded and when.

In the next lesson, we'll explore FSDP's design, see how it compares to DeepSpeed ZeRO, and understand when you might choose one over the other.

Both are valuable tools in your LLM engineering toolkit. Let's keep going.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous -Multi-GPU Training](./05-multi-gpu-training-faster-llm-fine-tuning-with-data.md)

➡️ [Next - FSDP for LLM Fine-Tuning](./07-fsdp-for-llm-fine-tuning-efficient-multi-gpu-model.md)

---

<br>

## Resources

- [LLMED Week 4 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week4)

---

[⬅️ Previous: Multi-GPU Training: Faster LLM Fine-Tuning with Data Parallelism](./05-multi-gpu-training-faster-llm-fine-tuning-with-data.md) · [📚 Contents](../README.md) · [Next: FSDP for LLM Fine-Tuning: Efficient Multi-GPU Model Parallelism ➡️](./07-fsdp-for-llm-fine-tuning-efficient-multi-gpu-model.md)
