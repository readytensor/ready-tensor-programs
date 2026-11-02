<!-- Generated from Ready Tensor lesson Zem0U6PE. Edit the converter, not this file. -->

# GGUF & llama.cpp: Run LLMs Locally Without a GPU

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 8 - LLM Inference Tools & Frameworks](./README.md) · Lesson 5 of 5  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![gguf-hero.png](./images/05-gguf-hero.png)

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - SGLang](./04-sglang-the-framework-for-constrained-llm-generation.md)

---

> [!NOTE]
>
> **Lesson 4: GGUF and llama.cpp**
>
> So far, everything has required an NVIDIA GPU. vLLM, GPTQ, AWQ — they're all GPU-first tools. But what if you want to run models locally on a laptop? On a CPU? On a Mac with Apple Silicon?<br><br>
>
> That's where llama.cpp comes in. It's the engine that powers local LLM inference on consumer hardware, and GGUF is its file format. This lesson covers how to find, run, and choose between different GGUF quantization levels.<br><br>
>
> By the end, you'll be able to run a 7B model on a MacBook or any CPU-only machine — and understand the quality/speed tradeoffs of different quantization options.

---

# What Is llama.cpp?

llama.cpp is a C/C++ implementation of LLM inference, originally created by Georgi Gerganov in March 2023. It was designed with one goal: **run LLMs on consumer hardware without requiring a GPU**.

<h2>Why It Matters</h2>

Before llama.cpp, running LLMs locally meant:

- Having an NVIDIA GPU with enough VRAM
- Installing CUDA, PyTorch, and various dependencies
- Dealing with Python environment issues

llama.cpp changed this:

- **Pure C/C++** — no Python required, minimal dependencies
- **CPU-first** — optimized for x86 and ARM (including Apple Silicon)
- **GPU optional** — can offload layers to GPU if available, but doesn't require it
- **Cross-platform** — runs on Windows, macOS, Linux, even Android and iOS

The result: you can run a quantized 7B model on a MacBook Air, or a 13B model on a decent desktop CPU.

<h2>The Ecosystem</h2>

llama.cpp spawned an entire ecosystem:

| Project              | What It Does                                |
| -------------------- | ------------------------------------------- |
| **llama.cpp**        | Core inference engine (C/C++)               |
| **llama-cpp-python** | Python bindings for llama.cpp               |
| **Ollama**           | User-friendly wrapper with model management |
| **LM Studio**        | GUI application for local LLM inference     |
| **Jan**              | Another GUI option, open source             |

If you've used Ollama or LM Studio, you've used llama.cpp under the hood.

---

# What Is GGUF?

GGUF (GPT-Generated Unified Format) is the file format used by llama.cpp. It replaced the older GGML format in August 2023.

<h2>Why a New Format?</h2>

GGUF was designed to be:

**Self-contained**: Everything needed to run the model is in one file — weights, tokenizer, metadata, quantization info. No separate config files.

**Extensible**: New features can be added without breaking compatibility.

**Efficient**: Optimized for fast loading and memory-mapped inference.

**Portable**: Same file works on any platform llama.cpp supports.

<h2>GGUF vs Other Formats</h2>

| Format          | Best For            | Requires                 |
| --------------- | ------------------- | ------------------------ |
| **GGUF**        | CPU/local inference | llama.cpp                |
| **GPTQ**        | GPU serving         | vLLM, TGI, AutoGPTQ      |
| **AWQ**         | GPU serving         | vLLM, AutoAWQ            |
| **Safetensors** | General storage     | HuggingFace Transformers |

If you're running on CPU or want a single-file solution for local use, GGUF is the answer.

---

![GGUF Quantization Levels](./images/05-quantization-levels.svg)

