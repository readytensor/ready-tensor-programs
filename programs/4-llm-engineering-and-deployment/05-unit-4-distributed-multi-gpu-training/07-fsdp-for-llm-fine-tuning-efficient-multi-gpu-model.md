<!-- Generated from Ready Tensor lesson BU3d8e3g. Edit the converter, not this file. -->

# FSDP for LLM Fine-Tuning: Efficient Multi-GPU Model Parallelism

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 4 - Distributed (Multi-GPU) Training](./README.md) · Lesson 7 of 9  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk4-L1-FSDP.jpeg](./images/07-llmed-wk4-l1-fsdp.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous -DeepSpeed ZeRO for LLM Fine-Tuning](./06-deepspeed-zero-for-llm-fine-tuning-efficient-multi-gpu.md)

➡️ [Next - Axolotl for Reproducible LLM Training](./08-axolotl-for-reproducible-llm-training-configuration-driven.md)

---

<br>

> [!NOTE]
>
> # FSDP: PyTorch's Built-In Model Parallelism Solution
>
> In the last lesson, you learned how **DeepSpeed ZeRO** shards model components across GPUs to break through single-device memory limits.
>
> </br>
>
> But DeepSpeed is an external library—a powerful one, but still a dependency you add to your stack.
>
> </br>
>
> What if you want memory sharding **built directly into PyTorch**? No extra libraries, no configuration files, just native framework support?
>
> </br>
>
> That's **FSDP (Fully Sharded Data Parallel)**—PyTorch's answer to model sharding. This lesson shows you how FSDP works, how it compares to DeepSpeed, and when to choose one over the other.

---

# What Is FSDP?

**Fully Sharded Data Parallel (FSDP)** is PyTorch's native approach to memory-efficient distributed training. It provides the same core capability as DeepSpeed ZeRO: **sharding model parameters, gradients, and optimizer states across GPUs**.

The key difference? FSDP is **part of PyTorch itself**—no external dependencies required.

Like ZeRO, FSDP lets you train models that won't fit on a single GPU by splitting memory across devices. But it takes a fundamentally different approach to how you configure and control that sharding.

Instead of JSON configuration files, FSDP uses **code-based wrapping**. You explicitly decide which parts of your model get sharded and how.

This gives you fine-grained control at the cost of being slightly more verbose in your training code.

---

# DeepSpeed vs FSDP: Configurability vs Simplicity

The clearest way to understand FSDP vs DeepSpeed is through their design philosophy around **flexibility and control**.

<h2>DeepSpeed: Fine-Grained Control</h2>

DeepSpeed's strength is **configurability**. It gives you surgical control over memory management, letting you make precise trade-offs between memory and speed.

You can offload optimizer states to CPU while keeping parameters on GPU. Or offload both. You can tune communication overlapping, buffer sizes, gradient partitioning, and dozens of other parameters.

This granularity lets you find the **minimal intervention** needed to fit your model—avoiding unnecessary performance hits from over-aggressive offloading.

<h2>FSDP: Opinionated Simplicity</h2>

FSDP takes a more **opinionated approach**. You pick a sharding strategy—FULL_SHARD, SHARD_GRAD_OP, or NO_SHARD—and PyTorch handles the rest.

```python
from torch.distributed.fsdp import FullyShardedDataParallel as FSDP, ShardingStrategy

model = FSDP(
    model,
    sharding_strategy=ShardingStrategy.FULL_SHARD,
    cpu_offload=CPUOffload(offload_params=True),  # All or nothing
)
```

CPU offloading in FSDP is essentially **all-or-nothing**: you either offload parameters or you don't. You don't get the same fine-grained control to offload just specific layers.

The strategies map roughly to ZeRO stages, but you can't mix and match components as freely.

<h2>Which Approach Is Better?</h2>

Neither—they optimize for different scenarios:

**Choose DeepSpeed when:**

- You need fine-grained control over memory management
- You're right at your memory limit and want to offload minimally
- You want to experiment with advanced optimizations (ZeRO-Infinity, communication tuning)
- You're willing to invest time tuning configuration parameters

**Choose FSDP when:**

- You want native PyTorch without external dependencies
- You prefer simpler, opinionated defaults over extensive configuration
- You're building on PyTorch's official distributed training roadmap
- You want "pick a strategy and go" simplicity

**The practical reality:** For many fine-tuning scenarios, FSDP's strategies are sufficient. But when you need to squeeze every bit of memory efficiency—or when you're working at the edge of what's possible on your hardware—DeepSpeed's configurability becomes invaluable.

---

# FSDP Sharding Strategies

Just like DeepSpeed has three ZeRO stages, FSDP offers multiple sharding strategies. They map roughly to ZeRO's stages but with different names and slightly different behavior. These strategies control the trade-off between memory savings and the communication overhead.

## FULL_SHARD (≈ ZeRO-3)

This is the most aggressive strategy—equivalent to DeepSpeed ZeRO-3.

