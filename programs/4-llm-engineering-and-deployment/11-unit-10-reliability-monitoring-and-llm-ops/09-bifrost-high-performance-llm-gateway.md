<!-- Generated from Ready Tensor lesson sChxT05S. Edit the converter, not this file. -->

# Bifrost: High-Performance LLM Gateway

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 10 - Reliability, Monitoring & LLM Ops](./README.md) · Lesson 9 of 12  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## ![bifrost.png](./images/09-bifrost.png)

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Hands-On with LiteLLM](./08-litellm-unified-llm-management.md)

➡️ [**Next** - AWS CloudWatch](./10-aws-cloudwatch-for-llms-monitoring-and-alerts.md)

---

> [!NOTE]
>
> **Lesson 9: Bifrost — High-Performance LLM Gateway**
>
> You need a fast, lightweight gateway to route requests across multiple LLM providers. You want to switch models without changing your application code. You need it running in seconds, not hours.<br><br>
>
> Bifrost is an open-source LLM gateway built for speed. It adds less than 100 microseconds of overhead per request while giving you a unified API, fallbacks, and governance features — all configurable through a clean web UI.<br><br>
>
> By the end of this lesson, you'll understand when to use Bifrost, how to set it up, and how it compares to LiteLLM.

---

# What Is Bifrost?

Bifrost is an LLM gateway — a proxy that sits between your application and your LLM providers. Like LiteLLM, it gives you a single OpenAI-compatible endpoint to access multiple models. Unlike LiteLLM, it's written in Go and optimized for raw performance.

<h2>Why Another Gateway?</h2>

| LiteLLM                                | Bifrost                |
| -------------------------------------- | ---------------------- |
| Python-based                           | Go-based               |
| Feature-rich (cost tracking, alerting) | Performance-focused    |
| \~1-5ms overhead                       | <100µs overhead        |
| CLI + YAML config                      | Web UI + JSON config   |
| Strong custom pricing support          | Built-in model catalog |

**Choose LiteLLM if:** You need advanced cost tracking with custom token pricing for self-hosted models, budget alerting via Slack, or deep observability integrations.

**Choose Bifrost if:** You need the fastest possible routing with minimal overhead, or you prefer configuring via a web UI.

---

# Getting Started

Bifrost is designed for quick setup. One command gets you a running gateway.

<h2>Start the Gateway</h2>

```bash
docker run -p 8080:8080 maximhq/bifrost
```

That's it. Bifrost is now running at [http://localhost:8080](http://localhost\:8080).

<h2>Configure Providers</h2>

Open the web UI and add your providers:

1. Go to **Model Providers** in the sidebar
2. Select a provider (OpenAI, Anthropic, etc.)
3. Add your API key
4. Save

No YAML files to edit. No restart required.

---

# Making Requests

Once providers are configured, send requests using the standard OpenAI format:

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-4o-mini",
    "messages": [
      {"role": "user", "content": "Hello!"}
    ]
  }'
```

The model format is `provider/model-name`:

- `openai/gpt-4o-mini`
- `anthropic/claude-sonnet-4-20250514`
- `openai/gpt-4o`

Your application uses the OpenAI SDK pointed at Bifrost — no code changes needed when switching models.

---

# Key Features

<h2>Unified API</h2>

All providers are accessed through the same OpenAI-compatible endpoint. Switch from GPT-4 to Claude by changing the model name — your code stays the same.

<h2>Fallbacks</h2>

If a provider fails (rate limit, timeout, error), Bifrost can automatically retry with a backup model. Configure fallbacks in the UI without writing code.

<h2>Load Balancing</h2>

Distribute requests across multiple API keys using weighted load balancing. Useful for staying under rate limits or spreading costs across accounts.

<h2>Virtual Keys & Budgets</h2>

Create keys with spending limits and model restrictions:

- Set a \$10/day budget
- Restrict to specific models
- Block requests when budget is exceeded

Enable governance in the UI, then create virtual keys under **Virtual Keys** in the sidebar.

---

# Bifrost vs LiteLLM

Both tools solve the same core problem — unified access to multiple LLM providers. Here's when to choose each:

| Feature                             | LiteLLM              | Bifrost                 |
| ----------------------------------- | -------------------- | ----------------------- |
| Performance overhead                | \~1-5ms              | <100µs                  |
| Custom token pricing                | ✅ Full support       | ❌ Built-in catalog only |
| Budget alerting (Slack/Email)       | ✅ Yes                | ❌ Not available         |
| Observability (LangFuse, LangSmith) | ✅ Built-in callbacks | ❌ Limited               |
| Web UI                              | ✅ Yes                | ✅ Yes                   |
| Configuration                       | YAML + CLI           | JSON + Web UI           |

**The bottom line:**

- For **cost tracking and alerting**, use LiteLLM
- For **maximum performance**, use Bifrost
- For **simple routing needs**, either works

---

<h1> 🎥 Use Bifrost as an LLM Proxy for Multi-Provider Routing </h1>

In this video, you’ll learn how to use Bifrost as a centralized LLM proxy to route requests across OpenAI, Anthropic, and custom-deployed models, while tracking usage, latency, and cost from a single dashboard.<br><br>

[![Watch on YouTube: Title](https://img.youtube.com/vi/5hk5d_GKY_s/hqdefault.jpg)](https://www.youtube.com/watch?v=5hk5d_GKY_s)

---

# Key Takeaways

**Bifrost is fast.** Less than 100 microseconds of overhead per request. If latency matters, Bifrost delivers.

**One command to start.** `docker run -p 8080:8080 maximhq/bifrost` — you're running in seconds.

**Configure via UI.** Add providers, set up fallbacks, and create virtual keys through a web interface. No YAML editing required.

**Same OpenAI API.** Your application code doesn't change. Point the OpenAI SDK at Bifrost and switch models by changing the model name.

**Use alongside LiteLLM.** They serve different purposes. Use LiteLLM for cost management and alerting; use Bifrost for high-performance routing.

---

# What's Next

We've covered LLM-specific tools for tracing and cost management. But what about the infrastructure underneath — the machines running your models on AWS?

In **Lesson 9: Hands-On with AWS CloudWatch**, we'll explore infrastructure monitoring for Bedrock and SageMaker deployments.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Hands-On with LiteLLM](./08-litellm-unified-llm-management.md)

➡️ [**Next** - AWS CloudWatch](./10-aws-cloudwatch-for-llms-monitoring-and-alerts.md)

## Resources

- [Unit 10 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week10)

---

[⬅️ Previous: LiteLLM: Unified LLM Management](./08-litellm-unified-llm-management.md) · [📚 Contents](../README.md) · [Next: AWS CloudWatch for LLMs: Monitoring and Alerts ➡️](./10-aws-cloudwatch-for-llms-monitoring-and-alerts.md)
