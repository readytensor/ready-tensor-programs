<!-- Generated from Ready Tensor lesson OAe5VeZ5. Edit the converter, not this file. -->

# Cost Monitoring & Optimization

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 10 - Reliability, Monitoring & LLM Ops](./README.md) · Lesson 7 of 12  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## ![cost.png](./images/07-cost.png)

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Alerting & Incident Response](./06-alerting-and-incident-response.md)

➡️ [**Next** - LiteLLM](./08-litellm-unified-llm-management.md)

---

> [!NOTE]
>
> **Lesson 7: Cost Monitoring & Optimization**
>
> LLM costs can spiral out of control faster than any other infrastructure spend. A bug that causes infinite retries. A user who pastes entire documents. A prompt that grew from 500 tokens to 5,000 without anyone noticing.<br><br>
>
> The difference between a \$500 month and a \$50,000 month often comes down to visibility. If you can't see what you're spending, you can't control it.<br><br>
>
> By the end of this lesson, you'll know how to track costs across providers, set up budgets and alerts, detect anomalies, and find optimization opportunities.

---

# Why LLM Costs Are Different

Traditional cloud costs are predictable. A server costs X dollars per hour. Storage costs Y dollars per gigabyte. You can forecast with reasonable accuracy.

LLM costs are **usage-driven and variable**:

| Factor             | Impact                                       |
| ------------------ | -------------------------------------------- |
| **Input tokens**   | Longer prompts = higher cost                 |
| **Output tokens**  | Longer responses = higher cost               |
| **Model choice**   | GPT-4 is 30x more expensive than GPT-4o-mini |
| **Request volume** | More users = more requests = more cost       |
| **Retries**        | Failed requests that retry still cost money  |

A single feature change — like adding conversation history to prompts — can double your costs overnight.

---

# Understanding LLM Pricing

Before you can optimize, you need to understand how you're being charged.

<h2>API-Based Pricing (OpenAI, Anthropic, etc.)</h2>

Most API providers charge per token:

| Component              | How It's Charged                               |
| ---------------------- | ---------------------------------------------- |
| **Input tokens**       | Per 1K or 1M tokens (prompt + context)         |
| **Output tokens**      | Per 1K or 1M tokens (usually 2-4x input price) |
| **Cached tokens**      | Discounted rate for repeated context           |
| **Image/audio tokens** | Separate rates for multimodal                  |

> [!NOTE]
>
> **Output Tokens Cost More**
>
> Output tokens typically cost 2-4x more than input tokens. A response of 500 tokens costs more than a prompt of 500 tokens. This means verbose responses are expensive.

<h2>Self-Hosted Pricing</h2>

When you run your own models, costs shift to infrastructure:

| Component     | How It's Charged                            |
| ------------- | ------------------------------------------- |
| **GPU hours** | Hourly rate for GPU instances               |
| **Idle time** | You pay even when no requests are coming in |
| **Storage**   | Model weights, logs, caches                 |
| **Network**   | Data transfer in/out                        |

The trade-off: self-hosted has higher fixed costs but lower marginal costs per request.

---

# What to Track

<h2>Essential Cost Metrics</h2>

| Metric                    | Why It Matters                                   |
| ------------------------- | ------------------------------------------------ |
| **Total spend**           | The bottom line — what are you paying?           |
| **Cost per request**      | Unit economics — is each request profitable?     |
| **Cost per user**         | Customer economics — are heavy users subsidized? |
| **Cost by model**         | Where is money going?                            |
| **Cost by feature**       | Which features are expensive?                    |
| **Input vs output ratio** | Are responses too verbose?                       |

<h2>Token Tracking</h2>

Track tokens at multiple levels:

```
Total tokens
├── By model (gpt-4, claude-3, llama-3)
├── By feature (chat, search, summarization)
├── By user (user_123, user_456)
└── By request type (streaming, batch)
```

This granularity helps you find optimization opportunities.

<h2>Example Cost Log Entry</h2>

```json
{
  "timestamp": "2024-01-15T14:32:01Z",
  "request_id": "req_abc123",
  "user_id": "user_789",
  "feature": "chat",
  "model": "gpt-4o",
  "input_tokens": 1250,
  "output_tokens": 340,
  "input_cost_usd": 0.003125,
  "output_cost_usd": 0.0034,
  "total_cost_usd": 0.006525,
  "cached_tokens": 800
}
```

---

# Setting Up Budgets and Alerts

Don't wait for the bill to find out you overspent.

| Budget                 | Purpose                           |
| ---------------------- | --------------------------------- |
| **Daily budget**       | Catch runaway costs quickly       |
| **Weekly budget**      | Smooth out daily variance         |
| **Monthly budget**     | Match billing cycles              |
| **Per-user budget**    | Prevent abuse, enforce fair usage |
| **Per-feature budget** | Control costs by product area     |

Set alerts at 50%, 75%, 90%, and 100% of each budget. Also set **rate-based alerts** (e.g., cost > 3x average hourly spend) to catch sudden spikes before they compound.

> [!TIP]
>
> **Alert Design**
>
> For detailed guidance on setting thresholds, severity levels, and notification strategies, see the previous lesson on Alerting & Incident Response.

When costs spike unexpectedly, investigate by dimension: which model? Which feature? Which user? Check for bugs (infinite loops, retry storms, missing caches) and abuse (unusual behavior, API key leaks) before assuming legitimate growth.

---

# Cost Optimization Strategies

Once you can see your costs, you can optimize them.

<h2>1. Optimize Prompts</h2>

