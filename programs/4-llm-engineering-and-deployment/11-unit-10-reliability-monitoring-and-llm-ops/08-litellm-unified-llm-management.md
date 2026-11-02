<!-- Generated from Ready Tensor lesson x1SYhMcr. Edit the converter, not this file. -->

# LiteLLM: Unified LLM Management

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 10 - Reliability, Monitoring & LLM Ops](./README.md) · Lesson 8 of 12  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## ![litellm.png](./images/08-litellm.png)

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Cost Monitoring & Optimization](./07-cost-monitoring-and-optimization.md)

➡️ [**Next** - Hands-On with Bifrost](./09-bifrost-high-performance-llm-gateway.md)

---

> [!NOTE]
>
> **Lesson 8: LiteLLM — Unified LLM Management**
>
> You're using GPT-4 for complex tasks, Claude for writing, and a fine-tuned model on your own servers. Each has different APIs, different pricing, different rate limits. Managing them separately is a nightmare.<br><br>
>
> LiteLLM solves this by giving you a single interface for all your models — with built-in cost tracking, budget enforcement, and automatic fallbacks. One proxy to rule them all.<br><br>
>
> By the end of this lesson, you'll understand how LiteLLM works, what problems it solves, and how to configure it for cost tracking, budgets, and multi-provider routing.

---

# What Is LiteLLM?

LiteLLM is an open-source proxy that sits between your application and your LLM providers. Instead of calling OpenAI, Anthropic, or your self-hosted model directly, you call LiteLLM — and it handles the rest.

<h2>Why Use a Proxy?</h2>

| Without LiteLLM                       | With LiteLLM                          |
| ------------------------------------- | ------------------------------------- |
| Each provider has different SDK       | One OpenAI-compatible API for all     |
| Track costs manually across providers | Unified cost dashboard                |
| Implement fallbacks yourself          | Automatic failover configured in YAML |
| No spending limits                    | Budget enforcement per user/team      |
| Scattered logs                        | Centralized observability             |

<h2>Key Capabilities</h2>

- **Unified API**: Call 100+ models through one OpenAI-compatible endpoint
- **Cost Tracking**: Automatic token counting and cost calculation
- **Budget Enforcement**: Block requests when spending limits are hit
- **Fallbacks**: Automatically retry with backup models on failure
- **Load Balancing**: Distribute requests across multiple deployments
- **Observability**: Send traces to LangFuse, LangSmith, or custom callbacks

---

# Architecture Overview

Here's how LiteLLM fits into your stack:

![LiteLLM Architecture](./images/08-litellm-architecture.svg)

Your app talks to LiteLLM using the standard OpenAI SDK. LiteLLM routes to the right provider, tracks the cost, and returns the response. The key insight: **your application code doesn't change** — you just point the OpenAI SDK to LiteLLM instead of OpenAI directly.

---

# Configuring Models

LiteLLM uses a YAML configuration file to define available models and their settings.

<h2>Model Name Mapping</h2>

The `model_name` is what your application requests. The `model` under `litellm_params` is the actual provider/model identifier.

```yaml
model_list:
  - model_name: fast-model        # What you call in your code
    litellm_params:
      model: openai/gpt-4o-mini   # Actual provider/model
      api_key: os.environ/OPENAI_API_KEY
```

This abstraction lets you swap models without changing application code. Today `fast-model` might be GPT-4o-mini; tomorrow it could be Claude Haiku — your app doesn't need to know.

<h2>Self-Hosted Models</h2>

LiteLLM can route to your own models running on vLLM, Ollama, or any OpenAI-compatible endpoint:

```yaml
- model_name: my-fine-tuned-model
  litellm_params:
    model: openai/my-model-name
    api_base: http://your-vllm-server:8000/v1
```

This means you can mix API providers and self-hosted models behind the same proxy.

---

# Cost Tracking

LiteLLM automatically tracks token usage and calculates costs for every request.

<h2>Built-in Pricing</h2>

For major providers (OpenAI, Anthropic, etc.), LiteLLM knows the pricing. It automatically calculates costs based on input and output tokens — no configuration needed.

<h2>Custom Pricing for Self-Hosted Models</h2>

For your own models, define the cost per token:

```yaml
- model_name: my-fine-tuned-model
  litellm_params:
    model: openai/my-model
    api_base: http://my-server:8000/v1
    input_cost_per_token: 0.00000015   # $0.15 per 1M input tokens
    output_cost_per_token: 0.0000006   # $0.60 per 1M output tokens
```

> [!NOTE]
>
> **Calculating Self-Hosted Costs**
>
> Estimate your cost based on: **GPU cost per hour** ÷ **tokens per hour throughput** = cost per token
>
> For example: \$2/hour GPU ÷ 100,000 tokens/hour = \$0.00002 per token

---

# Budget Enforcement

LiteLLM can block requests when spending limits are exceeded — preventing runaway costs.

<h2>How It Works</h2>

1. Enable budget blocking in your config
2. Create API keys with spending limits (called "virtual keys")
3. When a key hits its limit, requests are blocked with a clear error

```yaml
general_settings:
  budget_blocking: true   # Block requests when budget exceeded
```

<h2>Virtual Keys</h2>

