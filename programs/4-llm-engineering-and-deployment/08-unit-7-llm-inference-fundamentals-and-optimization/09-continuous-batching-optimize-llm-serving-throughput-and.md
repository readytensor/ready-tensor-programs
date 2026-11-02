<!-- Generated from Ready Tensor lesson Vr0bm6TF. Edit the converter, not this file. -->

# Continuous Batching: Optimize LLM Serving Throughput and Latency

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 7 - LLM Inference Fundamentals & Optimization](./README.md) · Lesson 9 of 10  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

[![Watch on YouTube: Continuous Batching: Optimize LLM Serving Throughput and Latency](https://img.youtube.com/vi/iiyu86UZwGg/hqdefault.jpg)](https://www.youtube.com/watch?v=iiyu86UZwGg)

In this video, we dive deep into continuous batching, the industry-standard technique for high-performance LLM serving. You will see exactly how it solves the common problems of static batching—like batch lock-in and wasted GPU cycles—by allowing requests to join and leave the execution batch dynamically.

You'll learn how to:

- Identify the three main limitations of static batching

- Understand hybrid batching and chunked prefill mechanics

- Visualize a real-time request pipeline from arrival to completion

- Efficiently process new request prefills without stalling active decodes

- Maximize GPU utilization by resizing batches on the fly

## Resources

- [Unit 7 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week7)

---

[⬅️ Previous: Static Batching: Why Your GPU Is Sitting Idle During LLM Inference](./08-static-batching-why-your-gpu-is-sitting-idle-during-llm.md) · [📚 Contents](../README.md) · [Next: Speculative Decoding: Make Your LLM Inference 2x-3x Faster ➡️](./10-speculative-decoding-make-your-llm-inference-2x-3x-faster.md)
