<!-- Generated from Ready Tensor lesson 8iI9gOPK. Edit the converter, not this file. -->

# Distributed Training Fundamentals: How GPUs Communicate and Coordinate

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 4 - Distributed (Multi-GPU) Training](./README.md) · Lesson 4 of 9  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

---

![LLMED-Wk4-L3-dist-training-fundamentals.jpeg](./images/04-llmed-wk4-l3-dist-training-fundamentals.jpeg)

</br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - LLM Training](./03-llm-training-techniques-to-reduce-gpu-memory-requirements.md)

➡️ [Next - Multi-GPU Training](./05-multi-gpu-training-faster-llm-fine-tuning-with-data.md)

---

<br>

> [!NOTE]
>
> # A Clear Mental Model for Multi-GPU Training
>
> Distributed training sounds intimidating — but at its core, it’s just **GPUs talking to each other**.\
> How they talk, how fast they talk, and what they exchange determines **everything**: performance, scalability, and why distributed training techniques like DDP, FSDP, and ZeRO behave the way they do. We cover implementation of these techniques in the lessons that follow in this week.
>
> </br>
>
> You don’t need this lesson to _use_ multi-GPU training — tools like Accelerate and Axolotl take care of DDP, FSDP, and ZeRO for you — but understanding the communication layer makes the rest of Week 4 much easier to follow.\
> And later, when you encounter more advanced strategies like tensor or pipeline parallelism (used in systems like Megatron-LM), this foundation becomes essential.
>
> </br>
>
> If you’ve ever wondered _what’s actually happening between GPUs_, this is where the fog lifts.

---

> [!NOTE]
>
> **Optional Lesson: Systems Understanding**
>
> This lesson covers the communication layer underneath distributed training techniques such as DDP, FSDP, and ZeRO. If you just want to use those tools, you can skip it. But if you want to understand what's happening under the hood and why certain setups are faster than others, this foundation will make everything else click.

---

# Why Distributed Training Is Just Organized Communication

On a single GPU, training is simple: one device holds the model, runs batches, computes gradients, and updates weights. Everything happens locally.

Large models break that pattern.\
A 7B model already pushes the limits of GPU memory once you include activations, optimizer states, and gradients. And even if it fits, training is slow.

So we add more GPUs.\
But multiple GPUs only help if they stay in sync. If each one trains independently, you don’t get one better model — you get many different ones.

That’s why distributed training exists. At its core, it’s about GPUs sharing what they learn so they behave like one larger training machine.

The rest of this lesson explains how that communication works.

---

# The Hardware Layer: How GPUs Are Connected

Before we talk about what GPUs communicate, we need to understand how they're physically connected. The hardware determines how fast communication can happen—and whether certain distributed training strategies are even practical.

Let's look at the four main connection types you'll encounter.

![interconnect-types.jpeg](./images/04-interconnect-types.jpeg)

---

## PCIe: The Standard Connection

PCIe (Peripheral Component Interconnect Express) is the general-purpose interface that connects hardware components—SSDs, network cards, GPUs—to the CPU and motherboard. It's how most peripherals communicate with the system.

PCIe uses multiple independent serial links called "lanes" to scale bandwidth. A single lane provides the base throughput, and configurations like x4, x8, or x16 multiply that by running multiple lanes in parallel. Most GPUs use x16 (16 lanes).

Each PCIe generation roughly doubles throughput per lane:

- **PCIe Gen 3 x16:** \~16 GB/s
- **PCIe Gen 4 x16:** \~32 GB/s
- **PCIe Gen 5 x16:** \~64 GB/s

For most workloads, these speeds are excellent. But distributed training has different demands. GPUs need to exchange large tensors—gradients, activations, model parameters—constantly, every single training step.

Here's the main issue: with PCIe, GPUs can't talk directly to each other. Data has to route through the CPU:

**GPU → CPU → GPU**

This CPU hop adds latency and limits effective bandwidth between GPUs. When you're synchronizing millions of parameters across multiple GPUs every step, PCIe quickly becomes a bottleneck.

That's why NVIDIA built NVLink—a dedicated, high-speed interconnect designed specifically for GPU-to-GPU communication.

---

## NVLink: NVIDIA’s Fast Lane

