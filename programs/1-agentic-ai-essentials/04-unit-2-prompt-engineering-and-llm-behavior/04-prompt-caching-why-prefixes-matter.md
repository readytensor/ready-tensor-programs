<!-- Generated from Ready Tensor lesson 8SaF3UOW. Edit the converter, not this file. -->

# Prompt Caching: Why Prefixes Matter

**Program:** [Agentic AI Essentials](../README.md) · **Unit:** [Unit 2 - Prompt Engineering and LLM Behavior](./README.md) · Lesson 4 of 10  
**Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

[![Watch on YouTube: Prompt Caching: Why Prefixes Matter](https://img.youtube.com/vi/AMwrLF_TeWo/hqdefault.jpg)](https://www.youtube.com/watch?v=AMwrLF_TeWo)

In this video, we walk through how prompt caching actually works inside major LLM APIs and show why two prompts with identical content can end up with wildly different bills. By the end, you'll know exactly why prompt order matters and how to structure prompts so the cache works for you on every call.

You'll learn how to:

- Understand what KV vectors are and why every token position triggers fresh computation
- See how prefix trees structure cached attention state across requests
- Identify why cache hits depend on prefix order, not total content
- Structure prompts so stable content sits first and variable content sits last
- Recognize the silent failure mode of cache eviction
- Apply this design pattern across Anthropic, OpenAI, and Gemini APIs

---

[⬅️ Previous: System Prompts: Your AI's Operating Manual](./03-system-prompts-your-ai-s-operating-manual.md) · [📚 Contents](../README.md) · [Next: LLM Reasoning Techniques: Chain-of-Thought, ReAct, Self-Ask ➡️](./05-llm-reasoning-techniques-chain-of-thought-react-self-ask.md)
