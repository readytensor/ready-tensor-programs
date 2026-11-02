<!-- Generated from Ready Tensor lesson GAWux9xV. Edit the converter, not this file. -->

# Monitoring Fundamentals: Latency, Tokens and What to Watch

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 10 - Reliability, Monitoring & LLM Ops](./README.md) · Lesson 2 of 12  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## ![monitoring.png](./images/02-monitoring.png)

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Unit Overview](./01-unit-10-overview-reliability-monitoring-and-llmops.md)

➡️ [**Next** - Observability & Tracing](./03-observability-and-tracing-for-llm-chains.md)

---

> [!NOTE]
>
> **Lesson 1: Monitoring Fundamentals — Metrics That Matter**
>
> Your LLM is deployed. Users are making requests. But how do you know if it's actually working well?<br><br>
>
> Traditional web services care about response time and error rates. LLM systems care about those too — but they also have unique metrics that matter: Time to First Token, tokens per second, GPU memory pressure. These numbers tell you whether your system is healthy or silently degrading.<br><br>
>
> By the end of this lesson, you'll know exactly which metrics to watch, what they mean, and what "healthy" looks like for different deployment patterns.

---

# Why LLM Monitoring Is Different

You've monitored web services before. You tracked response times, error rates, maybe CPU usage. LLM systems need all of that — plus metrics that don't exist anywhere else.

<h2>The Unique Challenges</h2>

**Variable response times.** A web API returns in 50ms whether you ask for one user or another. An LLM takes 200ms for a short answer and 10 seconds for a long one. The same prompt can vary wildly depending on the output length.

**Streaming responses.** Users don't wait for the full response — they see tokens appear one by one. The time to the _first_ token matters as much as the total time.

**Resource intensity.** LLMs consume GPU memory, not just CPU. A single request can use gigabytes of VRAM. Memory pressure affects every request in the queue.

**Cost per request.** Every token costs money — whether you're paying per API call or burning GPU hours. A monitoring blind spot can become a billing disaster.

---

# The Metrics That Matter

Let's break down the key metrics you need to track. We'll start with latency — the most visible indicator of user experience.

<h2>Latency Metrics</h2>

| Metric                         | What It Measures                             | Why It Matters                    |
| ------------------------------ | -------------------------------------------- | --------------------------------- |
| **Time to First Token (TTFT)** | How long until the first token appears       | User perception of responsiveness |
| **Tokens Per Second (TPS)**    | Generation speed after first token           | How fast the response "types out" |
| **End-to-End Latency**         | Total time from request to complete response | Overall request duration          |
| **Queue Time**                 | Time spent waiting before processing starts  | Indicates capacity issues         |

> [!NOTE]
>
> **Time to First Token (TTFT)**
>
> TTFT is the most important metric for user experience. It's the time between sending a request and receiving the first token of the response. For streaming applications, this is what users _feel_ — everything after that is just watching text appear. A TTFT under 500ms feels instant. Over 2 seconds feels broken.

<h2>How Latency Breaks Down</h2>

When a user sends a request, here's what happens:

```
User Request
     │
     ▼
┌─────────────┐
│ Queue Time  │  ← Waiting for available capacity
└─────────────┘
     │
     ▼
┌─────────────┐
│  Prefill    │  ← Processing the input prompt (TTFT happens here)
└─────────────┘
     │
     ▼
┌─────────────┐
│  Decode     │  ← Generating tokens one by one (TPS measured here)
└─────────────┘
     │
     ▼
Complete Response
```

**Prefill** is when the model processes your entire input prompt. Longer prompts = longer prefill = higher TTFT.

**Decode** is when the model generates output tokens. This is where Tokens Per Second matters.

> [!NOTE]
>
> **Want to go deeper?**
>
> We covered prefill and decode in detail in a previous unit. See [LLM Inference Fundamentals](../08-unit-7-llm-inference-fundamentals-and-optimization/02-how-llm-inference-works-prefill-decode-and-bottlenecks.md) for a full explanation of how LLM inference works under the hood.

---

# Throughput and Concurrency

Latency tells you how fast individual requests are. Throughput tells you how many requests you can handle.

<h2>Throughput Metrics</h2>

| Metric                         | What It Measures                                | Why It Matters          |
| ------------------------------ | ----------------------------------------------- | ----------------------- |
| **Requests Per Second**        | How many requests completed                     | Overall system capacity |
| **Tokens Per Second (System)** | Total tokens generated across all requests      | True throughput measure |
| **Concurrent Requests**        | How many requests are processing simultaneously | Utilization level       |
| **Queue Depth**                | How many requests are waiting                   | Capacity warning sign   |

