<!-- Generated from Ready Tensor lesson l9A2wsRv. Edit the converter, not this file. -->

# Unit 8 Overview:  LLM Inference Tools & Frameworks

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 8 - LLM Inference Tools & Frameworks](./README.md) · Lesson 1 of 5  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-U8L1 nan.jpg](./images/01-llmed-u8l1-nan.jpg)

---

🏠 [Home - All Lessons](../README.md)

⬅️ Previous - Continuous Batching and Speculative Decoding

➡️ [Next - Establishing the Baseline with Hugging Face Pipeline](./02-establishing-the-baseline-with-hugging-face.md)

---

> [!NOTE]
>
> **Inference Frameworks in Practice**
>
> So far, you’ve built a **solid mental model of LLM inference**.\
> You understand prefill vs decode, why KV cache dominates memory, how attention and scheduling optimizations affect performance, and why quantization changes the cost profile of serving models.
>
> At this point, it’s natural to think:
>
> > _“I understand inference now — I just need to deploy a model.”_
>
> That instinct is reasonable. But this is where many real-world deployments start to fail.
>
> Knowing **how inference works** is not the same as knowing **which inference system to use** — or how it behaves under real load.

---

# What You’ll Cover in Unit 8

In this unit, you’ll move from concepts to concrete systems by deploying and benchmarking real inference frameworks used in production:

- **Establishing a baseline**\
  Hugging Face Pipeline + FastAPI, measuring TTFT, ITL, throughput, and memory usage.

- **High-throughput GPU serving with vLLM**\
  Continuous batching, Paged Attention, and concurrency-focused benchmarking.

- **Text Generation Inference (TGI)**\
  Hugging Face’s production inference server and how it compares to vLLM.

- **Structured and agentic inference with SGLang**\
  Prefix reuse, constrained decoding, and when SGLang outperforms general-purpose servers.

- **Quantization in practice**\
  GPU quantization with GPTQ and AWQ, and CPU/local inference with GGUF and llama.cpp.

- **End-to-end evaluation**\
  Comparing all frameworks and configurations using a consistent evaluation environment.

Rather than guessing, you’ll answer questions like:

- Which framework performs best under concurrency?
- Where do latency gains actually come from?
- How much memory do different quantization strategies really save?
- When is CPU inference “good enough”?

---

This unit is deliberately **hands-on and comparison-driven**.

You’ll deploy multiple inference stacks, put them under load, and document how they behave.\
By the end, you’ll be able to justify inference decisions with **numbers, not intuition**.

This is where inference theory turns into deployment judgment.

---

# What's Next

In the next lesson, you’ll start at the foundation of this unit:

- building a simple Hugging Face inference server
- measuring real latency, throughput, and memory usage
- creating the baseline every optimization will be judged against

Before you optimize, you measure.

This is where production inference really begins.

---

🏠 [Home - All Lessons](../README.md)

⬅️ Previous - Continuous Batching and Speculative Decoding

➡️ [Next - Establishing the Baseline with Hugging Face Pipeline](./02-establishing-the-baseline-with-hugging-face.md)

---

## Resources

- [Unit 8 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week8)

---

[⬅️ Previous: Speculative Decoding: Make Your LLM Inference 2x-3x Faster](../08-unit-7-llm-inference-fundamentals-and-optimization/10-speculative-decoding-make-your-llm-inference-2x-3x-faster.md) · [📚 Contents](../README.md) · [Next: Establishing the Baseline with Hugging Face ➡️](./02-establishing-the-baseline-with-hugging-face.md)
