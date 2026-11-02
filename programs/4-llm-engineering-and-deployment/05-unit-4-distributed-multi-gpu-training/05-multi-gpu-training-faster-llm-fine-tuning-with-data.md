<!-- Generated from Ready Tensor lesson y1titZvTAF5I. Edit the converter, not this file. -->

# Multi-GPU Training: Faster LLM Fine-Tuning with Data Parallelism

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 4 - Distributed (Multi-GPU) Training](./README.md) · Lesson 5 of 9  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk4-L4-Data-Parallelism-v2.jpeg](./images/05-llmed-wk4-l4-data-parallelism-v2.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Distributed Training Fundamentals](./04-distributed-training-fundamentals-how-gpus-communicate-and.md)

➡️ [Next - DeepSpeed ZeRO for LLM Fine-Tuning](./06-deepspeed-zero-for-llm-fine-tuning-efficient-multi-gpu.md)

---

<br>

> [!NOTE]
>
> **Speed Up Training Across Multiple GPUs**
>
> In the last lesson, you learned how to squeeze more performance out of a single GPU — mixed precision, checkpointing, 8-bit optimizers, FlashAttention, and smarter batching. Those optimizations help you _fit_ bigger models.
>
> Now we turn to a different problem: **training time**.
>
> Distributed Data Parallelism (DDP) lets you use multiple GPUs to process more data in parallel while keeping the model’s behavior identical. It’s the simplest way to accelerate fine-tuning when the model already fits.
>
> By the end of this lesson, you’ll know how to launch training with Accelerate, run multi-GPU experiments, and understand how scaling affects speed.

---

# Introduction: When the Model Fits but Training Is Slow

Once your model fits comfortably on a single GPU, memory is no longer the limiting factor. The next question is simply: _how long will training take?_

And here, context matters. A training run that takes 10 hours, or even a few days, may be perfectly acceptable for your workflow, your budget, or your project timeline.

But when faster iteration becomes important — running multiple experiments per day, shortening development cycles, or meeting tighter deadlines — reducing training time starts to matter. At that point, adding more GPUs becomes the most straightforward way to accelerate the process.

That’s where multi-GPU training comes in. In this lesson, we’ll explore how **Distributed Data Parallelism (DDP)** distributes work across GPUs to shorten training time without changing the model or affecting its quality.

Let’s dive in.

---

# What is Data Parallelism?

Imagine training on a single GPU. The GPU runs a batch through the model, computes gradients, updates weights, and repeats. Straightforward — but slow if you have a large dataset.

Data parallelism simply replicates this process across multiple GPUs.

- GPU 0 receives batch A
- GPU 1 receives batch B
- GPU 2 receives batch C
- GPU 3 receives batch D

Each GPU computes gradients on its own slice of data.

Then, during synchronization:

- Gradients from all GPUs are averaged
- Every model copy receives the exact same averaged update
- All replicas stay in lockstep

The result is identical training, but in less time.

This comes with one important limitation:

**The full model must fit on each GPU.**

DDP parallelizes _computation_. It does not reduce memory usage.

Because each GPU processes its own batch, your _effective_ batch size grows automatically with the number of devices. Four GPUs running batch size 8 behave like a single GPU running batch size 32.

This gives you two immediate benefits: faster training and a larger effective batch size — without changing the model’s behavior. That’s why DDP is the standard first step in scaling out training when your model already fits on a single GPU.

---

# The Challenge of Gradient Synchronization

Data parallelism only works because all GPUs stay in sync. After each backward pass, every replica must exchange its gradients with every other replica and agree on a single averaged update. This step — **gradient synchronization** — keeps all model copies identical.

But it isn’t free.

For a 1B-parameter model, you’re moving roughly a billion gradient values across your **interconnect** every training step. The more GPUs you add, and the slower the link between them, the more time you spend communicating instead of computing.