NVLink is NVIDIA’s high-speed interconnect built specifically for **direct GPU-to-GPU communication**. Unlike PCIe, NVLink doesn’t route traffic through the CPU or chipset — GPUs talk to each other directly. That single design choice makes a dramatic difference for distributed training.

Modern NVLink generations (as found in A100 and H100 systems) offer roughly **600 GB/s of bidirectional bandwidth**, which is easily 10–20× faster than a PCIe Gen 5 x16 link. For operations like all-reduce or all-gather, this bandwidth boost is immediately noticeable.

But NVLink has a structural limitation: it’s **point-to-point**. Each GPU only has a limited number of NVLink connections, which means you can’t directly connect every GPU in a multi-GPU server to every other GPU. With 4–8 GPUs, the number of possible pairwise links grows quickly, and the wiring becomes impractical.

That’s the gap NVSwitch was designed to solve.

---

## NVSwitch: Connecting Many GPUs in One Place

NVSwitch takes the NVLink idea and turns it into a **fully connected fabric**. Instead of trying to link every GPU to every other GPU with dedicated NVLink cables, each GPU connects to the NVSwitch, and the switch routes traffic at full NVLink speeds.

You can think of it like this:

- **NVLink:** a few ultra-fast direct lanes between GPUs
- **NVSwitch:** an entire high-speed intersection that lets _every_ GPU reach _every other_ GPU at those same speeds

Systems like the NVIDIA DGX A100 and H100 use NVSwitch so that all eight GPUs in the node can communicate with each other as if they were directly linked. This gives you:

- full-bandwidth, all-to-all connectivity
- low-latency GPU-to-GPU transfers
- ideal conditions for communication-heavy strategies like FSDP and ZeRO

For single-node training, NVSwitch is about as good as it gets — fast, predictable, and engineered for the exact communication patterns LLM training depends on.

---

## InfiniBand: Connecting Multiple Servers

NVLink and NVSwitch give you ultra-fast communication inside a single machine. But once you scale beyond one node — for example, training on 32, 64, or hundreds of GPUs across multiple servers — you need a network that can move tensors **between** servers.

That’s where **InfiniBand** comes in.

InfiniBand is the high-performance interconnect used in data centers and HPC clusters. It provides predictable, low-latency communication and far higher throughput than standard Ethernet. Modern InfiniBand links typically offer **200–400 Gb/s** of bandwidth (around 25–50 GB/s), which is enough to support multi-node gradient synchronization and parameter sharding.

It’s not as fast as NVLink or NVSwitch, but it’s the best option once training spans multiple machines. Large-scale LLM training — GPT-3, LLaMA, PaLM, and others — depends on InfiniBand to coordinate gradients and model states across massive clusters.

In short:\
**NVLink/NVSwitch scale within a node; InfiniBand scales across nodes.**

---

# Why Topology Matters

Here's the practical question: if you need 64 GPUs to train your model, how should you organize them?

You might think: "Just get one machine with 64 GPUs." But that's not physically possible. Modern servers max out at **8 GPUs per node** (like NVIDIA DGX systems). Beyond that, you hit hard limits: power delivery, cooling, physical space, and the fact that NVSwitch is designed for up to 8 GPUs.

So you have choices. Here are three ways to get 64 GPUs:

**Option A: 8 nodes × 8 GPUs each**

- All 8 GPUs within each node communicate via NVLink/NVSwitch (fast)
- Communication between nodes uses InfiniBand (slower)
- This is the standard configuration

**Option B: 32 nodes × 2 GPUs each**

- Only 2 GPUs per node can use NVLink
- Most communication happens across InfiniBand
- Much slower for strategies like FSDP or tensor parallelism

**Option C: 64 nodes × 1 GPU each**

- No NVLink at all—everything goes through InfiniBand
- Terrible for any strategy requiring frequent GPU-to-GPU communication

The pattern is clear: **maximize GPUs per node first** (typically 8), then scale the number of nodes.

Why? Because intra-node communication (NVLink) is 10-20x faster than inter-node (InfiniBand). Strategies like FSDP and ZeRO rely on frequent all-gather and reduce-scatter operations. If most of your GPUs can only talk via slow inter-node links, training slows down dramatically.

