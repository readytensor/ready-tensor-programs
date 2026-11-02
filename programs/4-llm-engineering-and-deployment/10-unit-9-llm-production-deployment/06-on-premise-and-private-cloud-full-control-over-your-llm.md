<!-- Generated from Ready Tensor lesson hGoKyAHY. Edit the converter, not this file. -->

# On-Premise & Private Cloud: Full Control Over Your LLM Stack

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 9 - LLM Production Deployment](./README.md) · Lesson 6 of 6  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![onpremise-hero.png](./images/06-onpremise-hero.png)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Amazon Bedrock](./05-amazon-bedrock-the-easiest-path-from-hugging-face-to.md)

---

> [!NOTE]
>
> **Lesson 5: On-Premise & Private Cloud — Full Control Over Your LLM Stack**
>
> Welcome to the final lesson of this unit. So far, we've explored the cloud: Modal's serverless simplicity, Runpod's flexibility, SageMaker's enterprise power, and Bedrock's fully managed ease.<br><br>
>
> But today, we’re going off-grid. We’re talking about the times when you can't or won't use someone else's cloud. We’re talking about on-premise and private cloud deployment.<br><br>
>
> This is a high-level introduction to the fundamentals of self-hosted LLM deployment — why you’d do it, what hardware you’d need, and how the software stack comes together.

---

# Why Leave the Cloud?

Cloud platforms are the fastest way to start, but they aren't always the finish line. As you move from prototype to production, several factors might push you toward owning your infrastructure.

<h2>The Big Three: Compliance, Control, and Cost</h2>

**1. Data Sovereignty and Compliance**\
In industries like healthcare, finance, and government, data is often restricted by law. Regulations like HIPAA (healthcare) or PCI-DSS (finance) have strict requirements. Some organizations interpret these as requiring physical control over the servers. If your data can't leave your building or your private network, the cloud is off the table.

**2. Predictable High Volume**\
Cloud billing is great for bursty traffic — you pay for what you use. But if you have 24/7 high-volume traffic, renting GPUs becomes incredibly expensive. Owning hardware has a high upfront cost (CapEx), but the ongoing cost (OpEx) is significantly lower. At scale, on-premise can be 50-70% cheaper than cloud.

**3. Latency and Performance**\
If your application is running on a factory floor or in a high-frequency trading environment, every millisecond counts. Moving inference physically closer to the application eliminates the round-trip time to a cloud data center.

---

# The Physical Foundation: Hardware

Before we talk about code, we have to talk about the "metal." On-premise deployment starts with choosing the right components.

<h2>GPU Servers</h2>

LLMs live and die by VRAM. Here’s a quick look at the common choices for self-hosted servers:

| GPU              | VRAM  | FP16 Models  | Quantized (4-bit) |
| ---------------- | ----- | ------------ | ----------------- |
| NVIDIA A10       | 24GB  | Up to 7B     | Up to 30B         |
| NVIDIA L40S      | 48GB  | Up to 20B    | Up to 70B         |
| NVIDIA A100 40GB | 40GB  | Up to 13-20B | Up to 70B         |
| NVIDIA A100 80GB | 80GB  | Up to 30-40B | 70B+ comfortably  |
| NVIDIA H100      | 80GB  | Up to 30-40B | 70B+ comfortably  |
| 2x A100 80GB     | 160GB | Up to 70B    | 100B+             |

<h2>Networking and Storage</h2>

You can't just plug a server in and call it a day. You need:

- **Fast Storage**: NVMe SSDs are non-negotiable. Loading a 140GB model from a slow disk will make every restart feel like an eternity.
- **High-Bandwidth Interconnects**: If you're running multi-GPU setups, you need NVLink so GPUs can talk to each other without bottlenecks.

---

# The Orchestration Layer: Docker and Kubernetes

Once the hardware is ready, we need a way to run our software reliably. We don't install vLLM directly on the server; we use orchestration.

> [!NOTE]
>
> **What is Docker?**
>
> Docker packages everything — your code, vLLM, CUDA libraries, Python — into a single **container**. This ensures that the environment on your local machine is identical to the one on your \$30,000 server. You build it once, and it runs everywhere.

> [!NOTE]
>
> **What is Kubernetes?**
>
> While Docker runs a container, Kubernetes manages a **cluster** of servers. It's the "brain" that decides which server has room for a new inference container, restarts them if they crash, and scales them up when traffic hits.

For a single server, Docker alone is often enough:

```bash
docker run --gpus all -d --restart=always \
    -p 8000:8000 \
    vllm/vllm-openai:latest \
    --model meta-llama/Llama-3.2-1B-Instruct
```

But as you grow, Kubernetes becomes the standard for managing your fleet.

---

# Connecting the Dots: Reverse Proxies

Now, imagine you have three servers running vLLM. How do your users reach them? They shouldn't have to pick a server. This is where the **Reverse Proxy** comes in.

A reverse proxy sits between your users and your backend servers. It’s a specialized piece of software (like **NGINX** or **Traefik**) that handles the "front desk" duties.

![Reverse Proxy](./images/06-reverse-proxy.svg)

