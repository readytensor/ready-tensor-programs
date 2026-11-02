<!-- Generated from Ready Tensor lesson r80KXnQ17pRR. Edit the converter, not this file. -->

# Tokenization and Padding: Preparing Text Data for LLM Training

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 2 - Supervised Fine-Tuning Building Blocks](./README.md) · Lesson 5 of 10  
**Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-wk2-l4-tokenization-padding-masking.webp](./images/05-llmed-wk2-l4-tokenization-padding-masking.webp)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ Previous - Dataset Preparation for LLM Fine-Tuning

➡️ [Next - Instruction Fine-Tuning in LLMs](./06-instruction-fine-tuning-in-llms-assistant-only-masking.md)

---

<br>
<br>

> [!NOTE]
>
> **From Words to Tensors: The Hidden Step Before Fine-Tuning**
>
> Before you can fine-tune a model, you need to speak its language — numbers.
>
> </br>
>
> Language models don’t read sentences; they process **tokens** — small subword units that represent pieces of meaning.
>
> </br>
>
> But once you’ve turned text into tokens, another challenge appears: every sentence has a different length. Models train in batches, which means all sequences must line up. That’s where **padding** comes in — to make sequences uniform.
>
> Once you introduce padding, though, you create a new problem: the model might learn from filler tokens instead of real content. That's why we need **attention masks** — they tell the model which tokens are real and which to ignore.
>
> </br>
>
> In this lesson, you’ll see how **tokenization**, **padding**, and **attention masking** work together to convert raw text into the structured numerical format that every large language model needs before it can learn anything.

---

# From Text to Tokens

Language models can’t read like humans — they interpret text through numbers.\
Each word, subword, or symbol is turned into a **token ID**, a unique integer that represents a fragment of meaning.

Take this simple exchange:

```txt
User: What's the capital of France?
Assistant: The capital of France is Paris.
```

Before a model can learn from it, each part must pass through a preprocessing pipeline:

1. **Tokenization** — break text into small, meaningful units (tokens).
2. **Conversion** — map tokens to numerical IDs.
3. **Padding and masking** — make sequences the same length for batch processing while telling the model what to ignore.

This transformation — from messy human text to ordered numeric tensors — is the foundation of every fine-tuning workflow.

---

# How Tokenization Works

The simplest way to split text might seem obvious: separate by spaces. But that approach quickly fails when faced with contractions (“don’t”), compound terms (“state-of-the-art”), or new words like “ChatGPT.”

Tokenization solves this by breaking language into smaller, reusable pieces the model can recombine. Over the years, this evolved from **word-level** to **character-level** to **subword-level** tokenization — the standard in modern LLMs.

| Approach            | Example                                                                                | Strength                             | Limitation                                   |
| :------------------ | :------------------------------------------------------------------------------------- | :----------------------------------- | :------------------------------------------- |
| **Word-Level**      | “The capital of France is Paris.” → \[“The”, “capital”, “of”, “France”, “is”, “Paris”] | Intuitive and readable               | Huge vocabulary, can’t handle unseen words   |
| **Character-Level** | → \[“T”, “h”, “e”, “ ”, “c”, “a”, “p”, “i”, “t”, “a”, “l”, …]                          | Can represent anything               | Too granular and inefficient                 |
| **Subword-Level**   | → \[“The”, “▁cap”, “ital”, “▁of”, “▁France”, “▁is”, “▁Par”, “is”]                      | Handles new words using known chunks | None significant — this is the default today |

Subword tokenization hits the balance between flexibility and efficiency.\
It keeps the vocabulary manageable (usually 30k–50k tokens) while allowing unknown words to be expressed as combinations of familiar parts.\
For example, “unbelievable” becomes `[“un”, “believ”, “able”]` — the model already knows each part, so it can generalize to new words instantly.

---

<h2>Video Walkthrough: Understanding Tokenization in Large Language Models</h2>

In this video, you’ll learn how tokenization transforms plain text into token IDs — the numeric form that LLMs like LLaMA and Mistral use for training and inference.\
We’ll look at real examples using Hugging Face tokenizers and see why sticking to the right tokenizer is essential for accurate results.

