<!-- Generated from Ready Tensor assessment llm-preassessment. Edit the converter, not this file. -->

# LLM Engineering Pre-Assessment

[⬅️ All quizzes](./README.md) · Program: [LLM Engineering and Deployment](../programs/4-llm-engineering-and-deployment/README.md)

Readiness check for the LLM Engineering & Deployment Certification program.

- This multiple-choice test evaluates your prerequisite knowledge for the program
- Takes 6-8 minutes - your results will show specific preparation recommendations

**How to use it:** answer each question yourself, then open **Show answer** to check. There are 22 questions.

---

### 1. How much Python coding experience do you have?

_Python & Programming Fundamentals · readiness_

- **A.** I have no coding experience in any language
- **B.** Up to 1 year of Python coding experience
- **C.** 1+ years of Python coding experience
- **D.** I have coding experience in other languages but not Python

<details>
<summary>Show answer</summary>

**Answer: C.** 1+ years of Python coding experience

Partly right: B (70 of 100 points), D (30 of 100 points).

This program requires at least 1 year of Python experience to handle the coding demands of LLM engineering work.

</details>

### 2. Which of the following best describes your comfort level with Python classes and object-oriented programming (OOP)?

_Python & Programming Fundamentals · readiness_

- **A.** I regularly write classes with methods, inheritance, and can structure modular code
- **B.** I understand the basics and can work with existing class-based code when needed
- **C.** I haven't worked much with classes but I am aware what they are
- **D.** I'm not familiar with object-oriented programming concepts

<details>
<summary>Show answer</summary>

**Answer: A.** I regularly write classes with methods, inheritance, and can structure modular code

Partly right: B (70 of 100 points), C (30 of 100 points).

Object-oriented programming is essential for structuring ML code and working with frameworks like PyTorch and Hugging Face.

</details>

### 3. You see this code snippet. What is it doing?

_Python & Programming Fundamentals · preferred_

```python
def batch_generator(data, batch_size=32):
    for i in range(0, len(data), batch_size):
        yield data[i:i + batch_size]
```

- **A.** Sorting or filtering data
- **B.** Returning data in chunks/batches using a generator
- **C.** This looks unfamiliar to me
- **D.** Some kind of batching logic - I could figure it out with time

<details>
<summary>Show answer</summary>

**Answer: B.** Returning data in chunks/batches using a generator

Partly right: A (20 of 100 points), D (70 of 100 points).

This function uses a generator to efficiently process data in batches, a common pattern in ML for handling large datasets. Understanding generators is important for efficient data processing.

</details>

### 4. How comfortable are you with command line environments (terminal/bash/command prompt)?

_Python & Programming Fundamentals · readiness_

- **A.** Very comfortable - I regularly use pip, conda, git, and navigate file systems via CLI
- **B.** Somewhat comfortable - I can follow instructions and execute basic commands
- **C.** I prefer GUI tools but can manage simple CLI tasks
- **D.** I haven't used command line tools

<details>
<summary>Show answer</summary>

**Answer: A.** Very comfortable - I regularly use pip, conda, git, and navigate file systems via CLI

Partly right: B (70 of 100 points), C (40 of 100 points), D (10 of 100 points).

Command line proficiency is essential for ML work - installing packages, running training scripts, managing environments, and working with cloud platforms.

</details>

### 5. How comfortable are you with Git and version control?

_Python & Programming Fundamentals · readiness_

- **A.** I'm very comfortable with Git including branching, merging, and resolving conflicts
- **B.** I have experience with common operations (clone, commit, push, pull) but not complex tasks
- **C.** I know what Git is but have minimal hands-on experience
- **D.** I'm not familiar with Git or version control

<details>
<summary>Show answer</summary>

**Answer: A.** I'm very comfortable with Git including branching, merging, and resolving conflicts

Partly right: B (70 of 100 points), C (40 of 100 points).

Git is essential for managing code, collaborating, and tracking changes in ML projects. You'll need it for the capstone projects.

</details>

### 6. How do you typically manage Python dependencies and environments for ML projects?

_Python & Programming Fundamentals · readiness_

- **A.** I use virtual environments (venv, conda, uv) and requirements.txt/environment.yml files
- **B.** I'm familiar with the concept and can set up environments with guidance
- **C.** I usually install packages globally without isolated environments
- **D.** I'm not sure what environment management means

<details>
<summary>Show answer</summary>

**Answer: A.** I use virtual environments (venv, conda, uv) and requirements.txt/environment.yml files

Partly right: B (70 of 100 points), C (30 of 100 points).

Environment management is crucial for reproducible ML work and avoiding dependency conflicts, especially when working with different CUDA and PyTorch versions.

</details>

### 7. Have you written Python code to call an API (using requests, SDKs, or similar)?

_Python & Programming Fundamentals · readiness_

- **A.** Yes, I can do this confidently
- **B.** Yes, I've done this following tutorials or documentation
- **C.** No, but I understand what API calls are
- **D.** No, I'm not familiar with this

<details>
<summary>Show answer</summary>

**Answer: A.** Yes, I can do this confidently