> [!NOTE]
>
> **What's an Interconnect?**
>
> The **interconnect** is simply the physical connection between your GPUs — the hardware pathway that lets them talk to each other.
>
> The two most common types you'll encounter:
>
> - **PCIe** — The standard connection in most consumer machines and cloud instances. Works well for 2–4 GPUs, but has limited bandwidth (roughly 16–32 GB/s).
> - **NVLink** — NVIDIA's high-speed GPU-to-GPU connection found in data center hardware like A100s and H100s. Much faster (up to 600 GB/s), which means less communication overhead.
>
> Faster interconnects mean gradients sync quicker, which means less time waiting and better scaling. That's why you'll see better DDP performance on cloud instances with NVLink-connected GPUs compared to consumer hardware with PCIe.

The gap between ideal scaling (2 GPUs = 2× speed, 4 GPUs = 4× speed) and actual performance depends on several factors:

- **Gradient payload size** — QLoRA synchronizes \~1% of the gradients compared to full fine-tuning, resulting in minimal overhead
- **Interconnect speed** — NVLink reduces overhead dramatically compared to PCIe
- **Model size** — Larger models mean more data to synchronize (unless using PEFT)
- **Computation time** — Faster GPUs mean computation finishes quicker, making communication relatively more expensive

Put simply: **DDP accelerates training, but every additional GPU comes with a communication tax.** It’s a tradeoff — more compute parallelism in exchange for a bit of synchronization overhead — and for most practical fine-tuning setups, the speed gains far outweigh the cost.

Now that you understand the mechanics and the tradeoffs, the next step is seeing how to use it in practice. And the good news is that you don’t need to write any distributed training code yourself. Hugging Face’s **Accelerate** library handles the process launch, device coordination, and gradient synchronization for you.

---

# Introducing Hugging Face Accelerate for DDP

You _can_ write raw PyTorch DDP code yourself, but there's no reason to.\
Hugging Face's **Accelerate** library makes multi-GPU training feel almost identical to running a normal Python script.

It handles:

- Spawning multiple processes
- Distributing your model
- Synchronizing gradients
- Wrapping your dataloader
- Gathering results
- Managing device placement

And the best part: you don't have to change your LLM fine-tuning script much.

## The Accelerate Configuration

Before launching distributed training, you need to configure Accelerate. You have two options:

<h3>Option 1: Interactive Configuration</h3>

Run the interactive prompt:

```bash
accelerate config
```

You'll be asked about your setup:

```txt
In which compute environment are you running?
> This machine

Which type of machine are you using?
> multi-GPU

How many different machines will you use?
> 1

How many processes should be used for distributed training?
> 4  # Set to the number of GPUs you want to use
```

Accelerate saves this configuration and uses it every time you launch training. You can change it later by running `accelerate config` again.

<h3>Option 2: Create Config Files Directly</h3>

Alternatively, you can create YAML configuration files manually. This is useful when you want to quickly switch between different GPU configurations.

Here's an example config for 2 GPUs (`config_2gpu.yaml`):

```yaml
compute_environment: LOCAL_MACHINE
debug: false
distributed_type: MULTI_GPU
downcast_bf16: "no"
gpu_ids: all
machine_rank: 0
main_training_function: main
mixed_precision: bf16
num_machines: 1
num_processes: 2
rdzv_backend: static
same_network: true
tpu_env: []
tpu_use_cluster: false
tpu_use_sudo: false
use_cpu: false
```

**Key settings:**

- `distributed_type: MULTI_GPU` - Enables DDP
- `num_processes: 2` - Number of GPUs to use
- `mixed_precision: bf16` - Matches your training config

For our experiments, we'll use pre-configured files for 1, 2, and 4 GPUs, which you'll see in action in the next section.

---

## Using Accelerate with Hugging Face Trainer

When fine-tuning quantized models like QLoRA, you don't need to directly use the Accelerator API extensively. Instead, Hugging Face's `Trainer` integrates seamlessly with Accelerate, handling most of the distributed training complexity for you.