[![Watch on YouTube: Title](https://img.youtube.com/vi/E6S99jQd_2A/hqdefault.jpg)](https://www.youtube.com/watch?v=E6S99jQd_2A)

---

<h2>Video Walkthrough: Understanding Special Tokens and Chat Templates in LLMs</h2>

In this video, you’ll explore how **special tokens** — such as BOS, EOS, PAD, and UNK — give structure to text inside large language models.\
You’ll also see how **instruction-tuned models** like LLaMA use **chat templates** to format user–assistant conversations, and how Hugging Face’s `apply_chat_template()` method converts dialogue into model-ready input.

[![Watch on YouTube: Title](https://img.youtube.com/vi/WQLdiWNYxnI/hqdefault.jpg)](https://www.youtube.com/watch?v=WQLdiWNYxnI)

---

## Subword Tokenization in Action

Let’s test it on something messy:

```txt
Unknown text: "ChatGPT-4.5-turbo-ultra-mega-awesome"
```

A word-level tokenizer fails immediately — it’s never seen that “word.”\
A character-level tokenizer expands it into 30+ symbols.\
A subword tokenizer breaks it down intelligently:

```txt
["Chat", "GPT", "-", "4", ".", "5", "-", "turbo", "-", "ultra", "-", "mega", "-", "awesome"]
```

By combining known fragments, the model can “read” even new or domain-specific terms without confusion.

---

<h2>Video Walkthrough: How OpenAI Tokenization Works</h2>

In this video, you’ll see how GPT models tokenize text into subword pieces, why words like “overperformance” or “misinterpretation” get split into multiple tokens, and how this design helps reduce vocabulary size and improve model efficiency.\
You’ll also learn to use OpenAI’s tiktoken library to inspect and count tokens — a must-know for anyone working with GPT APIs.

[![Watch on YouTube: Title](https://img.youtube.com/vi/XQcvWC4Gxrs/hqdefault.jpg)](https://www.youtube.com/watch?v=XQcvWC4Gxrs)

---

## Implementing Tokenization with Hugging Face

Tokenization in practice is straightforward with Hugging Face:

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.2-1B")
text = "What's the capital of France?"

tokens = tokenizer.tokenize(text)
ids = tokenizer.encode(text)
decoded = tokenizer.decode(ids)

print(tokens)
print(ids)
print(decoded)
```

Output:

```txt
['What', "'s", 'Ġthe', 'Ġcapital', 'Ġof', 'ĠFrance', '?']
[128000, 3923, 596, 279, 6864, 315, 9822, 30]
<|begin_of_text|>What's the capital of France?
```

Every tokenizer also defines **special tokens** that mark important boundaries:

```python
print(tokenizer.bos_token)  # <s> (Beginning of sequence)
print(tokenizer.eos_token)  # </s> (End of sequence)
print(tokenizer.pad_token)  # <pad> (Padding)
print(tokenizer.unk_token)  # <unk> (Unknown)
```

These help the model understand where sequences start and end, or when padding is added.

---

# Padding and Batching: Keeping Sequences Aligned

Now that we can turn text into numbers, there’s one more challenge:\
different sentences produce different sequence lengths. Models process data in **batches**, but all examples in a batch must have the same shape.

That’s where **padding** comes in.\
Padding adds a special token — usually `<pad>` — to shorter sequences so they match the length of the longest one.

Example:

```txt
"Hi!" → [1, 2345, 3]
"What's the weather like?" → [1, 456, 78, 901, 234, 567, 8, 3]
```

After padding (to match length 8):

```txt
"Hi!" → [1, 2345, 3, 0, 0, 0, 0, 0]
```

Padding doesn’t add meaning — it just fills the space so the GPU can process batches efficiently.

Two main strategies exist:

- **Right Padding (default)**: Add padding tokens to the end — ideal for most training tasks.
- **Left Padding**: Add to the beginning — used during generation, when the model predicts tokens sequentially from right to left.

---

<h2>Video Walkthrough: Padding and Attention Masks in Large Language Models</h2>

In this video, you’ll learn how padding and attention masks make it possible for large language models to handle multiple sentences in a batch.\
We’ll go step-by-step through how Hugging Face tokenizers pad input sequences, generate attention masks, and ensure that models only focus on real tokens during training.

[![Watch on YouTube: Title](https://img.youtube.com/vi/fwI_tVHcg4Q/hqdefault.jpg)](https://www.youtube.com/watch?v=fwI_tVHcg4Q)

---

# Attention Masks: Telling the Model What to Ignore

Padding introduces a new issue:\
the model can’t tell which tokens are real and which are just filler.

That’s where **attention masks** come in — binary arrays marking real tokens as `1` and padding tokens as `0`.

Example:

```txt
Input IDs:     [1, 2345, 3, 0, 0]
Attention Mask: [1, 1, 1, 0, 0]
```

This mask ensures the model:

- Focuses on real tokens during training
- Ignores padding entirely
- Doesn’t distort the loss function or gradients

You can generate padded and masked batches automatically:

```python
result = tokenizer(
    ["Hello world!", "How are you doing today?"],
    padding=True,
    return_tensors="pt",
    return_attention_mask=True
)

print(result["input_ids"])
print(result["attention_mask"])
```

Without the attention mask, padding tokens would incorrectly influence the model’s learning — a small mistake that can lead to large training instability.

---

# Best Practices and Common Pitfalls

Even small preprocessing mistakes can cause silent issues during fine-tuning.\
Keep these rules in mind:

✅ **Use the same tokenizer for training and inference**\
Different tokenizers = different vocabularies = mismatched tokens.

✅ **Always define a pad token**\
Some models (like GPT-2) don’t include one by default:

```python
if tokenizer.pad_token is None:
    tokenizer.pad_token = tokenizer.eos_token
```

✅ **Always pass `attention_mask`**\
If you don’t, your model will compute loss on padding tokens — and learn noise.

✅ **Watch padding direction**\
Right padding for training, left padding for generation.

---

# What’s Next

You now understand how text becomes model input — from subword tokenization to batch-aligned tensors with padding and attention masks.

Next, we’ll explore how models decide **which tokens to actually learn from** during training through **label shifting and masking** — the final link between raw text and fine-tuning behavior.

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ Previous - Dataset Preparation for LLM Fine-Tuning

➡️ [Next - Instruction Fine-Tuning in LLMs](./06-instruction-fine-tuning-in-llms-assistant-only-masking.md)

---

<br>
<br>

## Resources

- [Week 2 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week2)

---

[⬅️ Previous: Dataset Preparation for LLM Fine-Tuning: Formats and Best Practices](./04-dataset-preparation-for-llm-fine-tuning-formats-and-best.md) · [📚 Contents](../README.md) · [Next: Instruction Fine-Tuning in LLMs: Assistant-Only Masking Explained ➡️](./06-instruction-fine-tuning-in-llms-assistant-only-masking.md)
