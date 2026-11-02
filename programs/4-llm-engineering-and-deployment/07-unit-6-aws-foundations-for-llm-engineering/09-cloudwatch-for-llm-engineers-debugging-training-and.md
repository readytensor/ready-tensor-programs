<!-- Generated from Ready Tensor lesson fvZAUMrE. Edit the converter, not this file. -->

# CloudWatch for LLM Engineers: Debugging Training and Inference

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 6 - AWS Foundations for LLM Engineering](./README.md) · Lesson 9 of 9  
**Authors:** Mohamed Abdelhamid, Rahul Parajuli · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-Wk7-L8-Cloudwatch.jpeg](./images/09-llmed-wk7-l8-cloudwatch.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Amazon SageMaker](./08-sagemaker-llm-training-how-to-fine-tune-models-on-aws.md)

---

> [!NOTE]
>
> **CloudWatch: Your Debugging Interface in AWS**
>
> Once your LLM workloads move to AWS, debugging changes completely.
>
> </br>
>
> There’s no terminal, no live prints, and no quick reruns to “see what happened.”\
> When a training job fails or an inference request errors out, the only way to understand why is through the signals AWS captures for you.
>
> </br>
>
> In this lesson, you’ll learn how CloudWatch fits into that reality:\
> where logs come from, why they sometimes don’t exist, how IAM controls visibility, and how logging decisions directly affect cost.
>
> </br>
>
> Think of this as a survival guide for debugging LLM workloads once they leave your laptop.

---

# Troubleshooting LLM Workloads in the Cloud

Imagine this.\
You kick off a distributed training job on SageMaker.\
Multiple GPUs. A large dataset. Everything looks fine at launch.

You walk away.

A few hours later, the job has failed.

There’s no terminal to scroll through. No traceback on your screen. Just a red “Failed” status and a vague error in the SageMaker console.

So what happened?

Did you hit an out-of-memory error?\
Did a worker crash while loading data?\
Was there a missing dependency in the container?

There’s only one place that can answer those questions.\
That place is CloudWatch.

---

# Introducing CloudWatch: Where the Evidence Lives

CloudWatch is AWS’s centralized service for logs, metrics, and events across nearly everything that runs in your account.

A useful mental model is this:\
when AWS runs something on your behalf, CloudWatch is where the evidence ends up.

Training jobs, inference requests, batch workloads, system errors, resource usage — all of it can be captured there. You don’t SSH into machines or tail log files directly. Managed services stream their output into CloudWatch instead.

This matters for LLM engineers because most real workloads are managed:

- SageMaker launches and tears down training containers
- Bedrock runs models you never interact with directly
- EC2 instances may exist only briefly

In all of these cases, CloudWatch becomes your primary window into what actually happened while a job was running.

What shows up there falls into these four broad buckets.

![cloudwatch-observability-signals.jpeg](./images/09-cloudwatch-observability-signals.jpeg)

**Logs**\
Text output like print statements, stack traces, error messages, and training progress. This is where you’ll see loss values, epoch logs, and the exact error that caused a job to fail.

**Events**\
Service-level signals like job state changes, throttling, or resource limits being hit. These are defined using rules and can be helpful for alerting and automation.

**Metrics**\
Time-series signals such as CPU, memory, GPU utilization, and request counts. Metrics help explain _how_ a system behaved leading up to a failure. These can also be added to dashboards to help you monitor your system.

**Alarms**\
Used to detect potential problems within applications. Alarms notify you when certain conditions are met (such as a threshold being crossed). An example is an anomaly detection alarm in a production system.

---

You don’t need to master all of this at once. What matters is knowing that CloudWatch is the default sink for operational data in AWS — whether you’re thinking about it or not.

---

<h2> Our Focus in This Lesson </h2>

CloudWatch is a broad service, used for everything from compliance to dashboards.

That’s not what we’re doing here.

In this lesson, we’ll focus on the parts of CloudWatch LLM engineers actually use: reading SageMaker training logs, diagnosing common failures like OOMs or missing dependencies, understanding inference errors, and seeing how runtime behavior connects to cost.

Think of this as learning how to debug once your models leave your laptop.

Next, we’ll look at the concrete ways CloudWatch shows up during real LLM training and inference workflows.

---

# How LLM Engineers Use CloudWatch

Let's make this concrete. CloudWatch isn't something you study in the abstract — it's something you use when you need to solve a problem.

Here are the situations where you'll rely on CloudWatch during LLM training and inference.

![how-llm-eng-use-cloudwatch.jpeg](./images/09-how-llm-eng-use-cloudwatch.jpeg)

## Debugging Failed Training Jobs

This is the most common use case.

When a SageMaker job fails, the console shows a status, but CloudWatch logs show the actual cause: OOM errors, missing dependencies, data loading issues, or configuration mistakes inside the container.

We'll see this in detail in the video walkthrough.

## Monitoring Training Progress

For long-running jobs, you don't want to wait until completion to discover something went wrong.

