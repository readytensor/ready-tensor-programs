<!-- Generated from Ready Tensor lesson GLWMc6zW. Edit the converter, not this file. -->

# LLM Evaluation Basics: Methods, Metrics, and Regression Testing

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 5 - Model Evaluation & Testing](./README.md) · Lesson 2 of 4  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/)

---

![LLMED-Wk5-L1-LLM-Eval-Fundamentals.jpeg](./images/02-llmed-wk5-l1-llm-eval-fundamentals.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Week 5 Overview](./01-unit-5-overview-evaluating-and-publishing-fine-tuned-llms.md)

➡️ [Next - Evaluating Fine-Tuned LLMs](./03-evaluating-fine-tuned-llms-building-a-practical-regression.md)

---

<br>

> [!NOTE]
>
> # Importance of Rigorous Evaluations
>
> You fine-tuned a model. Great.\
> But did it actually get better? And better at what, exactly?
>
> </br>
>
> This lesson gives you the mental framework every LLM engineer needs: how to measure model quality in a way that’s meaningful, repeatable, and aligned with your use case.
>
> </br>
>
> You’ll learn why evaluation is much more than a single number, why loss isn’t enough, and why real-world performance often depends on the entire evaluation setup — metrics, baselines, prompts, scoring methods, and regression tests.
>
> </br>
>
> By the end, you’ll know how to read your model’s signals, catch regressions early, and make fine-tuning decisions with confidence rather than guesswork.

---

# LLM Evaluation ≠ Agentic System Evaluation

Before we go deeper, let’s make one thing clear:\
**we are evaluating the model, not the system built around it.**

Agentic systems combine many moving parts—retrieval, multiple LLM calls, tools, loops, and control logic. When evaluating such systems, you look at questions like:

- Did the agent complete the task end-to-end?
- Did it call the right tools?
- Did it recover from errors?
- Did its reasoning hold across multiple steps?

That’s **system-level evaluation**, and not what we are going to cover in this course.

Here, we focus on **model-level evaluation**:\
how well the underlying LLM follows instructions, reasons, stays consistent, and preserves safety after fine-tuning. Think of it as tuning a single instrument before you assemble the orchestra.

---

> [!NOTE]
>
> **Agentic System Evaluation**
>
> We covered Agentic System evaluation extensively in the [**Agentic AI Developer Certification (AAIDC)**](../../1-agentic-ai-essentials/README.md) program, particularly in Weeks 7 and 9 where we built evaluation frameworks for multi-agent systems.

---

# LLM Evaluation Is Hard

Evaluating an LLM isn’t like checking accuracy on a classifier. LLMs generate long, stylistic text, which introduces several challenges.

First, **there’s rarely one “correct” answer**. Two very different responses can both be valid. Tone and structure influence perceived quality as much as factual correctness.

Second, LLMs are **prompt-sensitive**.\
A missing newline or a small wording change can alter the output enough to shift your judgment.

Third, evaluation isn't fully deterministic.\
Even with fixed seeds, generation can vary. Benchmarks may overlap with training data. Models evolve over versions.

In practice, evaluation becomes:

- subjective in places
- brittle to small changes
- harder to reproduce than it looks

This is why we don't rely on a single metric or a single run. A good evaluation uses multiple lenses and a stable setup—something you’ll build in Lesson 2.

---

> [!CAUTION]
>
> **A Note on Prompt Sensitivity**
>
> Even tiny, seemingly irrelevant prompt differences can shift evaluation scores:
>
> - extra whitespace or indentation
> - a missing newline
> - reordered instructions
> - different system vs. user prompt placement
> - formatting not seen during training
>
> Two prompts that look “the same” to a human may lead to noticeably different outputs for an LLM. This sensitivity is one of the reasons training, evaluation and inference need strict templates and consistent formatting.

---

# What LLM Evaluation Actually Includes

When we talk about “evaluating an LLM,” we’re actually evaluating several different things. A production-ready model must perform acceptably across all of them.

