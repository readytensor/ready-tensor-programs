<!-- Generated from Ready Tensor lesson FFOnwJBdO1Av. Edit the converter, not this file. -->

# When to Fine-Tune or Use RAG: Customizing Your LLM Effectively

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 1 - Introduction to LLM Engineering](./README.md) · Lesson 3 of 8  
**Authors:** Ready Tensor, Wasif Mehmood · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-wk1-l3-prompt-vs-rag-vs-finetuning-v2.webp](./images/03-llmed-wk1-l3-prompt-vs-rag-vs-finetuning-v2.webp)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - The LLM Landscape](./02-the-llm-landscape-frontier-vs-open-source-models-and.md)

➡️ [Next - LLM Fine-Tuning Options](./04-llm-fine-tuning-options-open-weight-models-infrastructure.md)

---

<br>
<br>

> [!NOTE]
>
> **To Fine-Tune Or Not to Fine-Tune**
>
> You’ve learned how LLMs differ by architecture and ecosystem — now comes the practical question every engineer faces:
>
> </br>
>
> _Should you fine-tune at all?_
>
> </br>
>
> Fine-tuning can be powerful, but it’s not always necessary.
>
> </br>
>
> Sometimes great results come from **clever prompting** or **connecting your model to external data** with **RAG**. Other times, only **training on your own data** will deliver the precision and consistency you need.
>
> </br>
>
> This lesson helps you tell those situations apart — understanding when fine-tuning is worth the cost, when lighter approaches are enough, and how all three methods can work **together** to build production-ready systems.

---

# The Three Ways to Adapt an LLM

When you start customizing an LLM for your use case, you have three main tools in your kit:

1. **Prompt Engineering** — guiding the model’s behavior through instructions and examples.
2. **RAG (Retrieval-Augmented Generation)** — giving the model access to external knowledge before it answers.
3. **Fine-Tuning** — retraining the model itself so it learns your patterns and data.

Each one builds on the other. Think of them less like competing options and more like layers:

> **Prompting** shapes the output.\
> **RAG** expands what the model knows.\
> **Fine-tuning** changes what the model _is_.

Let’s look at what each approach actually does — and when to reach for it.

---

# Prompt Engineering: Start Here, Always

Prompt engineering is the **simplest and fastest** way to customize an LLM.\
You craft instructions, examples, or formats that nudge the model toward the behavior you want.

Say you’re building a customer-support assistant:

```txt
You are a helpful, polite support agent for TechFlow.
Always respond in two short paragraphs.
If you don’t know the answer, politely say so.
```

With just this prompt, GPT-4 or Mistral can behave like a customer service agent — no training, no data collection, no GPUs.

Prompting is where every project begins because:

- It’s **cheap** — you pay only for API usage.
- It’s **instant** — results appear right away.
- It’s **iterative** — you can improve it by testing and tweaking.

But prompting has limits. It’s like telling a brilliant intern exactly what to do every time — useful, but repetitive.\
Each interaction resets the model’s memory, and you’re always re-supplying context within the input window. That’s where RAG steps in.

---

# RAG: When the Model Needs to Know More

Retrieval-Augmented Generation connects your LLM to external knowledge — documents, databases, or internal systems.\
Instead of teaching the model new facts through training, you feed it the right information at runtime.

![RAGFlow.png](./images/03-ragflow.png)

Here’s the flow:

1. The user asks a question.
2. The system searches your data (using embeddings or a vector database).
3. Relevant snippets are pulled and inserted into the prompt.
4. The LLM reads those snippets and crafts a grounded answer.

Example:

```txt
User: "What warranty coverage does our Pro Plan include?"

RAG provides:
"TechFlow Pro Plan: 2-year extended warranty on hardware, 24/7 chat support, no accidental damage coverage."

LLM output:
"Our Pro Plan includes a two-year hardware warranty and 24/7 chat support, but does not cover accidental damage."

```

The model never memorized this policy; it read it dynamically.\
That’s the magic of RAG — your data stays fresh, private, and easy to update.

When to use RAG:

- You need **accurate, up-to-date answers**.
- Your **data changes frequently**.
- You care about **data privacy** (you can keep retrieval local).
- You want **transparency** — the model can even cite its sources.

But RAG doesn’t make the model smarter — it only feeds it context.\
If your model struggles to interpret the information or follow domain conventions, that’s when fine-tuning becomes necessary.

---

# Fine-Tuning: When You Need True Adaptation

Fine-tuning means teaching the model new behaviors by training it on your own dataset.\
It’s not just giving examples — it’s updating the model’s internal weights so the behavior becomes permanent.

Think of it like moving from “telling” to “teaching.”

You’d fine-tune when:

- You want consistent, repeatable output for specialized tasks.
- You need the model to understand domain-specific language.
- You can’t rely on long prompts or retrieval pipelines.
- You care about data privacy and want the model to run offline.

**Example:**

