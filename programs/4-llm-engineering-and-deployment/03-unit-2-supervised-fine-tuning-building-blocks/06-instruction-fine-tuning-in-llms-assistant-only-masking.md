<!-- Generated from Ready Tensor lesson SQ4S9GahPcW9. Edit the converter, not this file. -->

# Instruction Fine-Tuning in LLMs: Assistant-Only Masking Explained

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 2 - Supervised Fine-Tuning Building Blocks](./README.md) · Lesson 6 of 10  
**Authors:** Ready Tensor, Wasif Mehmood · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-wk2-l6-assistant-only-masking.webp](./images/06-llmed-wk2-l6-assistant-only-masking.webp)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Tokenization and Padding](./05-tokenization-and-padding-preparing-text-data-for-llm.md)

➡️ [Next - Data Types in Deep Learning](./07-data-types-in-deep-learning-fp32-fp16-bf16-int8-int4.md)

---

<br>
<br>

> [!NOTE]
>
> **From Prediction to Selective Learning**
>
> In previous lessons, you learned how language models work through next-token prediction and how text becomes model-ready through tokenization.
>
> </br>
>
> You also learned how raw text becomes model-ready through tokenization, padding, and attention masks.
>
> </br>
>
> Now it's time to solve a critical challenge: **making the model learn from only the right parts of the conversation.**
>
> </br>
>
> In instruction-following tasks, training data contains both user prompts and assistant responses — but we only want the model to learn to generate the assistant's part.
>
> </br>
>
> This selective learning is achieved through **assistant-only masking** — a technique that tells the model which tokens to learn from and which to ignore.
>
> </br>
>
> This lesson shows you how masking works, why it matters, and how to verify it's working correctly in your fine-tuning pipeline.

---

# How Language Models Learn: A Quick Refresher

Language models learn by predicting the next token, one position at a time.

Given a sequence like "The cat sat on the mat," the model tries to predict:

- Given "The" → predict "cat"
- Given "The cat" → predict "sat"
- Given "The cat sat" → predict "on"

Each prediction generates a loss value — how wrong was the prediction? — and that loss guides learning through backpropagation.

**By default, the model computes loss at every position.** But during instruction fine-tuning, that's not what we want.

---

# The Selective Learning Challenge

Here's the problem with instruction fine-tuning.

Each training example contains both **user prompts** and **assistant responses**, but we only want the model to learn to generate the assistant's part.

Consider this simple exchange:

```txt
User: What's 2+2?
Assistant: 4
```

If we compute loss at every position, the model will learn to predict every token — including "What's," "2+2?," and "Assistant:."

**Why is this a problem?** During inference, the model will never generate user input. The user provides that. The model only needs to generate the assistant's response.

Training it to predict user tokens teaches the wrong behavior.

This is why **base models** (before instruction tuning) often mimic prompts or continue questions with more questions — they never learned to distinguish between _reading_ a prompt and _answering_ one.

**The solution:** Tell the model which tokens to learn from and which to ignore. That's what masking does.

---

# Assistant-Only Masking: Teaching the Model When to Learn

Masking solves this problem by controlling which positions contribute to the loss.\
In PyTorch, ignored tokens are marked with a special value, typically `-100`.\
When the loss function encounters `-100`, it skips that token entirely.

Imagine the same conversation, represented as tokens:

```txt
[User, :, What's, 2+2?, Assistant, :, 4]
```

We apply a mask so the model ignores everything before the assistant’s answer:

```txt
[-100, -100, -100, -100, -100, -100, 4]
```

Now, during training, loss is computed only on the final token — the assistant’s response.\
The model still sees the full context (user question included), but it only _learns_ from predicting the assistant’s part.\
That distinction is what turns a general language model into a responsive assistant.

---

> [!NOTE]
>
> **Why Selective Masking Is Needed**
>
> <h2> What Happens Without Masking: Training on the Wrong Task </h2>
>
> Let’s see what goes wrong when masking isn’t applied correctly.
>
> Without masking, the model computes loss on every token:
>
> ```txt
> User: What's 2+2? Assistant: 4
> ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
> Loss computed on ALL tokens
> ```
>
> This means it's learning to predict "What's", "2", "+", "2", "?" — tokens the model will never generate at inference (the user provides those).
>
> With masking, loss is computed only where it matters:
>
> ```txt
> User: What's 2+2? Assistant: 4
>                              ^
>                    Loss only on assistant tokens
> ```
>
> Now training aligns with inference: the model learns to generate assistant responses given conversation context.
>
> This alignment between training and inference is exactly what masking ensures.\
> You’re teaching the model to do only what it will actually do at runtime — generate the assistant’s reply based on the conversation context.

---

<h2>Video Walkthrough: Visualizing Assistant-Only Masking</h2>

In this video, you’ll see how assistant-only masking works in practice — the step that tells an LLM to learn _only from the assistant’s responses_.\
Using the Llama 3 Instruct tokenizer, we’ll identify where the assistant’s output begins, apply masking to user tokens, and visualize how `-100` ensures only answer tokens contribute to loss during training.

