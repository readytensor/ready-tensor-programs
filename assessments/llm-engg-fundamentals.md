<!-- Generated from Ready Tensor assessment llm-engg-fundamentals. Edit the converter, not this file. -->

# LLM Engineering Fundamentals Quiz

[⬅️ All quizzes](./README.md) · Program: [LLM Engineering and Deployment](../programs/4-llm-engineering-and-deployment/README.md)

Test your understanding of language model architectures, fine-tuning approaches, and model evaluation.

- This quiz covers foundational concepts in LLM architectures, fine-tuning approaches, model evaluation, and development tools
- Aim for 80% or higher to demonstrate strong understanding
- Takes approximately 5-7 minutes

**How to use it:** answer each question yourself, then open **Show answer** to check. There are 22 questions.

---

### 1. Which architecture type is used by modern LLMs like GPT-4, Claude, and LLaMA?

_LLM Architectures & Model Types_

- **A.** Encoder-only
- **B.** Encoder-Decoder
- **C.** Decoder-only
- **D.** Dynamic Transformer

<details>
<summary>Show answer</summary>

**Answer: C.** Decoder-only

Modern LLMs like GPT-4, Claude, and LLaMA use decoder-only transformer architectures, which are optimized for autoregressive text generation (predicting the next token).

</details>

### 2. What is the primary strength of encoder-only models like BERT?

_LLM Architectures & Model Types_

