<!-- Generated from Ready Tensor lesson CwBnS1n9. Edit the converter, not this file. -->

# Quantization and Double Quantization: How to Compress LLMs Efficiently

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 2 - Supervised Fine-Tuning Building Blocks](./README.md) · Lesson 8 of 10  
**Authors:** Mohamed Abdelhamid, Wasif Mehmood · **Licence:** Not specified

---

![LLMED-wk2-l8-quantization.webp](./images/08-llmed-wk2-l8-quantization.webp)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Data Types in Deep Learning](./07-data-types-in-deep-learning-fp32-fp16-bf16-int8-int4.md)

➡️ [Next - LoRA and QLoRA](./09-lora-and-qlora-parameter-efficient-fine-tuning-for-llms.md)

---

<br>
<br>

> [!NOTE]
>
> **Making Massive Models Fit on Modest GPUs**
>
> In the last lesson, you learned about data types—FP32, BF16, INT8, INT4, and NF4. You now know that a 7B model in FP32 needs about 8× more memory than in 4-bit precision.
>
> </br>
>
> But here's the practical question: **if you already have a model in FP32, can you actually convert it to 4-bit to save memory?**
>
> </br>
>
> Yes—and that's quantization. It's the process that takes trained models and compresses them from high-precision floats to compact integers. A 7B model that needs **28 GB** in FP32 can fit in **under 4 GB** with 4-bit quantization. That's the difference between "need a powerful cloud machine" and "runs on my laptop GPU."
>
> </br>
>
> In this lesson, you'll learn how quantization works: scale factors and zero points, why block-based quantization solves the outlier problem, and how double quantization compresses the metadata itself for an extra **10%-15% savings**.
>
> </br>
>
> By the end, you'll know exactly how to compress trained models efficiently—the foundation for QLoRA, which you'll use later this week.

---

# Why Quantization Matters

When you trained your first neural network, you probably didn’t think twice about how many bits each number used. FP32 was the default—it just worked.

But as models grew, that assumption started breaking down.\
Today, even **storing** all the parameters of a large model can exhaust the memory of most GPUs before a single training step runs.

Quantization fixes that by taking a radical but simple idea:\
you don’t always need 32-bit precision to represent your weights.\
Instead, you can **compress them into smaller integer formats**—like INT8 or INT4—without meaningfully changing model behavior.

That’s the heart of quantization: a mathematical shortcut that makes massive models trainable on limited hardware.

---

# The Core Idea: Mapping Floats to Integers

Let’s start with intuition.

Imagine your model weights are continuous numbers between -2.5 and +3.0.\
Quantization maps that smooth range into a small set of discrete bins—like rounding numbers to the nearest step on a ladder.

At the simplest level, that mapping is governed by two quantities:

- **Scale:** how wide each bin is
- **Zero point:** which integer corresponds to real zero

Together, they define how a floating-point value becomes an integer and how we can later reconstruct it.

Let’s see this with a short example.

---

## A Simple Quantization Example

Let’s walk through a concrete example to see how quantization actually works.

Suppose we have a small set of model weights that look like this:

```python
weights = [0.7, -1.4, 2.5, -0.8, 1.9, -1.0, 0.3, 2.1, -0.5, 0.0]
```

We’ll quantize them to **8-bit integers**, meaning each number must fit within the range **-128 to +127**.

---

**Step 1 – Find the range**

First, we need to know the span of our values:

```python
min_val = -1.4
max_val = 2.5
```

After we quantize, the range of -1.4 to 2.5 is mapped to the range of -128 to 127. This means that the value -1.4 maps to the integer -128 and the value 2.5 maps to the integer 127.

---

**Step 2 – Calculate Scale Factor and Zero Point**

Next, we compute the scale and zero point.

```python
scale = (max_val - min_val) / (127 - (-128))
scale = (2.5 - (-1.4)) / 255
scale = 3.9 / 255
scale ≈ 0.0153
```

A scale factor of 0.0153 means that a step of 1 unit in our quantized scale (say from -128 to -127) corresponds to a step of 0.0153 in the original scale (from -1.4 to -1.3847).

