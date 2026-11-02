<!-- Generated from Ready Tensor assessment aaie-prompt-engineering-quiz. Edit the converter, not this file. -->

# Prompt Engineering Fundamentals

[⬅️ All quizzes](./README.md) · Program: [Agentic AI Essentials](../programs/1-agentic-ai-essentials/README.md)

Test your understanding of core LLM concepts, prompt engineering techniques, and reasoning strategies.

- Topics covered: LLM API calls, prompt templates, system prompts, reasoning techniques
- Takes 6-8 minutes - passing score is 80%
- Covers content from Unit 2 of Agentic AI Essentials Program

**How to use it:** answer each question yourself, then open **Show answer** to check. There are 22 questions.

---

### 1. What is an LLM fundamentally doing when you make an API call with a text prompt?

_Prompting and LLM API Calls_

- **A.** Searching its training database for the most relevant stored answer
- **B.** Predicting and generating the most likely text continuation based on training patterns
- **C.** Executing logical operations to compute the correct answer
- **D.** Executing predefined rules written by the system developers

<details>
<summary>Show answer</summary>

**Answer: B.** Predicting and generating the most likely text continuation based on training patterns

LLMs generate text by predicting what comes next based on patterns learned during training. They don't retrieve stored facts or search databases - they generate probable continuations.

</details>

### 2. What does it mean to "ground" an LLM's response?

_Prompting and LLM API Calls_

- **A.** Limiting the model's creativity by lowering temperature
- **B.** Forcing the model to show intermediate reasoning steps
- **C.** Constraining the model to base its answer on provided external information
- **D.** Storing the output in a database for later use

<details>
<summary>Show answer</summary>

**Answer: C.** Constraining the model to base its answer on provided external information

Grounding means constraining the model to base its answer on provided external information, reducing hallucinations by anchoring responses to specific sources or context.

</details>

### 3. Beyond the text content, what other useful information do LLM API responses typically include?

_Prompting and LLM API Calls_

- **A.** Upcoming model updates
- **B.** Metadata like token counts, model name, response time, and other debugging information
- **C.** Statutory disclaimers about validity and accuracy of responses
- **D.** The training data sources used

<details>
<summary>Show answer</summary>

**Answer: B.** Metadata like token counts, model name, response time, and other debugging information

LLM API responses include valuable metadata such as token counts, model name, response time, and other debugging information that helps developers monitor and optimize their applications.

</details>

### 4. In the context of LLM-based applications, what is a prompt template?

_Prompting and LLM API Calls_

- **A.** A pre-trained model configuration optimized for reuse
- **B.** A reusable prompt structure with placeholders for dynamic inputs
- **C.** A technique for reducing token usage in large prompts
- **D.** A system-level instruction that remains fixed across all interactions

<details>
<summary>Show answer</summary>

**Answer: B.** A reusable prompt structure with placeholders for dynamic inputs

A prompt template is a reusable prompt structure with placeholders for dynamic inputs, allowing consistent prompt formatting while accommodating variable content.

</details>

### 5. Why are prompt templates especially valuable in production LLM workflows?

_Prompting and LLM API Calls_

- **A.** They encourage more creative and varied model outputs
- **B.** They allow dynamic inputs to be handled consistently and simplify maintenance
- **C.** They increase the model's inherent reasoning ability
- **D.** They remove the need for validation and error handling

<details>
<summary>Show answer</summary>

**Answer: B.** They allow dynamic inputs to be handled consistently and simplify maintenance

Prompt templates allow dynamic inputs to be handled consistently across many requests, simplifying maintenance and ensuring reliable behavior in production systems.

</details>

### 6. What is the primary benefit of using a modular approach to prompt design?

_Prompting and LLM API Calls_

- **A.** It makes prompts shorter and easier to read
- **B.** It creates reusable components that can be adjusted individually without rewriting the entire prompt
- **C.** It eliminates the need for examples in prompts
- **D.** It guarantees that the AI will never make mistakes

<details>
<summary>Show answer</summary>

