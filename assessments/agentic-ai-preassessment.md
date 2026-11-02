<!-- Generated from Ready Tensor assessment agentic-ai-preassessment. Edit the converter, not this file. -->

# Agentic AI Pre-Assessment

[⬅️ All quizzes](./README.md) · Program: [Agentic AI Essentials](../programs/1-agentic-ai-essentials/README.md)

Evaluate your readiness for the Agentic AI Essentials Certification program.

- This assessment contains both REQUIRED and PREFERRED knowledge questions
- Answer based on your actual knowledge - guess if unsure, but be honest
- Questions test real understanding, not just familiarity
- Takes 15-20 minutes - your results will show specific preparation recommendations

**How to use it:** answer each question yourself, then open **Show answer** to check. There are 16 questions.

---

### 1. What will this Python code output?

_Python Fundamentals_

```python
data = [1, 2, 3, 4, 5]
result = [x**2 for x in data if x % 2 == 0]
print(len(result))
```

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 5

<details>
<summary>Show answer</summary>

**Answer: A.** 2

This list comprehension filters even numbers (2 and 4) from the original list, squares them (4 and 16), then counts the resulting list length. Only two numbers (2 and 4) are even, so the result list has length 2.

</details>

### 2. Which Python data structure would be BEST for storing key-value pairs where you need fast lookups?

_Python Fundamentals_

- **A.** List
- **B.** Tuple
- **C.** Dictionary
- **D.** Set

<details>
<summary>Show answer</summary>

**Answer: C.** Dictionary

Partly right: D (20 of 100 points).

Dictionaries in Python are hash tables optimized for O(1) average-case lookups using keys. Lists require linear search, tuples are immutable sequences, and sets store only unique values without key-value mapping.

</details>

### 3. What is the correct way to handle exceptions when making an API call in Python?

_Python Fundamentals_

- **A.** Use if/else statements to check for errors
- **B.** Use try/except blocks to catch and handle exceptions
- **C.** Let the program crash and fix errors later
- **D.** Use assert statements to validate responses

<details>
<summary>Show answer</summary>

**Answer: B.** Use try/except blocks to catch and handle exceptions

Partly right: A (20 of 100 points).

Use try/except to gracefully handle network errors, timeouts, invalid responses, and JSON parsing errors. This prevents crashes and allows retries or fallbacks.

</details>

### 4. What is a 'prompt' in the context of Large Language Models?

_LLM & AI Basics_

- **A.** The model's training data
- **B.** The input text or instructions given to the model to generate a response
- **C.** The model's internal parameters
- **D.** The model's output format

<details>
<summary>Show answer</summary>

**Answer: B.** The input text or instructions given to the model to generate a response

A prompt is the input text or instructions given to the model. Good prompts provide context, constraints, and examples to guide the model toward the desired output.

</details>

### 5. Which statement about LLM temperature is CORRECT?

_LLM & AI Basics_

- **A.** Higher temperature makes outputs more random and creative
- **B.** Higher temperature makes outputs more accurate
- **C.** Temperature controls the model's training speed
- **D.** Temperature is only used during model training

<details>
<summary>Show answer</summary>

**Answer: A.** Higher temperature makes outputs more random and creative

Temperature controls randomness during token sampling. Higher values (e.g., 0.8-1.0) increase diversity/creativity; lower values (0.1-0.3) make outputs more deterministic.

</details>

### 6. What is the main purpose of a 'token' in LLM processing?

_LLM & AI Basics_

- **A.** Authentication for API access
- **B.** The basic unit of text that models process (words, subwords, or characters)
- **C.** A type of neural network layer
- **D.** A measure of model accuracy

<details>
<summary>Show answer</summary>

**Answer: B.** The basic unit of text that models process (words, subwords, or characters)

Tokens are the fundamental units (words or subwords) that models process. Tokenizers map text to token IDs, enabling neural networks to operate on text numerically.

</details>

### 7. What does this Python code do?

_API & Web Fundamentals_

```python
import requests
response = requests.post(url, json=data, headers=headers)
result = response.json()
```

- **A.** Downloads a file from a URL
- **B.** Sends JSON data to an API endpoint and parses the JSON response
- **C.** Creates a new JSON file
- **D.** Validates JSON data format

<details>
<summary>Show answer</summary>

**Answer: B.** Sends JSON data to an API endpoint and parses the JSON response

Sends JSON data in the request body with a POST request and parses the JSON response into a Python dict via response.json(). This is a standard API pattern.

</details>

### 8. What is the difference between GET and POST HTTP methods?

_API & Web Fundamentals_

- **A.** GET is faster than POST
- **B.** GET retrieves data, POST sends data to create/update resources
- **C.** POST is more secure than GET
- **D.** There is no significant difference

<details>
<summary>Show answer</summary>

**Answer: B.** GET retrieves data, POST sends data to create/update resources

Partly right: C (40 of 100 points).

GET retrieves resources without side effects; parameters appear in the URL. POST sends data in the body to create or update resources and may change server state.

</details>

### 9. What will this code output?

_Advanced Python · preferred_

```python
def decorator(func):
    def wrapper(*args, **kwargs):
        print("Before")
        result = func(*args, **kwargs)
        print("After")
        return result
    return wrapper

@decorator
def greet(name):
    print(f"Hello {name}")

greet("Alice")
```

- **A.** Hello Alice
- **B.** Before
Hello Alice
After
- **C.** Before
After
Hello Alice
- **D.** Error - invalid syntax