Instead of using a master key with unlimited access, you create keys with specific budgets:

- **Max budget**: \$10/month
- **Allowed models**: Only gpt-4o-mini
- **Metadata**: Tagged with team name for tracking

When a key exceeds its budget, LiteLLM returns a `budget_exceeded` error. Your application can handle this gracefully — show users a message, queue the request, or fall back to a cheaper model.

---

# Alerting

LiteLLM can send notifications when budgets are approaching limits or requests fail.

<h2>Supported Channels</h2>

| Channel             | Use Case                |
| ------------------- | ----------------------- |
| **Slack**           | Team notifications      |
| **Email**           | Formal alerts           |
| **Webhook**         | Custom integrations     |
| **Microsoft Teams** | Enterprise environments |

<h2>What Gets Alerted</h2>

| Alert Type       | When Triggered                           |
| ---------------- | ---------------------------------------- |
| Budget threshold | Key reaches 80% of budget (configurable) |
| Budget exceeded  | Key hits 100% of budget                  |
| Failed requests  | Model errors or provider outages         |
| Slow responses   | Latency exceeds thresholds               |

Configure the threshold to get early warnings before budgets are exhausted:

```yaml
general_settings:
  alerting:
    - slack
  alerting_threshold: 80  # Alert at 80% of budget
  slack_webhook_url: os.environ/SLACK_WEBHOOK_URL
```

---

# Observability Integration

LiteLLM can send traces to LangFuse, LangSmith, or other observability platforms automatically.

```yaml
litellm_settings:
  success_callback: ["langfuse", "langsmith"]
```

Every request through LiteLLM appears in your observability platform with:

- Full prompt and response
- Token counts
- Latency breakdown
- Cost calculation
- Model used

This means you get tracing "for free" without instrumenting your application code.

---

# Fallbacks and Load Balancing

<h2>Automatic Fallbacks</h2>

If the primary model fails (rate limit, timeout, error), LiteLLM can automatically retry with a backup:

```yaml
router_settings:
  fallbacks:
    - gpt-4o: ["gpt-4o-mini"]  # If GPT-4o fails, try GPT-4o-mini
```

This adds resilience without any application code changes.

<h2>Load Balancing</h2>

Distribute requests across multiple deployments of the same model:

```yaml
model_list:
  - model_name: gpt-4o
    litellm_params:
      model: openai/gpt-4o
      api_key: os.environ/OPENAI_API_KEY_1

  - model_name: gpt-4o
    litellm_params:
      model: openai/gpt-4o
      api_key: os.environ/OPENAI_API_KEY_2

router_settings:
  routing_strategy: least-busy  # or: simple-shuffle, latency-based
```

With multiple entries for the same `model_name`, LiteLLM distributes requests between them — useful for staying under rate limits or distributing load across API keys.

---

# Storing Prompts and Responses

For debugging and compliance, LiteLLM can store the actual prompts and responses in its database:

```yaml
general_settings:
  store_model_in_db: true
  store_prompts_in_spend_logs: true
```

This stores:

- The full prompt (messages)
- The complete response
- Token counts and costs
- Timestamps and metadata

> [!WARNING]
>
> **Privacy Consideration**
>
> Storing prompts may contain sensitive user data. Ensure you have appropriate data handling policies and consider PII redaction before enabling this in production.

---

<h1> 🎥 Control LLM Costs and Budgets with LiteLLM </h1>

In this video, you’ll learn how to use LiteLLM as a proxy to manage multiple LLM providers, track token usage, enforce budgets, and receive alerts when spending limits are exceeded — all while running locally with Docker.<br>

[![Watch on YouTube: Title](https://img.youtube.com/vi/9t-W51EHgzY/hqdefault.jpg)](https://www.youtube.com/watch?v=9t-W51EHgzY)

---

# Key Takeaways

**One proxy for all models.** LiteLLM gives you a unified OpenAI-compatible API for every provider — OpenAI, Anthropic, self-hosted, and more. Your application code stays the same.

**Cost tracking is automatic.** Every request logs token counts and costs. For self-hosted models, define custom pricing.

**Budgets prevent disasters.** Create keys with spending limits. When the budget is hit, requests are blocked — no surprise bills.

**Alerting keeps you informed.** Get Slack or email notifications when budgets approach limits or requests fail.

**Observability built-in.** Send traces to LangFuse, LangSmith, or both without changing your application code.

**Fallbacks add resilience.** If one model fails, LiteLLM can automatically retry with a backup.

---

# What's Next

LiteLLM handles cost tracking and multi-provider routing. But what about intelligent routing — sending simple queries to cheap models and complex ones to expensive models automatically?

In **Lesson 9: Hands-On with Bifrost**, we'll explore advanced model routing and gateway patterns.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Cost Monitoring & Optimization](./07-cost-monitoring-and-optimization.md)

➡️ [**Next** - Hands-On with Bifrost](./09-bifrost-high-performance-llm-gateway.md)

## Resources

- [Unit 10 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week10)

---

[⬅️ Previous: Cost Monitoring & Optimization](./07-cost-monitoring-and-optimization.md) · [📚 Contents](../README.md) · [Next: Bifrost: High-Performance LLM Gateway ➡️](./09-bifrost-high-performance-llm-gateway.md)
