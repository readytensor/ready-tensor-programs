<!-- Generated from Ready Tensor lesson FZ3NIXip. Edit the converter, not this file. -->

# LangFuse: LLM Tracing and Observability

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 10 - Reliability, Monitoring & LLM Ops](./README.md) · Lesson 4 of 12  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## ![langfuse.png](./images/04-langfuse.png)

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Observability & Tracing](./03-observability-and-tracing-for-llm-chains.md)

➡️ [**Next** - Hands-On with LangSmith](./05-langsmith-tracing-and-debugging-llm-applications.md)

---

> [!NOTE]
>
> **Lesson 3: Hands-On with LangFuse**
>
> Theory is good, but seeing your traces in a dashboard is better. LangFuse is an open-source LLM engineering platform that helps you trace, evaluate, and improve your LLM applications.<br><br>
>
> In this lesson, you'll learn how to integrate LangFuse into your Python applications, trace complex nested workflows, and analyze the results to find bottlenecks and quality issues.<br><br>
>
> By the end of this lesson, you'll have a fully instrumented LLM pipeline with deep visibility into every step of the process.

---

# What is LangFuse?

LangFuse is a specialized observability tool for LLM applications. While traditional tools like Datadog or CloudWatch focus on infrastructure, LangFuse focuses on **LLM-native concepts**:

- **Traces**: The full path of a user request.
- **Spans**: Individual units of work (e.g., a database lookup or a prompt template).
- **Generations**: Specific calls to an LLM (tracking tokens, model, and latency).
- **Scores**: Quality metrics (user feedback or automated evaluations).

---

# Setting Up LangFuse

You can use the cloud-hosted version of LangFuse or run it locally using Docker. For this lesson, we'll assume you have access to a LangFuse instance.

<h2>1. Install the SDK</h2>

```bash
pip install langfuse openai python-dotenv
```

<h2>2. Configure Environment Variables</h2>

You'll need three keys from your LangFuse project settings:

```bash
LANGFUSE_PUBLIC_KEY="pk-lf-..."
LANGFUSE_SECRET_KEY="sk-lf-..."
LANGFUSE_HOST="https://cloud.langfuse.com" # Or your local URL
OPENAI_API_KEY="sk-..."
```

---

# Basic Instrumentation: The `@observe()` Decorator

The easiest way to trace your code is using the `@observe()` decorator. It automatically captures function names, inputs, outputs, and timing.

```python
from langfuse import observe
from langfuse.openai import OpenAI

# The OpenAI wrapper automatically logs token usage and model metadata
client = OpenAI()

@observe()
def get_answer(question):
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": question}]
    )
    return response.choices[0].message.content

print(get_answer("Why is the sky blue?"))
```

---

# Tracing Nested Workflows

In production, LLM calls rarely happen in isolation. You might have a "Parent" process that calls multiple "Child" methods. LangFuse handles this nesting automatically.

```python
@observe()
def get_scientific_fact():
    return client.chat.completions.create(
        name="Scientific Query",
        model="gpt-4o",
        messages=[{"role": "user", "content": "Boiling point of water?"}],
    ).choices[0].message.content

@observe()
def get_historical_fact():
    return client.chat.completions.create(
        name="Historical Query",
        model="gpt-4o",
        messages=[{"role": "user", "content": "First steam engine?"}],
    ).choices[0].message.content

@observe(name="Research Pipeline")
def run_pipeline():
    science = get_scientific_fact()
    history = get_historical_fact()
    return f"Science: {science}\nHistory: {history}"

run_pipeline()
```

When you view this in LangFuse, you'll see a hierarchical tree:

- **Research Pipeline** (Trace)
  - **get_scientific_fact** (Span)
    - **Scientific Query** (Generation)
  - **get_historical_fact** (Span)
    - **Historical Query** (Generation)

---

# Customizing Your Traces

You can add extra context to your traces to make them easier to search and analyze.

<h2>1. Setting Trace Names and Tags</h2>

```python
@observe(name="Customer Support Bot", tags=["production", "v2"])
def handle_support_ticket(ticket_id):
    # ...
```

<h2>2. Adding Dynamic Metadata</h2>

Sometimes you need to add information that is only available _inside_ the function, like a User ID or a Session ID.

```python
from langfuse.decorators import langfuse_context

@observe()
def process_user_request(user_id, query):
    # Update the current trace with metadata
    langfuse_context.update_current_trace(
        user_id=user_id,
        metadata={"plan": "premium", "source": "mobile_app"}
    )
    # ...
```

---

# Analyzing the Results

Once your data is in LangFuse, you can use the dashboard to answer critical questions:

| Feature               | Question it Answers                                       |
| --------------------- | --------------------------------------------------------- |
| **Trace List**        | What was the exact prompt and response for request `xyz`? |
| **Generation Table**  | Which model is costing us the most money?                 |
| **Latency Histogram** | Why are 5% of our requests taking longer than 10 seconds? |
| **Token Tracking**    | How many tokens did we use in the last 24 hours?          |

---

<h1> 🎥 Trace and Observe Your LLM Applications </h1>
In this video, you’ll learn how to set up Langfuse to gain full visibility into your LLM calls, including chains, agents, and tool usage — all while running the infrastructure locally for maximum data privacy. <br><br> 

[![Watch on YouTube: Title](https://img.youtube.com/vi/3cUJKMMwhzo/hqdefault.jpg)](https://www.youtube.com/watch?v=3cUJKMMwhzo)

---

# Key Takeaways

**The `@observe()` decorator is your best friend.** It handles the heavy lifting of timing and nesting with minimal code changes.

**Use the OpenAI wrapper.** By using `from langfuse.openai import OpenAI`, you automatically get token counts and cost tracking without manual logging.

**Metadata is for searching.** Always log User IDs and Feature names. It makes finding specific failures in thousands of traces much easier.

**Generations are special.** Traces show the "what," but Generations show the "how much" (tokens, model, cost).

---

# What's Next

LangFuse is great for general-purpose tracing. But if you are heavily invested in the LangChain ecosystem, you might want to explore **LangSmith**.

In **Lesson 4: Hands-On with LangSmith**, we'll look at the specific advantages of using LangChain's native observability platform.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Observability & Tracing](./03-observability-and-tracing-for-llm-chains.md)

➡️ [**Next** - Hands-On with LangSmith](./05-langsmith-tracing-and-debugging-llm-applications.md)

## Resources

- [Unit 10 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week10)

---

[⬅️ Previous: Observability & Tracing for LLM Chains](./03-observability-and-tracing-for-llm-chains.md) · [📚 Contents](../README.md) · [Next: LangSmith: Tracing and Debugging LLM Applications ➡️](./05-langsmith-tracing-and-debugging-llm-applications.md)
