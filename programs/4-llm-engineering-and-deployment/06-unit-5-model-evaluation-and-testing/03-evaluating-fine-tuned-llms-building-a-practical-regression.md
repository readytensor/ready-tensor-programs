<!-- Generated from Ready Tensor lesson zWb8MKvJ. Edit the converter, not this file. -->

# Evaluating Fine-Tuned LLMs: Building a Practical Regression Suite

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 5 - Model Evaluation & Testing](./README.md) · Lesson 3 of 4  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk5-L2-evaluate-llms.jpeg](./images/03-llmed-wk5-l2-evaluate-llms.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - LLM Evaluation Basics](./02-llm-evaluation-basics-methods-metrics-and-regression-testing.md)

➡️ [Next - Publishing Fine-Tuned LLMs](./04-publishing-fine-tuned-llms-model-cards-versioning-and.md)

---

<br>

> [!NOTE]
>
> # Build Your First Regression Suite
>
> Last lesson, you learned why evaluation matters and why single metrics aren't enough.
>
> </br>
>
> In this lesson, you'll build a practical, lightweight regression suite that combines standard benchmarks with domain evaluation and operational checks. You'll catch catastrophic forgetting early, measure task-specific improvements, and validate production readiness — exactly how real engineering teams evaluate models.
>
> </br>
>
> By the end, you'll know how to run consistent evaluations across model versions, interpret results with confidence, and ship fine-tuned LLMs without guessing.

---

# The Goal: A Complete Regression Suite

Fine-tuning often makes your model _feel_ better.\
But in production, “feels better” isn’t a metric.

A proper evaluation suite tells you three things:

1. **Did domain performance improve?**\
   → Does your summarizer actually summarize better?

2. **Did general ability stay intact?**\
   → Did you accidentally ruin reasoning or commonsense?

3. **Does the model behave predictably?**\
   → Are outputs too long? Too short? Refusing? Hallucinating?

We’ll build a clean, modular suite that measures all three.\
Nothing fancy. Nothing brittle. Just the essentials that work.

---

# Repository Structure

Here's what we'll build:

```txt
rt-llm-eng-cert-week5/
├── code/
│   ├── run_eval_suite.py      # Main evaluation runner
│   ├── benchmark_eval.py      # MMLU & HellaSwag
│   ├── domain_eval.py         # SAMSum ROUGE scores
│   ├── operational_eval.py    # Operational checks
│   └── utils.py               # Model loading & results
├── config/
│   └── eval_config.yaml       # Evaluation settings
└── data/
    ├── datasets/              # SAMSum test data
    └── outputs/               # Model artifacts & results
```

This keeps evaluation logic separate, configuration centralized, and results organized by model version.

---

# Type 1: Domain Evaluation

You’ve been working with SAMSum since Week 1.\
Domain evaluation simply formalizes what you’ve been doing:

- Load dialogues
- Generate summaries
- Compare them to reference summaries
- Report ROUGE-1, ROUGE-2, ROUGE-L

This is your **primary signal**.\
If these numbers don’t go up, your fine-tune didn’t actually help.

But domain metrics alone aren’t enough.\
Fine-tuning can quietly break other things — and you won’t notice until a user does.

So we add two more pieces.

---

# Type 2: Benchmarks

Fine-tuning pushes the model to specialize.\
Sometimes, it specializes too much and loses skills it used to have.

That’s catastrophic forgetting.

We catch it with two small benchmarks:

## HellaSwag — checking commonsense

HellaSwag is great at catching reasoning drift.\
If your summarizer suddenly can’t complete a basic scenario, that’s a problem.

## MMLU (subset) — checking practical reasoning

MMLU has 57 subjects. We only need a few:

- reading comprehension
- logical fallacies
- psychology

These align well with summarizing human conversations.

**We’re not chasing leaderboard numbers here.**\
We’re watching for major drops.\
Small fluctuations are normal. Big drops mean training broke something.

---

# Type 3: Operational Checks (Production Readiness)

Real-world models fail in predictable ways. Operational checks catch these failures before they reach users.

## Length Check

Summaries that are too long defeat the purpose. Summaries that are too short miss critical information.

We set simple thresholds:

- **Maximum:** 150 words

This isn't about perfection — it's about preventing obvious failures like 500-word "summaries".

In `operational_eval.py`:

```python
def check_summary_length(summary, max_length):
    word_count = len(summary.split())

    if word_count > max_length:
        return {'pass': False, 'violation': 'too_long', 'word_count': word_count}
    else:
        return {'pass': True, 'violation': None, 'word_count': word_count}
```

Simple, fast, effective.

## What Else Could You Check?

Here are operational checks you might add for production systems:

### 1. Refusal Detection

Catch when the model refuses to answer instead of summarizing:

```python
refusal_patterns = ["i cannot", "i can't", "unable to", "i apologize"]
is_refusal = any(pattern in summary.lower() for pattern in refusal_patterns)
```

### 2. Hallucination Detection

