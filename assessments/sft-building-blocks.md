<!-- Generated from Ready Tensor assessment sft-building-blocks. Edit the converter, not this file. -->

# Supervised Fine-Tuning Building Blocks Quiz

[⬅️ All quizzes](./README.md) · Program: [LLM Engineering and Deployment](../programs/4-llm-engineering-and-deployment/README.md)

Test your knowledge of the basics of supervised fine-tuning of LLMs.

- Topics covered: masking, tokenization, quantization, and parameter-efficient fine-tuning
- Takes 7-10 minutes - passing score is 80%
- Covers content from Unit 2 of LLM Engineering and Deployment Program

**How to use it:** answer each question yourself, then open **Show answer** to check. There are 29 questions.

---

### 1. What is the core training objective during supervised fine-tuning (SFT) of LLMs?

_Training Fundamentals_

- **A.** Next-token prediction
- **B.** Sequence translation
- **C.** Reinforcement policy optimization
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** Next-token prediction

During SFT, LLMs are trained to predict the next token given previous context in structured instruction-response pairs.

</details>

### 2. What does cross-entropy loss measure during language model training?

_Training Fundamentals_

- **A.** The count of matching tokens between predicted and actual text
- **B.** The difference between predicted and actual token probabilities
- **C.** Tokenization speed
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: B.** The difference between predicted and actual token probabilities

Cross-entropy measures how well predicted token probabilities match the true next token.

</details>

### 3. Why is masking used during fine-tuning?

_Training Fundamentals_

- **A.** To increase vocabulary size
- **B.** To speed up data loading
- **C.** To prevent certain tokens from contributing to loss
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: C.** To prevent certain tokens from contributing to loss

Masking ensures certain tokens—such as user prompts—do not contribute to loss.

</details>

### 4. In instruction fine-tuning, which tokens should contribute to the loss?

_Training Fundamentals_

- **A.** User query tokens
- **B.** Assistant response tokens only
- **C.** System prompt tokens only
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: B.** Assistant response tokens only

Only assistant response tokens should contribute to loss; user and system tokens must be masked out.

</details>

### 5. How does Supervised Fine-Tuning (SFT) differ from pretraining?

_Training Fundamentals_

- **A.** SFT trains models from scratch
- **B.** Pretraining uses only assistant responses
- **C.** SFT uses task-specific structured labeled data
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: C.** SFT uses task-specific structured labeled data

SFT uses structured datasets for specific tasks, whereas pretraining uses broad corpora.

</details>

### 6. What dataset structure is used in the Alpaca format?

_Tokenization & Masking_

- **A.** Instruction / input / output
- **B.** Image-caption pairs
- **C.** Question / context / answer
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** Instruction / input / output

Alpaca-style datasets consist of instruction, input, and output fields.

</details>

### 7. What does tokenization do?

_Tokenization & Masking_

- **A.** Merges model layers
- **B.** Removes all punctuation
- **C.** Converts text into subword units and IDs
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: C.** Converts text into subword units and IDs

Tokenization converts raw text into subword units represented as integer IDs.

</details>

### 8. Why is padding required when batching sequences?

_Tokenization & Masking_

- **A.** To ensure all sequences in a batch are equal length
- **B.** To increase data size if the dataset is too small
- **C.** To improve attention scores
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** To ensure all sequences in a batch are equal length

Padding ensures all sequences in a batch have identical length for efficient parallel processing.

</details>

### 9. What does an attention mask control?

_Tokenization & Masking_

- **A.** Which tokens are visible to the model during training
- **B.** How many layers are trained
- **C.** The vocabulary size
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** Which tokens are visible to the model during training

Attention masks indicate which tokens are valid vs. padding so the model ignores padded positions.

</details>

### 10. Which value does PyTorch use to ignore tokens in loss?

_Tokenization & Masking_

- **A.** –100
- **B.** 0
- **C.** –1
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** –100

`ignore_index=-100` ensures masked tokens do not contribute to cross-entropy loss.

