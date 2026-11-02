<!-- Generated from Ready Tensor lesson zSJH8oXX. Edit the converter, not this file. -->

# LoRA and QLoRA: Parameter-Efficient Fine-Tuning for LLMs

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 2 - Supervised Fine-Tuning Building Blocks](./README.md) · Lesson 9 of 10  
**Authors:** Ready Tensor, Mohamed Abdelhamid · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-wk2-l8-lora-qlora.webp](./images/09-llmed-wk2-l8-lora-qlora.webp)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Quantization and Double Quantization](./08-quantization-and-double-quantization-how-to-compress-llms.md)

➡️ [Next - Week 2 Knowledge Check](./10-unit-2-knowledge-check-supervised-fine-tuning-building.md)

---

<br>

> [!NOTE]
>
> **Making Fine-Tuning Practical**
>
> You've learned the **building blocks** of fine-tuning—how language models learn through next-token prediction, how to prepare datasets, how tokenization and padding work, and how instruction masking focuses the model on assistant responses.
>
> </br>
>
> Now comes the practical breakthrough: **how do you actually fine-tune a 7B or 70B parameter model** without a data center budget?
>
> </br>
>
> This lesson introduces **LoRA** and **QLoRA**—the techniques that made large-scale fine-tuning accessible. You'll learn the mechanisms behind both approaches, when to use each one, and how to configure them for your hardware constraints.
>
> </br>
>
> By the end, you'll understand why updating just 0.1% of a model's parameters can match full fine-tuning performance—and how to fine-tune models that wouldn't even fit in your GPU's memory.

---

# The Accessibility Problem

Picture this: you’ve got a **powerful 7B model**—maybe something like LLaMA or Mistral—and you’re ready to fine-tune it for your task. You know fine-tuning will improve performance, but here's the challenge: you’re working on a budget, and **training 7B parameters** is no small feat.

In traditional fine-tuning, you’d need to update **every parameter**. And that means storing the weights, gradients, and optimizer states. For a 7B model, just storing the **weights** in 16-bit precision will take **14GB** of VRAM. But wait—add gradients and optimizer states, and you're looking at a total memory consumption of **40–50GB**. This works on a top-tier GPU like the A100, but what happens when you scale up?

Now, imagine training a **70B model**. With 16-bit precision, that’s about **140GB** of memory required for the weights alone—300GB+ when you include the training overhead. Even with a budget, this kind of hardware is out of reach for most individuals or smaller teams.

The real issue here wasn’t just the **cost**, but the **accessibility**. If only the big tech companies had the resources to fine-tune these massive models, how could the rest of the AI community experiment, iterate, and push boundaries?

This is where **Parameter-Efficient Fine-Tuning (PEFT)** methods changed everything. PEFT lets you fine-tune large models **without needing a budget of a large corporation**—making these models more **accessible to everyone**.

Let's dive into the mechanics of PEFT methods.

---

# What is Parameter-Efficient Fine-Tuning?

The genius of PEFT is pretty simple, yet powerful: you don’t need to update **all** the parameters to fine-tune a model.

Think about it this way: when you fine-tune a pre-trained model, you’re **guiding** the model with domain-specific information—like adjusting its language for your task, tweaking its tone, or teaching it specialized terminology. But remember, the model already knows the basics, like language structure and reasoning patterns. You're not starting from scratch; you're **nudging** it toward your needs.

PEFT works by **freezing the original model weights** and adding small **trainable adapters**. These adapters learn just the task-specific adjustments, while the model’s core knowledge stays intact. Instead of updating billions of parameters, you’re training just a small fraction—sometimes as little as **0.1%** of the model's total parameters.

LoRA and **QLoRA** are the two most popular PEFT methods, and they are what we’ll focus on today.

---

<h2> 🎥 Thinking Like a Problem Solver: Brainstorming PEFT Methods</h2>

In this video, you'll develop problem-solving intuition by approaching parameter-efficient fine-tuning from first principles. Instead of memorizing techniques, learn how to brainstorm and evaluate solutions like a researcher.