## Response Quality

This is the heart of evaluation:\
_Is the model producing good answers?_

That includes correctness, reasoning, instruction following, formatting, and domain knowledge. This week focuses primarily on this dimension, using both standardized benchmarks (like GSM8K and MMLU) and custom tasks you’ll design.

## Performance Benchmarks

A perfect answer is useless if the model is too slow or too expensive.\
Latency, throughput, memory, and cost all matter—but we’ll dig into these in Module 2 when you deploy models.

## Safety & Alignment

Even a fast, accurate model is unsafe if it hallucinates aggressively or violates policy. Safety checks ensure the model refuses harmful requests, avoids toxic content, and stays aligned with organizational guidelines.

We’ll touch on safety this week mainly in the context of regression testing—making sure fine-tuning didn’t break existing safeguards.

A complete evaluation framework eventually addresses all three.\
This week focuses on the one that changes the most during fine-tuning: **response quality**.

---

# What Do We Evaluate? Understanding Your Metrics

Before evaluating anything, you must know **what matters** for the model you're building.

Many teams fall into the trap of optimizing for a single use case, only to discover that the model regressed everywhere else. To avoid that, you need to be clear about the model’s intended role.

## Domain-Level Models (Recommended)

The best practice is to build **domain-level models**—one foundation model per domain that powers multiple use cases.

A domain model is usually fine-tuned on materials like regulatory documents, internal product guides, financial terminology, and customer communication patterns. That same model then powers multiple applications: a chatbot, a summarizer, a Q\&A tool, and an internal advisor.

You don’t fine-tune separate models for each workflow.\
Prompting, RAG, and tools handle the specialization.

**What do you evaluate for a domain-level model?**\
Breadth. You want to confirm it understands your domain, follows instructions, stays consistent, and retains general reasoning.

A healthy profile looks like this:

```txt
Domain QA: 78%
Regulatory questions: 82%
Financial terminology: 85%
MMLU (general knowledge): -2% from base
GSM8K (math reasoning): -1% from base
Instruction following: strong
```

The key idea: the model improves on domain tasks **without** sacrificing core abilities.

---

## Use-Case-Specific Models (Specialized Cases)

Sometimes you need a model optimized for exactly one narrow task. This makes sense when:

- The task is extremely specific and well-defined
- General prompting and tools can't achieve acceptable performance
- You're willing to maintain task-specific infrastructure

For example: a text-to-SQL model trained to generate queries against your specific database schema, with specialized syntax requirements and complex join patterns that general models struggle with.

**Evaluation focus for use-case-specific models:**

Even for narrow tasks, you still need to check that general reasoning and safety didn't collapse:

```txt
Primary task (SQL generation accuracy): 94%
Edge case handling: 89%
MMLU: -3% from base (acceptable for specialized use)
GSM8K: -2% from base
Safety checks: pass
```

The model can be specialized, but it shouldn't be so overfitted that it loses basic capabilities. A text-to-SQL model that generates perfect queries but can't follow simple instructions or has forgotten basic logic becomes brittle in production.

---

# Methods of LLM Evaluation

Once you know _what_ you’re measuring, the next question is _how_.

Evaluation methods fall into two main categories.

## Loglikelihood: Fast, Deterministic Benchmarks

Most standardized benchmarks—GSM8K, MMLU, ARC, HellaSwag—don't require free-form generation. Instead, the model assigns probabilities (more specifically loglikelihoods) to answer choices.

Here's how it works for a multiple-choice question:

```txt
Prompt: "The capital of France is"
Choices:
A) London
B) Paris
C) Berlin
D) Madrid

The model computes:
P(London | Prompt) = 0.02
P(Paris | Prompt) = 0.91
P(Berlin | Prompt) = 0.04
P(Madrid | Prompt) = 0.03

Predicted answer: B (highest loglikelihood)
Correct answer: B
Result: Correct ✓
```

