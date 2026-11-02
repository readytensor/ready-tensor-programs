<!-- Generated from Ready Tensor lesson QEXSJNen. Edit the converter, not this file. -->

# Fine-Tuning Llama 3: Complete QLoRA Training Pipeline

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 3 - LLM Fine-Tuning in Practice](./README.md) · Lesson 4 of 7  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

---

![LLMED-wk3-l3-llama3.2-1b-finetuning.webp](./images/04-llmed-wk3-l3-llama3-2-1b-finetuning.webp)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Fine-Tuning GPT Models](./03-fine-tuning-gpt-models-openai-s-managed-fine-tuning-api.md)

➡️ [Next - Fine-Tuning LLMs on RunPod](./05-fine-tuning-llms-on-runpod-your-cloud-gpu-training-setup.md)

---

<br>
<br>

> [!NOTE]
>
> **Building the Complete QLoRA Training Pipeline**
>
> You've already built your baseline and evaluated GPT-4o-mini through managed fine-tuning.\
> Now it's time to take control — to **fine-tune an open-weight model yourself**.
>
> </br>
>
> In this lesson, you'll train **Llama 3.2 1B-Instruct** on the **SAMSum dialogue summarization** dataset using QLoRA — a combination of 4-bit quantization and LoRA adapters.
>
> </br>
>
> We'll reuse everything you built in the earlier lessons: dataset loading, configuration management, and evaluation functions.\
> Then we'll add the **training pipeline** — with masking logic, Trainer setup, and model checkpointing.
>
> </br>
>
> By the end, you'll have a **reproducible training script**, a set of LoRA adapters, and measurable performance gains over your baseline.
>
> </br>
>
> **A note on goals:** This lesson focuses on getting the mechanics right — building a working pipeline that runs end-to-end. We're not optimizing for peak performance yet. That comes next, when we add experiment tracking and hyperparameter search.

---

# From Baselines to Training Custom Models

So far, you've loaded and cached SAMSum, run inference on base models, and computed ROUGE metrics for baseline evaluation.

Now you'll reuse those components and focus on what's new — **fine-tuning the model**.

This workflow is implemented in modular Python scripts, not notebooks. It's designed to scale and stay reproducible across runs.

**In this lesson, you'll:**

- Apply assistant-only masking to focus training on summaries
- Configure the Trainer API with QLoRA-specific settings
- Run your first full training loop
- Save and evaluate your LoRA adapters

---

# QLoRA Training Pipeline: The Big Picture

![qlora-training-workflow.jpeg](./images/04-qlora-training-workflow.jpeg)

## The Tools Behind the Training

This workflow relies on the same stack you've been using in earlier lessons:

- **transformers** — Loads models and tokenizers, handles training loops via Trainer API
- **PEFT** — Provides LoRA/QLoRA functionality for parameter-efficient fine-tuning
- **bitsandbytes** — Enables 4-bit quantization and 8-bit optimizers
- **datasets** — Handles SAMSum loading, caching, and preprocessing
- **accelerate** — Manages device placement and distributed training setup

You've already used these tools for evaluation. Now you're using them for training.

---

> [!NOTE]
>
> **Complete Code Available**
>
> All code for this lesson is available in the repository linked in the **Resources** section at the bottom of this page. You'll find the full training pipeline, utilities, and configuration files ready to run.

---

<h2> 🎥 QLoRA Fine-Tuning Pipeline Overview </h2>

In this video, you'll get a complete high-level understanding of the QLoRA fine-tuning pipeline, including both training and evaluation workflows. This overview will help you navigate the code repository without getting lost in implementation details.