Parameters, gradients, and optimizer states are all sharded across GPUs. No component is fully replicated.

```python
from torch.distributed.fsdp import ShardingStrategy

sharding_strategy = ShardingStrategy.FULL_SHARD
```

**Memory savings:** Maximum\
**Communication overhead:** Highest\
**Use when:** Your model won't fit with less aggressive sharding

## SHARD_GRAD_OP (≈ ZeRO-2)

Shards gradients and optimizer states, but keeps parameters replicated across all GPUs. This is equivalent to ZeRO-2.

```python
sharding_strategy = ShardingStrategy.SHARD_GRAD_OP
```

**Memory savings:** High\
**Communication overhead:** Moderate\
**Use when:** You need significant memory savings with reasonable communication

This is typically the **sweet spot** for most fine-tuning scenarios—just like ZeRO-2.

## NO_SHARD (≈ DDP)

No sharding at all—equivalent to standard PyTorch DDP. Everything is replicated.

```python
sharding_strategy = ShardingStrategy.NO_SHARD
```

**Memory savings:** None\
**Communication overhead:** Lowest\
**Use when:** Your model fits on a single GPU and you just want faster training

You'd rarely use this with FSDP—if you don't need sharding, regular DDP is simpler.

## HYBRID_SHARD

A special strategy that full shards within a node but replicates (DDP) across nodes. Useful for multi-node setups where inter-node communication is slower than intra-node.

```python
sharding_strategy = ShardingStrategy.HYBRID_SHARD
```

---

# Implementing FSDP with Hugging Face

The good news: Hugging Face `Trainer` supports FSDP natively, making it as easy to use as DeepSpeed.

Here's how you enable FSDP in your training code:

<h2>Option 1: Via TrainingArguments</h2>

The simplest approach—pass FSDP settings directly to `TrainingArguments`:

```python
from transformers import TrainingArguments, Trainer

training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    learning_rate=2e-4,
    bf16=True,
    gradient_accumulation_steps=4,
    fsdp="full_shard auto_wrap",  # Enable FSDP
    fsdp_config={
        "min_num_params": 1e8,  # Only wrap layers with 100M+ params
        "transformer_layer_cls_to_wrap": ["LlamaDecoderLayer"],
    },
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
)

trainer.train()
```

**Key parameters:**

- `fsdp`: Space-separated string of FSDP features
  - `full_shard`: Use FULL_SHARD strategy (≈ ZeRO-3)
  - `shard_grad_op`: Use SHARD_GRAD_OP strategy (≈ ZeRO-2)
  - `auto_wrap`: Automatically wrap model layers for sharding
- `fsdp_config`: Dictionary with additional settings
  - `min_num_params`: Only wrap layers above this parameter count
  - `transformer_layer_cls_to_wrap`: Specific layer classes to wrap

The `auto_wrap` feature is important—it tells FSDP which parts of your model should be sharded. For transformer models, you typically want to wrap at the **layer level** (each transformer block), not the entire model.

<h2>Option 2: Via Configuration File</h2>

You can also use a YAML config file, similar to DeepSpeed's approach:

```python
training_args = TrainingArguments(
    fsdp_config="fsdp_config.yaml",
    # ... rest of your args
)
```

Example `fsdp_config.yaml`:

```yaml
fsdp_config:
  sharding_strategy: "FULL_SHARD"
  cpu_offload: false
  backward_prefetch: "BACKWARD_PRE"
  forward_prefetch: true
  transformer_layer_cls_to_wrap:
    - "LlamaDecoderLayer"
    - "GPT2Block"
```

This gives you the configuration-file approach while still using PyTorch's native FSDP.

---

# Wrapping Strategies: Getting Granularity Right

One of FSDP's most important concepts is **wrapping granularity**—deciding which parts of your model get sharded together.

If you wrap the entire model as one unit, you're essentially back to DDP—no memory savings.

If you wrap every single parameter individually, communication overhead becomes overwhelming.

The sweet spot for transformers: **wrap at the layer level**.

```python
fsdp_config = {
    "transformer_layer_cls_to_wrap": [
        "LlamaDecoderLayer",  # For Llama models
        "GPT2Block",          # For GPT-2
        "BertLayer",          # For BERT
    ],
}
```

This tells FSDP: "Treat each transformer layer as a shardable unit."

During forward pass, FSDP will:

1. Gather parameters for one layer across GPUs
2. Compute that layer's output
3. Discard the gathered parameters
4. Move to the next layer

This gives you memory savings without excessive communication.

---

> [!NOTE]
>
> **How to Find the Right Layer Class Name**
>
> To wrap at the layer level, you need to know your model's layer class name.
>
> Quick way to find it:
>
> ```python
> print(model)
> ```
>
> Look for the repeating structure in the output. For Llama models, you'll see `LlamaDecoderLayer`. For GPT-2, it's `GPT2Block`.
>
> You can also check the model's source code on Hugging Face to confirm the exact class name.