<details>
<summary>Show answer</summary>

**Answer: B.** Before
Hello Alice
After

The decorator wraps greet with wrapper, printing 'Before' and 'After' around the original function call. Hence output is Before, Hello Alice, After.

</details>

### 10. Which approach is BEST for handling asynchronous API calls in Python?

_Advanced Python · preferred_

- **A.** Using threading with requests library
- **B.** Using asyncio with aiohttp library
- **C.** Making sequential calls in a loop
- **D.** Using multiprocessing module

<details>
<summary>Show answer</summary>

**Answer: B.** Using asyncio with aiohttp library

Partly right: A (40 of 100 points), D (20 of 100 points).

asyncio with aiohttp provides true non-blocking I/O and concurrency for HTTP calls, enabling higher throughput than threads with requests for I/O-bound tasks.

</details>

### 11. In a RAG (Retrieval-Augmented Generation) system, what is the primary purpose of embeddings?

_RAG & Vector Systems · preferred_

- **A.** To compress the input text
- **B.** To convert text into numerical vectors for similarity search
- **C.** To encrypt sensitive information
- **D.** To format the output response

<details>
<summary>Show answer</summary>

**Answer: B.** To convert text into numerical vectors for similarity search

Embeddings map text to high-dimensional numeric vectors that capture semantic meaning, enabling similarity search to retrieve relevant context for generation.

</details>

### 12. Which vector database operation is most important for RAG systems?

_RAG & Vector Systems · preferred_

- **A.** Exact string matching
- **B.** Semantic similarity search using vector embeddings
- **C.** Random document sampling
- **D.** Alphabetical sorting

<details>
<summary>Show answer</summary>

**Answer: B.** Semantic similarity search using vector embeddings

RAG relies on retrieving semantically similar chunks via vector search (kNN/ANN) over embeddings; exact string matching misses semantically related content.

</details>

### 13. What is the key difference between a traditional LLM workflow and an agentic AI system?

_Agent Architecture · preferred_

- **A.** Agentic systems use different models
- **B.** Agentic systems can make decisions, use tools, and adapt their behavior
- **C.** Agentic systems are faster
- **D.** Agentic systems are more accurate

<details>
<summary>Show answer</summary>

**Answer: B.** Agentic systems can make decisions, use tools, and adapt their behavior

Partly right: D (20 of 100 points).

Agentic systems maintain state, reason over goals, call tools/actuators, and adapt plans iteratively, rather than producing a single one-shot response.

</details>

### 14. In a multi-agent system, what is the primary challenge?

_Agent Architecture · preferred_

- **A.** Training individual agents
- **B.** Coordination and communication between agents
- **C.** Hardware requirements
- **D.** User interface design

<details>
<summary>Show answer</summary>

**Answer: B.** Coordination and communication between agents

Partly right: A (20 of 100 points).

Coordinating multiple agents—ensuring reliable communication, conflict resolution, and shared context—is harder than training a single agent.

</details>

### 15. What is the most important consideration when deploying an LLM-based application to production?

_Production & Testing · preferred_

- **A.** Using the largest possible model
- **B.** Implementing proper error handling, monitoring, and rate limiting
- **C.** Having a colorful user interface
- **D.** Minimizing code comments

<details>
<summary>Show answer</summary>

**Answer: B.** Implementing proper error handling, monitoring, and rate limiting

Production systems need robust error handling, observability (logs/metrics/traces), and rate limiting/backoff to handle provider limits and failures.

</details>

### 16. Which testing approach is MOST important for agentic AI systems?

_Production & Testing · preferred_

![Testing pyramid showing different levels of testing for agentic systems](images/id_4.png)
_Testing approaches for agentic AI systems_

- **A.** Only testing the UI components
- **B.** Testing individual functions in isolation
- **C.** End-to-end testing of agent behaviors and decision-making processes
- **D.** Load testing with maximum traffic

<details>
<summary>Show answer</summary>

**Answer: C.** End-to-end testing of agent behaviors and decision-making processes

Partly right: B (40 of 100 points), D (20 of 100 points).

End-to-end evaluations simulate real tasks and tool calls, validating planning, tool selection, memory usage, and guardrails—far beyond unit tests.

</details>

---

## How did you do?

The suggested passing score is 70%.

**Outstanding! You're Ready to Excel**  
Excellent knowledge across both required and preferred areas. You're exceptionally well-prepared and will thrive in this program.

**Great Foundation - Ready to Begin**  
You have solid required knowledge and good understanding of preferred topics. You're well-prepared to start this course successfully.

- Focus on the preferred skill areas during the course for maximum benefit
- Use the program to deepen your understanding of advanced concepts

**Some Preparation Will Help**  
You have good potential! A bit of preparation in key areas will set you up for success in this course.

- Review Python programming fundamentals (functions, classes, error handling)
- Familiarize yourself with basic LLM concepts and APIs
- Practice working with APIs and JSON data in Python
- Try some prompt engineering exercises
- You can start the course and learn these concepts alongside it

**Let's Build Your Foundation**  
This course will be challenging but rewarding! We recommend some preparation to help you get the most out of the experience.

- Start with Python programming basics (variables, functions, data structures)
- Learn about APIs and how to make web requests
- Explore AI and LLM concepts through online tutorials
- Try using ChatGPT or Claude APIs with simple prompts
- Consider our prerequisite materials to build confidence
- Remember: everyone starts somewhere, and we're here to help!
