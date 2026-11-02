<!-- Generated from Ready Tensor lesson w7RmaSJZ. Edit the converter, not this file. -->

# Static Batching: Why Your GPU Is Sitting Idle During LLM Inference

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 7 - LLM Inference Fundamentals & Optimization](./README.md) · Lesson 8 of 10  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

[![Watch on YouTube: Static Batching: Why Your GPU Is Sitting Idle During LLM Inference](https://img.youtube.com/vi/kT5ldzh04u0/hqdefault.jpg)](https://www.youtube.com/watch?v=kT5ldzh04u0)

In this video, we deep dive into static batching, the simplest yet most restrictive way to handle LLM inference requests. You will see exactly how a single slow request can bottleneck your entire system, leaving your GPU underutilized while users wait in a queue.

You'll learn how to:

- Visualize the lifecycle of an inference batch from collection to completion

- Identify the batch lock-in effect and its impact on throughput

- Understand why variable response lengths cause GPU fragmentation

- Measure the hidden costs of queue starvation for new requests

- Recognize the limitations that lead to the need for continuous batching

## Resources

- [Unit 7 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week7)

---

[⬅️ Previous: Post-Training Quantization](./07-post-training-quantization.md) · [📚 Contents](../README.md) · [Next: Continuous Batching: Optimize LLM Serving Throughput and Latency ➡️](./09-continuous-batching-optimize-llm-serving-throughput-and.md)
