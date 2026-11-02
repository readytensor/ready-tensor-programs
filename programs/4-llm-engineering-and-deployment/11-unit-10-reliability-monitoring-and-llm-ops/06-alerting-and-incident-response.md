<!-- Generated from Ready Tensor lesson icEvUS4d. Edit the converter, not this file. -->

# Alerting & Incident Response

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 10 - Reliability, Monitoring & LLM Ops](./README.md) · Lesson 6 of 12  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## ![alerting.png](./images/06-alerting.png)

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - CloudWatch](./10-aws-cloudwatch-for-llms-monitoring-and-alerts.md)

➡️ [**Next** - Cost Monitoring & Optimization](./07-cost-monitoring-and-optimization.md)

---

> [!NOTE]
>
> **Lesson 6: Alerting & Incident Response**
>
> Monitoring shows you what's happening. Alerting tells you when to care.<br><br>
>
> The difference between a minor issue and a major outage often comes down to response time. Did you catch the problem in 5 minutes or 5 hours? Did you have a plan, or did you panic? Did you learn from it, or did it happen again next month?<br><br>
>
> By the end of this lesson, you'll know how to set up alerts that matter, avoid alert fatigue, write runbooks that actually help, and run post-mortems that prevent repeat failures.

---

# Why Alerting Is Hard

Setting up alerts sounds simple: if metric > threshold, send notification. But in practice, alerting is one of the hardest parts of operations.

<h2>The Alerting Paradox</h2>

**Too few alerts:** Problems go unnoticed. Users discover outages before you do. Small issues become big incidents.

**Too many alerts:** Alert fatigue sets in. People ignore notifications. The critical alert gets lost in the noise.

The goal isn't more alerts or fewer alerts — it's **the right alerts**.

<h2>LLM-Specific Challenges</h2>

| Challenge                     | Why It's Hard                                                       |
| ----------------------------- | ------------------------------------------------------------------- |
| **Variable latency**          | A 5-second response might be normal (long output) or broken (stuck) |
| **Quality is subjective**     | The model responded, but was it a good response?                    |
| **Costs accumulate silently** | No single request is expensive, but thousands add up                |
| **Degradation is gradual**    | Performance gets 10% worse each week — when do you alert?           |

---

# Anatomy of a Good Alert

Not all alerts are created equal. A good alert has five properties.

<h2>The Five Properties</h2>

| Property       | What It Means                     | Bad Example                       | Good Example                                               |
| -------------- | --------------------------------- | --------------------------------- | ---------------------------------------------------------- |
| **Actionable** | Someone can do something about it | "CPU is high"                     | "LLM queue depth exceeds capacity — scale up or shed load" |
| **Timely**     | Fires before users notice         | Alert after 1 hour of degradation | Alert within 5 minutes                                     |
| **Specific**   | Points to the problem             | "Something is wrong"              | "Vector search latency P95 > 500ms for 5 minutes"          |
| **Rare**       | Only fires when it matters        | Alert fires 50 times/day          | Alert fires 2-3 times/month                                |
| **Documented** | Has a runbook attached            | "Figure it out"                   | "See runbook: high-latency-response"                       |

> [!NOTE]
>
> **The Page Test**
>
> Before creating an alert, ask: "Would I want to be woken up at 3 AM for this?" If the answer is no, it's not a page-worthy alert. Maybe it's a warning, a dashboard note, or nothing at all.

---

# Alert Levels and Routing

Not every problem needs the same response. Use severity levels to route alerts appropriately.

<h2>Severity Levels</h2>

| Level           | Meaning                              | Response Time     | Notification             |
| --------------- | ------------------------------------ | ----------------- | ------------------------ |
| **🔴 Critical** | Service is down or severely degraded | Immediate         | Page on-call, phone call |
| **🟠 High**     | Significant issue affecting users    | Within 1 hour     | Push notification, SMS   |
| **🟡 Warning**  | Something is off but service works   | Within 24 hours   | Slack/email              |
| **🔵 Info**     | Worth noting but not urgent          | Next business day | Dashboard only           |

<h2>LLM Alert Examples by Severity</h2>

