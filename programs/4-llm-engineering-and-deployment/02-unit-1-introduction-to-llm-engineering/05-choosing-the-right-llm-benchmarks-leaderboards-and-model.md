<!-- Generated from Ready Tensor lesson gNBq9Ow0. Edit the converter, not this file. -->

# Choosing the Right LLM: Benchmarks, Leaderboards, and Model Selection

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 1 - Introduction to LLM Engineering](./README.md) · Lesson 5 of 8  
**Authors:** Ready Tensor, Mohamed Abdelhamid, Wasif Mehmood · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-wk1-l5-llm-benchmarks-model-selection.webp](./images/05-llmed-wk1-l5-llm-benchmarks-model-selection.webp)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - LLM Fine-Tuning Options](./04-llm-fine-tuning-options-open-weight-models-infrastructure.md)

➡️ [Next - Using Google Colab](./06-using-google-colab-your-fastest-start-to-llm-development.md)

---

<br>
<br>

> [!NOTE]
>
> **Picking the Right LLM Starts Here**
>
> When you're building a chatbot, a RAG pipeline, or fine-tuning your own model — one question always comes first: **Which LLM should you use?**\
> </br>
>
> In most projects, you can experiment with a few shortlisted models and compare their results. But fine-tuning is different. It’s expensive, time-consuming, and hard to undo. You can’t just “try five and see what happens.”\
> </br>
>
> That’s why **choosing the right base model** is one of the most strategic decisions in any LLM workflow. Start with a model that already performs well on tasks like yours, fits your infrastructure, and has a license that matches your use case.\
> </br>
>
> This lesson teaches you how to read benchmarks and leaderboards the right way — cutting through hype, interpreting results in context, and finding models that will actually work for your specific goals.\
> </br>
>
> Your goal isn’t to chase the top-ranked model — it’s to choose the one that wins **for your task, your constraints, and your system**.

---

# Choosing Your Base Model: From Infrastructure to Benchmarks

Whether you’re fine-tuning or just using an existing LLM through APIs, every project starts with a key decision: **Which model should you use?**

Open Hugging Face and search for “7B instruct models.” You’ll see dozens of results: Llama, Mistral, Qwen, Phi, and more. All roughly the same size, all instruction-tuned — but not all equal.

The answer isn’t “pick the one at the top of the leaderboard.” The right choice depends on two things:

- **What your infrastructure can support**
- **Which model already excels at tasks like yours**

Fine-tuning amplifies existing capabilities — it doesn’t create new ones. A model weak at reasoning or coding won’t magically become great at it just because you fine-tuned it. This lesson gives you a **systematic two-step process** for choosing models wisely:\
(1) filter by infrastructure constraints, then\
(2) use benchmarks to find models proven strong in your task domain.

---

# The Two-Step LLM Selection Process

When selecting an LLM for any project, follow this structure:

**1. Check your infrastructure to decide parameter count**\
Assess your GPU memory and computing setup. That determines what model sizes are viable.

- 24GB GPU? You’re looking at 7B–13B models.
- Multi-GPU A100 cluster? You can consider 30B–70B.

This step eliminates models that simply won’t fit your hardware — no matter how good they look on paper.

**2. Use benchmarks to identify top performers for your task**\
Once you know your viable size range, compare models within it using benchmarks.

- Building a code assistant? Check HumanEval scores.
- Need instruction-following? Look at IFEval.
- Creating a reasoning system? Focus on BBH and MATH.

This two-step process ensures you’re not chasing hype or wasting compute — just making data-driven choices.

---

## Step 1: Understanding Model Size and Infrastructure Constraints

Model size is measured in parameters (1B, 7B, 13B, 70B). Your hardware dictates what’s realistic:

| Model Size | Inference Memory Needed | Works On                               |
| ---------- | ----------------------- | -------------------------------------- |
| 1B–3B      | \~3–10 GB               | Consumer GPU (12–16GB), mobile devices |
| 7B–8B      | \~18–20 GB              | Professional GPU (24GB)                |
| 13B–20B    | \~32–36 GB              | Enterprise GPU (40GB) or 2×24GB setup  |
| 30B–70B    | \~75–190 GB             | Multi-GPU A100 setup                   |

