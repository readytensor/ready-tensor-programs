<!-- Generated from Ready Tensor lesson 8loICL8Q. Edit the converter, not this file. -->

# Data Types in Deep Learning: FP32, FP16, BF16, INT8, INT4 Explained

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 2 - Supervised Fine-Tuning Building Blocks](./README.md) · Lesson 7 of 10  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-wk2-l4-data-types-in-deep-learning-v2.webp](./images/07-llmed-wk2-l4-data-types-in-deep-learning-v2.webp)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Instruction Fine-Tuning in LLMs](./06-instruction-fine-tuning-in-llms-assistant-only-masking.md)

➡️ [Next - Quantization and Double Quantization](./08-quantization-and-double-quantization-how-to-compress-llms.md)

---

<br>
<br>

> [!NOTE]
>
> **The Importance of Data Types in Deep Learning**
>
> Every number inside a large language model — every weight, activation, and gradient — has a data type.
>
> </br>
>
> It might sound like a small detail, but the choice of data type determines how fast your model trains, how much memory it consumes, and even how stable it is.
>
> </br>
>
> In this lesson, you’ll unpack what formats like FP32, FP16, BF16, INT8, and INT4 really mean, how they trade off precision for performance, and why modern LLMs rarely stick to just one.
>
> </br>
>
> By the end, you’ll know exactly which data type to use for training, fine-tuning, or inference — and how precision decisions can make or break large-scale model performance.

---

# Why Data Types Matter

Every model you train — whether it’s a 1B parameter LLaMA variant or a 70B behemoth — is just a huge collection of numbers.\
Each of those numbers has a format: 32 bits, 16 bits, or even 4 bits.

This simple choice affects everything:\
how much GPU memory you need, how fast the model runs, and how precisely it can represent gradients and weights.

Let’s unpack what those formats mean in practice.

---

# Floating-Point Data Types Explained

Let's start with the data types you'll encounter during **training and fine-tuning**: floating-point types.

Every floating-point number is built from three parts:

1. **Sign bit** — Is the number positive or negative?
2. **Exponent** — How large or small is the number? (Controls the range)
3. **Mantissa** (or significand) — What are the actual digits? (Controls the precision)

Think of it like scientific notation. The number `3.14 × 10²` has:

- A sign (positive)
- An exponent (`10²` = 100)
- A mantissa (`3.14`)

The same structure applies to how computers store decimals, except everything is in binary.

The key insight: Every floating-point format makes a trade-off between **range** (how big or small the numbers can be) and **precision** (how accurately you can represent them).

Let's see how FP32, FP16, and BF16 make different trade-offs.\
![Data Type Comparison Chart.png](./images/07-data-type-comparison-chart.png)

---

<h2>Video Walkthrough: Understanding FP32, FP16, and BF16 in PyTorch</h2>

In this video, you’ll learn how floating-point data types affect model precision and memory — and see live calculations comparing FP32, FP16, and BF16 tensors in PyTorch.