| Severity    | Alert                               | Why This Level              |
| ----------- | ----------------------------------- | --------------------------- |
| 🔴 Critical | Error rate > 10% for 5 minutes      | Users can't use the service |
| 🔴 Critical | All endpoints returning 5xx         | Complete outage             |
| 🟠 High     | TTFT P95 > 5 seconds for 15 minutes | Major UX degradation        |
| 🟠 High     | GPU memory > 95% for 10 minutes     | OOM crash imminent          |
| 🟡 Warning  | Token costs 50% above daily average | Cost anomaly, investigate   |
| 🟡 Warning  | Rate limit usage > 80%              | Approaching capacity        |
| 🔵 Info     | New model version deployed          | Informational               |

---

# Setting Meaningful Thresholds

The hardest part of alerting: what number should trigger the alert?

<h2>Start with Baselines</h2>

You can't set good thresholds without knowing what normal looks like. Before creating alerts:

1. **Collect at least 2 weeks of data** in production
2. **Calculate percentiles** — P50, P95, P99
3. **Note variance** — does latency spike at certain times?
4. **Identify patterns** — is Monday different from Sunday?

<h2>Threshold Guidelines for LLM Systems</h2>

| Metric          | Normal Range  | Warning             | Critical           |
| --------------- | ------------- | ------------------- | ------------------ |
| **TTFT**        | P95 < 1s      | P95 > 2s for 10 min | P95 > 5s for 5 min |
| **Error Rate**  | < 0.5%        | > 1% for 10 min     | > 5% for 5 min     |
| **Queue Depth** | < 10          | > 20 for 10 min     | > 50 for 5 min     |
| **GPU Memory**  | < 80%         | > 90% for 5 min     | > 95% for 2 min    |
| **Token Cost**  | Within budget | 20% over daily avg  | 50% over daily avg |

<h2>The Window Matters</h2>

Don't alert on instantaneous values. Use time windows to avoid noise.

```
Bad:  Alert if error_rate > 5%
Good: Alert if error_rate > 5% for 5 consecutive minutes
```

A single failed request shouldn't wake anyone up. A sustained pattern should.

<h2>Use Burn Rate for SLOs</h2>

> [!NOTE]
>
> **What's an SLO?**
>
> An **SLO (Service Level Objective)** is a target for how well your service should perform. For example: "99.9% of requests complete in under 2 seconds." The **error budget** is how much failure you're allowed before violating the SLO — in this case, 0.1% of requests can be slow.

Instead of "latency is high," think about "how fast are we burning through our error budget?"

```
SLO: 99.9% of requests complete in < 2 seconds
Monthly budget: 43 minutes of violations allowed

Burn rate 1x:  On track to exactly hit budget
Burn rate 2x:  Will exhaust budget in 15 days
Burn rate 10x: Will exhaust budget in 3 days → Alert!
```

This approach focuses on **user impact**, not arbitrary numbers.

---

# Avoiding Alert Fatigue

Alert fatigue is when your team ignores alerts because there are too many. It's dangerous — the real emergency gets lost.

<h2>Signs of Alert Fatigue</h2>

- Alerts firing multiple times per day
- Team members muting channels
- "Oh, that alert always fires, ignore it"
- Pages that don't get acknowledged for hours
- Incidents discovered by users, not alerts

<h2>How to Fix It</h2>

**1. Audit existing alerts**

For each alert, ask:

- When did this last fire?
- Was it actionable?
- Did it lead to meaningful action?
- Should it be a warning instead of a page?

Delete or demote alerts that don't pass this test.

**2. Tune thresholds**

If an alert fires 10 times but only 2 were real issues, the threshold is wrong. Either:

- Raise the threshold
- Increase the time window
- Add more conditions

**3. Group related alerts**

Instead of 5 separate alerts for different latency metrics, create one composite alert:

- "LLM Performance Degraded" (triggers if ANY of: TTFT > 2s, TPS < 20, queue > 30)

**4. Use alert dependencies**

If the database is down, don't also alert for high LLM latency — the database alert is enough. Create dependencies:

- If `database_down` is firing, suppress `llm_high_latency`

---

# Building a Notification Strategy