> [!NOTE]
>
> **Request vs Token Throughput**
>
> Requests per second can be misleading for LLMs. One request generating 500 tokens uses far more resources than one generating 50 tokens. **System-wide tokens per second** is the more accurate measure of throughput.

> [!NOTE]
>
> **What's Queue Depth?**
>
> **Queue depth** is the number of requests waiting to be processed. When your LLM is busy, new requests line up in a queue. A growing queue means demand exceeds capacity — users will wait longer, and if it keeps growing, requests may timeout or get rejected.

<h2>The Throughput-Latency Trade-off</h2>

Here's something that surprises people: you can increase throughput by accepting higher latency.

**Continuous batching** groups multiple requests together, processing them in parallel. This increases total tokens per second — but each individual request takes longer because it's sharing resources.

| Configuration | Throughput | Per-Request Latency |
| ------------- | ---------- | ------------------- |
| No batching   | Low        | Fast                |
| Small batches | Medium     | Medium              |
| Large batches | High       | Slower              |

For real-time chat, you optimize for latency. For batch processing, you optimize for throughput. Your monitoring should reflect which mode you're in.

---

# Resource Metrics

LLMs are resource-hungry. You need to track what they're consuming.

<h2>GPU Metrics (Self-Hosted)</h2>

| Metric              | What It Measures                    | Warning Signs               |
| ------------------- | ----------------------------------- | --------------------------- |
| **GPU Utilization** | Percentage of compute capacity used | Sustained 100% = bottleneck |
| **VRAM Usage**      | GPU memory consumed                 | Near max = OOM risk         |
| **GPU Temperature** | Heat level                          | >80°C = throttling risk     |

> [!NOTE]
>
> **KV Cache Memory**
>
> When running inference servers like vLLM, watch the **KV cache utilization**. This is separate from model weights — it stores the attention states for in-flight requests. When KV cache fills up, new requests get queued or rejected.

<h2>API Metrics (Managed Services)</h2>

If you're using OpenAI, Anthropic, Bedrock, or similar services, you don't see GPU metrics. Instead, track:

| Metric                   | What It Measures          | Warning Signs                      |
| ------------------------ | ------------------------- | ---------------------------------- |
| **Rate Limit Remaining** | How close to your limit   | Approaching 0 = requests will fail |
| **Rate Limit Resets**    | When your quota refreshes | Plan around these windows          |
| **Request Errors**       | Failed API calls          | Spikes = provider issues or quota  |
| **Retry Count**          | How often you're retrying | High retries = instability         |

---

# Token Usage Tracking

Tokens are the currency of LLMs. Track them carefully.

<h2>What to Track</h2>

| Metric                           | Why It Matters                 |
| -------------------------------- | ------------------------------ |
| **Input Tokens**                 | Affects prefill time and cost  |
| **Output Tokens**                | Affects decode time and cost   |
| **Total Tokens**                 | Overall resource consumption   |
| **Tokens Per Request (Average)** | Baseline for capacity planning |

<h2>The Hidden Cost of Long Contexts</h2>

A request with 100 input tokens and 100 output tokens is cheap. A request with 10,000 input tokens and 100 output tokens costs 10x more — even though the output is the same length.

Watch your **input token distribution**. If users start sending longer prompts (pasting documents, adding history), your costs and latency will increase even if request volume stays flat.

```
Prompt Length vs. Cost

Short prompts (< 500 tokens):     $
Medium prompts (500-2000):        $$
Long prompts (2000-8000):         $$$
Max context (8000+):              $$$$
```

---

# What Does "Healthy" Look Like?

Numbers without context are meaningless. Here's what healthy looks like for different deployment patterns.

<h2>Real-Time Chat Applications</h2>

| Metric          | Healthy | Warning    | Critical |
| --------------- | ------- | ---------- | -------- |
| **TTFT**        | < 500ms | 500ms - 1s | > 2s     |
| **TPS**         | > 30    | 15-30      | < 15     |
| **Error Rate**  | < 0.1%  | 0.1% - 1%  | > 1%     |
| **Queue Depth** | 0-2     | 3-10       | > 10     |

<h2>Batch Processing</h2>

