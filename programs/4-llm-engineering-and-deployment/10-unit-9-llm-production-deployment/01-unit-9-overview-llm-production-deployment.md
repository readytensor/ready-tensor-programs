<!-- Generated from Ready Tensor lesson R5LXn5RF. Edit the converter, not this file. -->

# Unit 9 Overview: LLM Production Deployment

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 9 - LLM Production Deployment](./README.md) · Lesson 1 of 6  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![week9.png](./images/01-week9-updated.png)

🏠 [**Home**](../README.md)\
⬅️ [**Previous** - GGUF & llama.cpp](../09-unit-8-llm-inference-tools-and-frameworks/05-gguf-and-llama-cpp-run-llms-locally-without-a-gpu.md)\
➡️ [**Next** - Lesson 1: Modal](./02-modal-deploy-llms-with-serverless-functions.md)

---

> [!NOTE]
>
> **Unit 9: LLM Production Deployment**
>
> You've optimized inference with vLLM and SGLang. You've quantized models for efficient serving. Now it's time to deploy to production.<br><br>
>
> This unit covers the major deployment platforms — from serverless GPU functions to managed enterprise services. You'll learn when to use each, how to optimize for cost and latency, and the tradeoffs between convenience and control.<br><br>
>
> By the end, you'll know how to deploy LLMs on Modal, Runpod, SageMaker, and Bedrock — plus considerations for on-premise and private cloud deployments.

---

# Unit Overview

Deploying LLMs to production is different from running them locally. You need to consider:

- **Scaling**: How do you handle traffic spikes?
- **Cost**: GPU compute is expensive — how do you optimize spend?
- **Latency**: Cold starts can kill user experience
- **Reliability**: What happens when things fail?
- **Operations**: How much infrastructure do you want to manage?

Different platforms make different tradeoffs. This unit helps you choose the right one.

---

# Lesson Outline

## Lesson 1: Modal — Serverless GPU Functions

Deploy LLMs as serverless functions with automatic scaling and pay-per-second billing.

**What you'll learn:**

- Creating Modal apps with GPU support
- Cold start optimization and persistent volumes
- Autoscaling and concurrency configuration
- Cost optimization strategies

**Best for:** Development, testing, bursty workloads, small-medium scale production

---

## Lesson 2: Runpod Serverless — On-Demand GPU Inference

Build custom inference endpoints on Runpod's serverless platform.

**What you'll learn:**

- Building custom Docker handlers
- Worker configuration and scaling behavior
- Request queuing and async processing
- GPU selection and pricing optimization

**Best for:** Custom deployments, cost-sensitive workloads, flexible infrastructure

---

## Lesson 3: AWS SageMaker — Enterprise ML Deployment

Deploy LLMs using AWS's managed ML platform with enterprise features.

**What you'll learn:**

- Real-time vs. async inference endpoints
- Hugging Face and custom containers
- Autoscaling policies and multi-model endpoints
- Integration with AWS ecosystem

**Best for:** Enterprise deployments, AWS-native organizations, compliance requirements

---

## Lesson 4: Amazon Bedrock — Managed Foundation Models

Use AWS's fully managed LLM API service without infrastructure management.

**What you'll learn:**

- Bedrock API and available models
- Provisioned throughput vs. on-demand pricing
- Knowledge bases and RAG integration
- Guardrails and content filtering

**Best for:** Zero-ops deployments, rapid prototyping, teams without ML infrastructure expertise

---

## Lesson 5: On-Premise & Private Cloud Deployment

A high-level overview of deploying LLMs on your own infrastructure — whether on-premise data centers or private cloud environments.

**What you'll learn:**

- When on-premise deployment makes sense
- Key infrastructure components (GPU servers, orchestration, networking)
- Container orchestration options (Kubernetes, Docker Swarm)
- vLLM and inference server deployment patterns
- Security and compliance considerations
- Cost analysis: buy vs. rent

**Best for:** Organizations with strict data residency requirements, existing GPU infrastructure, or high-volume workloads where owning hardware is more economical

---

# Platform Comparison

| Platform       | Scaling       | Complexity  | Cost Model        | Cold Starts          |
| -------------- | ------------- | ----------- | ----------------- | -------------------- |
| **Modal**      | Automatic     | Low         | Per-second GPU    | Optimizable          |
| **Runpod**     | Automatic     | Medium      | Per-second GPU    | Configurable         |
| **SageMaker**  | Policy-based  | Medium-High | Per-hour instance | Warm pools available |
| **Bedrock**    | Automatic     | Low         | Per-token         | None (managed)       |
| **On-Premise** | Manual/Custom | High        | CapEx + OpEx      | None (always on)     |

---

# Decision Framework

**Choose Modal or Runpod if:**

- You want serverless simplicity with GPU support
- Traffic is bursty or unpredictable
- You're optimizing for developer experience
- Pay-per-second billing makes sense for your workload

**Choose SageMaker if:**

- You're in an AWS-native organization
- You need enterprise features (IAM, VPC, compliance)
- You want managed infrastructure with some control
- You're deploying multiple models

**Choose Bedrock if:**

- You want zero infrastructure management
- The available models (Claude, Llama, etc.) meet your needs
- You prefer per-token pricing
- You need built-in guardrails and RAG

**Choose On-Premise / Private Cloud if:**

- Data cannot leave your network (regulatory, compliance)
- You have existing GPU infrastructure to leverage
- High, consistent traffic makes ownership more economical
- You need full control over the entire stack
- You have the team to manage infrastructure

---

# Prerequisites

Before starting this unit, you should:

- Complete Unit 2 (Inference Frameworks) — you'll deploy vLLM and SGLang
- Have AWS credentials configured (for SageMaker, Bedrock lessons)
- Have Modal and Runpod accounts (free tiers available)
- Understand basic containerization (Docker)

---

# What's Next

Start with **Lesson 1: Modal** to deploy your first serverless LLM endpoint. Modal has the gentlest learning curve and fastest iteration cycle — perfect for understanding the core concepts before tackling more complex platforms.

---

🏠 [**Home**](../README.md)\
⬅️ [**Previous** - GGUF & llama.cpp](../09-unit-8-llm-inference-tools-and-frameworks/05-gguf-and-llama-cpp-run-llms-locally-without-a-gpu.md)\
➡️ [**Next** - Lesson 1: Modal](./02-modal-deploy-llms-with-serverless-functions.md)

## Resources

- [Unit 9 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week9)

---

[⬅️ Previous: GGUF & llama.cpp: Run LLMs Locally Without a GPU](../09-unit-8-llm-inference-tools-and-frameworks/05-gguf-and-llama-cpp-run-llms-locally-without-a-gpu.md) · [📚 Contents](../README.md) · [Next: Modal: Deploy LLMs With Serverless Functions ➡️](./02-modal-deploy-llms-with-serverless-functions.md)