Where alerts go matters as much as what they say.

<h2>Channel Selection</h2>

| Channel               | Best For                            | Avoid For                     |
| --------------------- | ----------------------------------- | ----------------------------- |
| **Phone call**        | Wake someone up at 3 AM             | Anything non-critical         |
| **SMS**               | Critical issues during off-hours    | Warnings or informational     |
| **Push notification** | High-priority, needs attention soon | Routine alerts                |
| **Slack/Teams**       | Warnings, team visibility           | Critical pages (easy to miss) |
| **Email**             | Daily summaries, reports            | Anything time-sensitive       |
| **Dashboard**         | Trends, context, investigation      | Urgent notifications          |

<h2>Example Routing Rules</h2>

```
IF severity == CRITICAL:
    → Phone call to on-call
    → SMS backup to secondary
    → Post in #incidents channel

IF severity == HIGH:
    → Push notification to on-call
    → Post in #alerts channel

IF severity == WARNING:
    → Post in #alerts channel
    → Create ticket for review

IF severity == INFO:
    → Dashboard only
```

<h2>Include Context in Notifications</h2>

Bad alert message:

```
Alert: High latency detected
```

Good alert message:

```
🔴 CRITICAL: LLM TTFT P95 > 5s for 10 minutes

Current: P95 = 8.2s (normal: 400ms)
Affected: production-api-1, production-api-2
Queue depth: 47 requests
GPU memory: 94%

Runbook: https://wiki.example.com/runbooks/high-latency
Dashboard: https://grafana.example.com/d/llm-overview

On-call: @alice
```

---

# Hands-On: Alerting with LiteLLM

LiteLLM provides built-in alerting for LLM-specific concerns like budget thresholds, failed requests, and spend anomalies. Watch this walkthrough to see how to set up alerts for your LLM endpoints:

LiteLLM gives you:

- Budget alerts when users or teams hit spending thresholds
- Slack integration for instant notifications
- Automatic request blocking when budgets are exceeded
- Failed request alerts for provider outages or errors

---

# Writing Runbooks

A runbook is a step-by-step guide for responding to a specific alert. When an alert fires at 3 AM, you don't want to think — you want to follow a checklist.

<h2>Runbook Structure</h2>

Every runbook should include:

| Section              | Content                                     |
| -------------------- | ------------------------------------------- |
| **Alert name**       | Which alert triggers this runbook           |
| **What it means**    | Plain English explanation of the problem    |
| **Impact**           | What users are experiencing                 |
| **First steps**      | Immediate diagnostic commands               |
| **Common causes**    | Most likely reasons, in order of likelihood |
| **Resolution steps** | How to fix each common cause                |
| **Escalation**       | When and who to escalate to                 |
| **Post-resolution**  | Verification and follow-up tasks            |

<h2>Example Runbook: High TTFT Alert</h2>

```markdown
# Runbook: LLM High TTFT

## Alert

TTFT P95 > 5 seconds for 5 minutes

## What This Means

Users are waiting too long for responses to start.
The LLM is either overloaded or unhealthy.

## User Impact

- Chat feels "stuck" — users see spinner for 5+ seconds
- May lead to timeouts and errors
- Users may retry, making the problem worse

## First Steps

1. Check queue depth: `curl localhost:8000/metrics | grep queue`
2. Check GPU memory: `nvidia-smi`
3. Check error logs: `tail -100 /var/log/llm/error.log`
4. Check recent deployments: any changes in last 2 hours?

## Common Causes

### 1. Traffic spike (most common)

- **Diagnosis**: Queue depth > 30, GPU utilization 100%
- **Fix**: Scale up replicas OR enable request shedding
- **Command**: `kubectl scale deployment llm --replicas=3`

### 2. Memory pressure

- **Diagnosis**: GPU memory > 95%, OOM errors in logs
- **Fix**: Restart service to clear memory
- **Command**: `kubectl rollout restart deployment llm`

### 3. Bad deployment

- **Diagnosis**: Started after recent deploy
- **Fix**: Roll back to previous version
- **Command**: `kubectl rollout undo deployment llm`

### 4. Upstream provider issue

- **Diagnosis**: Using API provider, their status page shows issues
- **Fix**: Switch to fallback provider or wait
- **Check**: https://status.openai.com

## Escalation

If not resolved in 30 minutes, escalate to:

- Primary: @alice (Slack)
- Secondary: @bob (phone: 555-1234)

## Post-Resolution

1. Verify TTFT is back to normal (< 1s P95)
2. Check for any failed requests during incident
3. Create incident ticket for review
4. Schedule post-mortem if user-impacting
```