| Metric              | Healthy          | Warning        | Critical                |
| ------------------- | ---------------- | -------------- | ----------------------- |
| **Throughput**      | Stable           | Declining      | Stalled                 |
| **GPU Utilization** | 80-95%           | < 70%          | < 50% (wasted capacity) |
| **Error Rate**      | < 1%             | 1% - 5%        | > 5%                    |
| **Queue Growth**    | Stable/Shrinking | Growing slowly | Growing fast            |

<h2>API-Based Services</h2>

| Metric                | Healthy       | Warning              | Critical    |
| --------------------- | ------------- | -------------------- | ----------- |
| **Rate Limit Usage**  | < 70%         | 70% - 90%            | > 90%       |
| **P95 Latency**       | < 5s          | 5s - 15s             | > 15s       |
| **Retry Rate**        | < 1%          | 1% - 5%              | > 5%        |
| **Daily Token Spend** | Within budget | 80% - 100% of budget | Over budget |

---

# Setting Up Basic Monitoring

You don't need complex tools to start. Here's a minimal setup that covers the essentials.

<h2>What to Log</h2>

At minimum, log these fields for every request:

```python
{
    "timestamp": "2024-01-15T10:30:00Z",
    "request_id": "req_abc123",
    "model": "llama-3.2-1b",
    "input_tokens": 150,
    "output_tokens": 89,
    "ttft_ms": 245,
    "total_latency_ms": 1830,
    "status": "success",
    "user_id": "user_456"  # optional, for per-user tracking
}
```

<h2>What to Aggregate</h2>

Roll up your logs into these aggregations:

- **Per-minute**: Request count, error count, average latency
- **Per-hour**: Token usage, P50/P95/P99 latency, throughput
- **Per-day**: Total cost, unique users, peak concurrency

<h2>What to Alert On</h2>

Start with these alerts (we'll cover alerting in depth in Lesson 3):

| Alert              | Condition                | Urgency             |
| ------------------ | ------------------------ | ------------------- |
| High Error Rate    | > 5% errors in 5 minutes | 🔴 Page immediately |
| High Latency       | P95 > 10s for 10 minutes | 🟡 Investigate soon |
| Queue Building     | Depth > 20 for 5 minutes | 🟡 Investigate soon |
| Rate Limit Warning | > 80% of limit           | 🟢 Informational    |

---

# Common Monitoring Mistakes

<h2>1. Only Tracking Averages</h2>

Average latency of 500ms sounds fine. But if 5% of your users see 10-second responses, they're having a terrible experience. **Always track percentiles** — P50, P95, P99.

<h2>2. Ignoring Token Counts</h2>

Request volume can stay flat while costs double — if prompt lengths increase. Track tokens, not just requests.

<h2>3. No Baseline</h2>

"Latency is 800ms" — is that good or bad? You can't know without a baseline. Establish what normal looks like before something breaks.

<h2>4. Monitoring Only the LLM</h2>

Your LLM might be fast, but if your database query takes 2 seconds, users still wait. Monitor the full request path, not just the model.

---

# Key Takeaways

**LLM monitoring is different.** Time to First Token, tokens per second, and GPU memory matter as much as traditional metrics. Learn the vocabulary.

**Track latency in pieces.** Queue time, prefill, and decode each tell you something different. Don't just measure end-to-end.

**Tokens are your currency.** Input tokens, output tokens, tokens per request — these drive both cost and performance. Watch them closely.

**Know what healthy looks like.** A 500ms TTFT is great for chat. A 5-second TTFT might be fine for batch processing. Context matters.

**Percentiles over averages.** P95 latency tells you what your slowest users experience. Averages hide the pain.

---

# What's Next

You now know _what_ to measure. But how do you actually see inside your LLM calls? How do you trace a request through a multi-step chain? How do you log prompts without exposing sensitive data?

In **Lesson 2: Observability & Tracing**, we'll go deeper — from basic logging to full request tracing across complex LLM pipelines.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Unit Overview](./01-unit-10-overview-reliability-monitoring-and-llmops.md)

➡️ [**Next** - Observability & Tracing](./03-observability-and-tracing-for-llm-chains.md)

## Resources

- [Unit 10 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week10)

---

[⬅️ Previous: Unit 10 Overview: Reliability, Monitoring & LLMOps](./01-unit-10-overview-reliability-monitoring-and-llmops.md) · [📚 Contents](../README.md) · [Next: Observability & Tracing for LLM Chains ➡️](./03-observability-and-tracing-for-llm-chains.md)