A general model might need elaborate prompting to answer medical questions safely. Or, you may use RAG to provide the right context.\
But a fine-tuned version, trained on curated clinical data, can speak naturally and reliably in that domain — without having to re-feed examples or needing RAG for context.

Fine-tuning works best when you have at least a few hundred high-quality instruction–response pairs and clear evaluation goals.

Otherwise, you risk spending time and compute to make the model slightly worse than before.

> [!CAUTION]
>
> **Caution: Data Quality**
>
> <h2>The Hidden Variable: Data Quality</h2>
>
> Fine-tuning doesn't make a bad dataset better — it makes its flaws permanent.
>
> </br>
>
> Even the most powerful model can't learn useful behavior from inconsistent, noisy, or poorly labeled data.
>
> </br>
>
> If your training examples are ambiguous, repetitive, or off-task, your fine-tuned model will reflect those same weaknesses — just faster and more confidently.
>
> </br>
>
> **And here's the costly part**: LLMs can't unlearn what they've been trained on. If you fine-tune on flawed data, there's no "undo" button. You can't patch or correct specific behaviors easily. You'd need to start the fine-tuning process over from scratch with clean data.
>
> </br>
>
> This makes upfront data quality your most important investment.
>
> So what counts as **quality data**?
>
> - Each example should clearly reflect the task you're teaching.
> - Responses should be **consistent in tone and structure**.
> - Instructions should be **unambiguous and domain-accurate**.
> - Data should cover **edge cases**, not just happy paths.
>
> </br>
>
> You'll explore this in depth next week when we cover **dataset collection and preparation**.
>
> </br>
>
> For now, remember this rule of thumb: **Fine-tuning amplifies what's already there. So start with data worth amplifying.**

# Choosing the Right Approach

Let’s make it practical.

Imagine three engineers facing different challenges:

![LLMRightApproach2.png](./images/03-llmrightapproach2.png)

**1. Maya — the startup founder.**\
She needs an AI that drafts emails and support replies for her SaaS tool.\
She starts with **prompt engineering** — iterating instructions until responses sound professional.\
That’s enough. No GPUs required.

**2. Leo — the enterprise architect.**\
His team wants to answer internal policy questions securely.\
He builds a **RAG pipeline** over company documents so the model can fetch verified data at runtime.\
No retraining, but lots of control and transparency.

**3. Aisha — the healthcare researcher.**\
Her lab needs a model that generates consistent, structured clinical summaries.\
Prompts and RAG aren’t enough; she fine-tunes a medical LLM using labeled case notes, ensuring compliance and precision.

Three different goals. Three different approaches.\
The right choice depends not on hype — but on **data, requirements, and constraints**.

---

# How These Methods Work Together

Real-world systems rarely pick just one.

The most effective pipelines **combine** all three approaches:

- **Prompting** defines tone, task, and structure.
- **RAG** keeps the model grounded in the latest information.
- **Fine-tuning** bakes in domain knowledge and consistent behavior.

Example:\
A law firm might fine-tune an open-weight model on its legal corpus, use RAG to fetch relevant clauses, and apply prompts to shape the final writing style.

It’s not “either/or.” It’s a layered design:\
each method strengthens the others.

---

# When Not to Fine-Tune

Fine-tuning sounds impressive, but it’s often overused.\
Here’s when you should pause and reconsider:

- You have **limited data** — less than a few hundred examples.
- The task is **generic** (summarization, Q\&A, classification).
- You’re under **tight deadlines** or **budget constraints**.
- You can achieve 90% of your goal with good prompting and RAG.

> [!TIP]
>
> **Rule of Thumb: When to Skip Fine-Tuning**
>
> If your data fits in the context window and your results are already good — fine-tuning probably isn't worth it. Save that GPU time for when you've hit the ceiling of what prompting and RAG can do.

---

# Your Next Step

You now understand the three major ways to customize an LLM - and when each one makes sense.

In the next lesson, we'll tackle the practical question that comes right after deciding to fine-tune:

**Where should you actually run the training?**

We'll explore your options for fine-tuning infrastructure, from local setups to cloud platforms, and help you choose the right environment for your project.

That's where we move from _deciding_ to _doing_.

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - The LLM Landscape](./02-the-llm-landscape-frontier-vs-open-source-models-and.md)

➡️ [Next - LLM Fine-Tuning Options](./04-llm-fine-tuning-options-open-weight-models-infrastructure.md)

---

<br>
<br>

## Resources

- [Week 1 Repository](https://github.com/readytensor/rt-llm-eng-cert-week1)

---

[⬅️ Previous: The LLM Landscape: Frontier vs Open Source Models and Training Variants Explained](./02-the-llm-landscape-frontier-vs-open-source-models-and.md) · [📚 Contents](../README.md) · [Next: LLM Fine-Tuning Options: Open-Weight Models, Infrastructure, and Frameworks ➡️](./04-llm-fine-tuning-options-open-weight-models-infrastructure.md)