CloudWatch lets you check in while the job is still running: verify loss is decreasing, confirm epochs are progressing, catch issues before wasting more compute time.

## Troubleshooting Inference Failures

Inference errors rarely explain themselves in the API response.

CloudWatch logs reveal what actually happened: malformed inputs, timeouts, throttling, or individual failures in batch jobs that never surface in output files.

## Cost Forensics

When your AWS bill looks higher than expected, CloudWatch helps you reconstruct reality.

You can see how long jobs actually ran, whether retries occurred, and whether verbose logging contributed to charges you didn't anticipate.

---

> [!NOTE]
>
> **CloudWatch in Production Systems**
>
> As you move toward production deployments, CloudWatch becomes essential for system monitoring, alerting, compliance, and drift detection. We'll cover those use cases in **Week 9: LLM Ops & System Reliability**.
>
> For now, focus on CloudWatch as a debugging tool — the rest will build on this foundation.

---

# IAM Permissions for CloudWatch Logging

Here’s a confusing but common situation:

A SageMaker training job runs — maybe it even completes — but when you open CloudWatch, there are no logs.

This usually isn’t a CloudWatch problem.

It’s an IAM problem.

AWS services cannot write logs unless their execution role explicitly allows it. If the SageMaker execution role doesn’t have permission to create log groups, create log streams, and put log events, CloudWatch will stay empty.

At this stage, you don’t need to memorize policy JSON.

What you do need to recognize is the pattern:

- Service runs under an execution role
- That role must be allowed to write to CloudWatch
- No permissions often means no logs

In practice, engineers handle this by attaching AWS-managed policies or copying known-good policies from documentation. The goal here is awareness — not policy craftsmanship.

In the video, we’ll verify this setup directly.

---

# Video Walkthrough 🎥: CloudWatch with SageMaker Training Jobs </h2>

In this video, you'll see how to navigate CloudWatch logs to debug real SageMaker training failures - from verifying IAM permissions to reading actual error traces from failed jobs.

[![Watch on YouTube: CloudWatch for SageMaker](https://img.youtube.com/vi/5f0-wTDA7OY/hqdefault.jpg)](https://www.youtube.com/watch?v=5f0-wTDA7OY)

Timestamps:\
0\:00 - Introduction to CloudWatch for LLM engineers\
0\:21 - What CloudWatch captures and why it matters\
1\:40 - Checking IAM permissions for CloudWatch logging\
3\:16 - Accessing logs through SageMaker console\
4\:51 - Reading successful training job logs\
5\:44 - Debugging failed job: out-of-memory error\
6\:40 - Debugging failed job: missing module error\
7\:07 - Why CloudWatch is necessary in enterprise settings

---

# CloudWatch Costs: The Part People Forget

CloudWatch isn’t free.

You pay for:

- Log ingestion
- Log storage over time
- Some metrics beyond the free tier

For LLM workloads, this matters because training scripts can be very chatty. Printing loss every step, logging large objects, or running long jobs can generate a surprising amount of data.

A simple rule of thumb:

If your training code is noisy, CloudWatch will be expensive.

This doesn’t mean “don’t log.” It means log intentionally.

Once a pipeline is stable, reduce verbosity. And set retention policies so logs don’t live forever unless they need to.

We’ll cover budgets and alerts in the next lesson, but CloudWatch is often one of the first places unnecessary costs sneak in.

---

# Practical Habits That Save Time and Money

As you start using CloudWatch regularly, a few habits go a long way:

- Check logs early instead of waiting for job completion
- Add strategic print statements before expensive steps
- Don’t panic-scroll — search for the first real error
- Set log retention policies proactively
- Remember that logging and metrics collection have a cost; track judiciously.

SageMaker can generate a lot of noise. Finding the real issue is often about isolating the first meaningful error and ignoring the rest.

---

# Summary

CloudWatch is not optional for AWS-based LLM work.

Once you lose terminal access, it becomes your primary debugging interface — for training, inference, and cost analysis.

Two things determine whether CloudWatch helps or hurts you:

- Correct IAM permissions, so logs actually exist
- Awareness of the cost model, so logging doesn’t get out of hand

For now, think of CloudWatch as a debugging tool.

Later in the program, we’ll revisit it as part of a broader observability and reliability story. But everything starts here: knowing where the evidence lives, and how to read it.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Amazon SageMaker](./08-sagemaker-llm-training-how-to-fine-tune-models-on-aws.md)

---

## Resources

- [Week 6 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week6)

---

[⬅️ Previous: SageMaker LLM Training: How to Fine-Tune Models on AWS](./08-sagemaker-llm-training-how-to-fine-tune-models-on-aws.md) · [📚 Contents](../README.md) · [Next: Unit 7 Overview: LLM Inference Fundamentals and Optimization ➡️](../08-unit-7-llm-inference-fundamentals-and-optimization/01-unit-7-overview-llm-inference-fundamentals-and-optimization.md)