**Answer: B.** It creates reusable components that can be adjusted individually without rewriting the entire prompt

Modular prompt design allows you to create reusable components (like role, tone, or format) that can be mixed and matched across different use cases, and adjusted individually without rewriting entire prompts.

</details>

### 7. What is the main purpose of assigning a role or persona to an AI in a prompt?

_Prompting and LLM API Calls_

- **A.** To reduce latency
- **B.** To change the model's underlying knowledge
- **C.** To guide voice, audience awareness, and communication style
- **D.** To enable multi-turn memory

<details>
<summary>Show answer</summary>

**Answer: C.** To guide voice, audience awareness, and communication style

Assigning a role or persona guides the AI's voice, audience awareness, and communication style, helping it respond in a manner appropriate to the context and user needs.

</details>

### 8. When building prompts for API calls, why is it important to include modular prompt components such as style/tone, role, output format, etc.?

_Prompting and LLM API Calls_

- **A.** API based LLMs are trained differently and require more modular prompts
- **B.** API calls are stateless with no memory or prior context, so each prompt must be self-contained
- **C.** It ensures the responses are faster
- **D.** API calls only accept prompts with modular structure

<details>
<summary>Show answer</summary>

**Answer: B.** API calls are stateless with no memory or prior context, so each prompt must be self-contained

API calls are stateless with no memory or prior context, so each prompt must be self-contained with all necessary instructions to produce the desired output.

</details>

### 9. What is the primary purpose of a system prompt in an LLM-based application?

_System Prompts_

- **A.** To provide the model with new factual knowledge
- **B.** To define the AI's behavior, boundaries, and identity across all interactions
- **C.** To store conversation history
- **D.** To inform the LLM about the system infrastructure on which the application runs

<details>
<summary>Show answer</summary>

**Answer: B.** To define the AI's behavior, boundaries, and identity across all interactions

System prompts define the AI's behavior, boundaries, and identity across all interactions, establishing consistent guidelines that persist throughout the conversation.

</details>

### 10. How do system prompts differ from user prompts?

_System Prompts_

- **A.** System prompts are needed only in chatbot applications whereas user prompts are needed in all applications
- **B.** System prompts define ongoing behavior, while user prompts define individual tasks
- **C.** System prompts are only used during training
- **D.** System prompts cannot include formatting instructions

<details>
<summary>Show answer</summary>

**Answer: B.** System prompts define ongoing behavior, while user prompts define individual tasks

System prompts define ongoing behavior and constraints that apply across all interactions, while user prompts define specific tasks or questions for individual requests.

</details>

### 11. Why are system prompts considered a "first line of defense" against hallucinations and misuse?

_System Prompts_

- **A.** They permanently prevent incorrect outputs
- **B.** They allow developers to override the model's weights
- **C.** They establish scope, refusal rules, and ethical constraints
- **D.** They detect errors after responses are generated

<details>
<summary>Show answer</summary>

**Answer: C.** They establish scope, refusal rules, and ethical constraints

System prompts establish scope, refusal rules, and ethical constraints that help prevent inappropriate outputs, though they must be combined with other safeguards for production use.

</details>

### 12. What is the "transparency test" for system prompts?

_System Prompts_

- **A.** Testing whether the system prompt makes the AI respond faster
- **B.** Ensuring the system prompt would be acceptable if publicly shared, like on the front page of a newspaper
- **C.** Checking if the system prompt includes all technical specifications
- **D.** Verifying that users can see the system prompt on demand

<details>
<summary>Show answer</summary>

**Answer: B.** Ensuring the system prompt would be acceptable if publicly shared, like on the front page of a newspaper

The transparency test asks whether your system prompt would be acceptable if publicly shared, like on the front page of a newspaper, ensuring ethical and appropriate instructions.

</details>

### 13. Why should developers assume that system prompts may eventually be exposed to users?

_System Prompts_