| Technique                         | Savings                                     |
| --------------------------------- | ------------------------------------------- |
| **Shorter system prompts**        | Reduce input tokens                         |
| **Remove redundant instructions** | Every token counts                          |
| **Use examples sparingly**        | Few-shot is expensive                       |
| **Compress context**              | Summarize instead of including full history |

<h2>2. Implement Caching</h2>

| Cache Type                | When to Use                                        |
| ------------------------- | -------------------------------------------------- |
| **Exact match cache**     | Identical prompts (FAQ, common queries)            |
| **Semantic cache**        | Similar prompts (requires embedding comparison)    |
| **Prompt prefix caching** | Same system prompt or context across requests      |
| **Response cache**        | Deterministic outputs (classification, extraction) |

> [!NOTE]
>
> **Prompt Prefix Caching: The Biggest Cost Saver for RAG**
>
> If you have a 10,000-token system prompt or retrieved context that stays the same across requests, **prompt prefix caching** can reduce costs by up to 90% for that portion. Providers like Anthropic and OpenAI offer this automatically — you only pay full price for the tokens that change between requests. For RAG systems with large context windows, this is often the single biggest cost optimization available.

<h2>3. Control Output Length</h2>

```python
# Set max_tokens to limit verbose responses
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[...],
    max_tokens=150  # Limit output length
)
```

Also instruct the model: "Be concise. Respond in 2-3 sentences."

<h2>4. Batch When Possible</h2>

Some providers offer batch APIs at 50% discount for non-real-time use cases.

| Real-time                  | Batch                             |
| -------------------------- | --------------------------------- |
| Chat, interactive features | Nightly processing, bulk analysis |
| Full price                 | 50% off                           |

---

# Advanced Cost Optimization

Beyond the basics, these three techniques can dramatically reduce costs in production systems.

<h2>1. LLM Cascading (Model Routing)</h2>

Not every request needs your most expensive model. **LLM cascading** uses a cheap model for most tasks and only escalates to a powerful model when needed.

| Use Case                         | Model Tier                                   |
| -------------------------------- | -------------------------------------------- |
| Simple Q\&A, classification      | Cheap (GPT-4o-mini, Haiku) — 90% of requests |
| Complex reasoning, summarization | Medium (GPT-4o, Sonnet)                      |
| Critical, high-accuracy tasks    | Expensive (GPT-4, Opus) — 10% of requests    |

![LLM Cascading Flow](./images/07-llm-cascading.svg)

**Implementation strategies:**

- Use a classifier to route by task type (simple Q\&A → cheap, complex reasoning → expensive)
- Try the cheap model first, check confidence, escalate if uncertain
- Use the cheap model to verify if its own answer is "good enough"

**Typical savings:** 60-80% cost reduction with minimal quality impact.

<h2>2. Speculative Decoding (Self-Hosted)</h2>

For self-hosted deployments, **speculative decoding** uses a tiny "draft" model to guess multiple tokens, then a large model verifies them in a single forward pass.

![Speculative Decoding](./images/07-speculative-decoding.svg)

| Without Speculative Decoding          | With Speculative Decoding      |
| ------------------------------------- | ------------------------------ |
| Big model generates 1 token at a time | Small model guesses 4-8 tokens |
| Slow, expensive                       | Big model verifies in one pass |
|                                       | 2-3x faster at same quality    |

**When to use:** Self-hosted inference where generation speed directly impacts GPU costs. Not applicable to API-based providers.

<h2>3. Quantization (Self-Hosted)</h2>

**Quantization** reduces the precision of model weights from 16-bit floating point (FP16) to 8-bit or 4-bit integers.

| Precision | Memory | Quality       | Use Case                    |
| --------- | ------ | ------------- | --------------------------- |
| FP16      | 100%   | Best          | When quality is critical    |
| INT8      | 50%    | \~99% of FP16 | Good balance for most tasks |
| INT4      | 25%    | \~95% of FP16 | Cost-sensitive, high-volume |

**Impact:** A model that requires 2x A100 GPUs at FP16 might fit on a single GPU with INT4 quantization — cutting your infrastructure costs in half.

**Trade-off:** Slight quality degradation, especially for complex reasoning tasks. Always benchmark before deploying.

---

> [!WARNING]
>
> **Track Percentiles, Not Just Averages**
>
> Average cost per request can be misleading. If most requests cost \$0.002 but one costs \$0.50, your average is \$0.10 — a 50x overstatement of typical cost. Track **p50, p95, and p99** to find expensive outliers that skew your data.

---

# Key Takeaways

**LLM costs are variable and can spike quickly.** A bug, a long prompt, or a verbose response can blow your budget. Visibility is essential.

**Track costs at multiple dimensions.** By model, by feature, by user, by request type. Granularity reveals optimization opportunities.

**Set budgets and alerts before you need them.** Daily budgets catch problems fast. Rate alerts catch spikes before they compound.

**Choose the right model for the task.** Not every request needs GPT-4. Route simple requests to cheaper models.

**Optimize prompts and outputs.** Shorter prompts, concise responses, and caching can cut costs significantly without sacrificing quality.

---

# What's Next

You now understand how to track costs, set budgets, and optimize spend. But tracking costs across multiple providers manually is tedious.

In **Lesson 8: LiteLLM**, you'll get hands-on with a unified proxy that centralizes cost tracking, budget alerts, and multi-provider routing in one place.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Alerting & Incident Response](./06-alerting-and-incident-response.md)

➡️ [**Next** - LiteLLM](./08-litellm-unified-llm-management.md)

---

[⬅️ Previous: Alerting & Incident Response](./06-alerting-and-incident-response.md) · [📚 Contents](../README.md) · [Next: LiteLLM: Unified LLM Management ➡️](./08-litellm-unified-llm-management.md)