**Why is this essential?**

- **Load Balancing**: It distributes requests evenly across your healthy servers.
- **Health Checks**: If one server crashes, the proxy stops sending traffic there automatically.
- **Single Entry Point**: Your users hit one URL, regardless of how many servers you have behind the scenes.

---

# The Engine Room: Inference Servers

The "heart" of your deployment is the inference engine. You have three main contenders for on-premise serving:

<h2>1. vLLM</h2>

The go-to choice. It’s easy to set up, has the widest community support, and provides an OpenAI-compatible API. If you aren't sure what to use, start here.

<h2>2. SGLang</h2>

The high-performance challenger. If your application involves long conversations or shared prompts (like a system prompt used by every user), SGLang’s prefix caching can make it significantly faster than vLLM.

<h2>3. TensorRT-LLM</h2>

The specialist. This is NVIDIA's own engine. It requires more work to set up (you have to compile your models), but it squeezes every drop of performance out of NVIDIA hardware. It's for when you've reached the limits of vLLM and need maximum throughput.

---

# Deployment Patterns

How do you put this all together? Most on-premise journeys follow one of two patterns.

<h2>Pattern 1: The Single Server</h2>

The simplest setup: One GPU server running one inference container.

![Single Server Deployment](./images/06-single-server.svg)

This is perfect for development, testing, or internal tools with low traffic. It’s easy to manage but has no redundancy — if the server goes down, the service goes down.

<h2>Pattern 2: Multi-Server with Load Balancing</h2>

For production, you need more. You put multiple servers behind a reverse proxy.

![Multi-Server Deployment](./images/06-multi-server.svg)

This pattern provides **redundancy** and **horizontal scaling**. You can implement this using Docker Compose for simplicity, or Kubernetes for power.

---

# Protecting Your Stack: Security and VPC

On-premise doesn't mean "automatically secure." In fact, you're now responsible for everything the cloud provider used to handle.

<h2>VPC: Private Networks in the Cloud</h2>

Even if you use the cloud (like AWS), you can create a Virtual Private Cloud (VPC) to mimic the security of an on-premise setup. It’s a logically isolated network where your inference servers sit in a "private subnet" with no public IP addresses.

![VPC Architecture](./images/06-vpc.svg)

The only way into your network is through a Load Balancer or API Gateway. This prevents attackers from reaching your LLM servers directly.

---

# Keeping it Alive: Monitoring

In the cloud, you get dashboards for free. On-premise, if a GPU overheats at 3 AM, you need to be the one who knows about it.

<h2>What to Watch</h2>

- **GPU Metrics**: Utilization, Memory (OOM prevention), and Temperature.
- **Inference Metrics**: Latency (how long users wait) and Throughput (tokens per second).

Most teams use **Prometheus** to collect these numbers and **Grafana** to visualize them in beautiful dashboards. vLLM even exposes these metrics automatically!

---

# The Reality Check: Cost Analysis

Is on-premise actually cheaper? Let's look at the "Buy vs. Rent" math for a single A100 server.

- **Cloud (Rent)**: \~\$3,000 / month
- **On-Premise (Buy)**: \~$30,000 (Hardware) + ~$500 / month (Power/Cooling)

**The Break-Even**: You reach the "break-even" point in about **12 months**.

However, remember the hidden costs:

- **Staff Time**: You need people to manage the servers.
- **Hardware Lifecycle**: Your hardware ages. In the cloud, you can upgrade to the next generation with one click. On-premise, you have to buy a new server.
- **Redundancy**: To be truly reliable, you need at least two of everything.

---

# Key Takeaways

**On-premise is about control.** It’s for when data sovereignty, existing infrastructure, or massive scale makes cloud rental illogical.

**The stack is the same.** Whether you're on Modal or on your own server, you're still using vLLM, Docker, and standard networking. The principles don't change — only the management does.

**Redundancy is your job.** No cloud provider is watching your uptime. You need high-availability at every layer, from your proxy to your power supply.

**Security is on you.** You own the firewall, the certificates, and the access controls.

---

# What's Next

Congratulations! You've now seen the full spectrum of LLM deployment:

- **Modal** & **Runpod** for serverless agility.
- **SageMaker** & **Bedrock** for enterprise-grade cloud.
- **On-Premise** for ultimate control and ownership.

But deploying is only half the battle. In the next unit, we'll cover **monitoring and reliability** — how to keep your LLM systems running smoothly, detect issues before users do, and build resilience into your deployments.

See you in the next unit!

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Amazon Bedrock](./05-amazon-bedrock-the-easiest-path-from-hugging-face-to.md)

## Resources

- [Unit 9 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week9)

---

[⬅️ Previous: Amazon Bedrock: The Easiest Path from Hugging Face to Production](./05-amazon-bedrock-the-easiest-path-from-hugging-face-to.md) · [📚 Contents](../README.md) · [Next: Unit 10 Overview: Reliability, Monitoring & LLMOps ➡️](../11-unit-10-reliability-monitoring-and-llm-ops/01-unit-10-overview-reliability-monitoring-and-llmops.md)