### 1. Launch with Accelerate

```bash

# Use default configuration (from accelerate config)
accelerate launch train_qlora.py

# Or specify a config file explicitly
accelerate launch --config_file config_2gpu.yaml train_ddp_accelerate.py

```

This command automatically:

- Detects available GPUs
- Spawns one process per GPU
- Sets up distributed communication
- Configures environment variables (LOCAL_RANK, WORLD_SIZE, etc.)

No manual configuration needed — Accelerate reads your hardware and does the right thing.

### 2. Critical: Device Mapping for Quantized Models

When using 4-bit quantization with multi-GPU training, each process must load the model on its assigned GPU. Here's how to handle it:

```python
from accelerate import Accelerator

# Initialize Accelerator to get process information
accelerator = Accelerator()

# Load model with device mapping based on local process index
model, tokenizer = setup_model_and_tokenizer(
    cfg, 
    use_4bit=True, 
    use_lora=True, 
    device_map=accelerator.local_process_index
)
```

**Why this approach works:**

The `accelerator.local_process_index` property returns which GPU this process should use:

- Process 0 gets `local_process_index=0` → loads model on GPU 0
- Process 1 gets `local_process_index=1` → loads model on GPU 1
- And so on...

Passing this directly as the `device_map` tells the model loader: "Put all modules on GPU N for this process." This is cleaner than reading environment variables and is the recommended approach when using Accelerate.

**Why other approaches fail:**

1. **`device_map="auto"`** — Tries to split the model across devices, which conflicts with DDP's requirement that each process has a complete model copy

2. **`device_map=None`** — The model doesn't get moved to any GPU, causing device mismatch errors when training starts

### 3. Gradient Checkpointing for DDP

Distributed training with gradient checkpointing requires the non-reentrant implementation:

```python
args = TrainingArguments(
    output_dir=output_dir,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    gradient_checkpointing=True,
    gradient_checkpointing_kwargs={"use_reentrant": False},  # Critical for DDP
    # ... other args
)
```

Without `use_reentrant=False`, you'll encounter "variable marked ready twice" errors. This tells PyTorch to use the newer checkpointing implementation that's compatible with DistributedDataParallel.

### 4. Understanding Effective Batch Size

```python
per_device_train_batch_size = 4
gradient_accumulation_steps = 4
num_gpus = 4
```

Your effective batch size becomes:\
**4 (per device) × 4 (GPUs) × 4 (accumulation) = 64**

Each GPU processes 4 samples per step. Gradients accumulate over 4 steps before synchronization. Then all GPUs perform an all-reduce to average gradients. The model sees an effective batch of 64 samples per weight update.

### 5. Results: Near-Linear Scaling

In our experiments fine-tuning Llama 3.1 8B with QLoRA on the SAMSum dataset:

**Training Time:**

- 1 GPU: 87.6 minutes
- 2 GPUs: 44.6 minutes (1.96x speedup, 98.2% efficiency)
- 4 GPUs: 22.6 minutes (3.87x speedup, 96.8% efficiency)

**Model Quality (ROUGE-1 scores):**

- 1 GPU: 53.1%
- 2 GPUs: 52.1%
- 4 GPUs: 53.0%

The near-linear scaling shows excellent parallel efficiency. Model quality remains consistent across configurations, with minor variations due to different random batch orderings in distributed training.

## 6. Handling Duplicate Outputs

Each GPU runs its own Python process, so print statements execute multiple times:

```python
def print_rank0(msg):
    """Print only from main process"""
    if int(os.environ.get("LOCAL_RANK", 0)) == 0:
        print(msg)
```

This isn't necessary for Trainer's built-in logging (loss, metrics), which is already coordinated. But for custom print statements, checking `LOCAL_RANK` keeps your console clean.

---

