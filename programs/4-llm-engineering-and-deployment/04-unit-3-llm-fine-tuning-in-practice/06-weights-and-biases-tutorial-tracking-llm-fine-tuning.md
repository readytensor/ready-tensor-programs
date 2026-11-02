<!-- Generated from Ready Tensor lesson B7ZqSpbA. Edit the converter, not this file. -->

# Weights & Biases Tutorial: Tracking LLM Fine-Tuning Experiments

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 3 - LLM Fine-Tuning in Practice](./README.md) · Lesson 6 of 7  
**Licence:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

---

![LLMED-wk3-l4-wandb-intro.jpeg](./images/06-llmed-wk3-l4-wandb-intro.jpeg)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Fine-Tuning LLMs on RunPod](./05-fine-tuning-llms-on-runpod-your-cloud-gpu-training-setup.md)

➡️ [Next - LoRA Hyperparameter Tuning](./07-lora-hyperparameter-tuning-analyzing-systematic-fine-tuning.md)

---

<br>
<br>

> [!NOTE]
>
> **From One Run to Systematic Experimentation**
>
> You just fine-tuned your first model. It worked — you got results, saw improvement, and pushed it to the Hub.
>
> </br>
>
> But here's the question: **which hyperparameters did you use again?** Was that LoRA rank 8 or 16? Learning rate 1e-4 or 1e-5?
>
> </br>
>
> This is where experiment tracking comes in. As you start running multiple fine-tuning experiments — testing different LoRA ranks, learning rates, and configurations — you need a system to track what you tried, what worked, and why.\
> </br>
>
> In this lesson, we’ll integrate **Weights & Biases (W\&B)** into your fine-tuning pipeline to bring structure to your experimentation.\
> You’ll learn how to log hyperparameters, visualize metrics in real time, and organize multiple runs so you can make informed, data-driven decisions.
>
> </br>
>
> By the end, we’ll have a **repeatable and trackable fine-tuning workflow** — ready to execute multiple experiments on **RunPod**, analyze results through W\&B dashboards, and identify the configuration that delivers the **best model for your task**.

---

# Why Experiment Tracking Matters

You’ve fine-tuned a model. Great.\
But can you reproduce that same improvement next week? Or remember which learning rate or LoRA rank gave you the best result?

Without tracking, experiments become chaos — endless folders, cryptic filenames, and lost metrics.\
With W\&B, everything is automatically logged and stored in the cloud.

You can close your notebook, shut down your GPU, and still revisit every run later — parameters, loss curves, even system stats.

That’s how professionals iterate efficiently and keep their work reproducible.

---

# Getting Started with W\&B

Weights & Biases (W\&B) is an experiment tracking platform built for machine learning. It's widely used in both research and production — from individual practitioners to teams at OpenAI, Hugging Face, and major AI labs.

Here's what it does:

**Automatic logging**: Integrates with popular training frameworks (like Hugging Face Transformers) to log metrics, hyperparameters, and system info without manual work.

**Visual dashboards**: All your runs appear in an interactive dashboard where you can compare metrics, filter by hyperparameters, and spot patterns.

**Artifact tracking**: Beyond metrics, you can log model checkpoints, datasets, and evaluation results — keeping everything tied to specific experiments.

**Collaboration**: Share your workspace with teammates or generate public reports for portfolio projects.

W\&B isn't the only option — TensorBoard and MLflow are alternatives — but it's become the standard for LLM work because of its ease of use and rich feature set for comparing runs.

---

## Setting Up W\&B