**Key insight:** If you have a single 24GB GPU, 7B–13B models are your ceiling. That 70B model topping leaderboards? It’s irrelevant unless you have multi-GPU infrastructure.

**Context length also matters:**\
RAG systems with 8–16k token contexts add 30–40% to memory needs. Long-document processing (32k+) can double them.

**Quick rule of thumb:**

```txt

(GPU memory × 0.75) ÷ context multiplier ÷ 2 = max model size in billions

```

**Example:** For a 24GB GPU with medium context (8k tokens):

```txt

(24 × 0.75) ÷ 1.3 ÷ 2 ≈ 7B

```

> [!NOTE]
>
> **Common Size Categories and Use Cases**
>
> - **1B–3B (Tiny):** Mobile/edge deployment, classification, constrained environments
> - **7B–8B (Small):** The workhorse — fine-tuning, chatbots, RAG, domain assistants
> - **13B–20B (Medium):** Better reasoning, coding, analytical tasks
> - **30B–70B (Large):** Complex reasoning, enterprise workloads, accuracy-critical systems
>
> **Golden rule:** Start with the smallest model that meets your performance needs. A well-tuned 7B model often beats a poorly configured 70B one.

---

## Step 2: Using Benchmarks to Compare Models

Now that you know your feasible size range, you can pick the model. Benchmarks are your map.

**Key principle:** Fine-tuning refines existing skills — it doesn’t invent new ones.\
Choose models already strong in your target domain:

- **Coding:** HumanEval, SWE-Bench
- **Reasoning:** BBH, MATH
- **Instruction-following:** IFEval, HellaSwag
- **Truthfulness:** TruthfulQA

Benchmarks help you:

1. Filter by capability (find which 7B models excel in your use case)
2. Spot strengths and weaknesses
3. Make a shortlist before any expensive fine-tuning

Let’s unpack how benchmarks and leaderboards actually work.

---

# Making Sense of LLM Benchmarks and Leaderboards

> _“Gemini just beat GPT-4 on MMLU!”_\
> _“LLaMA 3 tops Chatbot Arena!”_

Headlines like these dominate the AI news cycle. But what do they really mean?

Benchmarks shape perception and guide engineering decisions. But they can mislead if taken at face value. This section explains how to interpret them and how to use them effectively.

---

# What Is an LLM Benchmark, Really?

At its core, a **benchmark** is a test. Models are given the same set of questions or tasks, their outputs are scored against reference answers, and results are compared.

But not all benchmarks are equal.\
Some are **static tests** (e.g., MMLU, GSM8K) measuring reasoning or factuality.\
Others rely on **human preference** — where evaluators judge which response feels more accurate or natural.

Each benchmark captures only part of a model’s ability. That’s why reading them in context matters.

---

<h2> The Benchmark Landscape</h2>

Benchmarks come in many forms — reasoning, coding, math, truthfulness, safety, and more. New ones keep emerging for long context, tool use, and multimodal tasks.

![llm-benchmark-landscape.jpeg](./images/05-llm-benchmark-landscape.jpeg)

Three takeaways:

1. **There are many benchmarks.** And new ones appear monthly.
2. **No single benchmark covers everything.** Each is a slice of ability.
3. **Different tests measure different skills.** You need to match them to your use case.

Let’s zoom into the most common ones.

---

<h2> A Closer Look at Common Benchmarks</h2>

These are the datasets you’ll see most often on leaderboards and in papers:

![overview-of-common-benchmarks-v2.jpeg](./images/05-overview-of-common-benchmarks-v2.jpeg)

Two insights stand out:

1. **Different formats = different skills.**\
   Multiple choice tests (MMLU, ARC) assess recall.\
   Reasoning tasks (GSM8K, MATH) test logical chains.\
   Code synthesis (HumanEval, SWE-Bench) checks real-world competence.

2. **Benchmarking costs compute.**\
   Evaluating a 70B model on multiple datasets can take hours and GPUs.\
   Public leaderboards save you that effort.