The zero point determines which number in our quantized scale corresponds with the real value zero in the original data:

```python
zero_point = round(-128 - (min_val / scale))
zero_point = round(-128 - (-1.4 / 0.0153))
zero_point = round(-128 - (-91.5))
zero_point = round(-36.46)
zero_point = -36
```

---

**Step 3: Quantize Each Weight**

Now we convert each float to an integer using the formula:

```python
quantized_value = round(weight / scale + zero_point)
```

Let's quantize a few:

```python
# Weight: 0.7
quantized = round(0.7 / 0.0153 + (-36))
quantized = round(45.8 - 36) = round(9.8) = 10

# Weight: -1.4 (the minimum)
quantized = round(-1.4 / 0.0153 + (-36))
quantized = round(-91.5 - 36) = round(-127.5) = -128

# Weight: 2.5 (the maximum)
quantized = round(2.5 / 0.0153 + (-36))
quantized = round(163.4 - 36) = round(127.4) = 127

# Weight: 0.0
quantized = round(0.0 / 0.0153 + (-36))
quantized = round(0 - 36) = -36
```

All 10 weights quantized:

```python
original:  [ 0.7, -1.4,  2.5, -0.8,  1.9, -1.0,  0.3,  2.1, -0.5,  0.0]
quantized: [  10, -128,  127,  -88,   88,  -101,  -16,  101,  -69,  -36]
```

---

**Step 4: Dequantize to Check Quality**

To use these weights during inference, we convert them back to floats:

```txt
dequantized_value = (quantized - zero_point) × scale
```

Let's dequantize our first weight:

```python
# Quantized value: 10
dequantized = (10 - (-36)) × 0.0153
dequantized = 46 × 0.0153
dequantized ≈ 0.70
```

**Original:** 0.7\
**Dequantized:** 0.70\
**Error:** 0.00 (excellent!)

Let's check another:

```python
# Original: -1.4, Quantized: -128
dequantized = (-128 - (-36)) × 0.0153
dequantized = -92 × 0.0153
dequantized ≈ -1.41
```

**Original:** -1.4\
**Dequantized:** -1.41\
**Error:** 0.01 (tiny rounding error)

Here are all the dequantized values:

```py
original:     [ 0.7,  -1.4,   2.5,  -0.8,   1.9,  -1.0,   0.3,   2.1,  -0.5,   0.0]
quantized:    [  10,  -128,   127,   -88,    88,  -101,   -16,   101,   -69,   -36]
dequantized:  [ 0.70, -1.41,  2.49, -0.80,  1.90, -0.99,  0.31,  2.10, -0.50,  0.00]
```

The precision loss is minimal—exactly what we need for neural networks. They're robust to these small errors.

---

**What We Just Achieved:**

Let's look at the memory savings:

**Original (FP32):**

- 10 weights × 4 bytes each = **40 bytes**

**Quantized (INT8):**

- 10 weights × 1 byte each = **10 bytes**
- 1 scale factor (FP32) = **4 bytes**
- 1 zero point (FP32) = **4 bytes**
- **Total: 18 bytes**

**Memory reduction:** 40 bytes → 18 bytes = **2.2× smaller**

Now, this example only has 10 weights, so the scale and zero point add noticeable overhead. But imagine a real model layer with **1 million weights**:

**Original (FP32):**

- 1,000,000 weights × 4 bytes = **4 MB**

**Quantized (INT8):**

- 1,000,000 weights × 1 byte = **1 MB**
- Scale + zero point = **8 bytes** (negligible!)
- **Total: \~1 MB**

**Memory reduction:** 4 MB → 1 MB = **4× smaller**

And we used 8-bit quantization in this example. With **4-bit quantization** (INT4), you'd get **8× compression** instead—cutting that 4 MB down to just **0.5 MB**. That's the level of compression that makes fine-tuning 70B models on consumer hardware possible.

---

# The Outlier Problem: Why One Scale Doesn’t Fit All

So far, so good. But there’s a catch.

If you use **one global scale and zero point** for the entire tensor, outliers can cause significant precision loss.

Imagine a matrix of mostly small weights, except one large spike:

