<!-- Generated from Ready Tensor lesson zg8kBnuU. Edit the converter, not this file. -->

# Observability & Tracing for LLM Chains

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 10 - Reliability, Monitoring & LLM Ops](./README.md) · Lesson 3 of 12  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## ![observability.png](./images/03-observability.png)

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Monitoring Fundamentals](./02-monitoring-fundamentals-latency-tokens-and-what-to-watch.md)

➡️ [**Next** - LangFuse](./04-langfuse-llm-tracing-and-observability.md)

---

> [!NOTE]
>
> **Lesson 2: Observability & Tracing for LLM Chains**
>
> Metrics tell you _that_ something is wrong. Observability tells you _what_ is wrong and _where_.<br><br>
>
> When a user reports "the AI gave a weird answer," how do you debug it? You need to see the exact prompt, the full response, and every step in between. For complex chains and agents, you need to trace the flow across multiple LLM calls, retrievals, and tool uses.<br><br>
>
> By the end of this lesson, you'll know how to log LLM interactions safely, trace multi-step workflows, and build dashboards that tell you exactly what's happening inside your system.

---

# Logs, Metrics, and Traces: What's the Difference?

Before diving in, let's clarify three terms that often get confused.

| Type        | What It Is                       | Example                                                                  |
| ----------- | -------------------------------- | ------------------------------------------------------------------------ |
| **Logs**    | Discrete events with context     | "User asked about refunds. Response generated in 1.2s."                  |
| **Metrics** | Aggregated numbers over time     | "Average TTFT is 340ms. P95 is 890ms."                                   |
| **Traces**  | Connected sequence of operations | "Request → Retrieval (200ms) → LLM (800ms) → Tool (150ms) → LLM (600ms)" |

**Logs** are your detailed record — what happened, when, and with what data.

**Metrics** are your dashboard — aggregated trends you can alert on.

**Traces** are your debugger — following a single request through every step.

For simple LLM calls, logs and metrics might be enough. For chains, agents, and RAG pipelines, you need traces.

---

# What to Log for LLM Systems

Every LLM call should generate a log entry. But what should be in it?

<h2>The Essential Fields</h2>

| Field           | Why It Matters                                             |
| --------------- | ---------------------------------------------------------- |
| `timestamp`     | When did this happen?                                      |
| `request_id`    | Unique identifier to correlate related logs                |
| `user_id`       | Who made this request? (for debugging and abuse detection) |
| `model`         | Which model handled this?                                  |
| `prompt`        | What was the input? (careful with PII!)                    |
| `response`      | What was the output?                                       |
| `input_tokens`  | How many tokens in the prompt?                             |
| `output_tokens` | How many tokens generated?                                 |
| `latency_ms`    | How long did it take?                                      |
| `status`        | Success, error, timeout?                                   |
| `error_message` | If failed, why?                                            |

<h2>Example Log Entry</h2>

```json
{
  "timestamp": "2024-01-15T14:32:01.234Z",
  "request_id": "req_abc123",
  "user_id": "user_789",
  "model": "llama-3.2-8b",
  "prompt": "What is your refund policy?",
  "response": "Our refund policy allows returns within 30 days...",
  "input_tokens": 8,
  "output_tokens": 47,
  "ttft_ms": 189,
  "total_latency_ms": 1204,
  "status": "success"
}
```

---

# Handling PII in Logs

Here's the problem: you need to log prompts and responses to debug issues. But those prompts might contain sensitive data — names, emails, medical information, financial details.

<h2>The Risk</h2>

User prompt: _"My name is John Smith, SSN 123-45-6789. What's my account balance?"_

If you log that verbatim, you've just stored PII in your logging system. That's a compliance nightmare.

<h2>Strategies for Safe Logging</h2>

| Strategy                  | How It Works                                       | Trade-off                                    |
| ------------------------- | -------------------------------------------------- | -------------------------------------------- |
| **Don't log prompts**     | Only log metadata (tokens, latency)                | Safe, but can't debug content issues         |
| **Hash sensitive fields** | Replace PII with hashes                            | Can correlate without exposing data          |
| **Redact patterns**       | Remove emails, SSNs, etc. with regex               | Keeps most context, removes obvious PII      |
| **Separate storage**      | Log prompts to a secured, access-controlled system | Full debugging, but more infrastructure      |
| **Sampling**              | Only log 1% of requests in full                    | Reduces exposure, still useful for debugging |