[![Watch on YouTube: Video Walkthrough: Understanding FP32, FP16, and BF16 in PyTorch](https://img.youtube.com/vi/oOYUS56pcwA/hqdefault.jpg)](https://www.youtube.com/watch?v=oOYUS56pcwA)

---

## FP32 (Float32) — The Full-Precision Baseline

FP32 is the traditional standard for deep learning. It uses **32 bits** to store each number:

- **1 bit** for the sign
- **8 bits** for the exponent
- **23 bits** for the mantissa

This gives you:

- **Range:** ±3.4 × 10³⁸ (extremely wide)
- **Precision:** About 7–8 decimal digits

FP32 is as stable as it gets. Gradients don't overflow or underflow easily. Rounding errors stay minimal. For small models or research experiments where you need maximum accuracy, FP32 is still the go-to choice.

But there's a catch: **it's expensive.**

Recall there are 8 bits in a byte, so an FP32 value occupies 4 bytes in memory.

A 7-billion-parameter model stored in FP32 takes **28 GB** of memory just for the weights. Add in gradients, optimizer states, and activations during training, and you're easily hitting 50+ GB. That doesn't fit on most GPUs.

So while FP32 is the safest option, modern workflows rarely use it exclusively.

---

## FP16 (Float16) – Half Precision

FP16 cuts the bit count in half: **16 bits total.**

- **1 bit** for the sign
- **5 bits** for the exponent
- **10 bits** for the mantissa

This gives you:

- **Range:** ±65,504 (much smaller than FP32!)
- **Precision:** About 3–4 decimal digits

The immediate benefit? **Half the memory.** A 7B model in FP16 takes just **14 GB** instead of 28 GB.

Modern GPUs also have specialized hardware (like NVIDIA's Tensor Cores) optimized for FP16 arithmetic, making it **faster** than FP32 for matrix operations.

But FP16 comes with a problem: **its range is much narrower.**

During training, gradients can easily exceed 65,504 or drop below the smallest representable number, causing **overflow** or **underflow**. When that happens, training becomes unstable or even breaks entirely.

To work around this, engineers use a technique called **loss scaling**: multiply gradients by a large constant before backpropagation, then scale them back down afterward. It works, but it's an extra layer of complexity.

FP16 is great for **inference** (where stability isn't as critical) and for **mixed precision training** (more on that later). But for pure training workflows, there's a better option.

---

## BF16 (BFloat16) – The Modern Standard

BF16 was designed by Google specifically for deep learning. Like FP16, it uses **16 bits**, but it allocates them differently:

- **1 bit** for the sign
- **8 bits** for the exponent (same as FP32!)
- **7 bits** for the mantissa

This gives you:

- **Range:** ±3.4 × 10³⁸ (same as FP32)
- **Precision:** About 2–3 decimal digits

Here's the key insight: **BF16 sacrifices precision to keep FP32's range.**

By giving the exponent the same 8 bits as FP32, BF16 can represent the same enormous range of values. This means gradients rarely overflow or underflow, even during training — **no loss scaling needed.**

Yes, BF16 is less precise than FP16. But in practice, neural networks don't need that extra precision. They're robust to small rounding errors. What they _do_ need is stability — and BF16 delivers that.

BF16 is now the **default training format** for modern LLMs. It's supported on:

- Google's TPUs (where it was invented)
- NVIDIA GPUs (A100, H100)
- AMD's MI250 accelerators

If you're training or fine-tuning a large model today, you're almost certainly using BF16.

---

> [!NOTE]
>
> **A Note on FP8**
>
> <h2> FP8 - An Emerging Standard </h2>
>
> There's a newer format called **FP8** (8-bit floating point) that's starting to appear on cutting-edge hardware like NVIDIA's H100 GPUs. It sits between FP16 and INT8, offering a floating-point representation with even less memory. It's promising, but not yet widely adopted in standard workflows.

---

# Integer Data Types for Inference

Now let’s look at how integer formats are used for efficient inference.

When your model is already trained, you don’t always need full floating-point precision to run it. Integer representations can store weights compactly and perform operations faster, with only minor accuracy trade-offs.

---

## INT8 – Efficient and Reliable

INT8 stores each number as an **8-bit integer** — no exponent, no mantissa, just a whole number.

A signed INT8 value can represent numbers from **–128 to +127**, and an unsigned one from **0 to 255**.

That means there’s **no way to represent decimals** like `0.00341` or `–12.8457` directly — only whole integers.

So how do we use integers to store floating-point model weights?

The answer is **quantization**: a scaling process that maps continuous float values into this limited integer range and rescales them back during inference.

We’ll explore exactly how that works in the next section.

---

## INT4 – Extreme Compression

INT4 takes this even further. It uses just **4 bits** per number:

A 4-bit signed integer can represent values from **-8 to +7.**\
A 4-bit unsigned integer can represent values from **0 to 15.**

That's an _incredibly_ narrow range. But with careful quantization, you can still get usable results.

INT4 is particularly popular in techniques like **QLoRA** (Quantized Low-Rank Adaptation), which enables fine-tuning large models on consumer GPUs by compressing the base model down to 4 bits while keeping the trainable adapters in higher precision.

---

## NF4 (NormalFloat-4) – Neural Network-Optimized 4-bit

Standard INT4 uniformly spreads its 16 discrete values across the range (e.g., -8 to +7).

But neural network weights aren't uniformly distributed—they cluster around zero\
in a roughly normal (Gaussian) distribution.

**NF4** is a specialized 4-bit format that places most of its representable values near zero\
(where most neural network weights lie) and fewer in the extremes. This preserves model\
quality far better than uniform 4-bit quantization.

> [!IMPORTANT]
>
> **INT type, not Float**
>
> Despite the name "NormalFloat," NF4 is not a floating-point format—it's a 4-bit integer quantization scheme optimized for normally-distributed floating-point values.

**Key characteristics:**

- Uses the same 4 bits as INT4
- Values are non-uniformly spaced (more resolution near zero)
- Specifically designed for quantizing pre-trained model weights

NF4 is the format used in **QLoRA** for storing the base model weights.\
You’ll see NF4 in action in the next lesson, where we’ll explore how quantization and double quantization use it to compress large models efficiently.

---

# Comparison Table - Data Types Summarized

| Format   | Structure                    | Range       | Precision    | Use Case                 |
| -------- | ---------------------------- | ----------- | ------------ | ------------------------ |
| **FP32** | 1 sign + 8 exp + 23 mantissa | ±10^38      | \~7 digits   | Full training (legacy)   |
| **BF16** | 1 sign + 8 exp + 7 mantissa  | ±10^38      | \~2-3 digits | Modern training          |
| **FP16** | 1 sign + 5 exp + 10 mantissa | ±65,504     | \~3-4 digits | Inference, some training |
| **INT8** | Just 8-bit integer           | -128 to 127 | ±scale       | Inference, QLoRA base    |
| **INT4** | Just 4-bit integer           | -8 to 7     | ±scale       | Inference, QLoRA base    |

---

<h2>Video Walkthrough: Calculating Model Memory Requirements</h2>

In this video, you’ll learn how to estimate how much GPU memory a model needs based on its parameter count and data type — and see how changing from FP32 to INT4 can reduce memory by up to 8×.

[![Watch on YouTube: Video Walkthrough: Calculating Model Memory Requirements](https://img.youtube.com/vi/anhLHBi1pP4/hqdefault.jpg)](https://www.youtube.com/watch?v=anhLHBi1pP4)

---

# Memory Requirements — Practical Calculations

Now that we understand the data types, let's talk about what really matters: **how much memory does your model actually need?**

The formula is simple:

```
Memory (in bytes) = Number of parameters × Bytes per parameter
```

For example:

- A 7-billion-parameter model in **FP32** uses: `7B × 4 bytes = 28 GB`
- The same model in **BF16** uses: `7B × 2 bytes = 14 GB`
- In **INT8**: `7B × 1 byte = 7 GB`
- In **INT4**: `7B × 0.5 bytes = 3.5 GB`

Let's put this in a table:

![Screenshot 2025-10-28 132836.png](./images/07-screenshot-2025-10-28-132836.png)

This is just for storing the **weights**. During **training**, you also need memory for:

- **Gradients** (same size as weights)
- **Optimizer states** (often 2× the weight size for Adam)
- **Activations** (depends on batch size and sequence length)

So training memory can easily be **3–4× the model size** or more.

---

# Summary & Key Takeaways

Data types are the quiet engineering decision that governs everything from GPU cost to model stability.

Here’s the cheat sheet:

| **Phase**     | **Recommended Precision** | **Reason**                     |
| ------------- | ------------------------- | ------------------------------ |
| Full Training | BF16                      | Stable and efficient           |
| Fine-Tuning   | FP16 or BF16              | Balance of speed and precision |
| Inference     | INT8 or INT4              | Small, fast, cost-efficient    |

Understanding these precision formats helps you choose the right balance between accuracy, stability, and efficiency — setting the stage for compression techniques like quantization, which we’ll cover next.

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Instruction Fine-Tuning in LLMs](./06-instruction-fine-tuning-in-llms-assistant-only-masking.md)

➡️ [Next - Quantization and Double Quantization](./08-quantization-and-double-quantization-how-to-compress-llms.md)

---

<br>
<br>

## Resources

- [Week 2 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week2)

---

[⬅️ Previous: Instruction Fine-Tuning in LLMs: Assistant-Only Masking Explained](./06-instruction-fine-tuning-in-llms-assistant-only-masking.md) · [📚 Contents](../README.md) · [Next: Quantization and Double Quantization: How to Compress LLMs Efficiently ➡️](./08-quantization-and-double-quantization-how-to-compress-llms.md)