Partly right: B (70 of 100 points), C (30 of 100 points).

API integration skills are essential for working with LLM services and building applications. You'll need to call various APIs throughout the program.

</details>

### 8. What is the primary purpose of a validation dataset in machine learning?

_Machine Learning Fundamentals_

- **A.** To get an unbiased estimate of the model's performance
- **B.** To tune hyperparameters and monitor performance during training
- **C.** To train the model on additional examples
- **D.** I'm not sure what validation datasets are used for

<details>
<summary>Show answer</summary>

**Answer: B.** To tune hyperparameters and monitor performance during training

Understanding train/validation/test splits is fundamental to ML. The validation set is used to tune hyperparameters and monitor training without touching the test set.

</details>

### 9. Which of these scenarios best describes overfitting?

_Machine Learning Fundamentals_

- **A.** Model trains too slowly
- **B.** Model performs poorly on both training and test data
- **C.** Model uses too much memory
- **D.** Model performs well on training data but poorly on unseen data

<details>
<summary>Show answer</summary>

**Answer: D.** Model performs well on training data but poorly on unseen data

Overfitting is a fundamental ML concept. It occurs when a model memorizes training data rather than learning generalizable patterns, resulting in poor performance on new data.

</details>

### 10. Which best describes your experience loading and manipulating data files (CSV, JSON, text files) in Python?

_Machine Learning Fundamentals · readiness_

- **A.** I'm very comfortable loading, cleaning, and transforming data files in Python
- **B.** I can load data files and perform basic operations in Python
- **C.** I've worked with data files in other tools (Excel, SQL, etc.) but not Python
- **D.** I haven't worked with data files in any tool

<details>
<summary>Show answer</summary>

**Answer: A.** I'm very comfortable loading, cleaning, and transforming data files in Python

Partly right: B (70 of 100 points), C (30 of 100 points).

Data handling is essential for preparing training datasets. You'll need to load, clean, and transform data in various formats throughout the program.

</details>

### 11. What is the role of a learning rate in neural network training?

_Deep Learning & Neural Networks_

- **A.** Determines how many neurons in the network to train in one batch
- **B.** Controls how much model weights are updated during each training step
- **C.** Configures CPU/GPU memory allocation to make the model train (learn) faster
- **D.** I'm not familiar with this concept

<details>
<summary>Show answer</summary>

**Answer: B.** Controls how much model weights are updated during each training step

The learning rate controls the step size during gradient descent optimization. It's one of the most important hyperparameters - too high and training is unstable, too low and training is slow.

</details>

### 12. What does 'batch size' refer to in neural network training?

_Deep Learning & Neural Networks_

- **A.** The number of layers in the model
- **B.** The number of training examples processed together in one iteration
- **C.** The total size of the dataset in memory
- **D.** I'm not familiar with this term

<details>
<summary>Show answer</summary>

**Answer: B.** The number of training examples processed together in one iteration

Batch size determines how many examples are processed together before updating weights. It affects training speed, memory usage, and model convergence.

</details>

### 13. Which of the following is NOT an optimizer commonly used in deep learning?

_Deep Learning & Neural Networks_

- **A.** RMSprop
- **B.** Softmax
- **C.** Adam
- **D.** SGD (Stochastic Gradient Descent)

<details>
<summary>Show answer</summary>

**Answer: B.** Softmax

Adam, SGD, and RMSprop are optimization algorithms that update model weights. Softmax is an activation function used for classification, not an optimizer.

</details>

### 14. What is dropout regularization used for?

_Deep Learning & Neural Networks · preferred_

- **A.** Speeding up model inference
- **B.** Reducing overfitting by randomly deactivating neurons during training
- **C.** I haven't encountered this concept
- **D.** Removing outlier data points from the dataset

<details>
<summary>Show answer</summary>

**Answer: B.** Reducing overfitting by randomly deactivating neurons during training

Dropout randomly deactivates neurons during training, forcing the network to learn robust features and preventing over-reliance on specific neurons. This reduces overfitting.

</details>

### 15. Why are Graphical Processing Units (GPUs) commonly used for training deep learning models?

_Deep Learning & Neural Networks · preferred_

- **A.** I'm not sure why GPUs are used
- **B.** They are more efficient for sequential operations that must be processed one step at a time
- **C.** They can perform many mathematical operations in parallel, speeding up training
- **D.** They have more storage capacity than CPUs

<details>
<summary>Show answer</summary>

**Answer: C.** They can perform many mathematical operations in parallel, speeding up training

GPUs excel at parallel processing, which is perfect for the matrix operations in neural networks. They can perform thousands of calculations simultaneously, dramatically speeding up training.

</details>

### 16. You encounter this code block. What does it represent?

_Deep Learning & Neural Networks · preferred_

```python
for epoch in range(num_epochs):
    for batch in dataloader:
        optimizer.zero_grad()
        outputs = model(batch)
        loss = criterion(outputs, labels)
        loss.backward()
        optimizer.step()
```

- **A.** A data preprocessing pipeline
- **B.** A neural network training loop
- **C.** Some kind of iterative process - I could figure out the details if needed
- **D.** This looks completely unfamiliar to me