[![Watch on YouTube: QLoRA Fine-Tuning Pipeline Overview](https://img.youtube.com/vi/s6cEPhlu190/hqdefault.jpg)](https://www.youtube.com/watch?v=s6cEPhlu190)

---

<h2> 🎥 QLoRA Preprocessing: Visual Walkthrough </h2>

In this video, you'll see exactly what happens to your data during preprocessing by examining the outputs at each transformation step. We demonstrate the mechanics using a concrete example to make the concepts clear and practical.

[![Watch on YouTube: QLoRA Preprocessing Deep Dive](https://img.youtube.com/vi/KPe7az5MyBw/hqdefault.jpg)](https://www.youtube.com/watch?v=KPe7az5MyBw)

---

<h2> 🎥 QLoRA Training: From Setup to Execution </h2>

In this video, you'll learn how to set up your model with quantization and LoRA adapters, implement dynamic padding for efficient training, and execute the fine-tuning process using HuggingFace Trainer.

[![Watch on YouTube: QLoRA Training Walkthrough](https://img.youtube.com/vi/LcuESD_jhtw/hqdefault.jpg)](https://www.youtube.com/watch?v=LcuESD_jhtw)

---

<h2> 🎥 QLoRA Evaluation: Measuring Fine-Tuning Success </h2>

In this video, you'll learn how to evaluate your fine-tuned QLoRA model by loading the adapters, generating predictions, and computing ROUGE scores to measure improvement over the baseline model.

[![Watch on YouTube: QLoRA Evaluation Walkthrough](https://img.youtube.com/vi/C0ZEGp5fnB8/hqdefault.jpg)](https://www.youtube.com/watch?v=C0ZEGp5fnB8)

---

## The Components We're Reusing

We built these utilities in earlier lessons, and now they come together:

| Module                        | Purpose                                                           |
| ----------------------------- | ----------------------------------------------------------------- |
| `load_config()`               | Loads training configuration from `config.yaml`                   |
| `load_and_prepare_dataset()`  | Downloads, caches, and subsets SAMSum                             |
| `setup_model_and_tokenizer()` | Loads the base Llama 3.2 model with quantization and LoRA enabled |
| `build_messages_for_sample()` | Formats conversation text for chat-style tokenization             |

These handle dataset, configuration, and model setup. You'll focus purely on **training logic**.

---

# Configuration: Your Training Blueprint

Before we dive into the training code, let's look at what's driving it — the `config.yaml` file.

You've already seen the dataset section in earlier lessons. Now we'll use the rest of the configuration: quantization settings, LoRA parameters, and training hyperparameters.

Here's the full config:

```yaml
# ==============================================
# Model Configuration
# ==============================================
base_model: meta-llama/Llama-3.2-1B-Instruct
tokenizer_type: meta-llama/Llama-3.2-1B-Instruct

# ==============================================
# Dataset
# ==============================================
dataset:
  name: knkarthick/samsum
  cache_dir: ../data/datasets
  field_map:
    input: dialogue
    output: summary
  type: completion
  splits:
    train: all
    validation: 200
    test: 200
  seed: 42

task_instruction: >
  You are a helpful assistant who writes concise, factual summaries of conversations.
  Summarize the following conversation into a single sentence.

# ==============================================
# Quantization (for QLoRA)
# ==============================================
load_in_4bit: true
bnb_4bit_quant_type: nf4
bnb_4bit_use_double_quant: true
bnb_4bit_compute_dtype: bfloat16

# ==============================================
# LoRA Configuration
# ==============================================
lora_r: 8
lora_alpha: 16
lora_dropout: 0.1
target_modules: ["q_proj", "v_proj", "k_proj", "o_proj"]

# ==============================================
# Training Configuration
# ==============================================
num_epochs: 1
max_steps: 400
learning_rate: 2e-5
batch_size: 4
gradient_accumulation_steps: 4
sequence_len: 512
lr_scheduler: cosine
warmup_steps: 50
bf16: true
logging_steps: 25
save_steps: 100
save_total_limit: 2
optim: paged_adamw_8bit

# ==============================================
# Output & Logging
# ==============================================
output_dir: ./outputs/lora_samsum
wandb_project: llama3_samsum
wandb_run_name: lora-finetuning-default-hps
```

Let's break down the new sections you're using in this lesson.

## Quantization Settings

These control how the model loads in memory:

```yaml
load_in_4bit: true
bnb_4bit_quant_type: nf4
bnb_4bit_use_double_quant: true
bnb_4bit_compute_dtype: bfloat16
```

**What this does:** Loads the model in 4-bit precision using NormalFloat4 (nf4) quantization. The model uses 4-bit weights during training but computes in bfloat16 for stability. Double quantization compresses the quantization constants themselves for extra memory savings.

**Why it matters:** A full-precision 1B model needs \~4GB of memory. With 4-bit quantization, you fit it in \~1GB — making fine-tuning possible on consumer GPUs.

## LoRA Configuration

These define your adapter parameters:

```yaml
lora_r: 8
lora_alpha: 16
lora_dropout: 0.1
target_modules: ["q_proj", "v_proj", "k_proj", "o_proj"]
```

**What this does:** Injects low-rank adapters with rank 8 into the query, key, value and output projection layers (i.e. all attention blocks in the LLaMA model). The alpha/r ratio (16/8= 2) controls the scaling of LoRA updates. Dropout helps prevent overfitting.

**Why it matters:** Instead of updating all 1 billion parameters, you're training only \~1-2 million parameters in the adapters. This is what makes fine-tuning fast and memory-efficient.

## Training Hyperparameters

These control the optimization process:

```yaml
num_epochs: 1
learning_rate: 2e-4
batch_size: 4
gradient_accumulation_steps: 4
sequence_len: 512
lr_scheduler: cosine
warmup_steps: 50
```

**What this does:** Trains for 1 epoch with a learning rate of 2e-4, using an effective batch size of 16 (4 × 4 gradient accumulation). Sequences are capped at 512 tokens. The cosine scheduler gradually reduces the learning rate after 50 warmup steps.

**Why it matters:** These are conservative settings that work well for most instruction fine-tuning tasks. You can experiment with these later, but they're a solid starting point.

## Memory Optimization

Two settings keep memory usage low:

```yaml
bf16: true
optim: paged_adamw_8bit
```

**BFloat16 training** uses 16-bit precision for activations and gradients — much faster than 32-bit with minimal quality loss.

**Paged AdamW 8-bit** reduces optimizer state memory by using 8-bit precision and paging optimizer states to CPU when needed.

Together, these let you train on GPUs with 16GB or less.

---

**The big picture:** This configuration gives you a production-ready training setup with minimal memory requirements and solid baseline hyperparameters. Everything is exposed in YAML so you can experiment later without touching code.

Now let's see how the training script uses these settings.

---

# Fine-Tuning Implementation - Key Components

Your main fine-tuning logic now lives in the training script. Here's what's new:

- **`preprocess_samples()`** — converts dialogue/summary pairs into tokenized chat sequences and applies assistant-only masking
- **`train_model()`** — configures the `Trainer` API, runs training, and saves LoRA adapters
- **`main()`** — loads config, initializes model, dataset, and starts training

Let's walk through each one.

---

## 1️⃣ Assistant-Only Masking

To train effectively on instruction data, you need to compute loss **only on the assistant's tokens** — the summary in this case.

Why? Because you don't want the model wasting capacity learning to predict the user's dialogue. You want it focused on generating high-quality summaries.

Here's how that works in code:

```python
def preprocess_samples(examples, tokenizer, task_instruction, max_length):
    """Tokenize dialogues and apply assistant-only masking for causal LM."""
    input_ids_list, labels_list, attn_masks = [], [], []

    for d, s in zip(examples["dialogue"], examples["summary"]):
        # Build message sequences
        msgs_full = build_messages_for_sample({"dialogue": d, "summary": s}, task_instruction, include_assistant=True)
        msgs_prompt = build_messages_for_sample({"dialogue": d, "summary": s}, task_instruction, include_assistant=False)

        text_full = tokenizer.apply_chat_template(msgs_full, tokenize=False, add_generation_prompt=False)
        text_prompt = tokenizer.apply_chat_template(msgs_prompt, tokenize=False, add_generation_prompt=True)
        prompt_len = len(text_prompt)

        tokens = tokenizer(
            text_full,
            max_length=max_length,
            truncation=True,
            padding="max_length",
            add_special_tokens=False,
            return_offsets_mapping=True,
        )

        # Find where the assistant response starts by matching character positions
        # offset_mapping tells us which character positions each token came from
        # We find the first token that starts at or after prompt_len
        start_idx = next((i for i, (start, _) in enumerate(tokens["offset_mapping"]) if start >= prompt_len), len(tokens["input_ids"]))

        # Mask everything before the assistant response with -100 (ignored in loss)
        labels = [-100] * start_idx + tokens["input_ids"][start_idx:]

        input_ids_list.append(tokens["input_ids"])
        labels_list.append(labels)
        attn_masks.append(tokens["attention_mask"])

    return {"input_ids": input_ids_list, "labels": labels_list, "attention_mask": attn_masks}
```

The key insight: `offset_mapping` tells you which character positions each token came from. We tokenize the full conversation, find where the assistant's response starts in the character string, then mask everything before that point with `-100` (which the loss function ignores).

This ensures the model learns to generate summaries — not waste capacity predicting the user's dialogue.

---

> [!NOTE]
>
> **Reality Check: Why Masking Matters**
>
> Without proper masking, your model will try to learn patterns from both the user input and the assistant response. That sounds reasonable until you realize:
>
> **The model will never generate user inputs in production.** It only generates assistant responses.
>
> Training it to predict user text wastes capacity and can actually hurt performance — the model learns patterns it'll never use and might start generating summaries that mimic dialogue structure instead of concise summaries.
>
> Masking fixes this by focusing all learning on what the model will actually do: generate summaries.

---

## 2️⃣ Training Configuration

Now we configure the Trainer. This is where you specify batch sizes, learning rates, optimizer settings, and logging.

```python
def train_model(cfg, model, tokenizer, train_data, val_data):
    """Tokenize datasets, configure Trainer, and run LoRA fine-tuning."""
    task_instruction = cfg["task_instruction"]

    print("\n📚 Tokenizing datasets...")
    tokenized_train = train_data.map(
        lambda e: preprocess_samples(e, tokenizer, task_instruction, cfg["sequence_len"]),
        batched=True,
        remove_columns=train_data.column_names,
    )
    tokenized_val = val_data.map(
        lambda e: preprocess_samples(e, tokenizer, task_instruction, cfg["sequence_len"]),
        batched=True,
        remove_columns=val_data.column_names,
    )

    collator = DataCollatorForLanguageModeling(tokenizer=tokenizer, mlm=False)

    args = TrainingArguments(
        output_dir="./outputs/lora_samsum",
        num_train_epochs=cfg["num_epochs"],
        per_device_train_batch_size=cfg["batch_size"],
        gradient_accumulation_steps=cfg["gradient_accumulation_steps"],
        learning_rate=cfg["learning_rate"],
        lr_scheduler_type=cfg.get("lr_scheduler", "cosine"),
        warmup_steps=cfg.get("warmup_steps", 100),
        bf16=cfg.get("bf16", True),
        optim=cfg.get("optim", "paged_adamw_8bit"),
        logging_steps=cfg.get("logging_steps", 25),
        save_total_limit=cfg.get("save_total_limit", 2),
        report_to="wandb",
    )

    trainer = Trainer(
        model=model,
        args=args,
        train_dataset=tokenized_train,
        eval_dataset=tokenized_val,
        data_collator=collator,
    )

    print("\n🎯 Starting LoRA fine-tuning...")
    trainer.train()
    print("\n✅ Training complete!")

    save_dir = "./outputs/lora_samsum/lora_adapters"
    model.save_pretrained(save_dir)
    tokenizer.save_pretrained(save_dir)
    print(f"💾 Saved LoRA adapters to {save_dir}")
```

A few settings worth noting:

- **`bf16=True`** enables BFloat16 training for memory efficiency without losing much precision
- **`paged_adamw_8bit`** reduces optimizer memory footprint — critical when working with limited VRAM
- **`gradient_accumulation_steps`** simulates larger batch sizes by accumulating gradients across multiple forward passes before updating weights

The rest is standard Hugging Face Trainer configuration. It handles the training loop, logging, and checkpointing automatically.

---

## 3️⃣ Running the Training

Everything ties together in the `main()` entry point:

```python
def main():
    cfg = load_config()

    # Load dataset
    train_data, val_data, _ = load_and_prepare_dataset(cfg)

    # Initialize quantized model with LoRA adapters
    model, tokenizer = setup_model_and_tokenizer(cfg, use_4bit=True, use_lora=True)

    # Train
    train_model(cfg, model, tokenizer, train_data, val_data)
```

You load config, prepare data, initialize the model with 4-bit quantization and LoRA, and kick off training.

---

# Evaluating Your Fine-Tuned Model

Once training finishes, you'll want to evaluate your LoRA adapters to measure improvement.

The evaluation process looks almost identical to what you did with the base model — except now you're loading the fine-tuned adapters on top of the base model.

![qlora-evaluation-workflow.jpeg](./images/04-qlora-evaluation-workflow.jpeg)

Here's how that works:

```python
def evaluate_lora_model(cfg):
    """Load base model, attach LoRA adapters, and evaluate."""

    # Load base model (same as baseline evaluation)
    model, tokenizer = setup_model_and_tokenizer(cfg, use_4bit=True, use_lora=False)

    # Attach your fine-tuned LoRA adapters
    adapter_dir = "./outputs/lora_samsum/lora_adapters"
    model = PeftModel.from_pretrained(model, adapter_dir)
    model.eval()

    # Load validation data
    _, val_data, _ = load_and_prepare_dataset(cfg)

    # Generate predictions (same inference function as before)
    preds = generate_predictions(
        model=model,
        tokenizer=tokenizer,
        dataset=val_data,
        task_instruction=cfg["task_instruction"],
        batch_size=cfg.get("eval_batch_size", 4),
    )

    # Compute ROUGE scores (same as before)
    scores = compute_rouge(preds, val_data)

    return scores, preds
```

The only difference from baseline evaluation is this line:

```python
model = PeftModel.from_pretrained(model, adapter_dir)
```

You load the base model in 4-bit precision, then use `PeftModel.from_pretrained()` to attach your trained adapters. Everything else — dataset loading, inference, ROUGE computation — reuses the exact same utilities you built earlier.

When you run this evaluation, you'll see the results that we showed in the table above: **4.37% increase in ROUGE-L** over the base model.

---

# Results: Llama 3.2 1B on SAMSum

After fine-tuning with QLoRA + LoRA adapters, the model achieved the following ROUGE scores on the validation split (200 samples):

| Model                               | ROUGE-1    | ROUGE-2    | ROUGE-L    |
| ----------------------------------- | ---------- | ---------- | ---------- |
| **Base Llama 3.2 1B**               | 35.12%     | 13.04%     | 27.26%     |
| **Llama 3.2 1B (QLoRA fine-tuned)** | **47.33%** | **22.17%** | **39.13%** |

Our ROUGE-L score improved from 27.24% to 39.13%, a 11.89% improvement.

Your fine-tuned 1B parameter model — trained with parameter-efficient techniques on a single GPU — now outperforms its base version by a significant margin.

---

# Summary of Results So Far

Here's how all your models stack up:

| Model                        | Type                   | ROUGE-1    | ROUGE-2    | ROUGE-L    |
| ---------------------------- | ---------------------- | ---------- | ---------- | ---------- |
| **Llama 3.2 1B**             | Open-weight baseline   | 35.12%     | 13.04%     | 27.26%     |
| **GPT-4o-mini (base)**       | Frontier base          | 39.97%     | 15.50%     | 31.28%     |
| **GPT-4o-mini (fine-tuned)** | Managed fine-tuned     | 55.72%     | 32.80      | 47.77%     |
| **Llama 3.2 1B (QLoRA)**     | Self-hosted fine-tuned | **47.33%** | **22.17%** | **39.13%** |

Your fine-tuned Llama 3.2 1B now **surpasses** the base GPT-4o-mini across all ROUGE metrics, despite being over an order of magnitude smaller.

The improvement highlights how parameter-efficient fine-tuning on a single GPU can yield a lightweight model that rivals — and even exceeds — the performance of a much larger baseline.

---

# Take a Moment

Before we move on, pause for a second.\
What you just did is not trivial — it's a genuine milestone.

You didn't just run a model; you **taught** one.\
You took a base Llama 3.2 1B and trained it to generate concise, accurate summaries of conversations — something it couldn't do nearly as well before.

This might feel like a small step, but it’s not.

You’ve just fine-tuned a **billion-parameter model** on your own dataset — and in doing so, you’ve unlocked the deeper potential of language models themselves.

This is where you shift from simply _using_ AI to _advancing_ it — shaping its capabilities, behaviors, and outcomes through your own data and design.

From here on, every experiment you run builds on this foundation — a foundation of real control, creativity, and engineering insight.

---

# What's Next

You’ve built a complete fine-tuning pipeline — from loading data and applying masking to training and evaluating your model with QLoRA.\
Now it’s time to **run this pipeline at scale**.

So far, you’ve trained locally or in Colab, where GPU memory and runtime limits can slow you down.\
In the next lesson, you’ll move your workflow to **RunPod**, a cloud GPU platform that gives you full control over your environment.

You’ll learn how to:

- Set up and connect to a RunPod instance
- Transfer your fine-tuning code and data
- Launch training runs on powerful GPUs
- Monitor progress and manage costs efficiently

Once your training pipeline runs smoothly in the cloud, you’ll be ready to take it even further — adding experiment tracking, reproducibility, and hyperparameter tuning with **Weights & Biases (W\&B)**.

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Fine-Tuning GPT Models](./03-fine-tuning-gpt-models-openai-s-managed-fine-tuning-api.md)

➡️ [Next - Fine-Tuning LLMs on RunPod](./05-fine-tuning-llms-on-runpod-your-cloud-gpu-training-setup.md)

---

<br>
<br>

## Resources

- [LLMED Week 3 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week3)

---

[⬅️ Previous: Fine-Tuning GPT Models: OpenAI's Managed Fine-Tuning API Walkthrough](./03-fine-tuning-gpt-models-openai-s-managed-fine-tuning-api.md) · [📚 Contents](../README.md) · [Next: Fine-Tuning LLMs on RunPod: Your Cloud GPU Training Setup ➡️](./05-fine-tuning-llms-on-runpod-your-cloud-gpu-training-setup.md)
