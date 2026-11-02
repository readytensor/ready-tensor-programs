<!-- Generated from Ready Tensor lesson x6R3aGoq. Edit the converter, not this file. -->

# LoRA Hyperparameter Tuning: Analyzing Systematic Fine-Tuning Experiments

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 3 - LLM Fine-Tuning in Practice](./README.md) · Lesson 7 of 7  
**Authors:** Mohamed Abdelhamid, Wasif Mehmood · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-wk3-l6-lora-hpt-experiments.jpeg](./images/07-llmed-wk3-l6-lora-hpt-experiments.jpeg)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Weights & Biases Tutorial](./06-weights-and-biases-tutorial-tracking-llm-fine-tuning.md)

➡️ [Next - Week 4 Overview](../05-unit-4-distributed-multi-gpu-training/01-unit-4-overview-scaling-llm-training-beyond-a-single-gpu.md)

---

<br>
<br>

> [!NOTE]
>
> **From One Model to Systematic Optimization**
>
> You’ve built a complete fine-tuning pipeline. You’ve trained your first LoRA model. You’ve set up cloud infrastructure and experiment tracking.
>
> </br>
>
> Now comes the next challenge: **which hyperparameters actually work best?**
>
> </br>
>
> In this lesson, we’ll look at results from a structured set of fine-tuning experiments—run on RunPod, tracked in Weights & Biases, and analyzed across multiple configurations. You’ll see how LoRA rank, learning rate, and target modules affect model performance, and how to reason about what’s “worth” changing.
>
> </br>
>
> This isn’t a random trial or an exhaustive grid search—it’s a **targeted exploration** of what truly matters for LoRA fine-tuning. By the end, you’ll know which knobs move the needle and how to decide on the right settings for your own projects.
>
> </br>
>
> Let’s unpack the results.

---

# The Experiments We Ran

Throughout Week 3, you’ve built every piece of the fine-tuning workflow: dataset preparation, QLoRA setup, cloud scaling, and experiment tracking.\
Now we bring all those together to test how sensitive our model really is to hyperparameter choices.

We focused on three core questions—the ones that almost always shape fine-tuning performance:

**1. How much capacity do the adapters need?**\
LoRA rank controls how many parameters each adapter can learn. We tested `r = 4, 8, 16, 32`.

**2. How fast should the model learn?**\
Learning rate decides how big each update step is. We compared `2e-5` and `2e-4`.

**3. Which parts of the model should we fine-tune?**\
We tried three configurations:

- query + value projections (baseline)
- all four attention projections (q, k, v, o)
- attention + MLP layers

Every run used the same setup—full SAMSum dataset (\~14K samples), QLoRA with 4-bit quantization, and evaluation on a shared 200-sample validation split.\
That means any performance difference you see comes purely from hyperparameters, not random variation.

All experiments were tracked in **Weights & Biases**, giving a clear view of training curves, loss trajectories, and final validation metrics.

---

<h2> 🎥 LoRA Fine-Tuning Experiments and Weights & Biases Tracking </h2>

In this video, you’ll learn how to run multiple fine-tuning experiments with different LoRA configurations, track them using Weights & Biases, and analyze which hyperparameters lead to the best results.