<h2>Simple Redaction Example</h2>

```python
import re

def redact_pii(text: str) -> str:
    """Redact common PII patterns from text."""
    # Email addresses
    text = re.sub(r'[\w\.-]+@[\w\.-]+\.\w+', '[EMAIL]', text)
    # Phone numbers (US format)
    text = re.sub(r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b', '[PHONE]', text)
    # SSN
    text = re.sub(r'\b\d{3}-\d{2}-\d{4}\b', '[SSN]', text)
    # Credit card numbers
    text = re.sub(r'\b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b', '[CARD]', text)
    return text

# Usage
prompt = "Contact john@example.com or call 555-123-4567"
safe_prompt = redact_pii(prompt)
# Result: "Contact [EMAIL] or call [PHONE]"
```

> [!NOTE]
>
> **Compliance Matters**
>
> If you're in healthcare (HIPAA), finance (PCI-DSS), or serving EU users (GDPR), logging raw prompts may violate regulations. Consult your compliance team before implementing logging.

---

# Tracing Multi-Step Chains

A simple LLM call is one request, one response. But real applications are rarely that simple.

<h2>The Problem with Complex Workflows</h2>

Consider a RAG pipeline:

```
User Question
     │
     ▼
┌─────────────────┐
│ Embed Question  │ ← Step 1: Convert to vector
└─────────────────┘
     │
     ▼
┌─────────────────┐
│ Vector Search   │ ← Step 2: Find relevant docs
└─────────────────┘
     │
     ▼
┌─────────────────┐
│ Build Prompt    │ ← Step 3: Combine question + context
└─────────────────┘
     │
     ▼
┌─────────────────┐
│ LLM Generation  │ ← Step 4: Generate answer
└─────────────────┘
     │
     ▼
Final Response
```

If the final response is wrong, where's the bug?

- Did the embedding miss the intent?
- Did vector search return irrelevant documents?
- Did the prompt construction lose important context?
- Did the LLM hallucinate despite good context?

Without tracing, you're guessing.

<h2>What a Trace Looks Like</h2>

A trace connects all the steps of a single request:

```
Trace ID: trace_xyz789
├── Span: embed_question (45ms)
│   └── model: text-embedding-3-small
│   └── input_tokens: 12
│
├── Span: vector_search (120ms)
│   └── index: products_v2
│   └── top_k: 5
│   └── results: [doc_1, doc_2, doc_3, doc_4, doc_5]
│
├── Span: build_prompt (2ms)
│   └── template: rag_qa_v3
│   └── context_tokens: 1847
│
└── Span: llm_generate (890ms)
    └── model: llama-3.2-8b
    └── input_tokens: 1859
    └── output_tokens: 156
    └── ttft_ms: 234
```

Now you can see exactly what happened at each step.

---

# Anatomy of a Span

Traces are made up of **spans**. Each span represents one operation.

<h2>Span Fields</h2>

| Field            | Purpose                           |
| ---------------- | --------------------------------- |
| `trace_id`       | Groups all spans from one request |
| `span_id`        | Unique identifier for this span   |
| `parent_span_id` | Which span triggered this one?    |
| `name`           | Human-readable operation name     |
| `start_time`     | When did this operation start?    |
| `end_time`       | When did it finish?               |
| `duration_ms`    | How long did it take?             |
| `attributes`     | Key-value pairs with details      |
| `status`         | Success, error, etc.              |

<h2>Parent-Child Relationships</h2>

Spans form a tree. The root span is the overall request. Child spans are operations within it.

```
Root Span: handle_request (1200ms)
│
├── Child: retrieve_context (300ms)
│   ├── Grandchild: embed_query (50ms)
│   └── Grandchild: search_index (250ms)
│
└── Child: generate_response (900ms)
    ├── Grandchild: format_prompt (10ms)
    └── Grandchild: call_llm (890ms)
```

This hierarchy shows where time is spent and how operations relate.

---

# Implementing Basic Tracing

You don't need a complex observability platform to start tracing. Here's a simple implementation:

<h2>Simple Trace Context</h2>