- **A.** Text generation and conversation
- **B.** Text translation and summarization
- **C.** Natural language understanding and classification
- **D.** Creative writing (such as for children's books and TV shows)

<details>
<summary>Show answer</summary>

**Answer: C.** Natural language understanding and classification

Encoder-only models excel at understanding and classification tasks because they process text bidirectionally, seeing the full context at once.

</details>

### 3. Which of the following best describes decoder-only models?

_LLM Architectures & Model Types_

- **A.** They process text bidirectionally, seeing the full context at once
- **B.** They generate text one token at a time, left to right
- **C.** They use both encoder and decoder components for sequence transformation
- **D.** They are primarily used for classification tasks

<details>
<summary>Show answer</summary>

**Answer: B.** They generate text one token at a time, left to right

Decoder-only models generate text autoregressively—one token at a time from left to right. They only see previous tokens when predicting the next one.

</details>

### 4. What is the main reason decoder-only models dominate modern LLM engineering?

_LLM Architectures & Model Types_

- **A.** They are the oldest and most established architecture
- **B.** They offer versatility, scalability, and ecosystem maturity
- **C.** They require less compute than other architectures
- **D.** They are only available through APIs

<details>
<summary>Show answer</summary>

**Answer: B.** They offer versatility, scalability, and ecosystem maturity

Decoder-only models dominate because they offer versatility, scalability, and a mature ecosystem of tools and frameworks.

</details>

### 5. Which training variant is ideal as a starting point for fine-tuning because it already understands conversational intent?

_LLM Architectures & Model Types_

- **A.** Base model
- **B.** Instruct model
- **C.** Reasoning model
- **D.** Fine-tuned model

<details>
<summary>Show answer</summary>

**Answer: B.** Instruct model

Instruct models have been trained to follow instructions and understand conversational patterns, making them ideal starting points for fine-tuning.

</details>

### 6. What happens when you ask a question to a base model (before instruction tuning)?

_LLM Architectures & Model Types_

- **A.** It answers the question directly
- **B.** It tries to continue your text rather than answer you
- **C.** It refuses to respond
- **D.** It generates random text

<details>
<summary>Show answer</summary>

**Answer: B.** It tries to continue your text rather than answer you

Base models are trained on next-token prediction without understanding conversational intent. When you ask a question, they tend to continue the text instead of directly answering.

</details>

### 7. Which of the following is a characteristic of reasoning models?

_LLM Architectures & Model Types_

- **A.** They generate responses faster than standard chat models
- **B.** They provide explanations or intermediate steps when solving problems
- **C.** They rely on external knowledge bases for improved factual accuracy
- **D.** They are exclusively trained on advanced scientific and mathematical text

<details>
<summary>Show answer</summary>

**Answer: B.** They provide explanations or intermediate steps when solving problems

Reasoning models show their intermediate steps or chains of thought before giving a final answer, improving transparency and reasoning accuracy.

</details>

### 8. What is the key difference between frontier models and open-weight models?

_LLM Architectures & Model Types_

- **A.** Frontier models are larger in size
- **B.** Frontier models are accessed via API, while open-weight models can be downloaded and run locally
- **C.** Open-weight models are always free
- **D.** Frontier models are only used for research

<details>
<summary>Show answer</summary>

**Answer: B.** Frontier models are accessed via API, while open-weight models can be downloaded and run locally

Frontier models (like GPT-4, Claude) are accessed only via API, while open-weight models (like LLaMA, Mistral) can be downloaded and fine-tuned locally.

</details>

### 9. When should you use RAG (Retrieval-Augmented Generation) instead of fine-tuning?

_Fine-Tuning Approaches & Methods_

- **A.** When you need the model to permanently learn new behaviors or skills
- **B.** When the information the model needs to reference is updated regularly
- **C.** When you only have a small number of training examples available
- **D.** When you need highly consistent, repeatable outputs for a fixed task

<details>
<summary>Show answer</summary>

**Answer: B.** When the information the model needs to reference is updated regularly

RAG is ideal when your data changes frequently and you need dynamic, up-to-date responses without retraining the model.

</details>

### 10. What is the primary advantage of prompt engineering?

_Fine-Tuning Approaches & Methods_

- **A.** It permanently changes the model's weights
- **B.** It's cheap, instant, and iterative
- **C.** It requires large datasets
- **D.** It works better than fine-tuning for all tasks

<details>
<summary>Show answer</summary>

**Answer: B.** It's cheap, instant, and iterative

Prompt engineering is cheap, fast, and iterative—you can achieve strong results without retraining or altering model weights.

</details>

### 11. When is fine-tuning the most appropriate approach?

_Fine-Tuning Approaches & Methods_

- **A.** When you can achieve 90% of your goal with good prompting
- **B.** When you have limited data (less than a few hundred examples)
- **C.** When you want consistent, repeatable output for specialized tasks and need the model to understand domain-specific language
- **D.** When you're under tight deadlines or budget constraints

<details>
<summary>Show answer</summary>

**Answer: C.** When you want consistent, repeatable output for specialized tasks and need the model to understand domain-specific language

Fine-tuning is best when you need consistent, repeatable outputs or domain-specific understanding that prompting alone can't achieve.

</details>

### 12. What is the most critical consideration when preparing data for LLM fine-tuning?

_Fine-Tuning Approaches & Methods_

- **A.** Prioritizing examples that closely match the desired task and response style
- **B.** Using a large dataset of at least tens of thousands of samples to ensure statistical diversity during training
- **C.** Ensuring text is grammatically correct and well-formatted for tokenization
- **D.** Mixing data from varied domains such as sports, technology, politics, etc. to improve generalization

<details>
<summary>Show answer</summary>

**Answer: A.** Prioritizing examples that closely match the desired task and response style

Fine-tuning amplifies patterns in your dataset. High-quality, well-structured, and representative examples are essential, since the model learns directly from them.

</details>

### 13. In which scenario would frontier model fine-tuning (via API providers) be the most appropriate choice?

_Fine-Tuning Approaches & Methods_

- **A.** When you need complete control over model architecture and weights
- **B.** When you operate in a regulated industry such as healthcare or financial services
- **C.** When you want to rapidly test if fine-tuning improves your use case
- **D.** When you need to inspect model internals and modify the training loop

<details>
<summary>Show answer</summary>

**Answer: C.** When you want to rapidly test if fine-tuning improves your use case

Frontier model fine-tuning is useful for rapid testing and prototyping without managing compute infrastructure.

</details>

### 14. Which approach gives you the most control and transparency in fine-tuning?

_Fine-Tuning Approaches & Methods_

- **A.** Frontier models with managed frameworks
- **B.** Open-weight models with custom code
- **C.** Frontier models with custom code
- **D.** Open-weight models with managed frameworks

<details>
<summary>Show answer</summary>

**Answer: B.** Open-weight models with custom code

Open-weight models with custom code give you complete control—every part of training can be inspected or modified.

</details>

### 15. What does Chatbot Arena measure that static benchmarks don't?

_Model Selection & Evaluation_

- **A.** How LLMs perform when conversing with each other
- **B.** How quickly models generate responses in production environments
- **C.** How models feel to use - clarity, tone, and helpfulness
- **D.** How efficiently models use memory during inference

<details>
<summary>Show answer</summary>

**Answer: C.** How models feel to use - clarity, tone, and helpfulness

Chatbot Arena evaluates models based on human preferences—helpfulness, tone, and clarity—capturing qualitative aspects that static benchmarks miss.

</details>

### 16. When selecting a model for a code assistant application, which of the following benchmarks provides the most relevant evaluation? (You can look up what these specific benchmarks measure if needed.)

_Model Selection & Evaluation_

- **A.** MMLU
- **B.** HumanEval
- **C.** TruthfulQA
- **D.** HellaSwag

<details>
<summary>Show answer</summary>

**Answer: B.** HumanEval

HumanEval evaluates a model's ability to generate correct Python code from descriptions—making it the primary coding benchmark.

</details>

### 17. What are best practices when using leaderboards to select models?

_Model Selection & Evaluation_

- **A.** Check per-task breakdowns to find models that excel at your specific task
- **B.** Recognize that small score differences may not represent meaningful improvements
- **C.** Consider deployment constraints and validate performance on your own data
- **D.** All of the above

<details>
<summary>Show answer</summary>

**Answer: D.** All of the above

Effective leaderboard use means checking per-task scores, ignoring tiny differences, and validating models with your own data and constraints.

</details>

### 18. Which evaluation toolkit is commonly used for LLM benchmarking, including by Hugging Face for many leaderboards?

_Model Selection & Evaluation_

- **A.** guardrails
- **B.** lm-evaluation-harness
- **C.** PyTorch
- **D.** transformers-eval

<details>
<summary>Show answer</summary>

**Answer: B.** lm-evaluation-harness

The lm-evaluation-harness (lm-eval) is the industry-standard toolkit for reproducible evaluation of large language models.

</details>

### 19. What is the main advantage of using Google Colab for LLM development?

_Development Environment & Tools_

- **A.** It provides permanent storage for all your files
- **B.** It gives you free GPU access with no installation hassles and instant setup
- **C.** It only works with small models
- **D.** It requires local CUDA installation

<details>
<summary>Show answer</summary>

**Answer: B.** It gives you free GPU access with no installation hassles and instant setup

Colab provides free GPU access with no setup, removing the hardware barrier for quick experimentation.

</details>

### 20. How do you typically install a package in Google Colab?

_Development Environment & Tools_

- **A.** Using conda install
- **B.** Using pip install with the `!` prefix to run shell commands
- **C.** Packages are pre-installed and cannot be changed
- **D.** Using apt-get install

<details>
<summary>Show answer</summary>

**Answer: B.** Using pip install with the `!` prefix to run shell commands

In Colab, prefixing a command with `!` runs it in the shell. Use `!pip install` to add dependencies.

</details>

### 21. What happens to installed packages when a Colab session ends?

_Development Environment & Tools_

- **A.** They are permanently saved
- **B.** They persist across sessions
- **C.** They disappear because each session is ephemeral
- **D.** They are saved to Google Drive automatically

<details>
<summary>Show answer</summary>

**Answer: C.** They disappear because each session is ephemeral

Colab sessions are ephemeral—packages are lost after runtime ends, so you need to reinstall them each time.

</details>

### 22. What is the best practice for managing dependencies in Colab?

_Development Environment & Tools_

- **A.** Install packages in every cell as needed
- **B.** Keep all installations in a setup cell at the top of your notebook
- **C.** Never install new packages
- **D.** Install packages only at the end

<details>
<summary>Show answer</summary>

**Answer: B.** Keep all installations in a setup cell at the top of your notebook

Keep all installs in a setup cell at the top—it ensures reproducibility and easy reinitialization after session resets.

</details>

---

## How did you do?

The suggested passing score is 80%.

**Excellent Work!**  
You've mastered the Unit 1 concepts. You're ready to move forward to hands-on fine-tuning.

**Good Job - You Pass!**  
You have a solid understanding of the foundational concepts. Review any missed questions before proceeding.

- Review the lessons covering questions you missed
- Make sure you understand the key differences between model types and fine-tuning approaches

**Additional Review Needed**  
You're close! Review the Unit 1 materials focusing on areas where you struggled, then retake the quiz.

- Re-watch videos for lessons covering your missed questions
- Focus on understanding model architectures and when to use different fine-tuning approaches
- Review the benchmark evaluation lesson
- Make sure you're comfortable with Google Colab basics

**Let's Review Unit 1 Together**  
Take time to thoroughly review the Unit 1 materials. These concepts are foundational for everything ahead.

- Revisit all Unit 1 lessons systematically
- Take notes on key concepts: decoder-only models, base vs instruct models, RAG vs fine-tuning
- Practice in Google Colab following the hands-on exercises
- Join the Discord community to ask questions
- Retake the quiz once you've reviewed the material