Flag summaries that introduce information not in the dialogue:

```python
dialogue_words = set(dialogue.lower().split())
summary_words = set(summary.lower().split())
common_words = {'the', 'a', 'is', 'and', 'to', 'of', 'they', 'he', 'she'}
novel_words = summary_words - dialogue_words - common_words
hallucination_risk = len(novel_words) / len(summary_words) > 0.4
```

### 3. Format Validation

Check that summaries follow expected structure (single paragraph, no bullet points, proper capitalization).

### 4. Tone Appropriateness

For customer-facing applications, ensure summaries maintain professional tone even when conversations contain frustration.

**Important Note**: These checks are heuristics, not guarantees. They catch obvious failures but don't replace human evaluation for edge cases.

We implement the length check in the starter code. The others are exercises for you to add based on your specific production requirements.

---

# Configuration: One File for Everything

All evaluation settings live in one place:

`config/eval_config.yaml`

```yaml
# Evaluation toggles
enable_benchmarks: false
enable_domain: false
enable_operational: true

# Benchmark settings
mmlu_samples: 33
mmlu_subjects:
  - high_school_psychology
  - logical_fallacies
  - moral_disputes

hellaswag_samples: 100

# Domain evaluation - SAMSum
samsum_dataset_path: data/datasets/knkarthick_samsum
samsum_split: test
samsum_samples: 100

# Operational checks
max_summary_length: 150

# Generation settings
max_new_tokens: 200
temperature: 0.7
do_sample: false
```

This keeps your code clean — you never change Python files just to tweak evaluation settings.

---

# Running Evaluations

We support three kinds of model artifacts:

### 1. **LoRA fine-tuned models**

```bash
python code/run_eval_suite.py \
    --model_path data/outputs/llama-1b-samsum/lora_adapters \
    --model_type lora \
    --base_model meta-llama/Llama-3.2-1B-Instruct
```

### 2. **Full fine-tuned models**

```bash
python code/run_eval_suite.py \
    --model_path data/outputs/llama-3b-samsum/final_model \
    --model_type full
```

### 3. **Base models**

```bash
python code/run_eval_suite.py \
    --model_path meta-llama/Llama-3.2-1B-Instruct \
    --model_type full \
    --output_name llama-3.2-1b-base
```

So we will have one runner to support any model version and provide consistent metrics.

---

# Interpreting Results

Let’s compare:

- Base Llama-3.2-1B\
  vs
- QLoRA fine-tuned Llama-3.2-1B on SAMSum

<h2>Domain (ROUGE)</h2>

| Metric | Base | Fine-tuned | Change |
| ------ | ---- | ---------- | ------ |
| R-1    | 34.2 | 46.3       | +35%   |
| R-2    | 11.1 | 20.7       | +87%   |
| R-L    | 25.7 | 38.5       | +50%   |

Big improvements — exactly what you’d expect after fine-tuning.

<h2>Benchmarks</h2>

| Metric    | Base | Fine-tuned | Change |
| --------- | ---- | ---------- | ------ |
| MMLU      | 49.5 | 47.5       | –2%    |
| HellaSwag | 62.0 | 59.0       | –3%    |

Small dips are observed, which is totally normal. The good news is that the model still retains most of its general capabilities. We clearly do not have catastrophic forgetting.

<h2>Operational</h2>

All summaries stayed under the 150-word limit, which is what we want for a customer-support workflow.\
This check is intentionally simple, but it highlights an important idea: models often drift toward verbosity or odd behaviors after fine-tuning, and operational tests catch these shifts early.

What we implemented here is just a demonstration.\
You’re encouraged to add the other checks we discussed earlier — refusal detection, hallucination heuristics, tone and structure checks — whatever matters for your production environment.

These small tests do a lot of work. They make sure the model behaves in a way that won’t surprise downstream systems or end users.

---

# The Verdict

This evaluation gives us a clear picture:

- domain performance improved
- general reasoning stayed stable
- outputs remain predictable

Together, these signals tell us the model is **ready for production use**.

And this is exactly why a regression suite matters.\
It replaces guesswork with evidence — the kind of evidence you want running automatically in your CI/CD pipeline every time a new model version is trained or deployed.

A suite like this becomes the gatekeeper for model quality, ensuring each new version is genuinely better, not just different.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - LLM Evaluation Basics](./02-llm-evaluation-basics-methods-metrics-and-regression-testing.md)

➡️ [Next - Publishing Fine-Tuned LLMs](./04-publishing-fine-tuned-llms-model-cards-versioning-and.md)

---

<br>

## Resources

- [LLMED Week 5 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week5)

---

[⬅️ Previous: LLM Evaluation Basics: Methods, Metrics, and Regression Testing](./02-llm-evaluation-basics-methods-metrics-and-regression-testing.md) · [📚 Contents](../README.md) · [Next: Publishing Fine-Tuned LLMs: Model Cards, Versioning, and Hugging Face ➡️](./04-publishing-fine-tuned-llms-model-cards-versioning-and.md)
