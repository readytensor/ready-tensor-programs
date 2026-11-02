<!-- Generated from Ready Tensor lesson YfMrwpkJ. Edit the converter, not this file. -->

# Unit 4 Overview: Scaling LLM Training Beyond a Single GPU

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 4 - Distributed (Multi-GPU) Training](./README.md) · Lesson 1 of 9  
**Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-U4L1 unit 4.jpg](./images/01-llmed-u4l1-unit-4.jpg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - LoRA Hyperparameter Tuning](../04-unit-3-llm-fine-tuning-in-practice/07-lora-hyperparameter-tuning-analyzing-systematic-fine-tuning.md)

➡️ [Next - LLM Memory Requirements](./02-llm-memory-requirements-how-much-gpu-vram-you-need.md)

---

<br>

> [!NOTE]
>
> **Mastering Scale: From One GPU to Many**
>
> Last week, you fine-tuned your first language model end-to-end.
>
> This week, you learn **what it actually takes to train larger models**, and the engineering behind the systems that make it possible.
>
> </br>
>
> You’ll understand where GPU memory goes, why fine-tuning an 8B or 13B model breaks a single device, and how professionals use **DDP, FSDP, ZeRO**, and production frameworks like **Axolotl** to scale training cleanly.
>
> </br>
>
> By the end of the week, you’ll know **how to choose the right training strategy for any model**, from small QLoRA projects all the way to multi-GPU full fine-tunes.

---

# What You'll Accomplish This Week

Weeks 1–3 focused on foundations and building a full single-GPU fine-tuning workflow.

**Week 4 steps up the engineering.**

This week answers the biggest question in LLM training:

> **"My model doesn't fit on my GPU. Now what?"**

You'll learn:

- How to calculate memory for any model
- How to stretch a single GPU as far as it can go
- How GPUs communicate during distributed training (hardware and software)
- When to switch to multi-GPU data parallelism for speed
- When you _must_ use sharded training (FSDP/ZeRO) for memory
- How Axolotl makes distributed training reproducible
- Where pipeline and tensor parallelism fit in real-world systems

You'll also run your first **multi-GPU training jobs** using Accelerate and observe how throughput improves.

This week is your bridge into real-world LLM engineering - the kind used in production teams, research labs, and large-model training environments.

---

# Your Week 4 Roadmap

**Lesson 1: GPU Memory Requirements**\
Break down memory usage (weights, gradients, activations) and compute how much you need for different training modes.

**Lesson 2: Memory Optimization Techniques**\
Push a single GPU further using gradient accumulation, checkpointing, mixed precision, 8-bit optimizers, and QLoRA.

**Lesson 3: Distributed Training Fundamentals (Optional)**\
Understand how GPUs communicate through PCIe, NVLink, and InfiniBand, and learn the collective operations (all-reduce, all-gather) that power DDP, FSDP, and ZeRO. Skip if you just want to use the tools; read if you want systems understanding.

**Lesson 4: Data Parallelism with Accelerate (DDP)**\
Train faster using multiple GPUs. Learn how Accelerate manages multi-GPU execution and gradient synchronization through Distributed Data Parallelism.

**Lesson 5: DeepSpeed ZeRO for Memory Sharding**\
Scale beyond single-GPU limits by sharding optimizer states, gradients, and parameters across GPUs using DeepSpeed's ZeRO optimization stages.

**Lesson 6: Fully Sharded Data Parallelism (FSDP)**\
Train models that _don't fit_ on a single device using PyTorch's native FSDP for efficient parameter and gradient sharding across GPUs.

**Lesson 7: Production-Ready Training with Axolotl**\
Move from scattered scripts to reproducible YAML configs. Enable DDP, FSDP, or DeepSpeed with configuration changes — no code rewrites.

**Lesson 8: Advanced Parallelism (Awareness Level)**\
Understand pipeline parallelism, tensor parallelism, and 3D parallelism — the methods behind frontier-scale training at companies like OpenAI and Anthropic.

---

# Your Next Step

In **Lesson 1**, we start with the fundamentals:

- where GPU memory actually goes
- how to compute requirements for any model
- and how to choose the right training method based on numbers

This sets the foundation for everything else in Week 4.

Let’s dive in.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - LoRA Hyperparameter Tuning](../04-unit-3-llm-fine-tuning-in-practice/07-lora-hyperparameter-tuning-analyzing-systematic-fine-tuning.md)

➡️ [Next - LLM Memory Requirements](./02-llm-memory-requirements-how-much-gpu-vram-you-need.md)

---

## Resources

- [LLMED Week 4 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week4)

---

[⬅️ Previous: LoRA Hyperparameter Tuning: Analyzing Systematic Fine-Tuning Experiments](../04-unit-3-llm-fine-tuning-in-practice/07-lora-hyperparameter-tuning-analyzing-systematic-fine-tuning.md) · [📚 Contents](../README.md) · [Next: LLM Memory Requirements: How Much GPU VRAM You Need ➡️](./02-llm-memory-requirements-how-much-gpu-vram-you-need.md)