```python
import uuid
import time
from dataclasses import dataclass, field
from typing import Optional, Dict, Any, List
from contextlib import contextmanager

@dataclass
class Span:
    trace_id: str
    span_id: str
    name: str
    parent_span_id: Optional[str] = None
    start_time: float = field(default_factory=time.time)
    end_time: Optional[float] = None
    attributes: Dict[str, Any] = field(default_factory=dict)
    status: str = "ok"
    
    @property
    def duration_ms(self) -> float:
        if self.end_time:
            return (self.end_time - self.start_time) * 1000
        return 0

@dataclass  
class Trace:
    trace_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    spans: List[Span] = field(default_factory=list)
    _current_span: Optional[Span] = None
    
    @contextmanager
    def span(self, name: str, **attributes):
        """Create a new span within this trace."""
        span = Span(
            trace_id=self.trace_id,
            span_id=str(uuid.uuid4()),
            name=name,
            parent_span_id=self._current_span.span_id if self._current_span else None,
            attributes=attributes
        )
        
        previous_span = self._current_span
        self._current_span = span
        
        try:
            yield span
            span.status = "ok"
        except Exception as e:
            span.status = "error"
            span.attributes["error"] = str(e)
            raise
        finally:
            span.end_time = time.time()
            self.spans.append(span)
            self._current_span = previous_span
```

<h2>Using the Tracer</h2>

```python
def rag_query(question: str) -> str:
    trace = Trace()
    
    with trace.span("rag_query", question=question):
        
        # Step 1: Embed the question
        with trace.span("embed_question") as span:
            embedding = embed(question)
            span.attributes["dimensions"] = len(embedding)
        
        # Step 2: Search for relevant docs
        with trace.span("vector_search") as span:
            docs = search(embedding, top_k=5)
            span.attributes["num_results"] = len(docs)
        
        # Step 3: Generate response
        with trace.span("llm_generate") as span:
            response = generate(question, docs)
            span.attributes["output_tokens"] = count_tokens(response)
    
    # Log the complete trace
    log_trace(trace)
    return response
```

---

# Tracing Agents and Tool Use

Agents are even more complex — they make decisions, call tools, and may loop multiple times.

<h2>Agent Trace Example</h2>

```
Trace: agent_xyz
│
├── Span: agent_start
│   └── user_input: "What's the weather in Paris and book me a flight there"
│
├── Span: llm_think (iteration 1)
│   └── decision: "call weather_tool"
│
├── Span: tool_call (weather_tool)
│   └── input: {"city": "Paris"}
│   └── output: {"temp": 18, "condition": "cloudy"}
│
├── Span: llm_think (iteration 2)
│   └── decision: "call flight_booking_tool"
│
├── Span: tool_call (flight_booking_tool)
│   └── input: {"destination": "Paris", "date": "2024-01-20"}
│   └── output: {"confirmation": "FL123", "price": 450}
│
├── Span: llm_think (iteration 3)
│   └── decision: "respond to user"
│
└── Span: final_response
    └── output: "The weather in Paris is 18°C and cloudy. I've booked flight FL123..."
```

<h2>What to Capture for Agents</h2>

| What                     | Why                                        |
| ------------------------ | ------------------------------------------ |
| Each LLM "thinking" step | See the reasoning process                  |
| Tool inputs and outputs  | Debug tool failures                        |
| Iteration count          | Detect infinite loops                      |
| Token usage per step     | Find expensive operations                  |
| Decision made            | Understand why the agent chose each action |

---

# Building Dashboards That Tell a Story

Raw traces are useful for debugging individual requests. Dashboards show patterns across all requests.

<h2>Essential Dashboard Panels</h2>

| Panel                    | What It Shows                 | Why It Matters              |
| ------------------------ | ----------------------------- | --------------------------- |
| **Request Volume**       | Requests over time            | Traffic patterns, anomalies |
| **Latency Distribution** | P50, P95, P99 over time       | User experience trends      |
| **Error Rate**           | Failures as percentage        | System health               |
| **Token Usage**          | Input/output tokens over time | Cost tracking               |
| **Latency Breakdown**    | Time per span type            | Where is time spent?        |
| **Top Errors**           | Most common error messages    | What's breaking?            |

<h2>Latency Breakdown Example</h2>

For a RAG system, you might see:

```
Average Request Latency: 1,200ms
├── Embedding:      50ms  (4%)
├── Vector Search: 150ms  (12%)
├── Prompt Build:   10ms  (1%)
└── LLM Generate:  990ms  (83%)
```