- **A.** Because models intentionally reveal them when requested
- **B.** Because system prompts are public by default
- **C.** Because prompt injection, probing, or debugging can cause leakage
- **D.** Because regulations such as GDPR require system prompts to be made available to all users

<details>
<summary>Show answer</summary>

**Answer: C.** Because prompt injection, probing, or debugging can cause leakage

System prompts can be exposed through prompt injection attacks, user probing, or debugging processes, so they should be written with the assumption they may become visible.

</details>

### 14. Which statement about system prompts and AI safety is true in production LLM systems?

_System Prompts_

- **A.** Expertly designed system prompts can guarantee safe behavior of agentic AI applications.
- **B.** System prompts eliminate the need for monitoring or validation once deployed.
- **C.** System prompts must be combined with additional safeguards such as validation, monitoring, and filtering
- **D.** System prompts only function correctly when used with proprietary LLMs

<details>
<summary>Show answer</summary>

**Answer: C.** System prompts must be combined with additional safeguards such as validation, monitoring, and filtering

System prompts help guide behavior but cannot fully prevent misuse or failures. Production systems rely on multiple layers of safeguards working together.

</details>

### 15. What is the primary purpose of using reasoning techniques like Chain of Thought, ReAct, and Self-Ask?

_Reasoning Techniques_

- **A.** I dont know the answer
- **B.** To trigger structured text generation patterns that produce more thorough, step-by-step responses
- **C.** To enable LLMs to truly think and reason like expert humans
- **D.** To inform the LLM to use scientific or mathematical tools for better responses

<details>
<summary>Show answer</summary>

**Answer: B.** To trigger structured text generation patterns that produce more thorough, step-by-step responses

These techniques trigger structured text generation patterns that the model learned during training, producing more thorough, step-by-step responses without creating true reasoning.

</details>

### 16. Which reasoning technique is best suited for this prompt: "A company has 120 employees. 40% work remotely. Of the remaining employees, 25% work part-time. How many work full-time on-site?"

_Reasoning Techniques_

- **A.** ReAct
- **B.** Self-Ask
- **C.** Chain of Thought
- **D.** I dont know the answer

<details>
<summary>Show answer</summary>

**Answer: C.** Chain of Thought

Chain of Thought is ideal for multi-step mathematical or logical problems that require sequential reasoning through intermediate steps to reach the final answer.

</details>

### 17. You see this instruction in a prompt. Which reasoning technique is being used?

_Reasoning Techniques_

```
Use this systematic approach to provide your response:
1. Thought: What approaches could I take to solve this?
2. Action: Choose and implement the best approach
3. Observation: What happened? What did I learn?
4. Reflection: Do I have enough information to provide my final answer, or should I try a different approach?
(Repeat steps 1-4 as needed)
Then provide your final answer.
```

- **A.** Chain of Thought
- **B.** ReAct
- **C.** Self-Ask
- **D.** Direct prompting with structured output

<details>
<summary>Show answer</summary>

**Answer: B.** ReAct

This is the ReAct pattern, which alternates between reasoning (Thought/Reflection) and taking actions (Action/Observation). The cyclical nature of Think→Act→Observe→Reflect distinguishes it from other techniques.

</details>

### 18. What distinguishes ReAct from the other reasoning techniques?

_Reasoning Techniques_

- **A.** I dont know the answer
- **B.** ReAct explicitly alternates between thinking and taking actions
- **C.** ReAct works well with small language models
- **D.** ReAct works better for coding tasks

<details>
<summary>Show answer</summary>

**Answer: B.** ReAct explicitly alternates between thinking and taking actions

ReAct explicitly alternates between thinking (reasoning) and acting (using tools or searching), making it ideal for tasks that require external information or tool use.

</details>

### 19. Which reasoning technique is best suited for this prompt: "Who lived longer, the author of '1984' or the first person to walk on the Moon?"

_Reasoning Techniques_

- **A.** Chain of Thought
- **B.** ReAct
- **C.** Self-Ask
- **D.** I dont know the answer

<details>
<summary>Show answer</summary>

**Answer: C.** Self-Ask

