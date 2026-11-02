<!-- Generated from Ready Tensor lesson R2lQ6sop. Edit the converter, not this file. -->

# Post-Training Quantization

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 7 - LLM Inference Fundamentals & Optimization](./README.md) · Lesson 7 of 10  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-U7L6 post-training.jpg](./images/07-llmed-u7l6-post-training.jpg)

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Paged Attention for LLM Inference](./06-paged-attention-for-llm-inference-efficient-kv-cache-memory.md)

➡️ **Next** - Continuous Batching and Speculative Decoding

---

> [!NOTE]
>
> **Lesson 5: Quantization for Inference**
>
> You've seen quantization in the context of training — how scale factors and zero points map floats to integers, and how techniques like blockwise quantization and NF4 minimize quality loss. (If you need a refresher on those fundamentals, see the [Quantization lesson](../03-unit-2-supervised-fine-tuning-building-blocks/08-quantization-and-double-quantization-how-to-compress-llms.md).)<br><br>
>
> This lesson focuses on quantization for inference: why it speeds things up, which formats to use for deployment, and the practical tradeoffs you'll face when serving quantized models.

---

# Why Quantization Speeds Up Inference

You might remember that quantization saves memory. But for inference, there's a more important benefit: **speed**.

Here's why. Yes, the model weights are loaded into GPU memory once when you start the server. But GPU memory (HBM) is separate from where computation actually happens. Each decode step needs to **read** the weights from GPU memory into the compute units to do the matrix multiplications. The weights don't stay in the fast on-chip memory — there isn't enough space. So every forward pass streams the entire model through the compute units.

Even on an A100 with 2 TB/s memory bandwidth, reading a 70B model (140GB in FP16) takes:

`140 GB / 2000 GB/s = 70ms per token`

That's your minimum latency — just from moving data, before any math happens.

With 4-bit quantization, the same model is 35GB:

`35 GB / 2000 GB/s = 17.5ms per token`

4x smaller weights = 4x faster reading. Quantization doesn't just let you fit bigger models — it makes them run faster.

![Why Quantization Speeds Up Inference](./images/07-quantization-bandwidth.svg)

<h2>Memory Savings</h2>

Beyond speed, quantization lets you fit bigger models on smaller hardware:

| Model | FP16 Size | INT8 Size | INT4 Size |
| ----- | --------- | --------- | --------- |
| 7B    | 14 GB     | 7 GB      | 3.5 GB    |
| 13B   | 26 GB     | 13 GB     | 6.5 GB    |
| 70B   | 140 GB    | 70 GB     | 35 GB     |

With INT4, you can run a 70B model on a single 48GB GPU, or a 7B model on a laptop with 4GB VRAM. The memory savings also mean more room for KV cache — which means larger batch sizes and higher throughput.

---

# Quality Impact

Quantization loses information. The question is: how much does it matter?

## Measuring Quality Loss

Common metrics:

- **Perplexity**: How "surprised" the model is by test data. Lower is better.
- **Task accuracy**: Performance on benchmarks (MMLU, HumanEval, etc.)
- **Output quality**: Human evaluation of generations

## Typical Degradation

| Precision   | Perplexity Increase | Task Accuracy Drop |
| ----------- | ------------------- | ------------------ |
| FP16 → INT8 | < 0.1               | < 1%               |
| FP16 → INT4 | 0.1 - 0.5           | 1-3%               |
| FP16 → INT3 | 0.5 - 2.0           | 3-10%              |

For most applications, INT8 is essentially lossless. INT4 is noticeable but acceptable for many use cases.

## When Quality Matters

**INT8 is safe for**: Almost everything. Code generation, chat, summarization.

**INT4 is good for**: General chat, creative writing, simple tasks.

**INT4 may struggle with**: Math, complex reasoning, code with edge cases.

**Use higher precision for**: Benchmarking, evaluation, tasks where accuracy is critical.

---

# Quantization Formats for Deployment

So you've decided to quantize. Now you need to pick a format. This is where things get a bit fragmented — there are several competing approaches, each optimized for different scenarios.

The good news: you really only need to know about four formats, and the choice usually comes down to one question: **GPU or CPU?**

## GGUF: The CPU Champion

If you want to run models on a CPU — or on a laptop without a dedicated GPU — GGUF is your answer. It's the file format used by llama.cpp, and it's become the standard for local, consumer-hardware inference.

GGUF supports a range of quantization levels, from 8-bit down to 2-bit, with various quality/size tradeoffs. We'll cover the specific variants (Q4_K_M, Q5_K_S, etc.) and how to use them in a later lesson when we work with llama.cpp directly.

For now, just know: GGUF = CPU inference, wide hardware support, runs anywhere.

## GPTQ and AWQ: GPU Serving

For GPU deployment — especially with serving frameworks like vLLM or TGI — you'll use either GPTQ or AWQ. Both are 4-bit quantization methods designed for fast GPU inference.

**GPTQ** was the first widely-adopted method. It uses calibration data to find optimal quantization parameters — essentially, it runs sample inputs through the model and adjusts the quantization to minimize error on those samples. The result is excellent quality for 4-bit, but creating a GPTQ model requires that calibration step.

**AWQ** (Activation-Aware Weight Quantization) takes a different approach. Instead of calibrating everything equally, it identifies which weights matter most for the model's outputs and protects those from quantization error. In practice, AWQ often matches or beats GPTQ quality while being faster to create.