</details>

### 11. What happens if user tokens are not masked out?

_Tokenization & Masking_

- **A.** The model may learn to repeat or mimic user messages
- **B.** The model may refuse to generate outputs
- **C.** The model will ignore EOS tokens
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** The model may learn to repeat or mimic user messages

If user tokens contribute to loss, the model will learn to repeat user inputs.

</details>

### 12. What is quantization?

_Quantization & Memory Optimization_

- **A.** Lowering model parameters' precision to save memory
- **B.** Increasing input sequence length
- **C.** Expanding the embedding matrix
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** Lowering model parameters' precision to save memory

Quantization converts model parameters to lower-precision formats such as INT8 or INT4 to reduce memory and improve efficiency.

</details>

### 13. Which datatype is most memory-efficient for model parameters?

_Quantization & Memory Optimization_

- **A.** INT4
- **B.** FP16
- **C.** BF16
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** INT4

Among common datatypes, INT4 provides the highest memory efficiency.

</details>

### 14. Which datatype offers the best balance of stability and memory efficiency for fine-tuning?

_Quantization & Memory Optimization_

- **A.** FP32
- **B.** BF16
- **C.** INT4
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: B.** BF16

BF16 provides numerical stability similar to FP32 but with half the memory footprint.

</details>

### 15. What is the benefit of blockwise quantization?

_Quantization & Memory Optimization_

- **A.** Higher accuracy via local scaling
- **B.** Eliminates padding
- **C.** Reduces tokenizer memory
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** Higher accuracy via local scaling

Blockwise quantization uses local scaling within small blocks of weights, preserving accuracy.

</details>

### 16. What does double quantization compress?

_Quantization & Memory Optimization_

- **A.** All 64-bit floating point values
- **B.** The quantization metadata
- **C.** The attention mask
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: B.** The quantization metadata

Double quantization compresses quantization metadata such as scales and zero-points.

</details>

### 17. What is NF4?

_Quantization & Memory Optimization_

- **A.** A normalization technique for text preprocessing
- **B.** A gradient clipping method
- **C.** A 4-bit quantization format optimized for neural network parameters
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: C.** A 4-bit quantization format optimized for neural network parameters

NF4 is a 4-bit quantization format designed specifically for neural network parameters.

</details>

### 18. What is the main advantage of LoRA?

_LoRA & Parameter-Efficient Fine-Tuning_

- **A.** Only a small number of parameters are updated
- **B.** It merges checkpoints automatically
- **C.** It improves text generation speed
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** Only a small number of parameters are updated

LoRA trains only small low-rank adapter matrices, significantly reducing trainable parameters.

</details>

### 19. What is the key distinction between LoRA and QLoRA?

_LoRA & Parameter-Efficient Fine-Tuning_

- **A.** QLoRA stores base weights in 4-bit precision
- **B.** LoRA trains all parameters
- **C.** QLoRA removes the need for adapters
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** QLoRA stores base weights in 4-bit precision

QLoRA stores base weights in 4-bit precision to drastically reduce memory usage.

</details>

### 20. What are typical LoRA ranks used in practice?

_LoRA & Parameter-Efficient Fine-Tuning_

- **A.** 1 or 2
- **B.** 8 or 16
- **C.** 1024 or 2048
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: B.** 8 or 16

Common LoRA ranks are 8 or 16, balancing expressiveness and efficiency.

</details>

### 21. What is the purpose of the alpha parameter in LoRA?

_LoRA & Parameter-Efficient Fine-Tuning_

- **A.** To scale LoRA updates proportionate to rank
- **B.** To control the number of training epochs
- **C.** To set the initial learning rate
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** To scale LoRA updates proportionate to rank

Alpha scales the LoRA updates proportionally to rank (alpha/r), ensuring consistent update magnitudes across different rank configurations.

</details>

### 22. Which transformer modules are most commonly targeted for LoRA adaptation?

_LoRA & Parameter-Efficient Fine-Tuning_