[![Watch on YouTube: LoRA Fine-Tuning Experiments](https://img.youtube.com/vi/fwUELKyGHpw/hqdefault.jpg)](https://www.youtube.com/watch?v=fwUELKyGHpw)

---

# Baseline Performance: Where We Started

We’ll begin with the configuration you used in Lesson 4—the one that gave you your first successful fine-tune.

**Configuration:**

- LoRA rank: `r = 8`
- LoRA alpha: `16`
- Learning rate: `2e-4`
- Target modules: `q_proj, v_proj`
- Training steps: 300 (\~1 epoch)
- Batch size: 4 (gradient accumulation = 4)

**Results:**

| Model                           | ROUGE-1 | ROUGE-2 | ROUGE-L |
| ------------------------------- | ------- | ------- | ------- |
| **Baseline (r8, lr 2e-4, q+v)** | 46.74%  | 23.17%  | 38.88%  |

That’s our reference point. The model clearly learned to summarize better than the base version—but we haven’t yet asked _why_ this configuration works, or whether a different one might work better.

---

> [!IMPORTANT]
>
> **A Note on Reproducibility**
>
> You might notice the baseline results here differ slightly from what you saw in Lesson 4. That's expected—GPU-based training with parallelization doesn't give you exact reproducibility, even with the same random seeds.
>
> </br>
>
> In production ML projects, you'd typically address this by running multiple experiments with different validation folds (k=3 or k=5) and averaging the results. That gives you confidence the differences you're seeing are real, not just noise from non-deterministic operations.
>
> </br>
>
> We're not doing that here to keep compute costs manageable—but it's good practice to know about for real-world projects where your budget allows it.

---

# Experiment 1: How Much Capacity Do Adapters Need?

LoRA rank (`r`) determines how expressive the adapters are. You can think of it as the model’s “learning bandwidth.”

Too low, and it can’t represent what you’re teaching it. Too high, and it starts memorizing noise—or simply wasting capacity.

We tested four ranks: `r = 4, 8, 16, 32`.

| LoRA Rank | ROUGE-1 | ROUGE-2 | ROUGE-L | Δ vs Baseline |
| --------- | ------- | ------- | ------- | ------------- |
| r = 4     | 45.70%  | 22.04%  | 38.16%  | -0.72%        |
| r = 8     | 46.74%  | 23.17%  | 38.88%  | baseline      |
| r = 16    | 47.27%  | 23.29%  | 39.25%  | **+0.37%** ✅  |
| r = 32    | 47.33%  | 23.10%  | 38.99%  | +0.11%        |

See results in the chart below. Note we denote the baseline scenario in green in all charts in this lesson.

![LoRA Rank Comparison](./images/07-hpt-lora-rank.jpeg)

Performance climbs up to `r = 16`, then plateaus. The jump from `r = 8` to `r = 16` gives a measurable but modest lift in ROUGE-L. Beyond that, the benefit fades.

**Recommendation:** Use **r = 16** for the best balance of performance and efficiency.\
If you need faster iteration, `r = 8` remains a strong default—you’ll lose less than half a percentage point on ROUGE-L.

---

# Experiment 2: How Fast Should the Model Learn?

Learning rate is the most sensitive hyperparameter you’ll ever tune. It decides how big each learning step is.

We compared `2e-5` and `2e-4`.

| Learning Rate | ROUGE-1 | ROUGE-2 | ROUGE-L | Δ vs Baseline |
| ------------- | ------- | ------- | ------- | ------------- |
| 2e-5          | 43.27%  | 19.19%  | 34.83%  | **-4.05%** ❌  |
| 2e-4          | 46.74%  | 23.17%  | 38.88%  | baseline      |

![Learning Rate Comparison](./images/07-hpt-learning-rate.jpeg)

The difference is stark.\
At `2e-5`, the model barely moves—the learning rate is so conservative that 300 steps just aren’t enough.\
Training loss stays almost flat, and the model fails to generalize beyond the initial weights.

At `2e-4`, convergence is smooth and effective. The model learns quickly without instability.

**Recommendation:** Stick with **2e-4** for single-epoch LoRA runs.

---

# Experiment 3: Which Model Components Should We Train?

LoRA adapters don’t have to go everywhere. You can target specific parts of the transformer to balance efficiency and impact.

We tested three setups:

1. **Query + Value (baseline)** – adapters on q and v projections only
2. **Full Attention** – adapters on q, k, v, o projections
3. **Attention + MLP** – adapters on all attention and MLP layers

| Target Modules  | ROUGE-1 | ROUGE-2 | ROUGE-L | Δ vs Baseline  |
| --------------- | ------- | ------- | ------- | -------------- |
| q + v           | 46.74%  | 23.17%  | 38.88%  | baseline       |
| Full attention  | 47.41%  | 24.06%  | 39.55%  | **+0.67%** ✅🏆 |
| Attention + MLP | 47.62%  | 23.73%  | 39.23%  | +0.35%         |

![Target Modules Comparison](./images/07-hpt-target-modules.jpeg)

Here’s what stands out:\
Adding **k** and **o** projections (full attention) gives the biggest gain—especially in ROUGE-L, which captures summary structure rather than word overlap.\
Adding MLP layers gives a slight bump in ROUGE-1 but doesn’t help overall quality and adds training overhead.

**Recommendation:** Use **full attention (q, k, v, o)** for the best trade-off. It’s still efficient, and it consistently boosts coherence in the summaries.

---

# The Winning Configuration

Putting it all together, the best setup for **Llama 3.2 1B on SAMSum** is:

**Hyperparameters:**

- LoRA rank: `16`
- LoRA alpha: `32`
- Learning rate: `2e-4`
- Target modules: `q, k, v, o`
- Training steps: 300 (\~1 epoch)
- Batch size: 4 (grad accumulation = 4)

| Configuration                          | ROUGE-1    | ROUGE-2    | ROUGE-L    |
| -------------------------------------- | ---------- | ---------- | ---------- |
| **Best Config (full attention, r=16)** | **47.41%** | **24.06%** | **39.55%** |

That’s a **+0.67% ROUGE-L gain** over the baseline—small on paper, but significant in model behavior. The summaries are more concise, consistent, and structured.

---

# Putting It All in Perspective

Let’s step back and see the full journey you’ve taken in Week 3.

When you started this week, you had a base Llama 3.2 1B model that could barely summarize dialogue. It would ramble or miss key points entirely. Here’s where you’ve ended up:

| Model                        | Type                      | ROUGE-1    | ROUGE-2    | ROUGE-L    |
| ---------------------------- | ------------------------- | ---------- | ---------- | ---------- |
| **Llama 3.2 1B (base)**      | Open-weight baseline      | 34.18%     | 11.52%     | 27.24%     |
| **GPT-4o-mini (base)**       | Frontier baseline         | 40.76%     | 16.15%     | 32.91%     |
| **Llama 3.2 1B (Lesson 4)**  | First fine-tune (r8, q+v) | 46.74%     | 23.17%     | 38.88%     |
| **Llama 3.2 1B (optimized)** | **Best HPT config** 🏆    | **47.41%** | **24.06%** | **39.55%** |
| **GPT-4o-mini (fine-tuned)** | Managed fine-tuned        | 53.68%     | 30.73%     | 45.96%     |

Your optimized 1B model now **outperforms the base GPT-4o-mini**—a frontier model likely 10–20 times larger.\
You improved **+12.3 ROUGE-L points** over your starting baseline (27.24 → 39.55).\
That’s not incremental progress—that’s a leap in capability.

You’re still below the fine-tuned GPT-4o-mini, but that model’s scale and training setup make it an entirely different class—one that also requires sending data to a third-party provider.\
In contrast, your fine-tune is **fully open, private, and reproducible**.

Ultimately, this comes down to trade-offs: model size, cost, latency, and data privacy.\
Sometimes a smaller model you control entirely is the right call; other times, the extra performance of a managed frontier model justifies the cost.\
The difference now is that you can make that decision **with evidence**, not guesswork.

---

# What You Could Explore Next

You’ve only scratched the surface. The same process could test:

- **Training dynamics:** more epochs, warmup schedules, or different batch sizes
- **LoRA configurations:** other alpha ratios, dropout settings, or mixed ranks per layer
- **Data variations:** larger or domain-specific datasets, or transferring this setup to other summarization tasks

You now have everything you need: a reproducible pipeline, cloud GPU access, experiment tracking, and clear baselines.\
Every new test you run from here builds on evidence, not guesswork.

---

# What You Built This Week

Take a moment to reflect.

This week, you didn’t just fine-tune—you engineered a repeatable, production-grade system.\
You learned how to prepare data, set up cloud GPUs, log experiments, and optimize systematically.\
You moved from intuition to evidence—from “what if?” to “here’s what works.”

That’s the essence of applied LLM engineering.

You built something you can trust, reuse, and extend—on any model, any dataset, any task.

---

# What’s Next: Week 4 and Beyond

Week 4 takes you further.\
You’ll move beyond word-overlap metrics like ROUGE and explore advanced evaluation strategies—methods that assess factual accuracy, coherence, and instruction-following.\
You’ll also learn how to prepare fine-tuned models for deployment: quantization, inference optimization, and packaging for real-world use.

Next, you’ll dive into reproducible and scalable training with Axolotl, multi-GPU setups, and model merging — the tools that let you fine-tune efficiently across environments and blend models without retraining.

You’ve learned to fine-tune.\
Next, you’ll learn to evaluate, scale, and ship.

**See you in Week 4.**

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Weights & Biases Tutorial](./06-weights-and-biases-tutorial-tracking-llm-fine-tuning.md)

➡️ [Next - Week 4 Overview](../05-unit-4-distributed-multi-gpu-training/01-unit-4-overview-scaling-llm-training-beyond-a-single-gpu.md)

---

<br>
<br>

## Resources

- [LLMED Week 3 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week3)

---

[⬅️ Previous: Weights & Biases Tutorial: Tracking LLM Fine-Tuning Experiments](./06-weights-and-biases-tutorial-tracking-llm-fine-tuning.md) · [📚 Contents](../README.md) · [Next: Unit 4 Overview: Scaling LLM Training Beyond a Single GPU ➡️](../05-unit-4-distributed-multi-gpu-training/01-unit-4-overview-scaling-llm-training-beyond-a-single-gpu.md)