Both work great with vLLM and TGI. If you're downloading a pre-quantized model from Hugging Face, you'll often see both GPTQ and AWQ versions available. Either is a solid choice.

## bitsandbytes: Quick Experimentation

bitsandbytes is the easiest way to try quantization — just add `load_in_8bit=True` or `load_in_4bit=True` when loading a Hugging Face model. It's great for experimentation and for fine-tuning workflows like QLoRA.

However, bitsandbytes is slower than GPTQ/AWQ for inference. If you're building a production serving system, you'll want to use GPTQ or AWQ instead. Think of bitsandbytes as the "quick and dirty" option for development and prototyping.

---

# Choosing a Format

The decision is simpler than it looks:

| Scenario                         | Use This     |
| -------------------------------- | ------------ |
| Running on CPU or laptop         | GGUF         |
| Serving on GPU with vLLM/TGI     | GPTQ or AWQ  |
| Quick experiments or fine-tuning | bitsandbytes |

If you're on GPU and unsure between GPTQ and AWQ, just pick whichever has a pre-quantized version of your model on Hugging Face. They're both good.

---

# KV Cache Quantization

Here's something that often gets overlooked: you can quantize the KV cache too, not just the model weights.

Remember from Lesson 3 that the KV cache often becomes the memory bottleneck when serving multiple requests. Each request needs its own cache, and these caches grow with context length. On an 8B model, the KV cache uses about 0.5 MB per token in FP16.

Switch to FP8, and that drops to 0.25 MB per token. Same model, same context length, but now you can fit twice as many concurrent requests. That's a significant throughput boost.

![KV Cache Quantization doubles batch capacity](./images/07-kv-cache-quantization.svg)

| KV Cache Precision | Memory per token (8B model) |
| ------------------ | --------------------------- |
| FP16               | 0.5 MB                      |
| FP8                | 0.25 MB                     |
| INT4               | 0.125 MB                    |

The quality impact is smaller than you might expect. FP8 KV cache is usually imperceptible — the cached values don't need as much precision as the model weights themselves. INT4 KV cache can hurt quality and should be used with caution, but FP8 is generally safe.

Most modern serving frameworks support KV cache quantization. vLLM and SGLang both support FP8 KV cache — it's often just a configuration flag. If you're memory-constrained and need higher batch sizes, this is one of the easiest wins available.

---

# Mixing Precision Levels

You don't have to quantize everything the same way. In fact, a common production setup uses different precision for different components.

A typical combination: INT4 weights (aggressive, maximizes memory savings) with FP8 KV cache (conservative, preserves quality). You get most of the memory benefits from the weight quantization while keeping the KV cache accurate enough that output quality stays high.

Advanced quantization methods like AWQ go even further. They analyze which weights matter most for the model's outputs and protect those from aggressive quantization while compressing less important weights more heavily. This happens automatically — you don't need to configure it.

---

# When Quantization Helps (and When It Doesn't)

You might wonder: does quantization always speed things up?

Mostly yes, but not always. The speedup comes from reduced memory traffic — smaller weights transfer faster from GPU memory to compute units. During decode, this is almost always the bottleneck, so quantization helps a lot.

During prefill, the story is different. Prefill is more compute-heavy, and you're doing large matrix multiplications. If your prefill is very long and your decode is short, you might be compute-bound rather than memory-bound, and quantization helps less.

There's also overhead to consider. INT4 weights need to be dequantized (converted back to FP16) before the actual math happens. And storing the scale factors adds metadata. With per-group quantization, your "4-bit" weights are really more like 4.5 bits effective. Still much better than 16 bits, but not quite 4x compression.

When should you skip quantization? If you're running evaluation benchmarks and need the true model quality. If you're debugging and want to eliminate variables. Or if you're already compute-bound and not memory-constrained. But for most inference serving, quantization is a win.

---

# Key Takeaways

The main insight from this lesson: quantization isn't just about fitting models in memory — it's about speed. Smaller weights transfer faster from GPU memory, which directly speeds up decode. A 4-bit model doesn't just take 4x less space; it runs faster too.

For quality, INT8 is essentially free — you lose almost nothing. INT4 has a noticeable impact, but it's acceptable for most use cases. The only time to really worry is if you're doing math-heavy tasks or need the absolute best quality.

For format choice, keep it simple: GGUF for CPU, GPTQ/AWQ for GPU serving. And don't forget about KV cache quantization — FP8 KV cache can double your batch capacity with minimal quality loss.

Finally, always test on your actual use case. Benchmark numbers won't tell you how quantization affects your specific application.

---

# What's Next

You now know how to choose quantization formats for inference deployment — GGUF for CPU, GPTQ/AWQ for GPU — and when to apply KV cache quantization for better throughput.

In Lesson 6, we'll cover scheduling optimizations: continuous batching and speculative decoding. These techniques maximize GPU utilization by intelligently managing how requests are processed together.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - Paged Attention for LLM Inference](./06-paged-attention-for-llm-inference-efficient-kv-cache-memory.md)

➡️ **Next** - Continuous Batching and Speculative Decoding

---

## Resources

- [Week 7 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week7)

---

[⬅️ Previous: Paged Attention for LLM Inference: Efficient KV Cache Memory Management](./06-paged-attention-for-llm-inference-efficient-kv-cache-memory.md) · [📚 Contents](../README.md) · [Next: Static Batching: Why Your GPU Is Sitting Idle During LLM Inference ➡️](./08-static-batching-why-your-gpu-is-sitting-idle-during-llm.md)