- **A.** Embedding and normalization layers
- **B.** Query, key, value, and output projections
- **C.** Only the final classification head
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: B.** Query, key, value, and output projections

Query, key, value, and output projection layers (q_proj, k_proj, v_proj, o_proj) in attention blocks are the standard LoRA targets.

</details>

### 23. What is the goal of parameter-efficient fine-tuning?

_LoRA & Parameter-Efficient Fine-Tuning_

- **A.** Enable training large models on limited hardware
- **B.** Remove positional embeddings
- **C.** Add more transformer layers
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** Enable training large models on limited hardware

PEFT methods like LoRA enable fine-tuning large models on modest hardware by training only small subsets of parameters.

</details>

### 24. Which framework applies assistant-only masking automatically?

_Training Techniques & Best Practices_

- **A.** Scikit-learn
- **B.** Hugging Face TRL
- **C.** TensorFlow Serving
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: B.** Hugging Face TRL

Hugging Face TRL handles automatic masking through chat templates.

</details>

### 25. What purpose do chat templates serve?

_Training Techniques & Best Practices_

- **A.** Increase tokenizer speed
- **B.** Add metadata to model weights
- **C.** Standardize conversation structure and enable correct masking
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: C.** Standardize conversation structure and enable correct masking

Chat templates define conversation roles and enable automatic masking for SFT.

</details>

### 26. What is a risk of incorrect masking in multi-turn data?

_Training Techniques & Best Practices_

- **A.** The model stops generating responses
- **B.** The model predicts tokens outside vocabulary
- **C.** The model may generate user or system prompts
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: C.** The model may generate user or system prompts

If masking is incorrect, the model may learn to generate user or system messages instead of assistant responses.

</details>

### 27. What is teacher forcing?

_Training Techniques & Best Practices_

- **A.** Sampling tokens from model predictions
- **B.** Forcing longer sequences
- **C.** Feeding the ground-truth previous token during training
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: C.** Feeding the ground-truth previous token during training

Teacher forcing uses the true previous token at each step during training, speeding up convergence.

</details>

### 28. What is a key benefit of dynamic padding?

_Training Techniques & Best Practices_

- **A.** Reduces wasted compute by padding only to the longest sequence in the batch
- **B.** Removes the need for attention masks
- **C.** Allows training without batching
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: A.** Reduces wasted compute by padding only to the longest sequence in the batch

Dynamic padding reduces wasted computation by padding only to the longest sequence *within each batch*.

</details>

### 29. What problem does sequence packing solve?

_Training Techniques & Best Practices_

- **A.** Increasing context length
- **B.** Improving vocabulary alignment
- **C.** Reducing padding by placing multiple short examples into one sequence
- **D.** I'm not sure

<details>
<summary>Show answer</summary>

**Answer: C.** Reducing padding by placing multiple short examples into one sequence

Sequence packing reduces padding by placing multiple shorter sequences into a single packed training sequence.

</details>

---

## How did you do?

The suggested passing score is 80%.

**Excellent Work!**  
You've mastered fine-tuning fundamentals. You're ready for advanced techniques and hands-on implementation.

**Good Job - You Pass!**  
You have a solid grasp of fine-tuning concepts. Review any missed questions before proceeding to implementation.

- Review the lessons covering questions you missed
- Make sure you understand masking, tokenization, and loss computation

**Additional Review Needed**  
You're close! Review the Unit 2 materials focusing on areas where you struggled, then retake the quiz.

- Re-watch videos for lessons covering your missed questions
- Focus on understanding LoRA/QLoRA and quantization concepts
- Review the masking and tokenization fundamentals
- Work through the hands-on labs step by step

**Let's Review Unit 2 Together**  
Take time to thoroughly review the Unit 2 materials. These concepts are essential for effective fine-tuning.

- Revisit all Unit 2 lessons systematically
- Take notes on key concepts: masking, LoRA, quantization, loss computation
- Work through the code examples carefully
- Join the Discord community to ask questions
- Retake the quiz once you've reviewed the material