<details>
<summary>Show answer</summary>

**Answer: B.** A neural network training loop

Partly right: C (70 of 100 points).

This is a standard neural network training loop. It iterates through epochs and batches, computing predictions, calculating loss, computing gradients (backward), and updating weights (optimizer.step).

</details>

### 17. Which of the following best describes your experience with PyTorch?

_Deep Learning & Neural Networks · readiness_

- **A.** I've used PyTorch for building, training, or fine-tuning neural networks
- **B.** I understand basic PyTorch concepts and could follow documentation
- **C.** I've heard of PyTorch but haven't used it
- **D.** I'm not familiar with PyTorch

<details>
<summary>Show answer</summary>

**Answer: A.** I've used PyTorch for building, training, or fine-tuning neural networks

Partly right: B (70 of 100 points), C (30 of 100 points).

PyTorch is the primary framework used in this program. You should be comfortable with basic PyTorch operations, tensors, and model training.

</details>

### 18. Which of the following best describes your experience with Hugging Face 'transformers' library?

_Deep Learning & Neural Networks · readiness_

- **A.** I'm comfortable using it to load models, train/fine-tune them and run inference
- **B.** I've used it a few times following tutorials or examples
- **C.** I'm familiar with what it does but haven't used it hands-on
- **D.** I'm not familiar with Hugging Face 'transformers' library

<details>
<summary>Show answer</summary>

**Answer: A.** I'm comfortable using it to load models, train/fine-tune them and run inference

Partly right: B (70 of 100 points), C (30 of 100 points).

Hugging Face transformers is heavily used throughout the program for loading, fine-tuning, and deploying models. Familiarity with it is strongly recommended.

</details>

### 19. What are word embeddings in NLP?

_NLP & Transformer Concepts_

- **A.** A compression algorithm for reducing text file sizes
- **B.** Keywords inserted within longer text passages for search purposes
- **C.** Numerical vector representations that encode word meanings
- **D.** I'm not sure what these are

<details>
<summary>Show answer</summary>

**Answer: C.** Numerical vector representations that encode word meanings

Word embeddings are vector representations of words that capture semantic meaning. Words with similar meanings have similar vectors, enabling mathematical operations on language.

</details>

### 20. In transformer-based models, what is the primary function of an attention mask?

_NLP & Transformer Concepts · preferred_

- **A.** To hide certain layers during training to avoid overfitting on smaller datasets
- **B.** I am not familiar with attention masks
- **C.** To indicate which input tokens should be considered or ignored to make predictions
- **D.** To encrypt data for privacy reasons

<details>
<summary>Show answer</summary>

**Answer: C.** To indicate which input tokens should be considered or ignored to make predictions

Attention masks tell the model which tokens to pay attention to and which to ignore (like padding tokens). This is crucial for processing variable-length sequences in batches.

</details>

### 21. Which architecture type is predominantly used in modern LLMs like GPT-4 or Llama?

_NLP & Transformer Concepts_

- **A.** Encoder-decoder transformers
- **B.** Dynamic transformers
- **C.** Encoder-only transformers
- **D.** Decoder-only transformers

<details>
<summary>Show answer</summary>

**Answer: D.** Decoder-only transformers

Modern LLMs like GPT-4 and Llama use decoder-only transformer architectures, which are optimized for autoregressive text generation.

</details>

### 22. Which of these is commonly used to measure similarity between text embeddings?

_NLP & Transformer Concepts · preferred_

- **A.** Mean squared error
- **B.** Cross-entropy
- **C.** Cosine similarity
- **D.** I'm not familiar with embedding similarity metrics

<details>
<summary>Show answer</summary>

**Answer: C.** Cosine similarity

Cosine similarity measures the angle between two vectors, making it ideal for comparing embeddings. It's scale-invariant and ranges from -1 to 1, with 1 indicating identical direction.

</details>

---

## How did you do?

The suggested passing score is 70%.

**Outstanding! You're Ready to Excel**  
Excellent knowledge across all prerequisite areas. You're exceptionally well-prepared and will thrive in this program.

**Great Foundation - Ready to Begin**  
You have solid foundational knowledge. You're well-prepared to start this course successfully.

- Continue building on your strong foundation during the program
- Focus on advanced topics to maximize your learning

**Some Preparation Will Help**  
You have good potential! A bit of preparation in key areas will set you up for success in this course.

- Review Python programming fundamentals (classes, generators, APIs)
- Familiarize yourself with PyTorch basics and training loops
- Practice working with Hugging Face Transformers library
- Study transformer architecture and attention mechanisms
- Strengthen your command line and Git skills

**Let's Build Your Foundation**  
This course will be challenging! We recommend preparation to help you get the most out of the experience.

- Start with Python programming basics and OOP concepts
- Learn machine learning fundamentals (overfitting, validation, learning rates)
- Get comfortable with PyTorch and neural network training
- Explore transformer architecture and NLP basics
- Practice with command line tools, Git, and virtual environments
- Consider prerequisite courses in Python and deep learning
- Remember: everyone starts somewhere, and we're here to help!