[![Watch on YouTube: Title](https://img.youtube.com/vi/HoKAp7sRD28/hqdefault.jpg)](https://www.youtube.com/watch?v=HoKAp7sRD28)

---

# Masking Across Conversations and Other Task Types

So far, we’ve looked at masking for single-turn instruction data — one user prompt followed by one assistant reply.\
But real-world fine-tuning datasets often contain **multi-turn dialogues** or other specialized formats.\
The same principle still applies: mask what you don’t want the model to learn to generate.

In multi-turn conversations, user and system messages are masked, while each assistant turn remains unmasked.\
That ensures the model learns to produce only the assistant’s replies, no matter how long the dialogue runs.

**Concrete example:**

Conversation:

```txt

System: You are a math tutor.
User: What's 2+2?
Assistant: It's 4.
User: And 3+3?
Assistant: That's 6.
```

Masking applied:

```txt
[System: You are a math tutor.] ← masked
[User: What's 2+2?] ← masked
[Assistant: It's 4.] ← LEARNS from this
[User: And 3+3?] ← masked
[Assistant: That's 6.] ← LEARNS from this
```

The model sees the full conversation but only updates its weights based on the assistant's responses.

System messages such as “You are a math tutor” are also treated as context, not training targets.

Modern chat templates handle this automatically, but understanding the pattern helps when customizing data or debugging masked spans.

</br>

Beyond instruction tuning, the same idea powers other fine-tuning setups:

- In **code generation**, loss is computed only on the generated code, not the problem statement.
- In **fill-in-the-middle (FIM)** tasks, only the missing region contributes to loss.
- In **structured or JSON-style outputs**, schema keys are masked, while value fields remain unmasked.

No matter the task, the principle never changes:\
**decide which tokens should influence learning — and ignore the rest.**

---

# How Masking is Implemented in Practice

By now, you know what masking does — it tells the model which tokens to learn from.\
So how do you implement it in real fine-tuning workflows?

Most of the time, you don’t.\
Modern frameworks like **Hugging Face TRL** and **Axolotl** handle masking automatically through **chat templates** — predefined rules that mark where user, assistant, and system turns begin and end.

A single call to the tokenizer formats the entire conversation correctly:

```python
formatted = tokenizer.apply_chat_template(conversation, tokenize=False)
```

Once your data follows this format, the training framework applies **assistant-only masking** under the hood.\
You rarely need to touch it yourself — your main responsibility is making sure your dataset follows the correct role structure and separators.

</br>

Of course, there are exceptions.\
In custom or experimental setups — for instance, unusual conversation roles, structured outputs, or multimodal data — you might need to apply masking manually.\
Here’s a minimal example showing how that works:

```python
def apply_assistant_masking(input_ids, labels, assistant_start_token):
    masked = labels.clone()
    start = (input_ids == assistant_start_token).nonzero(as_tuple=True)[0]
    if len(start) > 0:
        masked[:start[0]] = -100  # Mask everything before the assistant's response
    return masked
```

This function ensures that only tokens after the assistant marker contribute to loss.

</br>

In modern SFT workflows:

- **95 % of the time**, masking is fully automatic when you use chat templates or tools like TRL’s `SFTTrainer` or Axolotl configs.
- **5 % of the time**, you’ll handle it manually — for nonstandard formats, multimodal data, or research experiments.

The goal of this lesson isn’t to make you hand-code masks; it’s to make you recognize when masking fails and know how to fix it.

---

# Debugging Masking Issues

Masking errors are the #1 cause of strange fine-tuning behavior. Here's how to spot and fix them:

**Symptom 1: The model echoes the user's input**

```txt
User: What is the capital of France?
Assistant: Where is it located?  What is its population?
```

**Diagnosis:** User turns aren't masked. The model learned to predict the user's text.\
**Fix:** Verify your chat template applies masking correctly to user roles.

**Symptom 2: Loss doesn't decrease**\
**Diagnosis:** All tokens might be masked (all `-100`), so there's nothing to learn from.\
**Fix:** Check that assistant responses are NOT masked — verify labels contain actual token IDs in those positions.

**Symptom 3: Model generates system prompts in responses**

```txt
Model: You are a helpful assistant. The answer is 4.
```

**Diagnosis:**  System messages aren't being masked.\
Fix: Ensure system role tokens are set to -100 in labels.

---

# Wrap-Up: Selective Learning in Practice

Assistant-only masking is a small detail with huge impact.

By controlling which tokens contribute to loss, masking ensures the model learns exactly the behavior you want — generating helpful assistant responses rather than echoing user inputs.

Understanding masking helps you:

- Debug strange model behaviors during fine-tuning
- Verify your training data is formatted correctly
- Adapt masking strategies for custom use cases

**What's next:** Now that you understand how models learn selectively from training data, we need to address a practical concern: **how that data is represented in memory.**

In the next lesson, you'll learn about **numerical precision formats** — FP32, FP16, BF16, and quantization — a core concept you need to understand before we explore LoRA and quantized LoRA (QLoRA) in upcoming lessons.

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Tokenization and Padding](./05-tokenization-and-padding-preparing-text-data-for-llm.md)

➡️ [Next - Data Types in Deep Learning](./07-data-types-in-deep-learning-fp32-fp16-bf16-int8-int4.md)

---

<br>
<br>

## Resources

- [Week 2 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week2)

---

[⬅️ Previous: Tokenization and Padding: Preparing Text Data for LLM Training](./05-tokenization-and-padding-preparing-text-data-for-llm.md) · [📚 Contents](../README.md) · [Next: Data Types in Deep Learning: FP32, FP16, BF16, INT8, INT4 Explained ➡️](./07-data-types-in-deep-learning-fp32-fp16-bf16-int8-int4.md)
