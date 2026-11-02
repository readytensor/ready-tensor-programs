<!-- Generated from Ready Tensor lesson hF0A0MYP. Edit the converter, not this file. -->

# Publishing Fine-Tuned LLMs: Model Cards, Versioning, and Hugging Face

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 5 - Model Evaluation & Testing](./README.md) · Lesson 4 of 4  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk5-L3-Publishing-LLMs.jpeg](./images/04-llmed-wk5-l3-publishing-llms.jpeg)

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Evaluating Fine-Tuned LLMs](./03-evaluating-fine-tuned-llms-building-a-practical-regression.md)

➡️ [Next - Week 7 Overview](../07-unit-6-aws-foundations-for-llm-engineering/01-unit-6-overview-aws-for-llm-engineers.md)

---

<br>

> [!NOTE]
>
> **Your Fine-Tuned Model Isn’t Finished Until It’s Published**
>
> You’ve trained and evaluated a model. Now you need to turn it into something others can actually use.
>
> </br>
>
> This lesson shows you how to package, version, document, and publish your model so it becomes a clean, reproducible artifact rather than a folder on your machine.
>
> </br>
>
> By the end, you’ll know how to publish to Hugging Face, write a proper model card, track versions, and organize your work with W\&B — the same workflow you’ll use in your capstone and in real LLM teams.
>
> Let’s make your model real.

---

# Why Publishing Matters

When you finish fine-tuning, your model is still just a folder on your machine.\
It’s not a _versioned asset_. It’s not documented. It’s not reproducible.\
And nobody — not even future-you — can confidently pick it up and use it.

Publishing solves all of that.

A well-released model has three properties:

1. **It’s loadable** by anyone (or any system) with a simple snippet.
2. **It’s reproducible** because the training parameters, configuration, and evaluation results are attached to that exact version.
3. **It’s documented** so downstream users know what it does, what it doesn’t do, and how to run it safely.

When you publish a model, you’re no longer sharing a collection of files — you’re sharing a versioned product.

That mindset is the hallmark of an LLM engineer.

---

# Preparing Your Model for Release

Before you publish anything, take a moment to package your model the way a downstream engineer would expect.

The exact files depend on your training approach.

---

## Full fine-tuned model

A full fine-tune should include:

- `pytorch_model.bin` (or sharded weights)
- `config.json`
- `tokenizer.json`, `tokenizer.model`, `tokenizer_config.json`
- `generation_config.json` (optional but recommended)
- Your evaluation report (JSON or Markdown)
- Your model card (`README.md`)

If you trained with Axolotl, it already outputs a clean directory structure.\
Just publish the folder as-is.

## LoRA / QLoRA adapters

For LoRA adapters, include:

- the LoRA adapter weights directory
- the base model version you fine-tuned from
- the training config
- instructions in your model card for loading:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-1B-Instruct")
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3.2-1B-Instruct")
model = PeftModel.from_pretrained(model, "your-username/your-lora-repo")
```

---

**Alternative: Publish a merged model**

If you want users to load your model without dealing with adapters:

```bash
python -m peft.merge_and_unload --base_model meta-llama/Llama-3.2-1B-Instruct --adapter_path ./lora_adapters --output_path ./merged_model
```

Then publish the merged model instead. This makes loading simpler but creates a larger repository.

---

> [!IMPORTANT]
>
> **Key Rule for Publishing Your Model**
>
> _If someone else can’t load your model with 5 lines of code, it’s not ready for publishing._

---

# 🎥 Video Walkthrough: Push Your LLM to Hugging Face

In this walkthrough, you’ll learn how to publish your LoRA adapters to the Hugging Face Hub and load them back in any environment using simple Python code.

[![Watch on YouTube: Video Walkthrough: Publishing Fine-Tuned LLMs](https://img.youtube.com/vi/GDEanh06U1Y/hqdefault.jpg)](https://www.youtube.com/watch?v=GDEanh06U1Y)

---

# Publishing to Hugging Face Hub

To publish a model, you’ll need a **Hugging Face account**.\
You likely created one earlier in the program when downloading models, but if not, take a moment to create an account at:

<https://huggingface.co/join>

Once logged in, you can create model repositories, upload weights, and manage versions.

Authentication happens once via:

```bash
huggingface-cli login
```

After that, you’re ready to push your model.

## Push a model repository

Create an empty repo (or do this in the UI):

```bash
huggingface-cli repo create your-username/samsum-llama-1b --type model
```

Then push your model folder:

```bash
huggingface-cli upload ./final_model \
  --repo-id your-username/samsum-llama-1b \
  --repo-type model
```

That’s it.

The Hub automatically:

- creates a new revision
- tracks file changes
- makes your model loadable via Transformers

Now anyone can run:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("your-username/samsum-llama-1b")
model = AutoModelForCausalLM.from_pretrained("your-username/samsum-llama-1b")
```

This is also what deployment frameworks (vLLM, SageMaker, Modal) expect in Module 2.

> [!TIP]
>
> **Private HuggingFace Repositories**
>
> You can also create private repositories if you need to keep your model non-public while still using the Hub as your registry.

---

## Upload evaluation results

If your regression suite outputs a `results.json`, upload it:

```bash
huggingface-cli upload results.json \
  --repo-id your-username/samsum-llama-1b
```

Attaching eval results to your model is one of the most important habits you can form.\
A model without evaluation is a mystery.\
A model with poor evaluation documentation is a liability.

---