The model never generates "Paris" as free text. It just assigns probabilities to pre-written options.

This method is:

- fast
- deterministic
- easy to reproduce
- free of parsing headaches

It’s ideal for tracking general capabilities and catching catastrophic forgetting.'

But it also has a limitation:\
**it doesn’t reflect how the model behaves in real usage.**

In a real prompt, the model isn’t choosing from a fixed set of options — it’s generating text freely. In fact, in the example above, it might assign even higher probability to an answer that wasn’t listed at all (for instance, “Marseille”), but loglikelihood evaluation would never reveal that because the choice isn’t included.

---

## Text Generation: The Core of Real-World Evaluation

Most real applications rely on generated text — summaries, explanations, JSON outputs, SQL queries, email drafts, recommendations. Because of that, **generation-based evaluation is usually the most important part of assessing an LLM for a specific use case.**

In this mode, the model writes a full response, and you score it using metrics such as ROUGE, F1, exact match, or an LLM-as-judge. You can also use custom checks for things like JSON validity or SQL correctness.

What makes generation evaluation essential is that it **connects directly to business KPIs**.\
For example:

- Good summaries reduce **ticket handling time**.
- Accurate explanations reduce **compliance risk**.
- Correct JSON or SQL increases **automation success rates**.

The metric isn’t the goal — the business outcome is.\
Generation tasks let you design evaluations that match what the model actually needs to accomplish in production.

The tradeoff is that this method is slower, more sensitive to prompts, and less deterministic than loglikelihood. But for application-specific models, **generation-based evaluation is where the real signal comes from**, and it will form a central part of your regression suite in Lesson 2.

---

## The Combined View

Loglikelihood checks general abilities quickly.\
Generation tasks measure domain performance realistically.

Together, they give you a complete view of your model.

---

# Catastrophic Forgetting and Why You Need Regression Suites

Here's a problem you'll encounter the moment you start fine-tuning seriously: **your model gets better at your task but worse at everything else.**

This is called **catastrophic forgetting**, and it's one of the biggest risks in LLM fine-tuning.

---

![catastrophic-forgetting.jpeg](./images/02-catastrophic-forgetting.jpeg)

## What Is Catastrophic Forgetting?

When you fine-tune a model, you shift its weights toward your domain. That improves domain behavior — but it can also weaken abilities the model learned during pretraining.

For example, suppose you fine-tune Llama 3.2 1B on customer-support conversations:

- ✓ Customer handling: 62% → 81%
- ✗ Math reasoning (GSM8K): 55% → 28%
- ✗ General knowledge (MMLU): 68% → 41%
- ✗ Code generation: drops sharply

The model became a specialist, but lost broad competence.

---

## Why This Matters

It’s easy to think, “I only care about customer support — who cares if math or coding dropped?”\
But the base model wasn’t just trained on domain text; it was optimized for **general reasoning, safety, and consistency** across a wide range of tasks.

Fine-tuning should **add** capabilities, not replace them.\
You’re not rebuilding the foundation — you’re adding a new layer on top of it.

When broad skills degrade, the model becomes less reliable, less safe, and harder to repurpose.\
You lose the general flexibility that makes LLMs valuable in the first place.

---

## How to Detect It: Run Standard Benchmarks

The simplest way to catch forgetting is to compare your fine-tuned model’s scores against the base model on the **same set of general benchmarks** (GSM8K, MMLU, ARC, HellaSwag, etc.).

What matters isn’t the exact percentage — it’s the **relative change**.

In most real workflows:

- **small drops** on these benchmarks are normal
- **consistent or moderate retention** is ideal
- **large, unexpected drops** signal that fine-tuning damaged core abilities

And here’s the practical rule of thumb used by engineering teams:

> **If you have two candidate models — one with slightly lower domain performance but much better retention of general abilities — choose the one that preserved its capabilities.**

A model that retains reasoning, safety, and general knowledge will perform more reliably across edge cases and will require far less downstream prompting or system complexity.