---

# Advanced FSDP Options

Beyond basic sharding strategies, FSDP offers several optimizations for fine-tuning performance:

<h2>CPU Offloading</h2>

Move parameters to CPU when not in use—saves GPU memory at the cost of transfer overhead:

```python
from torch.distributed.fsdp import CPUOffload

fsdp_config = {
    "cpu_offload": True,
}
```

Useful when GPU memory is extremely constrained, but can significantly slow training.

<h2>Mixed Precision</h2>

FSDP integrates seamlessly with mixed precision training:

```python
training_args = TrainingArguments(
    bf16=True,  # or fp16=True
    fsdp="full_shard auto_wrap",
)
```

Use `bf16` on newer GPUs (A100, H100) for better numerical stability. Use `fp16` on older GPUs (V100).

<h2>Activation Checkpointing</h2>

Combine with gradient checkpointing to save even more memory:

```python
model.gradient_checkpointing_enable()

training_args = TrainingArguments(
    gradient_checkpointing=True,
    fsdp="full_shard auto_wrap",
)
```

Trade computation for memory—useful when sequence length is the bottleneck.

---

# Combining FSDP with QLoRA

Just like DeepSpeed, FSDP works beautifully with parameter-efficient fine-tuning methods like QLoRA.

Here's how to combine them:

```python
from peft import LoraConfig, get_peft_model
from transformers import TrainingArguments

# 1. Load and quantize base model
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=BitsAndBytesConfig(
        load_in_4bit=True,
        bnb_4bit_compute_dtype=torch.bfloat16,
    ),
)

# 2. Add LoRA adapters
lora_config = LoraConfig(
    r=16,
    lora_alpha=32,
    target_modules=["q_proj", "v_proj"],
)
model = get_peft_model(model, lora_config)

# 3. Enable FSDP
training_args = TrainingArguments(
    fsdp="shard_grad_op auto_wrap",  # SHARD_GRAD_OP strategy
    fsdp_config={
        "transformer_layer_cls_to_wrap": ["LlamaDecoderLayer"],
    },
    bf16=True,
)

trainer = Trainer(model=model, args=training_args, ...)
trainer.train()
```

This combination gives you:

- **QLoRA's memory efficiency** from 4-bit quantization
- **FSDP's multi-GPU scaling** for gradients and optimizer states
- **The ability to fine-tune massive models** on mid-tier hardware

It's one of the most powerful setups for practical LLM fine-tuning.

---

# 🎥 Video Walkthrough: Fine-Tuning with FSDP

Watch the following video for a complete walkthrough of setting up FSDP with Hugging Face Trainer:

[![Watch on YouTube: Title](https://img.youtube.com/vi/youtube_video_id/hqdefault.jpg)](https://www.youtube.com/watch?v=youtube_video_id)

**Video covers:**

- Setting up the FSDP configuration
- Choosing the right sharding strategy
- Wrapping transformer layers correctly
- Monitoring memory usage across GPUs
- Comparing training speed with DeepSpeed

---

# Next Steps: Config-Based Training with Axolotl

You now understand two approaches to memory-efficient multi-GPU training:

- **DeepSpeed ZeRO** (fine-grained control, external library)
- **PyTorch FSDP** (opinionated simplicity, native PyTorch)

Both let you scale beyond single-GPU limits by sharding model states across devices.

But there's one more piece of the distributed training puzzle we haven't covered: **making all of this reproducible and production-ready**.

Right now, your training involves:

- Writing Python scripts with specific hyperparameters
- Managing configuration files
- Coordinating distributed launches
- Tracking experiments manually

As you move toward serious fine-tuning projects, you need a system that:

- Captures every hyperparameter in version control
- Makes experiments reproducible from a single config file
- Provides consistent interfaces across different training backends
- Integrates seamlessly with experiment tracking

That's where **Axolotl** comes in—a configuration-first framework built specifically for LLM fine-tuning.

In the next lesson, we'll see how Axolotl wraps DeepSpeed, FSDP, and other backends behind clean YAML configs, making production-grade training workflows much simpler.

Let's keep going.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous -DeepSpeed ZeRO for LLM Fine-Tuning](./06-deepspeed-zero-for-llm-fine-tuning-efficient-multi-gpu.md)

➡️ [Next - Axolotl for Reproducible LLM Training](./08-axolotl-for-reproducible-llm-training-configuration-driven.md)

---

<br>

## Resources

- [LLMED Week 4 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week4)

---

[⬅️ Previous: DeepSpeed ZeRO for LLM Fine-Tuning: Efficient Multi-GPU Memory Sharding](./06-deepspeed-zero-for-llm-fine-tuning-efficient-multi-gpu.md) · [📚 Contents](../README.md) · [Next: Axolotl for Reproducible LLM Training: Configuration-Driven Fine-Tuning at Scale ➡️](./08-axolotl-for-reproducible-llm-training-configuration-driven.md)
