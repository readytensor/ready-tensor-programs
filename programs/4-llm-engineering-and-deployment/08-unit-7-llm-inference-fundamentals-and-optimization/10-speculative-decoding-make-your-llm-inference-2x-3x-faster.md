<!-- Generated from Ready Tensor lesson tJgcYiqG. Edit the converter, not this file. -->

# Speculative Decoding: Make Your LLM Inference 2x-3x Faster

**Program:** [LLM Engineering and Deployment](../README.md) · **Unit:** [Unit 7 - LLM Inference Fundamentals & Optimization](./README.md) · Lesson 10 of 10  
**Authors:** Ready Tensor · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

[![Watch on YouTube: Speculative Decoding: Make Your LLM Inference 2x-3x Faster](https://img.youtube.com/vi/etz4VCx02rI/hqdefault.jpg)](https://www.youtube.com/watch?v=etz4VCx02rI)

In this video, we break down speculative decoding, one of the most effective techniques for speeding up large language model inference. You will learn how to overcome the sequential bottleneck of autoregressive decoding to make models like Llama-70B or GPT-class models respond significantly faster without losing output quality.

You'll learn how to:

- Understand the problem with sequential autoregressive decoding

- Use a small draft model to speculate multiple tokens ahead

- Verify batches of tokens in a single target model forward pass

- Accept and correct tokens to maintain high-quality output

- Optimize the three key parameters: speed ratio, acceptance rate, and verification overhead

## Resources

- [Unit 7 Code Repository](https://github.com/readytensor/rt-llm-eng-cert-week7)

---

[⬅️ Previous: Continuous Batching: Optimize LLM Serving Throughput and Latency](./09-continuous-batching-optimize-llm-serving-throughput-and.md) · [📚 Contents](../README.md) · [Next: Unit 8 Overview:  LLM Inference Tools & Frameworks ➡️](../09-unit-8-llm-inference-tools-and-frameworks/01-unit-8-overview-llm-inference-tools-and-frameworks.md)