This is why large-scale training clusters are built as "8 GPUs per node × N nodes." The NVIDIA DGX SuperPOD, for example, uses 8-GPU building blocks connected by InfiniBand. Meta's LLaMA training clusters follow the same pattern.

Understanding this topology—how your GPUs are connected—is the first step to making smart decisions about distributed training.

---

# Collective Communication Primitives: The Patterns GPUs Use to Talk

Now that we know how GPUs are physically connected, let's talk about how they actually communicate during training.

There are five fundamental communication patterns, called **collective operations**, that distributed training strategies use. Every distributed training framework (PyTorch DDP, DeepSpeed, FSDP, Megatron) is built on top of these primitives.

![communication-patterns.jpeg](./images/04-communication-patterns.jpeg)

Think of them as the vocabulary of GPU communication. Once you understand these patterns, you'll be able to look at any distributed training strategy and immediately recognize what it's doing under the hood.

---

## all-reduce: Everyone Contributes, Everyone Gets the Result

Imagine 8 GPUs each computing gradients for a model. Each GPU has its own set of gradients based on the batch of data it processed. But for training to work, every GPU needs the average of all those gradients.

That's what all-reduce does: it collects a value from every GPU (like gradients), combines them (usually by summing or averaging), and then gives the result back to every GPU.

**Example:**

- GPU 0 has gradient = 2
- GPU 1 has gradient = 4
- GPU 2 has gradient = 6
- GPU 3 has gradient = 8

After all-reduce (sum): every GPU now has 20.

**Where it's used:** Distributed Data Parallel training (DDP) uses all-reduce to synchronize gradients across all GPUs after every backward pass.

---

## all-gather: Collect Everything from Everyone

all-gather is simpler: it collects data from every GPU and gives the combined result to everyone—but without doing any computation on the data.

Think of it as gathering puzzle pieces. Each GPU has one piece, and after all-gather, every GPU has the complete puzzle.

**Example:**

- GPU 0 has tensor A
- GPU 1 has tensor B
- GPU 2 has tensor C
- GPU 3 has tensor D

After all-gather: every GPU now has \[A, B, C, D].

**Where it's used:** FSDP and ZeRO use all-gather to temporarily reconstruct sharded model parameters when needed for a forward or backward pass.

---

## reduce-scatter: Compute and Distribute the Results

reduce-scatter is like all-reduce, but instead of giving the full result to everyone, it splits the result and gives each GPU a different piece.

**Example:**

- GPU 0 has gradients \[2, 3]
- GPU 1 has gradients \[4, 5]

After reduce-scatter (sum):

- GPU 0 gets 6 (sum of first elements: 2+4)
- GPU 1 gets 8 (sum of second elements: 3+5)

**Where it's used:** FSDP and ZeRO use reduce-scatter to compute full gradients and then immediately shard them back across GPUs, so each GPU only stores a piece.

---

## broadcast: One GPU Tells Everyone Else

broadcast is straightforward: one GPU has data, and it sends that data to all other GPUs.

**Example:**

- GPU 0 has initialized weights for a model layer
- All other GPUs need those same weights

After broadcast: GPUs 1-7 now have copies of GPU 0's weights.

**Where it's used:** Initializing models, distributing configuration, or sending control signals during training.

---

## send/recv: Direct Point-to-Point Communication

Sometimes you don't need everyone involved—just two GPUs need to exchange data directly.

send and recv handle this: one GPU sends data, another receives it.

**Where it's used:** Pipeline parallelism uses send/recv extensively. When different model layers live on different GPUs, activations flow through the pipeline using point-to-point communication.

---

# NCCL: The Communication Engine Under the Hood

You might be wondering: who actually implements these collective operations? How do all-reduce or all-gather actually work at the hardware level?

The answer is NCCL (NVIDIA Collective Communications Library).

NCCL is the low-level library that handles multi-GPU communication for NVIDIA GPUs. Every major distributed training framework—PyTorch, TensorFlow, DeepSpeed, Megatron—uses NCCL under the hood.

Here's what NCCL does:

