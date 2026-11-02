<!-- Generated from Ready Tensor lesson KafYmBgF. Edit the converter, not this file. -->

# Axolotl for Reproducible LLM Training: Configuration-Driven Fine-Tuning at Scale

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 4 - Distributed (Multi-GPU) Training](./README.md) · Lesson 8 of 9  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk4-L6-Axolotl.jpeg](./images/08-llmed-wk4-l6-axolotl.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous -FSDP for LLM Fine-Tuning](./07-fsdp-for-llm-fine-tuning-efficient-multi-gpu-model.md)

➡️ [Next - LLM Training at Extreme Scale](./09-llm-training-at-extreme-scale-tensor-and-pipeline.md)

---

<br>

> [!NOTE]
>
> # Axolotl: One YAML To Control Your Entire Training Workflow
>
> Fine-tuning an LLM doesn’t stay simple for long.\
> Over the past lessons, you’ve learned LoRA, QLoRA, DDP, DeepSpeed, and FSDP — each powerful, each flexible, and each with its own configuration knobs.
>
> Axolotl brings all of this under one roof.
>
> </br>
>
> In this lesson, you’ll learn how Axolotl uses a **single YAML file** to define your entire training workflow — the model, dataset, precision settings, quantization, LoRA parameters, and even multi-GPU strategies like DDP, ZeRO, or FSDP.
>
> </br>
>
> By the end, you’ll be able to:
>
> - run QLoRA, full fine-tuning, or multi-GPU training **just by editing config keys**,
> - switch between precision modes or parallelism strategies **without rewriting code**,
> - and adopt a workflow that is **clean, reproducible, and ready for real production use**.
>
> </br>
>
> Axolotl is how LLM engineers keep experiments organized — and how you’ll start managing fine-tuning at scale in production.

---

# Moving From Scripts to a Unified Training Workflow

As you’ve seen throughout this program, fine-tuning an LLM involves many moving parts.\
You configure LoRA or QLoRA, set up mixed precision, adjust batch sizes, manage datasets, and decide whether to use DDP, DeepSpeed, or FSDP for multi-GPU training. Each technique introduces new flags, new scripts, or new config files.

And this works — until you want to try something different.

Maybe you want to compare full fine-tuning with QLoRA.\
Or switch from fp16 to bf16.\
Or test ZeRO-2 on one run and FSDP on the next.\
Or run the same experiment on a different machine months later.

Suddenly you’re editing multiple scripts, copying arguments around, or maintaining several versions of the same training code. The pipeline becomes harder to manage, harder to document, and harder to reproduce.

Axolotl solves this.

Instead of wiring together low-level libraries yourself, Axolotl lets you define your **entire training workflow** — model, dataset, LoRA settings, precision, quantization, DDP, DeepSpeed, FSDP, checkpoints, evaluation — all inside a **single YAML config file**.

You get a workflow that is consistent, clean, and production-grade.\
You can switch strategies by editing a few lines.\
And every experiment becomes easy to repeat, share, or scale.

Let’s see how it works.

---

# What Is Axolotl

![axolotl-logo.png](./images/08-axolotl-logo.png)