This immediately tells you: optimizing embedding won't help much, but faster LLM inference would.

<h2>Trace-Driven Debugging Workflow</h2>

1. **Dashboard shows spike in P95 latency**
2. **Filter traces** from that time window
3. **Sort by duration** to find slowest requests
4. **Open a slow trace** and see the span breakdown
5. **Identify the slow span** (e.g., vector search took 2 seconds)
6. **Check span attributes** (e.g., query returned 10,000 results instead of 5)
7. **Root cause found**: a bug in the filtering logic

---

# Hands-On: Tracing with LangFuse

Everything we've discussed — traces, spans, dashboards — can be implemented with LangFuse, an open-source LLM observability platform. Watch this walkthrough to see it in action:

LangFuse gives you:

- Automatic trace and span creation with simple decorators
- Built-in token counting and latency tracking
- A dashboard for exploring traces and debugging issues
- PII handling and data privacy controls

---

# Structured Logging Best Practices

<h2>Use JSON, Not Plain Text</h2>

Bad:

```
2024-01-15 14:32:01 - User asked "what is refund policy" - responded in 1204ms
```

Good:

```json
{"timestamp": "2024-01-15T14:32:01Z", "prompt": "what is refund policy", "latency_ms": 1204}
```

JSON is parseable. Plain text requires regex to analyze.

<h2>Include Correlation IDs</h2>

Every log line should include `request_id` and `trace_id`. This lets you:

- Find all logs for one request
- Connect logs to traces
- Correlate across services

<h2>Log at the Right Level</h2>

| Level     | When to Use                                        |
| --------- | -------------------------------------------------- |
| `DEBUG`   | Detailed info for development                      |
| `INFO`    | Normal operations (request completed)              |
| `WARNING` | Something unexpected but handled (retry succeeded) |
| `ERROR`   | Something failed (request failed)                  |

Don't log every token at `INFO` level in production — you'll drown in noise.

---

# Common Observability Mistakes

<h2>1. Logging Too Much</h2>

Logging every token, every intermediate step, every retry at full verbosity. Result: huge storage costs, slow queries, needle-in-haystack debugging.

**Fix:** Log summaries at INFO, details at DEBUG. Sample detailed logs.

<h2>2. Logging Too Little</h2>

Only logging errors. When something goes wrong, you have no context.

**Fix:** Log every request with basic metadata. You need the "before" to understand the "after."

<h2>3. No Correlation</h2>

Logs exist but you can't connect them. "I see an error, but which request caused it?"

**Fix:** Always include `request_id` in every log line.

<h2>4. Ignoring Prompt/Response Content</h2>

You have latency numbers but can't see what the LLM actually said.

**Fix:** Log prompts and responses (with PII handling). You need content to debug quality issues.

---

# Key Takeaways

**Logs, metrics, and traces serve different purposes.** Logs record events. Metrics track trends. Traces follow requests through complex systems. You need all three.

**Handle PII carefully.** Prompts and responses often contain sensitive data. Redact, hash, or secure your logs accordingly.

**Traces are essential for chains and agents.** When a request touches multiple LLM calls, retrievals, or tools, traces show you exactly what happened and where.

**Spans are the building blocks.** Each operation is a span. Spans have parents and children. The tree structure reveals your system's behavior.

**Dashboards show patterns, traces show specifics.** Use dashboards to spot problems, traces to diagnose them.

---

# What's Next

You can now see inside your LLM system. You know what's happening, when, and how long it takes. But what do you do when something goes wrong?

In **Lesson 3: LangFuse**, you'll get hands-on with LLM tracing — setting up traces, analyzing workflows, and building evaluation datasets from production data.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Monitoring Fundamentals](./02-monitoring-fundamentals-latency-tokens-and-what-to-watch.md)

➡️ [**Next** - LangFuse](./04-langfuse-llm-tracing-and-observability.md)

## Resources

- [Unit 10 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week10)

---

[⬅️ Previous: Monitoring Fundamentals: Latency, Tokens and What to Watch](./02-monitoring-fundamentals-latency-tokens-and-what-to-watch.md) · [📚 Contents](../README.md) · [Next: LangFuse: LLM Tracing and Observability ➡️](./04-langfuse-llm-tracing-and-observability.md)