---

# From Benchmarks to Leaderboards

Benchmarks yield scores. Leaderboards turn those scores into **rankings** — an easy-to-digest snapshot of model performance. But rankings can oversimplify the story.

Let’s look at the three major sources:

## Hugging Face Open LLM Leaderboard

![hf-open-llm-leaderboard.jpeg](./images/05-hf-open-llm-leaderboard.jpeg)

<p align="center"><em>Hugging Face Open LLM Leaderboard (Aug. 26th, 2025)</em></p>

- Aggregates static benchmarks (MMLU, ARC, HellaSwag, TruthfulQA).
- Provides overall and per-task scores.
- Standardized via automated evaluation harnesses.
- Focuses on open-weight models.

<h2> Video Walkthrough: Choosing the Right LLM on Hugging Face Leaderboard 🎥</h2>

In this video, you’ll learn how to navigate the Hugging Face leaderboard to filter, compare, and select the best LLM for your fine-tuning project based on performance and infrastructure needs.

[![Watch on YouTube: Chatbot Arena Tutorial: Compare LLMs Based on Real User Interactions](https://img.youtube.com/vi/tsPMFYSvaEs/hqdefault.jpg)](https://www.youtube.com/watch?v=tsPMFYSvaEs)

---

## Vellum Leaderboard

![vellum-leaderboard.jpeg](./images/05-vellum-leaderboard.jpeg)

<p align="center"><em>Vellum Public Leaderboard (Aug. 26th, 2025)</em></p>

Vellum tracks state-of-the-art models on newer, less-saturated benchmarks. It also enables **custom evaluations**, so you can test models with your **own prompts** before committing to one. This bridges public data and real-world workflows.

<h2> Video Walkthrough: Using the Vellum Leaderboard for Model Comparison 🎥</h2>

In this video, you'll learn how to use the Vellum leaderboard to compare open-source LLMs and make informed decisions for fine-tuning based on performance, latency, and cost considerations.

[![Watch on YouTube: Vellum Leaderboard Tutorial: Compare Open-Source LLMs for Fine-Tuning](https://img.youtube.com/vi/WdQU0-ZaWko/hqdefault.jpg)](https://www.youtube.com/watch?v=WdQU0-ZaWko)

---

## Human Preference Testing: Chatbot Arena

Static benchmarks measure competence. Chatbot Arena measures **how models feel to use**.

![chatbot-arena.jpeg](./images/05-chatbot-arena.jpeg)

Run by LMSYS, it presents users with two anonymized model responses to the same prompt. Humans vote for the better one. Results form an **Elo rating** (like chess). Over time, thousands of votes yield a live, human-driven ranking.

Watch this video to learn how to use **Chatbot Arena** to compare LLMs based on their responses to the same prompt, allowing you to evaluate models not just on their benchmarks, but on how they actually perform in a conversational setting.

[![Watch on YouTube: Title](https://img.youtube.com/vi/SfKSUcxMMmg/hqdefault.jpg)](https://www.youtube.com/watch?v=SfKSUcxMMmg)

Why it matters:

- Captures clarity, tone, and helpfulness — not just correctness
- Reveals practical differences invisible to static tests
- Helps identify models that “feel right” for end-user interactions

In short:

- **Static benchmarks → competence**
- **Vellum → task-specific validation**
- **Chatbot Arena → user preference and feel**

---

# Interpreting Leaderboards Wisely

Leaderboards are powerful tools — but only if you know how to interpret them. It’s easy to get dazzled by a top-ranked model or misled by tiny score differences.\
Instead of treating them like a race, think of them as **filters** that help you shortlist candidates worth deeper evaluation.

Here’s how to use them effectively:

1. **Start with overall scores — but dig deeper.**\
   The average score gives a quick sense of general capability. But the breakdown by benchmark reveals where a model actually shines.\
   Example: a model strong in reasoning but weak on TruthfulQA might not be ideal for customer support systems.

2. **Consider deployment realities.**\
   Model size, latency, and context length affect practical usability far more than a one-point bump in MMLU.

3. **Check licensing and access.**\
   Can you actually use it? Is it open-weight or API-only? Some models forbid commercial deployment.

4. **Run your own evaluations.**\
   Always test leaderboard favorites on your actual use case before committing resources.

---

<h2> Common Pitfalls to Avoid </h2>

Even with careful reading, leaderboards can mislead. Keep these cautions in mind:

- **The Benchmark-to-Reality Gap:**\
  Numbers don’t capture tone, clarity, or how well a model integrates into a workflow.

- **Benchmark Overfitting:**\
  Some models are tuned specifically to ace tests without improving real-world behavior.

- **Unmeasured Variables:**\
  Latency, memory footprint, and cost-per-token are rarely reflected in leaderboard scores.

- **Tiny Deltas Aren’t Meaningful:**\
  A 0.5% change is often noise, not progress. Avoid chasing hype around microscopic differences.

Used thoughtfully, leaderboards point you toward promising options. Used blindly, they’ll send you chasing hype instead of results.

---

> [!NOTE]
>
> **Example**
>
> <h3> A Practical Example</h3>
>
> You’re building a customer support assistant.\
> The top model on the Hugging Face leaderboard is a 70B system — but it’s too large for your infrastructure and weak on TruthfulQA.
>
> Instead, you find a 13B model ranked slightly lower overall but stronger in truthfulness and instruction-following. After testing it on your own documents, it meets your accuracy and latency goals — at a fraction of the cost.
>
> 👉 The best model isn’t always #1 — it’s the one that fits your constraints and your task.

---

# Beyond Benchmarks: What Really Matters

Benchmarks and leaderboards help you find strong _base models_. But production success depends on far more than leaderboard rankings.

- **Prompt engineering matters.**\
  The same model can perform poorly or brilliantly depending on how you structure instructions and constraints.

- **Grounding matters.**\
  Retrieval-Augmented Generation (RAG) pipelines can make a smaller model outperform a larger one by anchoring it to the right knowledge.

- **System design matters.**\
  Reflection loops, supervisor–worker architectures, and error recovery strategies often determine real-world reliability.

- **Engineering quality matters.**\
  Monitoring, safety, and optimization turn a model into a robust product.

The industry is moving beyond static benchmarks toward **system-level evaluation**, measuring:

- RAG grounding accuracy
- Tool-use reliability
- Error recovery and adaptability
- Multi-agent collaboration

Even the strongest LLM can fail in a weak system, while a smaller one can excel in a well-engineered setup.

👉 **Key takeaway:** Don’t chase leaderboard glory — build systems that win in practice.

---

# Your Next Step

You now have a **structured framework for choosing LLMs** — whether you’re fine-tuning or deploying out of the box.

1. **Infrastructure first:** Know your GPU limits.
2. **Benchmarks second:** Identify models already strong in your domain.
3. **Validate:** Use Vellum and Chatbot Arena to confirm real-world performance.

In the rest of this week, you’ll put this knowledge into practice.\
We’ll show you how to **reproduce a model’s benchmark scores** from a public leaderboard — choosing one from the Hugging Face Open LLM Leaderboard as our example.

To do that, you’ll first learn how to use **Google Colab**, a zero-setup, browser-based environment with GPU access that’s perfect for this exercise.\
Then, you’ll walk through the steps to **run and reproduce a real benchmark** — your first coding exercise in this program, and a valuable one!

Let’s keep building.

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - LLM Fine-Tuning Options](./04-llm-fine-tuning-options-open-weight-models-infrastructure.md)

➡️ [Next - Using Google Colab](./06-using-google-colab-your-fastest-start-to-llm-development.md)

---

<br>
<br>

## Resources

- [Week 1 Repository](https://github.com/readytensor/rt-llm-eng-cert-week1)

---

[⬅️ Previous: LLM Fine-Tuning Options: Open-Weight Models, Infrastructure, and Frameworks](./04-llm-fine-tuning-options-open-weight-models-infrastructure.md) · [📚 Contents](../README.md) · [Next: Using Google Colab: Your Fastest Start to LLM Development ➡️](./06-using-google-colab-your-fastest-start-to-llm-development.md)
