<!-- Generated from Ready Tensor lesson UibfEjJs. Edit the converter, not this file. -->

# Setting Up Local LLMs (Ollama)

**Program:** [Agentic AI Essentials](../README.md) · **Unit:** [Getting Environment Ready (Optional - Check if needed)](./README.md) · Lesson 3 of 3  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

# Running Local LLMs with Ollama

> [!NOTE]
>
> **TL;DR**
>
> This article shows you how to run large language models locally on your own machine using Ollama. No API keys, no rate limits, no internet connection required after the initial download. You'll install Ollama, pull a model, and make your first LLM call from Python — all without spending a cent or sending your data to anyone.

This article shows you how to run large language models entirely on your own machine using Ollama. No API keys, no rate limits, no internet required once models are downloaded. Whether you want full privacy, unlimited usage, or just want to explore how these models work under the hood, Ollama is the way to do it.

## Why Run Models Locally?

Cloud APIs like Groq and Gemini are great for getting started, but they come with tradeoffs: rate limits, internet dependency, and your data leaving your machine. Ollama removes all of that.

With Ollama, you get:

- **No rate limits** — run as many requests as your hardware can handle
- **Full privacy** — your data never leaves your machine
- **Completely offline** — works without internet after the initial model download
- **Free forever** — no subscriptions, no credits, no billing surprises

The tradeoff? You need decent hardware, especially if you want to run larger models. But even a laptop with 8GB of RAM can run useful models.

## What Your System Needs

Running local models requires memory. Here's the key formula:

**Memory required (in GB) = Model size in billions × bytes per parameter**

At full precision (FP32), each parameter uses 4 bytes. So a 7B model would need 28GB — more than most laptops have. But there's a trick.

### Quantization: The Key to Running Models on Your Hardware

Most models don't need full 32-bit precision to run effectively. Quantization stores each parameter in fewer bits, dramatically reducing memory usage while keeping quality high enough for most tasks.

| Precision | Bytes per Parameter | Notes                                       |
| :-------- | :------------------ | :------------------------------------------ |
| FP32      | 4                   | Full precision                              |
| FP16      | 2                   | Common for inference                        |
| Q8        | 1                   | 8-bit quantization                          |
| Q4        | 0.5                 | 4-bit quantization (most common for Ollama) |

With Q4 quantization, that same 7B model drops from 28GB to just 3.5GB — easily fits on a laptop.

### Memory Requirements by Model Size

| Model Size | FP16 (2 bytes) | Q8 (1 byte) | Q4 (0.5 byte) |
| :--------- | :------------- | :---------- | :------------ |
| 1B         | 2 GB           | 1 GB        | 0.5 GB        |
| 3B         | 6 GB           | 3 GB        | 1.5 GB        |
| 7B         | 14 GB          | 7 GB        | 3.5 GB        |
| 8B         | 16 GB          | 8 GB        | 4 GB          |
| 13B        | 26 GB          | 13 GB       | 6.5 GB        |
| 20B        | 40 GB          | 20 GB       | 10 GB         |
| 70B        | 140 GB         | 70 GB       | 35 GB         |

**Important:** These numbers only cover model weights. During inference, your system also needs memory for activations, input tokens, and temporary buffers. A safe rule of thumb: add 20–50% extra on top of the base estimate.

### What Will Run on Your Machine?

- **8 GB RAM** — stick with 1B–3B models in Q4
- **16 GB RAM** — you can run 7B–8B models in Q4 or Q8
- **32 GB+ RAM** — capable of running 13B+ models

If you have a dedicated GPU, models run significantly faster. But Ollama also supports CPU-only inference — it's just slower.

## How to Set Up Ollama

### Step 1: Install Ollama

Go to [ollama.com](https://ollama.com) and download the installer for your system (macOS, Windows, or Linux).

Follow the instructions to complete installation. On macOS, it's a simple drag-and-drop. On Linux, it's a one-line install script.

### Step 2: Download a Model

Once installed, open your terminal and pull a model:

```bash
# Recommended starting point — small and capable
ollama pull llama3.2

# Other popular options
ollama pull mistral
ollama pull codellama
ollama pull gemma2
```

The first download takes a few minutes depending on your connection. After that, the model is cached locally and starts instantly.

### Step 3: Test It in the Terminal

You can chat with the model directly:

```bash
ollama run llama3.2
```

This opens an interactive chat session right in your terminal. Type a question, get a response. No API key, no configuration.

### Step 4: Use It from Python with LangChain

Install the LangChain integration:

```bash
pip install langchain-ollama
```

Then write a simple test script:

```python
from langchain_ollama import ChatOllama

llm = ChatOllama(model="llama3.2")
response = llm.invoke("Explain what a virtual environment is in Python.")
print(response.content)
```

This calls the model running on your machine and returns a response. No API key needed, no internet required.

### Step 5: Try Different Models

Ollama supports a wide range of models. Here are some worth trying:

| Model     | Size | Best For                                            |
| :-------- | :--- | :-------------------------------------------------- |
| llama3.2  | 3B   | General purpose, fast, fits anywhere                |
| llama3.3  | 70B  | Best open-source quality (needs 35GB+ RAM)          |
| mistral   | 7B   | Strong reasoning, good code generation              |
| codellama | 7B   | Code-focused tasks                                  |
| gemma2    | 9B   | Google's open model, good for instruction following |
| phi3      | 3.8B | Microsoft's small but capable model                 |

To pull any of them:

```bash
ollama pull <model-name>
```

## Using Ollama with LangChain

The best part about using Ollama with LangChain is that the code looks almost identical to what you'd write for a cloud API. The same `invoke` pattern, the same response structure.

```python
from langchain_ollama import ChatOllama

# Switch models by changing one string
llm = ChatOllama(model="llama3.2")
response = llm.invoke("What is agentic AI?")
print(response.content)
```

If you've been using Groq or Gemini with LangChain, switching to Ollama is a one-line change. Replace `ChatGroq` or `ChatGoogleGenerativeAI` with `ChatOllama` and you're done. Your prompts, chains, and agents all work the same way.

## When to Use Ollama vs. Cloud APIs

|              | Cloud APIs (Groq, Gemini)   | Ollama (Local)                        |
| :----------- | :-------------------------- | :------------------------------------ |
| **Setup**    | Get an API key, done        | Install software, download models     |
| **Speed**    | Fast (especially Groq)      | Depends on your hardware              |
| **Cost**     | Free tier with limits       | Completely free, no limits            |
| **Privacy**  | Data sent to provider       | Data stays on your machine            |
| **Offline**  | Needs internet              | Works offline                         |
| **Best for** | Quick prototyping, learning | Privacy, unlimited usage, exploration |

There's no single best choice. Use cloud APIs when you want speed and convenience. Use Ollama when you want control and privacy. LangChain makes switching between them trivial — just change the model class.

## Next Steps

You now have a local LLM running on your own machine. From here, you can:

- Try different models to find what works best for your use case
- Build LangChain agents and chains that run entirely offline
- Experiment without worrying about rate limits or costs
- Explore how different model sizes and quantization levels affect quality

The tools are all free. The models are all open. Start building.

---

[⬅️ Previous: Setting Up Free APIs (Groq and Gemini)](./02-setting-up-free-apis-groq-and-gemini.md) · [📚 Contents](../README.md) · [Next: What Is Agentic AI: Agents vs Workflows ➡️](../03-unit-1-understanding-agentic-ai/01-what-is-agentic-ai-agents-vs-workflows.md)
