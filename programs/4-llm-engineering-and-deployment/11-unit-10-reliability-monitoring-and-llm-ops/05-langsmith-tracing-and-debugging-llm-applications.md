<!-- Generated from Ready Tensor lesson 9GamgoH8. Edit the converter, not this file. -->

# LangSmith: Tracing and Debugging LLM Applications

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 10 - Reliability, Monitoring & LLM Ops](./README.md) · Lesson 5 of 12  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## ![langsmith.png](./images/05-langsmith.png)

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Hands-On with LangFuse](./04-langfuse-llm-tracing-and-observability.md)

➡️ [**Next** - Alerting & Incident Response](./06-alerting-and-incident-response.md)

---

> [!NOTE]
>
> **Lesson 4: Hands-On with LangSmith**
>
> LangSmith is an enterprise-grade platform for tracing, debugging, and evaluating LLM applications. While it's built by the LangChain team, you don't need to use LangChain to benefit from it.<br><br>
>
> In this lesson, you'll learn how to trace any Python code — including vanilla OpenAI SDK calls — using LangSmith's simple decorators and wrappers.<br><br>
>
> By the end of this lesson, you'll have full observability into your LLM calls, including token counts, latencies, and the ability to replay prompts in an interactive playground.

---

# What is LangSmith?

LangSmith is a developer platform for building production-grade LLM applications. It works with **any LLM provider** and **any framework** (or no framework at all).

- **Tracing**: See every step of your LLM workflow with full input/output capture.
- **The Playground**: Test and iterate on prompts directly from production traces.
- **Evaluation**: Build datasets from real-world failures and run automated tests.
- **Collaboration**: Share traces with teammates to debug together.

---

# Setting Up LangSmith

<h2>1. Get your API Key</h2>

Sign up at [smith.langchain.com](https://smith.langchain.com) and create an API key in your settings.

<h2>2. Install the SDK</h2>

```bash
pip install langsmith openai python-dotenv
```

<h2>3. Configure Environment Variables</h2>

Add these to your `.env` file:

```bash
LANGSMITH_TRACING="true"
LANGSMITH_API_KEY="lsv2_pt_..."
LANGSMITH_PROJECT="my-project" # Optional: defaults to "default"
OPENAI_API_KEY="sk-..."
```

---

# Tracing OpenAI Calls

You don't need LangChain. LangSmith provides two ways to trace vanilla OpenAI SDK calls.

<h2>Method 1: The `@traceable` Decorator</h2>

Wrap any function with `@traceable` to capture its inputs, outputs, and timing.

```python
import os
from langsmith import traceable
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()

client = OpenAI()

@traceable(name="Get Scientific Fact")
def get_scientific_fact(topic):
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": f"Tell me a fact about {topic}"}]
    )
    return response.choices[0].message.content

@traceable(name="Research Pipeline")
def run_pipeline():
    fact = get_scientific_fact("quantum physics")
    return fact

if __name__ == "__main__":
    result = run_pipeline()
    print(result)
```

<h2>Method 2: The `wrap_openai` Wrapper</h2>

For even deeper integration (automatic token tracking), wrap your OpenAI client:

```python
from langsmith import traceable
from langsmith.wrappers import wrap_openai
from openai import OpenAI

# Wrap the client to auto-capture all LLM calls
client = wrap_openai(OpenAI())

@traceable(name="Chat with User")
def chat(user_message):
    # This call is automatically traced with token counts
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": user_message}]
    )
    return response.choices[0].message.content

chat("What is the speed of light?")
```

With `wrap_openai`, every call to `client.chat.completions.create` is automatically logged as a **Generation** with:

- Model name
- Input/output tokens
- Latency
- Full prompt and response

---

# Tracing Nested Workflows

Just like LangFuse, LangSmith automatically handles nesting. Decorated functions called inside other decorated functions become child spans.

```python
@traceable(name="Step 1: Fetch Data")
def fetch_data(query):
    # Simulate a database lookup
    return {"context": "Some relevant data..."}

@traceable(name="Step 2: Generate Response")
def generate_response(context, question):
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": f"Context: {context}"},
            {"role": "user", "content": question}
        ]
    )
    return response.choices[0].message.content

@traceable(name="RAG Pipeline")
def rag_pipeline(question):
    data = fetch_data(question)
    answer = generate_response(data["context"], question)
    return answer

rag_pipeline("What is machine learning?")
```

In LangSmith, this appears as:

- **RAG Pipeline** (Trace)
  - **Step 1: Fetch Data** (Span)
  - **Step 2: Generate Response** (Span)
    - **ChatOpenAI** (Generation — if using `wrap_openai`)

---

# Adding Metadata

You can add custom metadata to help filter and search traces later.

```python
@traceable(
    name="User Query Handler",
    metadata={"environment": "production", "version": "1.2.0"}
)
def handle_query(user_id, query):
    # You can also add run-time metadata
    return client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": query}]
    ).choices[0].message.content
```

---

# Unique Feature: The Playground

One of LangSmith's most loved features is the **Playground**.

If you find a trace where the LLM gave a bad response, you can click **"Open in Playground."** This pulls the exact prompt, model configuration, and parameters into an interactive UI. You can then tweak the prompt and re-run it immediately to see if you can fix the issue — without touching your code.

---

# Comparing LangSmith vs LangFuse

Both are excellent tools. Here's how they compare:

| Feature                   | LangSmith                         | LangFuse                        |
| ------------------------- | --------------------------------- | ------------------------------- |
| **Framework**             | Works with any code               | Works with any code             |
| **LangChain Integration** | Native (auto-traces)              | Supported via callbacks         |
| **Hosting**               | SaaS (Cloud only)                 | SaaS or Self-hosted (Docker)    |
| **Pricing**               | Free tier + Paid plans            | Open Source / Flexible          |
| **Playground**            | ✅ Built-in                        | ❌ Not available                 |
| **Best For**              | Teams wanting polish & playground | Teams wanting full data control |

---

# Video Demonstration

In this video, we'll walk through:

1. Setting up LangSmith with environment variables.
2. Tracing OpenAI SDK calls using `@traceable` and `wrap_openai`.
3. Viewing nested traces in the dashboard.
4. Using the Playground to debug a bad prompt.

---

# Key Takeaways

**LangSmith works with any code.** You don't need LangChain. The `@traceable` decorator and `wrap_openai` wrapper work with vanilla Python and the OpenAI SDK.

**`wrap_openai` gives you token tracking for free.** Wrapping your client automatically captures model, tokens, and cost without any extra code.

**Nesting is automatic.** Decorated functions called inside other decorated functions become child spans in your trace.

**The Playground is a superpower.** Pull any production prompt into an interactive UI to debug and iterate without code changes.

---

# What's Next

We've looked at two LLM-native tracing tools. Now, let's see how to integrate LLM monitoring into your existing cloud infrastructure.

In **Lesson 5: Hands-On with CloudWatch**, you'll learn how to build production-grade dashboards using AWS native tools.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Hands-On with LangFuse](./04-langfuse-llm-tracing-and-observability.md)

➡️ [**Next** - Alerting & Incident Response](./06-alerting-and-incident-response.md)

## Resources

- [Unit 10 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week10)

---

[⬅️ Previous: LangFuse: LLM Tracing and Observability](./04-langfuse-llm-tracing-and-observability.md) · [📚 Contents](../README.md) · [Next: Alerting & Incident Response ➡️](./06-alerting-and-incident-response.md)