First, create a free account at [wandb.ai](https://wandb.ai). You'll get an API key — keep it handy.

Install the library:

```python
!pip install -q wandb
```

Log in from your notebook:

```python
import wandb
wandb.login()
```

Paste your API key when prompted. You're authenticated and ready to track experiments.

---

## Minimal Example: Logging Your First Run

Before integrating with Hugging Face, let’s see how W\&B works in isolation.

```python
import wandb

wandb.init(
    project="llm-finetuning-demo",
    name="baseline-run",
    config={
        "learning_rate": 0.001,
        "lora_rank": 8,
        "epochs": 3
    }
)

for epoch in range(3):
    train_loss = 2.5 - (epoch * 0.4)
    val_loss = 2.7 - (epoch * 0.35)
    accuracy = 0.3 + (epoch * 0.12)
    wandb.log({"train_loss": train_loss, "val_loss": val_loss, "accuracy": accuracy})

wandb.finish()
```

You’ve just simulated an experiment — the dashboard now shows all metrics and configs automatically.\
Next, let’s connect this to real training.

---

# Integrating W\&B into Your Pipeline

Return to your Llama 3.2 fine-tuning code from the last lesson. Adding W\&B takes just a few lines.

First, initialize W\&B at the start of your notebook:

```python
import wandb

wandb.init(
    project="gsm8k-fine-tuning",
    name="llama-1b-lora-r16-baseline",
    config={
        "model": "meta-llama/Llama-3.2-1B-Instruct",
        "lora_r": 16,
        "lora_alpha": 32,
        "learning_rate": 1e-4,
        "epochs": 2
    }
)
```

Then add one parameter to your `TrainingArguments`:

```python
args = TrainingArguments(
    output_dir="./llama3_gsm8k_lora",
    num_train_epochs=2,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    learning_rate=1e-4,
    logging_steps=50,
    evaluation_strategy="epoch",
    save_strategy="epoch",
    bf16=True,
    optim="paged_adamw_8bit",
    report_to="wandb"  # 👈 This enables W&B logging
)
```

That's it. When you run `trainer.train()`, W\&B automatically logs training loss, evaluation metrics, learning rate schedule, and system info.

> [!NOTE]
>
> **You Don't Need to Rerun Now**
>
> We're showing you the integration so you understand how it works. In the next section, we'll run multiple experiments with W\&B tracking enabled — that's when you'll see the dashboard in action.

---

**What Gets Logged**

When you run training with W\&B enabled, here's what you'll see in your dashboard:

**Hyperparameters**: Everything in your `config` dict, plus all `TrainingArguments`.\
**Training metrics**: Loss, learning rate, epoch, step count — updated in real time.\
**Evaluation metrics**: Whatever your eval function computes (accuracy, perplexity, etc.).\
**System info**: GPU type, memory usage, Python version, library versions.\
**Code**: W\&B can save your notebook or script so you know exactly what code produced each run.

You don't have to manually log any of this. It happens automatically once you set `report_to="wandb"`.

---

# Planning a Few Targeted Experiments

Now that you know how W\&B works, let’s plan the experiments you’ll run in the next two lessons on **RunPod**.\
You won’t execute them in Colab — for now, we’re just defining what to test.

We’ll explore three key **hyperparameters** that most affect fine-tuning outcomes:

---

### **Experiment 1: LoRA Rank**

Try `r = 4`, `8`, and `16` while keeping other parameters constant.\
This explores how the number of trainable adapter parameters affects learning and generalization.

**Goal:** See if increasing rank consistently improves accuracy or if diminishing returns appear after a point.

---

### **Experiment 2: Learning Rate**

Try `1e-4` and `1e-5` while using your best LoRA rank from Experiment 1.\
This shows how learning rate controls convergence speed and stability.

**Goal:** Observe which learning rate gives smoother training and better final accuracy.

---

### **Experiment 3: Target Modules**

Compare two configurations for `target_modules`:

1. `["q_proj", "v_proj"]` — trains only the query and value projections (our baseline).
2. `["q_proj", "k_proj", "v_proj", "o_proj"]` — trains all attention block projections.

**Goal:** Determine whether fine-tuning the full attention block gives a meaningful accuracy boost over the lighter setup.

---

Together, these create a **small, well-structured experiment set** — six to eight runs in total, manageable on RunPod while still revealing clear performance patterns.

You’ll launch these experiments soon and track them side-by-side in W\&B.

---

# What Comes Next

You’ve now built a professional-grade experiment tracking workflow — structured, organized, and ready for scale.

Next, we’ll put it all into action.\
You’ll run your fine-tuning experiments on **RunPod**, monitor them in **Weights & Biases**, and analyze the results side by side to see which configuration truly performs best.

This is where experimentation turns into insight — and you identify the **best model for your task**.

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Fine-Tuning LLMs on RunPod](./05-fine-tuning-llms-on-runpod-your-cloud-gpu-training-setup.md)

➡️ [Next - LoRA Hyperparameter Tuning](./07-lora-hyperparameter-tuning-analyzing-systematic-fine-tuning.md)

---

<br>
<br>

---

[⬅️ Previous: Fine-Tuning LLMs on RunPod: Your Cloud GPU Training Setup](./05-fine-tuning-llms-on-runpod-your-cloud-gpu-training-setup.md) · [📚 Contents](../README.md) · [Next: LoRA Hyperparameter Tuning: Analyzing Systematic Fine-Tuning Experiments ➡️](./07-lora-hyperparameter-tuning-analyzing-systematic-fine-tuning.md)