- It automatically detects your GPU topology (PCIe, NVLink, InfiniBand) and chooses the fastest communication paths.
- It implements optimized algorithms (like ring-based or tree-based patterns) to perform collective operations efficiently.
- It handles all the low-level details: memory transfers, synchronization, error handling.

You almost never call NCCL directly—frameworks like PyTorch wrap it in higher-level APIs. But when you see "DDP uses all-reduce," what's really happening is PyTorch is calling NCCL to execute that all-reduce operation across your GPUs.

Understanding that NCCL exists helps explain why distributed training works so well on NVIDIA hardware—and why some operations (like all-reduce on 8 GPUs connected via NVLink) are extremely fast while others (like all-reduce across 64 GPUs on different servers) are slower.

---

# Latency vs Bandwidth: The Two Numbers That Matter

When we talk about communication performance, two metrics dominate: latency and bandwidth.

**Latency** is the time it takes to start a communication operation—the "startup cost." Even if you're only sending a tiny amount of data, there's a fixed overhead to initiate the transfer.

**Bandwidth** is how much data you can transfer per second once the transfer is running. Think of it as throughput: once the pipeline is flowing, how many bytes can you push through?

Here's why this matters: small, frequent communication operations are latency-bound, while large, infrequent operations are bandwidth-bound.

**Example:**

If you're using DDP to train a small model, you might be synchronizing just a few megabytes of gradients after every step. The time spent is mostly latency—the overhead of starting 100 small all-reduce operations, not the time to actually transfer the data.

But if you're using FSDP to train a 70B parameter model, you might be transferring gigabytes of sharded parameters. Now bandwidth matters more—you need fast interconnects like NVLink or InfiniBand to move that much data quickly.

Different distributed training strategies have different communication patterns, and understanding latency vs bandwidth helps you predict which strategies will perform well on your hardware.

---

# Intra-Node vs Inter-Node Communication: Why Location Matters

The last piece of the puzzle is understanding where your GPUs are located relative to each other.

**Intra-node communication** happens between GPUs in the same physical server. These GPUs are typically connected via NVLink or NVSwitch, which means communication is extremely fast—high bandwidth, low latency.

**Inter-node communication** happens between GPUs on different servers. These servers are connected via InfiniBand (or sometimes Ethernet), which is much slower than NVLink.

This distinction matters because distributed training strategies that require heavy communication between all GPUs work great on a single 8-GPU node but struggle when scaled to multiple nodes.

**Example:**

Tensor parallelism splits individual model layers across GPUs. Every forward and backward pass requires all those GPUs to exchange activations and gradients. If those GPUs are in the same server (intra-node), this works beautifully. But if they're on different servers (inter-node), communication overhead kills performance.

That's why tensor parallelism is almost always used within a single node, while pipeline parallelism is used across nodes.

---

# Your Next Step

You now have a clear mental model of how GPUs communicate during distributed training—the hardware connections, the software primitives, and the performance trade-offs that matter.

This foundation makes everything else in Week 4 much easier to understand. When we dive into DDP, FSDP, and ZeRO in the next lessons, you'll recognize the communication patterns immediately. You'll understand why certain strategies work better on single-node setups while others scale to hundreds of GPUs. And when something goes wrong—when training is slower than expected or communication becomes a bottleneck—you'll have the vocabulary to diagnose the problem.

In the next lesson, we'll put this knowledge to work with your first practical distributed training setup: **Distributed Data Parallel (DDP) with Accelerate**. You'll see how all-reduce is used to synchronize gradients across multiple GPUs, and you'll run your first multi-GPU training job.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - LLM Training](./03-llm-training-techniques-to-reduce-gpu-memory-requirements.md)

➡️ [Next - Multi-GPU Training](./05-multi-gpu-training-faster-llm-fine-tuning-with-data.md)

---

<br>

## Resources

- [Week 1 Repository](https://github.com/readytensor/rt-llm-eng-cert-week1)

---

[⬅️ Previous: LLM Training: Techniques to Reduce GPU Memory Requirements](./03-llm-training-techniques-to-reduce-gpu-memory-requirements.md) · [📚 Contents](../README.md) · [Next: Multi-GPU Training: Faster LLM Fine-Tuning with Data Parallelism ➡️](./05-multi-gpu-training-faster-llm-fine-tuning-with-data.md)