**Key Takeaway:** With Trainer + Accelerate, distributed training is mostly transparent. The main gotchas are quantized model device placement (use `accelerator.local_process_index`) and gradient checkpointing configuration (`use_reentrant=False`). Get those right, and you'll see 2x speedup on 2 GPUs, 4x on 4 GPUs — with no loss in model quality.

# 🎥 Video Walkthrough: 1 GPU vs 2 GPUs vs 4 GPUs

In this video, you’ll see how to fine-tune an LLM using Distributed Data Parallel and measure real speedups as you scale from 1 GPU to 4 GPUs using Hugging Face Accelerate.

[![Watch on YouTube: Video Walkthrough: 1 GPU vs 2 GPUs vs 4 GPUs](https://img.youtube.com/vi/ZI4-BHvE58s/hqdefault.jpg)](https://www.youtube.com/watch?v=ZI4-BHvE58s)

---

# Summary of Results So Far

Here's how all your models stack up:

| Model                        | Type                   | ROUGE-1    | ROUGE-2    | ROUGE-L    |
| ---------------------------- | ---------------------- | ---------- | ---------- | ---------- |
| **Llama 3.2 1B**             | Open-weight baseline   | 35.12%     | 13.04%     | 27.26%     |
| **GPT-4o-mini (base)**       | Frontier base          | 39.97%     | 15.50%     | 31.28%     |
| **GPT-4o-mini (fine-tuned)** | Managed fine-tuned     | **55.72%** | **32.80%** | **47.77%** |
| **Llama 3.2 1B (QLoRA)**     | Self-hosted fine-tuned | 47.33%     | 22.17%     | 39.13%     |
| **Llama 3.2 3B (QLoRA)**     | Self-hosted fine-tuned | 51.60%     | 29.50%     | 44.60%     |

Your fine-tuned Llama 3.2 3B now **approaches** the fine-tuned GPT-4o-mini across all ROUGE metrics, coming within 4.12 points on ROUGE-1, 3.3 points on ROUGE-2, and 3.17 points on ROUGE-L.

The 3B model outperforms the 1B variant, showing a 4.27 point improvement on ROUGE-1 and 7.3 points on ROUGE-2. With data parallelism using Accelerate, you can train this larger model across multiple GPUs, achieving near-linear speedup (4x on 4 GPUs) while maintaining consistent model quality.

The improvement highlights how scaling to larger models with efficient multi-GPU training can yield performance that rivals managed API solutions, while maintaining full control over your infrastructure and data.

---

# What's Next?

DDP solves a very specific problem:

**“My model fits on a single GPU — how do I train it faster?”**

If the model no longer fits, the bottleneck changes. Speed isn’t the issue anymore — memory is. At that point, data parallelism won’t help, because every GPU still needs to hold a full copy of the model.

The solution is **sharded training**, where parameters, gradients, and optimizer states are split across devices instead of replicated. That’s what techniques like **FSDP** and **DeepSpeed ZeRO** are designed for.

In the next lesson, we’ll look at how these approaches reduce memory pressure and make it possible to train models far larger than a single GPU could hold.

Let’s move to sharded training.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Distributed Training Fundamentals](./04-distributed-training-fundamentals-how-gpus-communicate-and.md)

➡️ [Next - DeepSpeed ZeRO for LLM Fine-Tuning](./06-deepspeed-zero-for-llm-fine-tuning-efficient-multi-gpu.md)

---

<br>

## Resources

- [LLMED Week 4 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week4)

---

[⬅️ Previous: Distributed Training Fundamentals: How GPUs Communicate and Coordinate](./04-distributed-training-fundamentals-how-gpus-communicate-and.md) · [📚 Contents](../README.md) · [Next: DeepSpeed ZeRO for LLM Fine-Tuning: Efficient Multi-GPU Memory Sharding ➡️](./06-deepspeed-zero-for-llm-fine-tuning-efficient-multi-gpu.md)
