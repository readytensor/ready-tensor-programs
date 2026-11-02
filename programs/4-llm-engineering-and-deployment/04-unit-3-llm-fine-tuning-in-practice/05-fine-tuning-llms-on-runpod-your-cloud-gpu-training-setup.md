<!-- Generated from Ready Tensor lesson ss6LGOaR. Edit the converter, not this file. -->

# Fine-Tuning LLMs on RunPod: Your Cloud GPU Training Setup

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 3 - LLM Fine-Tuning in Practice](./README.md) · Lesson 5 of 7  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![LLMED-wk3-l5-intro-to-runpod.webp](./images/05-llmed-wk3-l5-intro-to-runpod.webp)

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Fine-Tuning Llama 3](./04-fine-tuning-llama-3-complete-qlora-training-pipeline.md)

➡️ [Next - Weights & Biases Tutorial](./06-weights-and-biases-tutorial-tracking-llm-fine-tuning.md)

---

<br>
<br>

> [!NOTE]
>
> **Scaling Beyond Colab: Your Professional Training Environment**
>
> You've fine-tuned in Colab—now it's time to upgrade your infrastructure.
>
> </br>
>
> Colab is great for learning, but it has limits: session timeouts, GPU availability issues, and environments that reset every time you reconnect.
>
> </br>
>
> **RunPod gives you more control.** Dedicated GPUs, persistent storage, and the freedom to run training jobs for hours or days without interruption.
>
> </br>
>
> In this lesson, you'll set up your first RunPod environment and run your fine-tuning code end-to-end. You'll learn SSH access, workspace management, environment configuration, and how to execute training scripts. By the end, you'll have a professional-grade GPU environment ready for the systematic experiments coming in the next lesson.
>
> </br>
>
> You're not changing your workflow—just upgrading your infrastructure to something built for serious, repeatable training.

---

# From Colab to Cloud: Why Move to RunPod

You’ve already seen how easy it is to fine-tune an LLM in Google Colab.\
But as soon as you start running longer jobs or experimenting with larger models, you hit the limits quickly — disconnects, runtime caps, and non-persistent environments.

RunPod solves all that.\
It gives you a **dedicated GPU instance** in the cloud where you can run fine-tuning jobs for hours or even days without interruption.

You don’t need to change your workflow — just your environment.\
The same scripts and datasets you used in Colab will work here, only faster, more reliably, and with full control over your resources.

Think of it as moving from a temporary bench in a shared lab to **your own workstation** — same code, but built for serious, repeatable training.

---

# Meet RunPod: Your Dedicated GPU Workspace

RunPod is a cloud platform built for developers and researchers who need reliable, high-performance GPU compute, without the complexity of traditional cloud providers.

![runpod2.jpeg](./images/05-runpod2.jpeg)

At its core, RunPod offers four products that cover the full AI lifecycle — from training to deployment:

- **Pods:** On-demand cloud GPUs. Launch a single machine or hundreds across regions in seconds. Perfect for fine-tuning, training, or inference.
- **Clusters:** Multi-node GPU clusters with ultra-fast networking for large-scale training or distributed jobs. Ideal for teams working on foundation models or high-performance computing.
- **Serverless:** Auto-scaling GPU endpoints for inference. No setup, no infrastructure management — just deploy your model as an API.
- **Hub:** A collaborative space to fork, customize, and instantly deploy open-source AI projects directly from GitHub.

Each product fits a different stage of the ML workflow — but together, they form a complete infrastructure for AI development.

In this lesson, we’ll focus on **Pods**, since they give you full control over a single GPU instance — the ideal environment for **fine-tuning large language models**.

Pods combine flexibility, affordability, and developer control:

- You choose your GPU (A40, A100, H100, and more).
- You only pay while it’s running.
- You can connect directly via SSH and work exactly as you would locally.

> In short: RunPod gives you the same power as enterprise cloud GPUs — without the complexity or wait times.

---

<h2>🎥 Video Walkthrough: Getting Started with RunPod</h2>

Watch this walkthrough to see the complete RunPod setup process in action—from account creation to deploying your first GPU pod.