> [!NOTE]
>
> **Info**
>
> <h1>GGUF Quantization Levels (Reference)</h1>
> GGUF supports many quantization levels. Here's how to understand them.
>
> <h2>The Naming Convention</h2>
>
> GGUF quantization names follow a pattern: `Q{bits}_{type}_{size}`
>
> - **Q** = Quantized
> - **{bits}** = Bits per weight (2, 3, 4, 5, 6, 8)
> - **{type}** = Quantization method (K = k-quant, 0/1 = legacy)
> - **{size}** = Variant (S = small, M = medium, L = large)
>
> Examples:
>
> - `Q4_K_M` = 4-bit, k-quant, medium
> - `Q5_K_S` = 5-bit, k-quant, small
> - `Q8_0` = 8-bit, legacy method
>
> <h2>What Do S, M, L Mean?</h2>
>
> The size variants (S, M, L) control **which tensors get higher-precision quantization** — a technique called mixed-precision quantization.
>
> K-quants don't apply the same bit-width uniformly. Instead, they use higher precision for important tensors (like attention and feed-forward layers) while using lower precision for less critical ones.
>
> - **S (Small)**: Uniform quantization across all tensors. **Smallest file size**, but **lowest quality**.
> - **M (Medium)**: 6-bit quantization on half of `attention.wv` and `feed_forward.w2` tensors, 4-bit on the rest. **Best tradeoff for most use cases.**
> - **L (Large)**: 5-bit quantization on `attention.wv`, `attention.wo`, and `feed_forward.w2` tensors, 4-bit on the rest. **Largest file size**, but **best quality**.
>
> **Why it matters:** The attention and feed-forward layers have the biggest impact on model quality. Giving them more bits preserves quality where it counts most.
>
> **Important:** The file size difference between S/M/L is small — typically just a few percent. The bit-width (Q4 vs Q5 vs Q8) dominates file size far more than the S/M/L variant.
>
> For most use cases, **M (medium) is the sweet spot**. Use S only if you need the absolute smallest file, or L if you want maximum quality at that bit level.
>
> ![Mixed-Precision Quantization: S, M, L](./images/05-quantization-groups-updated-1.svg)
>
> <h2>K-Quants vs Legacy Quants</h2>
>
> **Legacy quants** (Q4_0, Q4_1, Q5_0, Q5_1, Q8_0):
>
> - Older method, simpler
> - Q8_0 is still excellent quality
> - Q4_0/Q4_1 are lower quality than k-quants
>
> **K-quants** (Q2_K, Q3_K, Q4_K, Q5_K, Q6_K):
>
> - Newer method, better quality at same size
> - Uses different quantization for different layers
> - Important layers get more bits, less important layers get fewer
> - Always prefer k-quants over legacy quants at same bit level
>
> <h2>The Common Options</h2>
>
> Here's what you'll actually use:
>
> | Quantization | Bits | Size (7B) | Quality          | Use Case                  |
> | ------------ | ---- | --------- | ---------------- | ------------------------- |
> | `Q8_0`       | 8    | \~7 GB    | Excellent        | When you have the RAM     |
> | `Q6_K`       | 6    | \~5.5 GB  | Very good        | Best quality/size balance |
> | `Q5_K_M`     | 5    | \~4.5 GB  | Good             | Recommended default       |
> | `Q4_K_M`     | 4    | \~4 GB    | Acceptable       | Memory constrained        |
> | `Q3_K_M`     | 3    | \~3 GB    | Noticeable loss  | Very limited RAM          |
> | `Q2_K`       | 2    | \~2.5 GB  | Significant loss | Experimental only         |
>
> <h2>Which One Should You Use?</h2>
>
> **Start with Q5_K_M.** It's the sweet spot for most use cases — good quality, reasonable size, fast inference.
>
> **If you have plenty of RAM**, use Q6_K or Q8_0 for better quality.
>
> **If you're memory constrained**, drop to Q4_K_M. Below that, quality degrades noticeably.
>
> **Avoid Q2_K and Q3\_K** unless you're experimenting or truly desperate for memory.

---

# Getting GGUF Models

You have two options for getting GGUF models:

1. **Download pre-quantized models** — Fast and easy. Thousands of models are already converted and available on Hugging Face.
2. **Quantize yourself** — Required for custom models, fine-tuned models, or LoRA adapters. Covered in the **Installing llama.cpp** section.