```txt
Block 1: [-0.05, 0.03, -0.02, 0.01, ...]
Block 2: [-0.08, 0.04, 8.5, -0.06, ...]
```

That single **8.5** stretches the range dramatically.\
Now, all the smaller values—where most of the learning happens—get squashed into a few bins and lose precision.

The solution? **Don't use one scale for everything.**

---

# Blockwise Quantization: Local Scales for Local Context

Instead of quantizing the entire tensor with one scale, we divide it into smaller chunks (typically **64 or 128 values per block**).\
Each block gets its own scale and zero point, adapting to its local range.

Visually, you can imagine slicing a large matrix into tiles—each tile with its own miniature quantization scheme.

This drastically improves precision because outliers in one part of the model don’t affect the rest.

Most modern libraries, including **bitsandbytes**, use blockwise quantization by default.

---

# The Hidden Cost: Metadata Overhead

Blockwise quantization solves the precision problem—but introduces a new one.

Each block needs its **own scale and zero point**, and those numbers take up memory too.\
They’re small, but there are millions of them.

Let’s run the numbers for a 7B model.

```txt
7 billion parameters
block size = 64
→ 109 million blocks
```

Each block’s scale and zero point are stored as 32-bit floats.\
So we need to store:

- 109 million scale factors × 4 bytes = 436 MB
- 109 million zero points × 4 bytes = 436 MB
- **Total: 872 MB**

That’s roughly **0.9 GB** of overhead just to store the quantization constants.

So, can we compress those too?

---

# Double Quantization: Compressing the Compressors

Here’s the clever insight:\
Those scale and zero-point values are just numbers—why not quantize _them_ too?

That’s exactly what **double quantization** does.

It applies a second quantization pass, reducing those scale factors and zero points from **32-bit to 8-bit precision**, saving another **10-15%** in total memory.

Let’s break it down step by step.

---

## Step-by-Step: Two Layers of Quantization

1. **First layer:** Quantize model weights (e.g., 4-bit).\
   → produces scale and zero-point per block.

2. **Second layer:** Collect all those scale and zero-point values and quantize them again (usually to 8-bit).\
   → reduces their storage cost drastically.

It's compression stacked on compression.

Here's a simple illustration:

```txt
Single quantization → 4-bit weights + (32-bit scale, 32-bit zero) per block
Double quantization → 4-bit weights + (8-bit scale, 8-bit zero) per block
                      + (32-bit meta-scale, 32-bit meta-zero) per group of blocks
```

Let's calculate the memory savings for a 7B model:

**Setup:**

- 7 billion parameters
- Block size: 64 parameters per block
- Number of blocks: 7B ÷ 64 = \~109 million blocks

**Original Model (BF16):**

```python
Weights:         7B × 2 bytes (BF16)        = 14 GB
```

**Single Quantization (4-bit):**

```python
Weights:         7B × 0.5 bytes (4-bit)     = 3.5 GB
Scale factors:   109M × 4 bytes (FP32)      = 436 MB
Zero points:     109M × 4 bytes (FP32)      = 436 MB
────────────────────────────────────────────────────
Total:                                        ~4.37 GB
```

**Double Quantization (4-bit + 8-bit metadata):**

Now we quantize those 109 million scale factors and zero points. We group them into blocks of 256:

```python
Weights:                7B × 0.5 bytes          = 3.5 GB
Scale factors (8-bit):  109M × 1 byte           = 109 MB  ⬇️
Zero points (8-bit):    109M × 1 byte           = 109 MB  ⬇️

Second-level blocks:    109M ÷ 256 = ~426K blocks
Meta-scales:            426K × 4 bytes          = 1.7 MB
Meta-zeros:             426K × 4 bytes          = 1.7 MB
────────────────────────────────────────────────────────
Total:                                           ~3.72 GB
```

**Total Compression:**

- Original (BF16): **14 GB**
- Single quantization: **4.37 GB** (69% reduction)
- Double quantization: **3.72 GB** (73% reduction)

**Memory saved:** 650 MB from single to double quantization (15% additional savings)

For a 7B model, we have gone from 14 GB (BF16) to 3.72 GB (4-bit + double quantization), a reduction of 73%.

---