Self-Ask is ideal for questions that require breaking down into sub-questions, each potentially requiring separate lookups or reasoning before combining answers.

</details>

### 20. Why do reasoning techniques like Chain of Thought work, even though LLMs don't actually "think"?

_Reasoning Techniques_

- **A.** I dont know the answer
- **B.** They increase the model's ability to compute complex operations
- **C.** They prompt the model to follow structured problem-solving patterns learned from human examples
- **D.** They convert probabilistic text generation into symbolic logic

<details>
<summary>Show answer</summary>

**Answer: C.** They prompt the model to follow structured problem-solving patterns learned from human examples

These techniques trigger patterns of structured problem-solving that the model learned from human-written examples in its training data, mimicking reasoning without true understanding.

</details>

### 21. What is a key limitation of all reasoning techniques in LLMs?

_Reasoning Techniques_

- **A.** They only work with specific model architectures
- **B.** They make the model slower
- **C.** They make outputs more structured but don't guarantee factual correctness
- **D.** I dont know the answer

<details>
<summary>Show answer</summary>

**Answer: C.** They make outputs more structured but don't guarantee factual correctness

Reasoning techniques make outputs more structured and thorough, but they don't guarantee factual correctness - the model can still hallucinate or make logical errors.

</details>

### 22. How do you implement a reasoning technique like Chain of Thought in practice?

_Reasoning Techniques_

- **A.** Fine-tune the LLM specifically for that reasoning technique
- **B.** Add a reasoning instruction to your prompt (e.g., "Let's think step by step")
- **C.** Use a specialized model architecture that enbles reasoning capabilities
- **D.** I dont know the answer

<details>
<summary>Show answer</summary>

**Answer: B.** Add a reasoning instruction to your prompt (e.g., "Let's think step by step")

Reasoning techniques are implemented simply by adding instructions to your prompt (e.g., "Let's think step by step"), not through fine-tuning or special API parameters.

</details>

---

## How did you do?

The suggested passing score is 80%.

**Excellent Work! Unit 4 Mastered**  
You've demonstrated strong understanding of LLM fundamentals and prompt engineering. You're ready 
to apply these concepts in building agentic systems.

- You've mastered the core concepts of prompt engineering.
- Consider experimenting with different reasoning techniques in your own projects
- Share your knowledge with peers in the community who may be learning these concepts

**Well Done! Solid Understanding**  
You have a good grasp of LLM fundamentals and prompt engineering. You're ready to continue building on 
this foundation.

- You've got the fundamentals - keep practicing with real LLM API calls
- Review any questions you missed to strengthen specific areas
- Experiment with prompt templates and reasoning techniques in hands-on projects

**Review Recommended**  
You understand some concepts but would benefit from reviewing Unit 4 materials before moving forward.

- Review lessons on basic LLM API calls and response structure
- Revisit the section on grounding and how to constrain LLM responses
- Study prompt templates and their role in production workflows
- Focus on understanding the difference between system prompts and user prompts
- Practice identifying when to use Chain of Thought vs ReAct vs Self-Ask
- Work through examples of modular prompt design
- Join the Discord community to discuss concepts that are unclear

**Let's Strengthen Your Foundation**  
Unit 4 concepts need more review. Take time to revisit the lessons - these fundamentals are critical for 
building effective agentic AI systems.

- Rewatch all Unit 4 video lessons carefully
- Start with the basics: understand what happens in a basic LLM API call
- Study the concept of grounding and why it's important for accuracy
- Learn about prompt templates and why they're essential for production systems
- Master the difference between system prompts and user prompts
- Understand the transparency test and why system prompts can be exposed
- Study each reasoning technique: Chain of Thought, ReAct, and Self-Ask
- Practice identifying which reasoning technique fits different problem types
- Remember: reasoning techniques trigger patterns, they don't create true reasoning
- Work through hands-on examples with real LLM APIs
- Reach out in Discord - the community is here to help
- Not yet enrolled? Join the program to access all materials and support