<h2>Option 1: Download Pre-Quantized Models</h2>

Search Hugging Face for `[model name] GGUF`. Major quantizers include:

- **bartowski** — currently active, high-quality quantizations
- **mradermacher** — automated quantization pipeline, very comprehensive
- **TheBloke** (retired but models still available) — huge library of quantized models
- **Official model repos** — some model creators now include GGUF versions

**What to look for** in a good GGUF repository:

- Multiple quantization levels (Q4_K_M, Q5_K_M, Q6_K, Q8_0)
- README with quality comparisons
- Perplexity scores for each quantization
- File sizes listed

Example: For Llama-3-8B, search for `Llama-3-8B GGUF` and you'll find repos like `bartowski/Meta-Llama-3-8B-Instruct-GGUF`.

**Download directly:**

```bash
# Using wget
wget https://huggingface.co/bartowski/Meta-Llama-3-8B-Instruct-GGUF/resolve/main/Meta-Llama-3-8B-Instruct-Q5_K_M.gguf

# Using huggingface-cli
huggingface-cli download bartowski/Meta-Llama-3-8B-Instruct-GGUF \
    Meta-Llama-3-8B-Instruct-Q5_K_M.gguf \
    --local-dir ./models
```

<h2>Option 2: Quantize Yourself</h2>

Use this option when:

- You have a **fine-tuned model** not available on Hugging Face
- You want to use a **LoRA adapter**
- You need a specific quantization not available pre-made
- You want full control over the conversion process

---

## Installing llama.cpp

### Step 1: Clone and Build

```bash
git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
mkdir build && cd build
```

**Build commands by operating system:**

| OS                        | Command                                                           |
| ------------------------- | ----------------------------------------------------------------- |
| **macOS (Apple Silicon)** | `cmake .. -DGGML_METAL=ON && cmake --build . --config Release -j` |
| **Linux (CUDA GPU)**      | `cmake .. -DGGML_CUDA=ON && cmake --build . --config Release -j`  |
| **Linux (CPU only)**      | `cmake .. && cmake --build . --config Release -j`                 |
| **Windows (CUDA)**        | `cmake .. -DGGML_CUDA=ON && cmake --build . --config Release`     |
| **Windows (CPU only)**    | `cmake .. && cmake --build . --config Release`                    |

After building, return to the llama.cpp root:

```bash
cd ..
```

Binaries will be in `./build/bin/`.

**Alternative: Pre-built binaries**