[![Watch on YouTube: Title](https://img.youtube.com/vi/Wofw-l7Cnis/hqdefault.jpg)](https://www.youtube.com/watch?v=Wofw-l7Cnis)

---

# Setting Up Your Environment

Before launching your first pod, you’ll need to create an account, add credits, and set up SSH access so you can connect securely from your terminal.

## Account and Credits

Head to [runpod.io](https://runpod.io) and create a new account.\
Once inside the dashboard, add some credits — $10–$20 is plenty to get started.\
Disable auto-recharge for now; this keeps you in full control of spending.

RunPod charges only while pods are running. When a pod is stopped, you’ll only pay a small storage fee (about \$0.10/hour) to retain your `/workspace` data.

---

## SSH Access

While RunPod offers a browser terminal, SSH gives you a more stable and secure connection — ideal for long fine-tuning runs.

On macOS or Linux, generate a new SSH key pair:

```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
```

Press Enter to accept defaults, then copy your public key:

```bash
cat ~/.ssh/id_rsa.pub
```

On Windows, open PowerShell and run the same command — you can copy the key using:

```bash
cat ~/.ssh/id_rsa.pub | clip
```

Next, go to your **RunPod dashboard → Settings → SSH Keys**, paste your public key, and save.\
Keep your private key safe — you’ll use it to authenticate when connecting to pods.

Test your connection once you have a pod running (we’ll create one next):

```bash
ssh root@ssh.runpod.io -p <port> -i ~/.ssh/id_rsa
```

If the connection succeeds, you’re ready to train in the cloud.

> **Note:** If you see "connection refused," make sure your pod is running and SSH access was enabled during deployment.

---

# Launching and Connecting to Your First Pod

Now, let’s spin up your first RunPod environment.

From the dashboard, navigate to **Pods → Deploy New Pod**.\
Choose a **GPU type** (A40 is ideal for development — it’s fast and cost-efficient).\
Keep the default PyTorch + CUDA image, enable **SSH access**, and click **Deploy**.

Within a couple of minutes, your pod will show a green “Running” status.\
Copy the SSH command provided and connect from your local terminal:

```bash
ssh root@ssh.runpod.io -p <your-port> -i ~/.ssh/id_rsa
```

You’re now inside a full GPU machine in the cloud.\
Move into your persistent storage directory:

```bash
cd /workspace
```

Then clone your fine-tuning repository:

```bash
git clone https://github.com/yourname/llm-finetuning
cd llm-finetuning
pip install -r requirements.txt
```

That’s it — your project is now set up and ready to train.

---

<h2>Video Walkthrough: Running Your Code on Runpod</h2>

Watch this walkthrough to see the complete workflow for deploying and running your LLM training scripts on RunPod infrastructure.

[![Watch on YouTube: RunPod Workflow: Running LLM Fine-Tuning Scripts on Cloud GPUs](https://img.youtube.com/vi/yTl2DMSxSbA/hqdefault.jpg)](https://www.youtube.com/watch?v=yTl2DMSxSbA)

---

# Working Inside RunPod

Your workflow on RunPod mirrors what you did locally — the main difference is persistence and power.

## Persistent Storage

Everything inside `/workspace` is permanent between sessions.\
Anything you save outside that folder is deleted when the pod stops.

Always navigate to `/workspace` before starting work:

```bash
cd /workspace
```

## Syncing Code

To update your code, commit locally and pull changes inside the pod:

```bash
cd /workspace/llm-finetuning
git pull origin main
```

For large files (like trained weights or datasets), push to Hugging Face Hub or use `scp` for direct transfer.

## Environment Validation

Check that your GPU is active:

```bash
python -c "import torch; print(torch.cuda.get_device_name(0))"
python -c "import torch; print(f'CUDA available: {torch.cuda.is_available()}')"
```

If both commands return successfully, your environment is ready. You should see output like:

```
NVIDIA A40
CUDA available: True
```

This confirms you're connected to a GPU-enabled machine and ready to train.

You can even run a quick smoke test — a short 50-step LoRA fine-tuning script — to confirm that your training pipeline works in this new environment.

## Keeping Sessions Alive

For long training runs, use `tmux` to keep your process running even if SSH disconnects:

```bash
# Start a new tmux session
tmux new -s training

# Run your training script
python train.py

# Detach with: Ctrl+B, then D
# Reattach later with: tmux attach -t training
```

This ensures your training continues even if your internet connection drops.

## Preparing for Experiment Tracking

Before we wrap up setup, log in to your experiment tracking tools so they’re ready for the next lesson:

```bash
wandb login
huggingface-cli login
```

These credentials are stored in `/workspace`, so you only need to do this once.

---

# Managing Pods and Costs

Cloud GPUs are powerful — but they’re also metered.\
You’ll want to manage your pods carefully to avoid unnecessary charges.

When your training run finishes, **stop** the pod from the dashboard.\
This shuts down compute but keeps your `/workspace` intact for about \$0.10/hour.\
You can **resume** anytime and pick up right where you left off.

If you’re completely done and don’t need the data, **terminate** the pod — this deletes everything and stops all charges.

As a general guide:

- Development or short runs → **A40** (\~\$0.40/hour)
- Longer or heavier runs → **A100** (\~\$1–\$2/hour)
- Very large experiments → **H100** (for production-scale tasks)

Fine-tuning a 1B parameter model typically costs around **\$15–\$30** depending on runtime and batch size.

> Treat cloud compute like a taxi meter — stop it when you’re done, and it’ll never surprise you.

---

# What’s Next

You now have a **fully functional cloud GPU environment** — the perfect foundation for serious fine-tuning work.\
Your pipeline runs end-to-end, your resources scale on demand, and you’re no longer limited by Colab runtimes or local hardware.

Next, you’ll take this one step further by making your experiments **trackable and reproducible**.

In the upcoming lesson, you’ll integrate **Weights & Biases (W\&B)** into your RunPod setup to:

- Log hyperparameters, losses, and ROUGE scores automatically
- Compare multiple training runs side by side
- Visualize performance improvements in real time

You’ve set up the cloud. Now let’s turn scattered trials into structured experimentation that helps you build your best model yet.

<br>

---

🏠 [Home - All Lessons](../README.md)

⬅️ [Previous - Fine-Tuning Llama 3](./04-fine-tuning-llama-3-complete-qlora-training-pipeline.md)

➡️ [Next - Weights & Biases Tutorial](./06-weights-and-biases-tutorial-tracking-llm-fine-tuning.md)

---

<br>
<br>

---

[⬅️ Previous: Fine-Tuning Llama 3: Complete QLoRA Training Pipeline](./04-fine-tuning-llama-3-complete-qlora-training-pipeline.md) · [📚 Contents](../README.md) · [Next: Weights & Biases Tutorial: Tracking LLM Fine-Tuning Experiments ➡️](./06-weights-and-biases-tutorial-tracking-llm-fine-tuning.md)