# NF4: Optimizing 4-bit Quantization for Neural Networks

We've covered how quantization works and how double quantization saves memory. But there's one more optimization that makes 4-bit quantization much more effective: **NF4 (NormalFloat4)**.

You learned about NF4 in the previous lesson—it's a 4-bit format with non-uniform bin spacing, optimized for the normal distribution of neural network weights. Standard INT4 spaces its 16 values uniformly (like -8, -7, -6, ..., 6, 7), but neural network weights cluster around zero. NF4 allocates more bins near zero where most weights live, and fewer in the tails.

Here's why that matters for quantization:

**NF4:**

```txt
Bins: [-1.0, -0.70, -0.53, -0.39, -0.28, -0.18, -0.09, 0,
       0.08, 0.16, 0.25, 0.34, 0.44, 0.56, 0.72, 1.0]
      Dense near zero → maximizes resolution where it matters
```

**Standard INT4:**

```txt
Bins: [-8, -7, -6, -5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7]
      Equal spacing → wastes resolution in sparse regions
```

![nf4-vs-uniform-bins.png](./images/08-nf4-vs-uniform-bins.png)

When you quantize a neural network to 4-bit, using NF4 instead of standard INT4 typically reduces quality loss from **3-5%** down to **1-2%**—a significant improvement with zero memory cost.

This is why **QLoRA uses NF4 by default** for the base model weights. It's the combination of blockwise quantization + double quantization + NF4 that makes it possible to fine-tune 70B models on 48GB of VRAM with minimal loss in output quality.

---

# Implementation in Practice

Now let's see how all these techniques come together in code.

You don't have to build all this by hand. Libraries like **bitsandbytes** handle quantization automatically when you load a model.

Here's what it looks like:

```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
import torch

bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,                      # Enable 4-bit quantization
    bnb_4bit_quant_type="nf4",              # Use NormalFloat4 format
    bnb_4bit_use_double_quant=True,         # Enable double quantization
    bnb_4bit_compute_dtype=torch.bfloat16   # Compute in BF16 for stability
)

model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-7b-hf",
    quantization_config=bnb_config,
    device_map="auto"
)

print("Model loaded with 4-bit NF4 quantization and double quantization enabled.")
```

Notice three key settings:

- `load_in_4bit=True` → Activates 4-bit quantization with blockwise approach
- `bnb_4bit_quant_type="nf4"` → Uses optimized bin spacing for neural networks
- `bnb_4bit_use_double_quant=True` → Compresses the quantization metadata

With this configuration, a **7B model that normally requires \~14 GB in BF16** fits comfortably in **under 4 GB of VRAM**, with minimal quality loss.

---

# Summary and What's Next

Quantization is an essential technique in LLM Engineering projects. It’s what enables LLM fine-tuning at scale.

By now, you understand:

- How quantization maps continuous weights to integers
- Why blockwise quantization solves the outlier problem
- How double quantization compresses the metadata
- And how NF4 provides an optimal 4-bit representation for neural weights

Together, these techniques cut model size by **up to 8×**, enabling fine-tuning of 70B-parameter models on GPUs that would otherwise be far too small.

Next, we’ll see how this efficiency combines with **LoRA** to create **QLoRA**—a technique that fine-tunes large models using both adapter-based updates and quantized base weights.

In other words: we’ve learned _how_ to fit big models; next, we’ll learn _how to fine-tune them efficiently._

Let’s keep going.

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Data Types in Deep Learning](./07-data-types-in-deep-learning-fp32-fp16-bf16-int8-int4.md)

➡️ [Next - LoRA and QLoRA](./09-lora-and-qlora-parameter-efficient-fine-tuning-for-llms.md)

---

<br>
<br>

---

[⬅️ Previous: Data Types in Deep Learning: FP32, FP16, BF16, INT8, INT4 Explained](./07-data-types-in-deep-learning-fp32-fp16-bf16-int8-int4.md) · [📚 Contents](../README.md) · [Next: LoRA and QLoRA: Parameter-Efficient Fine-Tuning for LLMs ➡️](./09-lora-and-qlora-parameter-efficient-fine-tuning-for-llms.md)