Download from the [llama.cpp releases page](https://github.com/ggml-org/llama.cpp/releases) on GitHub.

### Step 2: Set Up HuggingFace Authentication

For gated models (like Llama), set your HuggingFace token:

```bash
# Linux/macOS
export HF_TOKEN=your_token_here

# Windows (PowerShell)
$env:HF_TOKEN = "your_token_here"

# Windows (Command Prompt)
set HF_TOKEN=your_token_here
```

### Step 3: Download the Models

Download the base model and LoRA adapter (if using one):

```bash
# Download base model
hf download meta-llama/Llama-3.2-1B-Instruct --local-dir ./base-model

# Download LoRA adapter (optional)
hf download your-username/your-lora-adapter --local-dir ./lora-adapter
```

### Step 4: Convert Base Model to GGUF

Convert the HuggingFace model to FP16 GGUF:

```bash
python convert_hf_to_gguf.py \
    --outfile ./base-model-f16.gguf \
    --outtype f16 \
    ./base-model
```

### Step 5: Quantize the Base Model

Choose your quantization level and run:

```bash
# Linux/macOS
./build/bin/llama-quantize ./base-model-f16.gguf ./base-model-q4_k_m.gguf Q4_K_M

# Windows
.\build\bin\Release\llama-quantize.exe .\base-model-f16.gguf .\base-model-q4_k_m.gguf Q4_K_M
```

**Quantization options:**

| Type     | Bits | Quality         | Use Case                      |
| -------- | ---- | --------------- | ----------------------------- |
| `Q8_0`   | 8    | Excellent       | When you have plenty of RAM   |
| `Q6_K`   | 6    | Very good       | High quality, reasonable size |
| `Q5_K_M` | 5    | Good            | **Recommended default**       |
| `Q4_K_M` | 4    | Acceptable      | Memory constrained            |
| `Q3_K_M` | 3    | Noticeable loss | Very limited RAM              |

### Step 6: Convert LoRA Adapter to GGUF (Optional)

If you have a LoRA adapter, convert it (requires the base model for reference):

```bash
python convert_lora_to_gguf.py \
    --base ./base-model \
    --outfile ./lora-adapter.gguf \
    ./lora-adapter
```

### Step 7: Serve the Model

Start the server:

```bash
# Linux/macOS (without LoRA)
./build/bin/llama-server \
    -m ./base-model-q4_k_m.gguf \
    --host 0.0.0.0 \
    --port 8080

# Linux/macOS (with LoRA)
./build/bin/llama-server \
    -m ./base-model-q4_k_m.gguf \
    --lora ./lora-adapter.gguf \
    --host 0.0.0.0 \
    --port 8080

# Windows (with LoRA)
.\build\bin\Release\llama-server.exe -m .\base-model-q4_k_m.gguf --lora .\lora-adapter.gguf --host 0.0.0.0 --port 8080
```

### Step 8: Test the Server

Send a request to verify everything works:

```bash
curl http://localhost:8080/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
        "messages": [
            {"role": "system", "content": "You are a helpful assistant."},
            {"role": "user", "content": "Hello!"}
        ],
        "max_tokens": 100
    }'
```

> [!NOTE]
>
> **Alternative: Merge LoRA Before Conversion**
>
> Instead of serving the LoRA adapter separately, you can merge it into the base model first:
>
> ```python
> from transformers import AutoModelForCausalLM
> from peft import PeftModel
>
> base_model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3.2-1B-Instruct")
> model = PeftModel.from_pretrained(base_model, "your-username/your-lora-adapter")
> merged = model.merge_and_unload()
> merged.save_pretrained("./merged-model")
> ```
>
> Then convert the merged model to GGUF and serve without the `--lora` flag.

---

# Running Inference with llama.cpp

<h2>Basic Inference</h2>

Run a completion:

```bash
./build/bin/llama-cli -m ./base-model-q4_k_m.gguf \
    -p "The capital of France is" \
    -n 50
```

Key flags:

- `-m` — model path
- `-p` — prompt
- `-n` — max tokens to generate

<h2>Interactive Chat</h2>

For chat models, use conversation mode:

```bash
./build/bin/llama-cli -m ./base-model-q4_k_m.gguf \
    --conversation \
    -n 256
```

<h2>Server Mode</h2>

llama.cpp includes a server with an OpenAI-compatible API:

```bash
./build/bin/llama-server -m ./base-model-q4_k_m.gguf \
    --port 8080 \
    --host 0.0.0.0
```

Now you can send requests:

```bash
curl http://localhost:8080/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "local",
        "messages": [{"role": "user", "content": "Hello!"}]
    }'
```

<h2>Performance Tuning</h2>

| Flag      | What It Does             | When to Use                       |
| --------- | ------------------------ | --------------------------------- |
| `-t N`    | Number of CPU threads    | Set to physical core count        |
| `-ngl N`  | Layers to offload to GPU | If you have a GPU                 |
| `-c N`    | Context size             | Increase for longer conversations |
| `--mlock` | Lock model in RAM        | Prevents swapping, faster         |
| `-b N`    | Batch size               | Larger = faster prefill           |

Example with tuning:

```bash
./build/bin/llama-cli -m model.gguf -p "Hello" -n 100 \
    -t 8 \        # 8 CPU threads
    -ngl 35 \     # Offload 35 layers to GPU
    -c 4096 \     # 4K context
    --mlock
```

---

# Python Integration

For Python workflows, use `llama-cpp-python`.

<h2>Installation</h2>

```bash
pip install llama-cpp-python
```

For GPU support (CUDA):

```bash
CMAKE_ARGS="-DGGML_CUDA=on" pip install llama-cpp-python
```

For Apple Silicon (Metal):

```bash
CMAKE_ARGS="-DGGML_METAL=on" pip install llama-cpp-python
```

<h2>Basic Usage</h2>

```python
from llama_cpp import Llama

llm = Llama(
    model_path="./base-model-q4_k_m.gguf",
    n_ctx=4096,      # Context length
    n_threads=8,     # CPU threads
    n_gpu_layers=35  # Layers on GPU (0 for CPU-only)
)

output = llm(
    "The capital of France is",
    max_tokens=50,
    temperature=0.7
)

print(output["choices"][0]["text"])
```

<h2>Chat Completion</h2>

```python
output = llm.create_chat_completion(
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "What is the capital of France?"}
    ],
    max_tokens=100
)

print(output["choices"][0]["message"]["content"])
```

<h2>Streaming</h2>

```python
for chunk in llm.create_chat_completion(
    messages=[{"role": "user", "content": "Tell me a story"}],
    max_tokens=500,
    stream=True
):
    delta = chunk["choices"][0]["delta"]
    if "content" in delta:
        print(delta["content"], end="", flush=True)
```

---

# When to Use GGUF vs GPU Quantization

| Scenario                 | Use This                           |
| ------------------------ | ---------------------------------- |
| Production GPU serving   | vLLM + AWQ/GPTQ                    |
| Local development on GPU | vLLM or llama.cpp with GPU offload |
| Local inference on CPU   | llama.cpp + GGUF                   |
| MacBook / Apple Silicon  | llama.cpp + GGUF (Metal)           |
| Edge deployment          | llama.cpp + GGUF                   |
| Mobile apps              | llama.cpp + GGUF                   |

**Rule of thumb**: If you have an NVIDIA GPU and are building a server, use vLLM. If you're running locally or on CPU, use llama.cpp.

---

<h1> 🎥 Quantize and Serve LLMs with GGUF and llama.cpp </h1>

In this lesson, you’ll learn how to convert a fine-tuned Hugging Face model into GGUF format, apply efficient quantization, and serve it using llama.cpp with an OpenAI-compatible API — all without needing a GPU.

[![Watch on YouTube: Title](https://img.youtube.com/vi/vvrGfqd1oxE/hqdefault.jpg)](https://www.youtube.com/watch?v=vvrGfqd1oxE)

---

# Key Takeaways

**llama.cpp is the standard for local inference.** It runs on CPU, doesn't need CUDA, and powers Ollama, LM Studio, and countless other tools.

**GGUF is a self-contained format.** One file has everything — weights, tokenizer, config. No dependency hell.

**Q5_K_M is the default choice.** Good balance of quality and size. Go higher (Q6_K, Q8_0) if you have RAM, lower (Q4_K_M) if constrained.

**K-quants beat legacy quants.** Always prefer Q4_K_M over Q4_0, Q5_K_M over Q5_0, etc.

**GPU offload is optional but helpful.** Use `-ngl` to offload layers if you have any GPU (even integrated).

---

# What's Next

You now have the complete toolkit for LLM inference:

- **vLLM** for production GPU serving
- **AWQ/GPTQ** for GPU quantization
- **llama.cpp/GGUF** for local and CPU inference

In Lesson 6, we'll bring it all together with the capstone project: using NVIDIA NIM to evaluate and compare different optimization approaches, and producing a complete optimization report.

Time to put everything to the test.

---

🏠 [**Home** - All Lessons](../README.md)

⬅️ [**Previous** - SGLang](./04-sglang-the-framework-for-constrained-llm-generation.md)

## Resources

- [Week 8 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week8)

---

[⬅️ Previous: SGLang: The Framework for Constrained LLM Generation](./04-sglang-the-framework-for-constrained-llm-generation.md) · [📚 Contents](../README.md) · [Next: Unit 9 Overview: LLM Production Deployment ➡️](../10-unit-9-llm-production-deployment/01-unit-9-overview-llm-production-deployment.md)