---

# On-Call & Escalation

Someone needs to respond when alerts fire. That's the on-call rotation.

<h2>On-Call Essentials</h2>

| Principle                | What It Means                                         |
| ------------------------ | ----------------------------------------------------- |
| **Clear ownership**      | Everyone knows who's responsible right now            |
| **Backup coverage**      | Secondary on-call if primary is unreachable           |
| **Defined expectations** | Acknowledge pages within 5 minutes, have laptop ready |
| **Escalation path**      | Know when and how to get help                         |

<h2>When to Escalate</h2>

Escalate when: you can't diagnose the problem, you need access you don't have, you're outside your area of expertise, or you're not making progress within the SLA.

**Escalation is not failure** — it's getting the right expertise involved. A false escalation is much better than a prolonged outage. If in doubt, escalate.

---

# Post-Mortems: Learning from Incidents

Every significant incident is a learning opportunity. Hold a post-mortem after any incident that impacted users, required escalation, or could have been severe.

<h2>Post-Mortem Essentials</h2>

| Section              | Purpose                                         |
| -------------------- | ----------------------------------------------- |
| **Timeline**         | What happened, when                             |
| **Root cause**       | Why it happened                                 |
| **What went well**   | What worked, keep doing it                      |
| **What went poorly** | What didn't work                                |
| **Action items**     | Concrete improvements with owners and due dates |

> [!NOTE]
>
> **Blameless Culture**
>
> "Alice made a mistake" is not useful. "Our deployment process allowed a bad config to reach production" is useful. The goal is to improve systems so that any human could make the same mistake without causing an incident.

---

# Common Alerting Mistakes

| Mistake                                                               | Fix                                                  |
| --------------------------------------------------------------------- | ---------------------------------------------------- |
| **Alerting on symptoms, not causes** — 5 alerts fire for one incident | Create dependency relationships; alert on root cause |
| **No alert ownership** — who responds?                                | Every alert needs a clear owner                      |
| **Stale alerts** — thresholds from a year ago                         | Audit quarterly, delete or update                    |
| **Alert without runbook** — now what?                                 | No alert goes live without a runbook                 |

---

# Key Takeaways

**Alerts should be actionable, timely, specific, rare, and documented.** If an alert doesn't have all five properties, fix it or delete it.

**Severity levels route alerts appropriately.** Not everything is critical. Not everything needs to wake someone up.

**Thresholds come from baselines.** You need to know what normal looks like before you can define abnormal.

**Alert fatigue is dangerous.** Too many alerts is worse than too few. Audit and prune regularly.

**Runbooks turn panic into process.** At 3 AM, you want a checklist, not a puzzle.

**Post-mortems prevent repeat incidents.** Every outage should make your system stronger. Blameless, thorough, action-oriented.

---

# What's Next

You can now detect problems (monitoring), see inside your system (observability), and respond to incidents (alerting). But there's one metric that keeps executives up at night: cost.

In **Lesson 7: Cost Monitoring & Optimization**, you'll learn how to track your LLM spend, detect anomalies, and find opportunities to reduce costs without sacrificing quality.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - CloudWatch](./10-aws-cloudwatch-for-llms-monitoring-and-alerts.md)

➡️ [**Next** - Cost Monitoring & Optimization](./07-cost-monitoring-and-optimization.md)

## Resources

- [Unit 10 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week10)

---

[⬅️ Previous: LangSmith: Tracing and Debugging LLM Applications](./05-langsmith-tracing-and-debugging-llm-applications.md) · [📚 Contents](../README.md) · [Next: Cost Monitoring & Optimization ➡️](./07-cost-monitoring-and-optimization.md)