[![Watch on YouTube: Title](https://img.youtube.com/vi/ZPGD7Fx4ZQc/hqdefault.jpg)](https://www.youtube.com/watch?v=ZPGD7Fx4ZQc)

---

# Introducing LoRA: Low-Rank Adaptation

LoRA (Low-Rank Adaptation of Large Language Models) was introduced in a 2021 paper from Microsoft researchers, and it fundamentally changed how we think about fine-tuning.

Instead of updating the entire weight matrix during fine-tuning, LoRA does something clever. It keeps the original weights frozen and learns a low-rank decomposition of the weight updates.

Here's what that means in practice.

Let’s say you have a **weight matrix** **W** in your model—perhaps the **query projection** in an attention layer.\
Normally, during fine-tuning, you’d update this entire matrix. But LoRA introduces a more efficient approach: instead of modifying **W** directly, it keeps **W** frozen and learns an **update matrix** called **ΔW**, which represents the changes we want to apply to **W** for the new task.

**ΔW** is the same shape as **W** (m × n), but instead of training all of its parameters, LoRA parameterizes it as the product of two much smaller matrices **A** and **B**:

- **A**: **m × r**
- **B**: **r × n**

Where **r** is the rank of the decomposition and **r** << **min(m, n)**. It is an important hyperparameter you can tune to control the trade-off between memory and performance. More on this hyperparameter later.

During training, LoRA learns only **A** and **B**. When multiplied (**A × B**), we get a matrix of the same shape as **W**. **A** and **B** form a **low-rank approximation** of **ΔW**, capturing the task-specific adjustments to the frozen base weights.

During inference, the model computes:

$$
W_{\text{effective}} = W + \Delta W = W + A \times B
$$

This means the pre-trained weights **W** remain intact, while the adapters apply small, efficient corrections that specialize the model for the new task.

![lora-diagram.webp](./images/09-lora-diagram.webp)

Let’s use an example to illustrate this:

- Suppose **W** is an **m × n matrix** (e.g., **5000 × 4000**), so the matrix has **20 million parameters**.
- Instead of training all 20 million of **ΔW**, LoRA trains only the adapter matrices. Suppose we choose **r = 8**, then:

  - **A** (5000 × 8) = **40,000** parameters
  - **B** (8 × 4000) = **32,000** parameters

* **Total:** **72,000 trainable parameters**

That’s a **99.6% reduction** in the number of parameters you need to update for this one layer.

This **massive reduction** allows you to fine-tune large models with **much less memory and compute power**.

---

<h2>🎥 How LoRA Reduces Trainable Parameters</h2>

In this video, we break down how LoRA decomposes model weights, show parameter savings layer by layer, and walk through applying LoRA to a real LLaMA 3 model using the Hugging Face PEFT library.

[![Watch on YouTube: Title](https://img.youtube.com/vi/o-78bm5JMdo/hqdefault.jpg)](https://www.youtube.com/watch?v=o-78bm5JMdo)

---

> [!NOTE]
>
> **Balancing Memory Savings with Quality Drop**
>
> <h2>But Is There a Trade-Off?</h2>
>
> At this point, you might be thinking: _“Wow, we’ve saved so many parameters from fine-tuning—there must be a catch, right?”_
>
> </br>
>
> You're right - **there’s no free lunch**.
>
> </br>
>
> LoRA’s efficiency does come with a **slight performance drop** compared to full fine-tuning.
>
> But research shows this gap is **surprisingly small**, especially given the huge gains in **memory savings and compute efficiency**.
>
> </br>
>
> In practice, the quality loss is negligible, especially for tasks like **instruction-following** and **domain adaptation**. Even massive models—7B, 13B, or 70B parameters—can be fine-tuned on modest hardware while maintaining **near full-precision performance**.
>
> </br>
>
> The bottom line: **LoRA** lets you fine-tune enormous models **efficiently and effectively**, achieving almost the same results with a fraction of the resources.

---

<h2> 🎥 Configuring LoRA Hyperparameters </h2>

In this video, you'll learn how to set the three key LoRA hyperparameters—rank, alpha, and target modules—based on your memory constraints and fine-tuning objectives.

[![Watch on YouTube: LoRA Hyperparameters Explained](https://img.youtube.com/vi/8KLy3vcWR6M/hqdefault.jpg)](https://www.youtube.com/watch?v=8KLy3vcWR6M)

---

# LoRA Hyperparameters: The “Knobs” You Control

![lora-hyperparameters.jpeg](./images/09-lora-hyperparameters.jpeg)

So how do we make LoRA work for our specific task? Here’s where we get to tweak the hyperparameters.

1. **Rank (r)** — The size of the adaptation.
2. **Scaling Factor (α)** — The strength of the adaptation.
3. **Target Modules** — The parts of the model that we’ll apply LoRA to.
4. **Lora Dropout** — Regularization for LoRA layers.

**1. Rank (r) - The "Capacity" Knob:**\
This controls how much your adapters can learn. It's like deciding how many sticky notes you can use on that book we mentioned earlier. Higher ranks like 64 or 128 give you more learning capacity, but they use more memory and might overfit on small datasets. Lower ranks like 4 or 8 use less memory and train faster, but might not capture complex changes your task needs. The sweet spot is r = 8, which works well for most tasks and has become the popular default.

**2. Alpha (α) - The "Volume" Knob:**\
This controls how loud your adapters "speak" compared to the original model. It's like adjusting the volume on those sticky note corrections. Set it too low and your adapters barely affect the model (like whispering). Set it too high and your adapters overwhelm the original model (like shouting). The rule of thumb is to set α = 2 × r, so if r = 8, use α = 16.

**3. Target Modules - The "Where" Choice:**

LoRA doesn't adapt the entire model—you choose which layers to target.

In transformer models, each attention block contains four weight matrices:

- **Query (Wq):** Projects inputs to query vectors
- **Key (Wk):** Projects inputs to key vectors
- **Value (Wv):** Projects inputs to value vectors
- **Output (Wo):** Projects attention outputs back to model dimension

**The most common configuration:** Target **q\_proj** and **v\_proj** (Query and Value). This gives you good adaptation power with minimal memory overhead.

**For more capacity:** Add **k\_proj** and **o\_proj** (Key and Output). This approximately doubles your trainable parameters but provides more adaptation power for challenging tasks.

**Beyond attention:** You can also target the feed-forward layers (**gate_proj**, **up_proj**, **down_proj** in LLaMA-style models). This is less common but useful for domain shifts that require changing the model's knowledge base, not just its output style.

**The practical strategy:** Spread moderate ranks across multiple modules rather than using very high ranks on fewer modules. For example, r = 8 on four modules typically outperforms r = 32 on one module, while using similar parameter budgets.

**4. Lora Dropout - The Regularizer:**\
Lora Dropout is a regularization parameter used inside the LoRA layers to prevent overfitting during fine-tuning, especially when training on small or narrow datasets.\
**What LoRA Dropout Does:** Before applying the LoRA adapter (the low-rank update), dropout randomly zeroes out a fraction of the activations that flow through the LoRA path; hence, it reduces the effective capacity of the adapter during training, encouraging it to learn more robust and generalized representations instead of overfitting to the training data.\
**Common Values:**\
**0.0** → No dropout (faster but risk of overfitting)\
**0.05–0.1** → Good default for most setups\
**> 0.1** → Only if dataset is extremely small or overfitting is clear

---

> [!TIP]
>
> **&#x20;A Starting Recipe for LoRA**
>
> <h2> Choosing Hyperparameters for LoRA </h2> 
>
> Here's a reliable configuration that works for most fine-tuning tasks:
>
> - **Rank (r):** 8
> - **Alpha (α):** 16
> - **Target modules:** q_proj, v_proj
> - **Dropout:** 0.05 or 0.1 for regularization
>
> This configuration trains roughly 4-8 million parameters on a 7B model, uses minimal memory, and achieves strong results across a wide range of tasks.
>
> Adjust from there based on your specific needs:
>
> - Model underfitting? Increase rank to 16 or add more target modules
> - Running out of memory? Decrease rank to 4 or target fewer modules
> - Small dataset (< 1000 examples)? Keep rank low to avoid overfitting
> - Large domain shift? Increase rank, alpha and target more modules
> - Catastrophic forgetting (degradation of general performance)? Lower rank and alpha to help preserve generalization.

---

# QLoRA: Quantized Low-Rank Adaptation

LoRA solved the trainable parameter problem, but one bottleneck remained: the frozen base model still needed to fit in GPU memory at full precision.

A 7B model in 16-bit precision requires \~14GB of VRAM. That's manageable on modern GPUs. But a 13B model needs \~26GB, a 33B model needs \~66GB, and a 70B model needs \~140GB. Even with LoRA's efficiency, most practitioners couldn't fine-tune models beyond 7B parameters.

QLoRA, introduced in 2023, solved this by adding quantization to the LoRA approach.

<h3>1. NF4 (NormalFloat-4) Quantization</h3>

Standard quantization schemes spread values evenly across the available bins. But neural network weights aren't evenly distributed—they cluster around zero in a roughly normal distribution.

NF4 is a quantization scheme designed specifically for normally-distributed data. It allocates more bins near zero (where most weights live) and fewer bins in the tails. This preserves model quality much better than naive 4-bit quantization.

You covered data types in the previous lesson, so you already know the difference between float16, bfloat16, int8, and int4. NF4 is specifically designed to be the optimal 4-bit representation for neural network weights.

<h3>2. Double Quantization</h3>

Even after quantizing weights to 4-bit, there's memory overhead from the quantization constants themselves.

When you quantize a block of weights, you store a scaling factor and zero point for that block. For a large model, these constants can add up to hundreds of megabytes.

Double quantization quantizes these quantization constants themselves, typically to 8-bit. This cuts the overhead by another \~30% without affecting model quality.

<h3>3. Paged Optimizers</h3>

During training, the optimizer states (like Adam's momentum and variance) can cause temporary memory spikes, especially with large batch sizes or long sequences.

Paged optimizers solve this by automatically moving optimizer states between GPU and CPU memory as needed. When GPU memory pressure builds, less-frequently-used optimizer states get paged out to CPU RAM. When they're needed again, they're paged back in.

This happens transparently in the background, letting you train with larger effective batch sizes without running out of memory.

---

## How QLoRA Training Works

During QLoRA training, here's what happens:

1. The base model weights are stored on disk in 4-bit NF4 format
2. When a layer is needed for computation, its weights are loaded and dequantized to bfloat16
3. Forward and backward passes happen in bfloat16 for numerical stability
4. Only the LoRA adapters accumulate gradients and get updated
5. The paged optimizer manages memory automatically

The result: you can fine-tune a 70B parameter model in under 48GB of VRAM while maintaining near-full-precision quality.

---

# LoRA vs QLoRA: When to Use Each

The decision between LoRA and QLoRA is straightforward: it comes down to whether the base model fits in your GPU memory.

![lora-qlora.webp](./images/09-lora-qlora.webp)

**Use LoRA when:**

- The base model fits comfortably in your GPU memory (e.g., 7B models on 24GB GPUs, 13B on 40GB GPUs)
- You want the simplest setup with fastest iteration
- You're fine-tuning frequently and want minimal overhead

**Use QLoRA when:**

- The base model doesn't fit in your GPU memory at full precision
- You want to fine-tune 33B, 65B, or 70B models on consumer hardware
- You're willing to accept \~10-20% slower training for massive memory savings

Here's a practical reference:

| Model Size | LoRA Memory (16-bit) | QLoRA Memory (4-bit) | Recommendation     |
| ---------- | -------------------- | -------------------- | ------------------ |
| 7B         | \~16GB               | \~6GB                | LoRA on 24GB GPU   |
| 13B        | \~30GB               | \~10GB               | QLoRA on 24GB GPU  |
| 33B        | \~70GB               | \~20GB               | QLoRA on 40GB GPU  |
| 70B        | \~150GB              | \~40GB               | QLoRA on 48GB+ GPU |

**Bottom line:** If it fits, use LoRA. If it doesn't, use QLoRA. Both deliver strong results.

---

# Implementation: Code Examples

Let's see how to implement both approaches using Hugging Face's libraries.

## LoRA Implementation

```python
from peft import LoraConfig, get_peft_model
from transformers import AutoModelForCausalLM, AutoTokenizer

# Load model and tokenizer normally
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b-hf")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-2-7b-hf")

# Configure LoRA
lora_config = LoraConfig(
    r=8,                                      # rank
    lora_alpha=16,                           # scaling factor (2 × r)
    target_modules=["q_proj", "v_proj"],     # which layers to adapt
    lora_dropout=0.05,                       # dropout for regularization
    bias="none",                             # don't adapt bias terms
    task_type="CAUSAL_LM"                    # specify the task type
)

# Apply LoRA adapters to the model
model = get_peft_model(model, lora_config)

# Check trainable parameters
model.print_trainable_parameters()
# Output: trainable params: 4,194,304 || all params: 6,742,609,920 || trainable%: 0.0622
```

That's it. The model is now ready for training with your standard training loop.

---

## QLoRA Implementation

Now let’s see how we apply **QLoRA** for even greater memory efficiency.

```python
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
import torch

# Configure 4-bit quantization
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,                       # enable 4-bit loading
    bnb_4bit_quant_type="nf4",              # use NF4 quantization
    bnb_4bit_compute_dtype=torch.bfloat16,  # compute in bfloat16
    bnb_4bit_use_double_quant=True,         # enable double quantization
)

# Load model with quantization
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-7b-hf",
    quantization_config=bnb_config,
    device_map="auto",                       # automatically distribute across GPUs
    trust_remote_code=True
)

tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-2-7b-hf")

# Prepare model for training (handles gradient checkpointing, etc.)
model = prepare_model_for_kbit_training(model)

# Same LoRA configuration as before
lora_config = LoraConfig(
    r=8,
    lora_alpha=16,
    target_modules=["q_proj", "v_proj"],
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM"
)

# Apply LoRA adapters to the quantized model
model = get_peft_model(model, lora_config)

model.print_trainable_parameters()
# Output: trainable params: 4,194,304 || all params: 3,752,071,168 || trainable%: 0.1118
```

**The key difference:** QLoRA adds the `BitsAndBytesConfig` when loading the model and calls `prepare_model_for_kbit_training()` before applying LoRA. Everything else stays the same.

The memory difference? LoRA uses \~16GB for this 7B model, QLoRA uses \~6GB. That's the power of 4-bit quantization.

---

# Common Pitfalls and Best Practices

Here's what you need to watch out for when working with LoRA and QLoRA.

**Start Conservative, Scale Up:**

Always begin with r = 8, α = 16, targeting q_proj and v_proj. This works for most tasks. Only increase rank or add modules if you see clear underfitting.

**Don't Adjust Rank and Alpha Independently:**

If you increase rank to 16, increase alpha to 32. The α/r ratio should stay around 2. Changing rank without adjusting alpha often hurts performance.

**Watch for Training Instability:**

If loss becomes erratic or spikes suddenly, you likely have alpha set too high. Drop it back and check your learning rate.

**Overfitting on Small Datasets:**

LoRA and QLoRA naturally reduce overfitting compared to full fine-tuning (fewer parameters to overfit with), but it can still happen. On datasets under 1000 examples, keep rank low (4-8) and use dropout (0.05-0.1).

**Target Module Selection:**

The default (q_proj, v_proj) works for most instruction fine-tuning tasks. For domain adaptation where you need to teach new concepts, add the feed-forward layers. For style/format changes, attention layers alone usually suffice.

**QLoRA Training Speed:**

QLoRA is typically 10-20% slower than LoRA due to quantization/dequantization overhead. The memory savings make this trade-off worthwhile when you need it, but don't use QLoRA if LoRA fits in memory.

**Saving and Loading:**

LoRA and QLoRA adapters are tiny (usually 10-50MB). You can save just the adapter weights and load them on top of the base model later. This makes model distribution and versioning much easier than distributing full model checkpoints.

---

# Wrap-Up: Next Steps

You’ve now mastered **LoRA** and **QLoRA**, two powerful methods for **fine-tuning large language models** with much less memory and compute power. These methods are game-changers for efficiently adapting massive models to your needs.

Next week, we’ll bring everything from this week together, applying these techniques to fine-tune models for real-world tasks. Get ready for some hands-on projects, where you’ll apply what you’ve learned in a practical, impactful way.

Let’s keep building!

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Quantization and Double Quantization](./08-quantization-and-double-quantization-how-to-compress-llms.md)

➡️ [Next - Week 2 Knowledge Check](./10-unit-2-knowledge-check-supervised-fine-tuning-building.md)

---

## Resources

- [Week 2 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week2)

---

[⬅️ Previous: Quantization and Double Quantization: How to Compress LLMs Efficiently](./08-quantization-and-double-quantization-how-to-compress-llms.md) · [📚 Contents](../README.md) · [Next: Unit 2 Knowledge Check: Supervised Fine-Tuning Building Blocks ➡️](./10-unit-2-knowledge-check-supervised-fine-tuning-building.md)