This is why your regression suite compares **both** domain improvements and general capability retention — both matter when deciding which model version to ship.

---

# The Regression Suite Concept

A **regression suite** is the set of evaluations you run every time you produce a new model checkpoint. Think of it as your safety net: it confirms that the model actually improved on your domain tasks _and_ that you didn’t accidentally break anything else.

A good regression suite has three parts.

<h3>1. General benchmarks (loglikelihood)</h3>

These are your early warning system for catastrophic forgetting. You run fast, standardized multiple-choice tasks such as:

- GSM8K (math reasoning)
- MMLU (general knowledge)
- ARC (science reasoning)
- HellaSwag (common sense)

If these drop sharply, it’s a sign the fine-tune damaged general reasoning or knowledge.

<h3>2. Domain-specific tasks (text generation)</h3>

This is where you measure real improvement. These tasks reflect the work your model will actually do:

- Domain Q\&A
- Instruction-following patterns
- Formatting or style expectations
- Summaries, explanations, or structured outputs

These are the metrics that tell you whether fine-tuning helped in the way you intended.

<h3>3. Operational tests</h3>

These catch issues that benchmarks rarely reveal but that matter a lot in production:

- Structured output (e.g., JSON)
- Strict instruction adherence
- Edge-case prompts
- Basic safety checks

This is where you ensure your model still behaves predictably, even when prompts get weird.

---

## Running Regression Suites Properly

A regression suite only works if you run it the same way every time. The workflow is straightforward.

### Step 1: Establish baselines

Run the full suite on the **base model** before fine-tuning.\
These scores become your reference point.

### Step 2: Fine-tune and evaluate

After each fine-tuning run, run the **same suite** on your new model.\
Consistency matters more than the specific metrics you choose.

### Step 3: Compare and decide

Look at the full picture — not just one number.

You’re generally looking for patterns like:

```
Ship it when:
✓ Domain metrics improved meaningfully
✓ General abilities are largely retained
✓ Safety and formatting behave as expected
✓ No surprising regressions in adjacent tasks
```

And reasons to pause:

```
Hold off if:
✗ General benchmarks regress unexpectedly
✗ Safety or formatting becomes unreliable
✗ Gains on your task come at the cost of broad ability
✗ Behavior feels more brittle or prompt-sensitive
```

There are no universal thresholds — different use cases tolerate different tradeoffs.\
What matters is whether the _total behavior_ aligns with the expectations of your product or workflow.

### Step 4: Iterate

If you see instability or forgetting, adjust:

- lower the learning rate
- shorten training
- blend in a small amount of general instruction data
- tune LoRA ranks or dropout

Then re-run the suite to verify the fix.

Fine-tuning is iterative, and the regression suite keeps the loop grounded in evidence rather than guesswork.

---

# Summary & Transition

In this lesson, you learned what LLM evaluation really involves: the distinction between model and system evaluation, why scoring is tricky, and how different evaluation methods reveal different aspects of model quality. You saw why both loglikelihood and text generation matter, why perplexity isn’t helpful for fine-tuned models, and why regression suites are essential for maintaining stability.

Now it's time to put this understanding into practice.

**Next: Build your evaluation regression suite using `lm-eval-harness`.**

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Week 5 Overview](./01-unit-5-overview-evaluating-and-publishing-fine-tuned-llms.md)

➡️ [Next - Evaluating Fine-Tuned LLMs](./03-evaluating-fine-tuned-llms-building-a-practical-regression.md)

---

<br>

---

[⬅️ Previous: Unit 5 Overview: Evaluating and Publishing Fine-Tuned LLMs](./01-unit-5-overview-evaluating-and-publishing-fine-tuned-llms.md) · [📚 Contents](../README.md) · [Next: Evaluating Fine-Tuned LLMs: Building a Practical Regression Suite ➡️](./03-evaluating-fine-tuned-llms-building-a-practical-regression.md)