Axolotl is an [open-source](https://github.com/axolotl-ai-cloud/axolotl) framework that lets you fine-tune LLMs through a single YAML config file. Instead of stitching together Transformers, Accelerate, PEFT, DeepSpeed, or FSDP on your own, you describe the setup in one place, run `axolotl train`, and it assembles the full training pipeline behind the scenes.

This becomes especially valuable once your experiments start to evolve.\
Switching from QLoRA to full fine-tuning, trying out 4-bit loading, or testing ZeRO-2 vs. FSDP normally means editing multiple scripts or maintaining different versions of the same training code. Over time, things drift — it becomes harder to remember what changed and why.

Axolotl removes that friction.\
Your entire workflow — model, dataset, precision, LoRA settings, distributed strategy — stays inside a single, clean config. It’s easy to copy, easy to tweak, and easy to rerun months later. That’s why teams use Axolotl for production-grade training: it keeps experiments organized, consistent, and repeatable.

---

# Why Axolotl Matters

Fine-tuning an LLM becomes messy as soon as you want to change anything.\
Switch LoRA to full fine-tuning? New script.\
Try 4-bit instead of fp16? New flags.\
Test ZeRO-2 vs FSDP? Change your launch command and add new config files.\
Re-run the same experiment a month later? Hope you kept notes.

Axolotl eliminates this drift.\
Every choice — model, dataset, sequence length, precision mode, LoRA settings, DeepSpeed/FSDP strategy — lives in one place. The config becomes the single source of truth. You can copy it, version it, share it, and rerun it without guessing what changed.

![axolotl-benefits-v2.png](./images/08-axolotl-benefits-v2.png)

This is how real teams track experiments at scale.

---

# Video Walkthrough 🎥: Training LLMs with Axolotl

In this video, you’ll learn how to fine-tune a large language model using Axolotl, a configuration-based framework that lets you run full training workflows from a single YAML file. We cover how to use example configs, how to launch training on RunPod, how Axolotl handles DDP automatically, and how to compare your results with earlier custom fine-tuning runs.

[![Watch on YouTube: Video Walkthrough: Training LLMs with Axolotl](https://img.youtube.com/vi/HL0K9IkSd0U/hqdefault.jpg)](https://www.youtube.com/watch?v=HL0K9IkSd0U)

---

# Working With Axolotl

At runtime, Axolotl reads your YAML and assembles a training pipeline automatically.\
It uses Hugging Face Transformers for the model, PEFT for LoRA, bitsandbytes for 8-bit/4-bit loading, and Accelerate for multi-GPU setup. If your config enables DeepSpeed or FSDP, Axolotl wires those in too — no extra scripts, no JSON files, no manual wrapping.

The key idea is that **your workflow becomes declarative**.\
You edit config keys instead of editing code.

---

## Docker - The Fastest Way to Get Started

The fastest path is through the official Docker image.\
It bundles CUDA, PyTorch, bitsandbytes, FlashAttention (when supported), DeepSpeed, FSDP, and all Axolotl dependencies into a clean environment. You avoid version conflicts and mismatched wheels entirely.

```bash
docker run --gpus all --rm -it axolotlai/axolotl:main-latest
```

Once inside the container, you can immediately launch a run:

```bash
axolotl train config.yml
```

For local installs (pip, uv, or from source), Axolotl supports them — but Docker is both simpler and more reliable, especially on consumer hardware.

---

## Axolotl Config Structure

Axolotl config is a YAML file that defines your training workflow. It is a declarative way to define your training workflow.

A typical config file can look big, but most of the file never changes. The sections you’ll modify in almost every experiment are:

**The model block** — the base model name, trust settings, tokenizer behavior.\
**The dataset block** — where your data lives, its format, and validation split.\
**Precision and quantization** — fp16, bf16, 8-bit, 4-bit, QLoRA options.\
**Adapters** — LoRA rank, alpha, dropout, target modules.\
**Strategy** — whether to use DDP, DeepSpeed, or FSDP.\
**Training loop parameters** — epochs, batch size, accumulation steps, learning rate.\
**Saving and logging** — where outputs go and how often evaluation runs.

Everything else is usually boilerplate.

---

## Starting From an Example Config

Axolotl ships dozens of example configs in its [GitHub repo](https://github.com/axolotl-ai-cloud/axolotl/tree/main/examples): Llama, Qwen, Mistral, Gemma, DeepSeek, LoRA, QLoRA, full fine-tuning, DeepSpeed, FSDP, SFT, DPO — the works.

Real-world Axolotl users do not write configs from scratch.\
You find the closest example, copy it, and tweak only what you need: model path, dataset, training steps, precision mode, LoRA settings.

It keeps your workflow clean and prevents subtle mistakes that are easy to make in a 200-line config.

Let's see some example configs.

---

## Example 1: QLoRA Fine-Tuning (Our Week 3 Setup)

Here’s a minimal Axolotl version of the exact QLoRA run you performed manually:

```yaml
base_model: meta-llama/Llama-3.2-1B-Instruct
load_in_4bit: true
strict: false

datasets:
  - path: samsum
    type: alpaca

val_set_size: 0.1

adapter: lora
lora_r: 16
lora_alpha: 32
lora_dropout: 0.05
lora_target_modules:
  - q_proj
  - k_proj
  - v_proj
  - o_proj

sequence_len: 2048
sample_packing: true

output_dir: ./outputs/qlora-run

num_epochs: 2
micro_batch_size: 4
gradient_accumulation_steps: 4
learning_rate: 2e-4
optimizer: adamw_8bit

bf16: auto
gradient_checkpointing: true
```

This entire experiment — model, LoRA configuration, QLoRA loading, precision, batching, checkpoints — fits in one file.

---

## Example 2: Multi-GPU Training with DDP

DDP in Axolotl is just a switch:

```yaml
ddp: true
```

You launch it through Accelerate:

```bash
accelerate launch --num_processes 4 -m axolotl.cli.train config_ddp.yml
```

Axolotl handles the world size, ranks, synchronization, and gradient flow.\
There’s nothing else to edit.

---

## Example 3: DeepSpeed ZeRO-2 for Memory-Efficient Training

If your model is too large for standard DDP, you enable ZeRO-2 directly in the YAML:

```yaml
deepspeed:
  zero_optimization:
    stage: 2
```

Optionally, you can enable the performance flags:

```yaml
allgather_partitions: true
reduce_scatter: true
overlap_comm: true
```

And launch:

```bash
deepspeed --num_gpus=4 -m axolotl.cli.train config_ds.yml
```

No DeepSpeed JSON file.\
No custom launcher logic.\
Sharding just works.

---

> [!NOTE]
>
> **Tracking Experiments with Weights & Biases**
>
> Axolotl integrates with W\&B automatically through the Hugging Face Trainer. Add these lines to any config:
>
> ```yaml
> wandb_mode: online
> wandb_project: llm-fine-tuning
> wandb_entity: your-team-name # Optional - leave blank for personal account
> wandb_log_model: checkpoint # Or "end" to log only final model
> ```
>
> Before your first run, authenticate once:
>
> ```bash
> wandb login
> ```
>
> That's it. Training metrics, hyperparameters, and system stats stream to your W\&B dashboard automatically.
>
> To disable W\&B entirely, set `wandb_mode: disabled` or leave all `wandb_*` fields empty.

---

# Wrap-Up: Why Axolotl Becomes Your Default

Axolotl doesn’t replace DeepSpeed, FSDP, Transformers, or PEFT — it organizes them.\
Once your workflow is config-driven, experimentation becomes faster, cleaner, and easier to reproduce. You don’t rewrite scripts. You don’t risk silently breaking a training loop. You change a few lines, run a command, and track results consistently.

It’s the difference between ad-hoc fine-tuning and a real engineering workflow — the kind you can scale, version, and return to months later.

You're now ready to use Axolotl the way LLM teams use it in production.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous -FSDP for LLM Fine-Tuning](./07-fsdp-for-llm-fine-tuning-efficient-multi-gpu-model.md)

➡️ [Next - LLM Training at Extreme Scale](./09-llm-training-at-extreme-scale-tensor-and-pipeline.md)

---

<br>

## Resources

- [LLMED Week 4 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week4)

---

[⬅️ Previous: FSDP for LLM Fine-Tuning: Efficient Multi-GPU Model Parallelism](./07-fsdp-for-llm-fine-tuning-efficient-multi-gpu-model.md) · [📚 Contents](../README.md) · [Next: LLM Training at Extreme Scale: Tensor and Pipeline Parallelism ➡️](./09-llm-training-at-extreme-scale-tensor-and-pipeline.md)