# Writing a Professional Model Card

A model card isn’t paperwork — it’s an engineering contract.

It tells downstream users:

- what this model is
- how it was trained
- how it was evaluated
- what it can safely be used for
- and what it _should not_ be used for

The best model cards are practical, honest, and reproducible.

Here’s a structure you can copy for your capstone project:

---

## Model Overview

Short description of what the model is and why it exists.

## Intended Use

What the model is _appropriate_ for.\
(e.g., summarizing short multi-turn conversations.)

## Not Intended For

What the model _should not_ be used for.\
(e.g., medical diagnoses, safety-critical decisions.)

## Training Data

- dataset: SAMSum
- number of samples
- preprocessing decisions

## Training Procedure

- base model
- training method (QLoRA or full fine-tune)
- hyperparameters
- training duration
- hardware

## Evaluation

Include the results from your regression suite:

- ROUGE scores
- MMLU subset score
- HellaSwag
- operational checks (length violations, refusals, etc.)

Then reference it in your model card:

```markdown
## Evaluation Results

Full results available in [results.json](./results.json)

| Metric | Score |
|--------|-------|
| ROUGE-1 | 46.3 |
| ROUGE-2 | 20.7 |
...
```

## Limitations and Risks

Be honest.\
No summarization model is perfect, and LLM engineers acknowledge that.

Common examples:

- may omit important details in long dialogues
- may produce generic summaries
- occasional hallucinations
- performance may degrade on out-of-domain text

## Inference Examples

Provide a working code snippet.\
Show an input + output example.

## Version History

- v1 — base model
- v2 — SAMSum fine-tune
- v2.1 — improved tuning, updated evals

This helps evaluators understand your development process.

---

# Model Versioning and Reproducibility

You’re not just releasing a model.\
You’re releasing a _version_ — a snapshot in the model’s evolution.

Every time you:

- change hyperparameters
- clean data
- improve training duration
- update the eval suite
- fix quality issues

…that constitutes a new version.

The Hub handles revision tracking automatically, but you should call out major versions explicitly in your **README.md** and evaluation files.

A good rule:

> If a user might see different behavior, it deserves a new version number.

This discipline matters when models are deployed in production, where version mismatches can break entire pipelines.

---

# Organizing Model Versions with W\&B Artifacts

W\&B Artifacts complement the Hub — they're your **experiment tracker** while the Hub is your **final registry**. During development, you might log 10 checkpoints to W\&B, but only publish the best one to the Hub.

You can log artifacts for:

- LoRA checkpoints
- full model weights
- training configs
- tokenizer
- regression suite results
- model card drafts

And artifacts automatically track lineage:

```txt
base model → lora checkpoint → final weights → published version
```

> [!NOTE]
>
> **Weights & Biases account**
>
> Before you start logging artifacts, you’ll need a **Weights & Biases account**.\
> If you’ve already been tracking training runs in earlier weeks, you’re good to go.\
> If not, create an account at:
>
> <https://wandb.ai/>
>
> Then authenticate once:
>
> ```bash
> wandb login
> ```

A simple logging pattern:

```python
import wandb

run = wandb.init(project="llm-samsum")

artifact = wandb.Artifact("llama1b-samsum", type="model")
artifact.add_dir("outputs/final_model")
run.log_artifact(artifact)
```

For your capstone, artifacts help you keep your experiments clean and traceable — especially if you iterate several times.

---

# Model Registries in Real Organizations

For this program, you’ll publish your model to the **public Hugging Face Hub**, because it enables easy sharing, grading, and reuse.

But in industry, many companies prohibit publishing any model — even privately — to third-party cloud platforms.

In those environments, teams rely on **internal model registries**, such as:

- W\&B Artifacts (private workspace)
- AWS SageMaker Model Registry (covered in Module 2)
- Azure ML / Vertex AI registries
- Self-hosted Hugging Face Hub (Enterprise edition)
- GitLab/GitHub Enterprise with object storage

The tools differ, but the principles don’t:

- each model is versioned
- each version has documentation
- each version has evaluation results
- each version is reproducible

Once you understand the workflow in this lesson, you’ll recognize the same pattern anywhere.

---

# Final Thoughts: Your Model Is Now a Product

You’ve completed the entire cycle:

- establishing a baseline
- fine-tuning and hyperparameter tuning
- evaluating
- regression testing
- publishing
- documenting
- versioning

This is the workflow real LLM engineers follow.

Your next step is your **Capstone Project**, where you’ll apply everything you’ve learned to prepare and publish your own model end-to-end — and produce a model card that demonstrates engineering maturity.

Then in Module 2, we’ll take your published model and show you how to **deploy it**, **serve it**, and **monitor it** in real production environments.

You’re ready.\
Let’s ship your first model.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Evaluating Fine-Tuned LLMs](./03-evaluating-fine-tuned-llms-building-a-practical-regression.md)

➡️ [Next - Week 7 Overview](../07-unit-6-aws-foundations-for-llm-engineering/01-unit-6-overview-aws-for-llm-engineers.md)

---

<br>

---

[⬅️ Previous: Evaluating Fine-Tuned LLMs: Building a Practical Regression Suite](./03-evaluating-fine-tuned-llms-building-a-practical-regression.md) · [📚 Contents](../README.md) · [Next: Unit 6 Overview: AWS for LLM Engineers ➡️](../07-unit-6-aws-foundations-for-llm-engineering/01-unit-6-overview-aws-for-llm-engineers.md)
