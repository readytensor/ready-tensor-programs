<!-- Generated from Ready Tensor assessment aaie-agentic-ai-intro. Edit the converter, not this file. -->

# Agentic AI Foundations Quiz

[⬅️ All quizzes](./README.md) · Program: [Agentic AI Essentials](../programs/1-agentic-ai-essentials/README.md)

Test your understanding of core agentic AI foundational concepts.

- Topics covered: workflows vs agents, use case selection, and essential tools
- Takes 4-5 minutes - passing score is 80%
- Covers content from Unit 1 of Agentic AI Essentials Program

**How to use it:** answer each question yourself, then open **Show answer** to check. There are 24 questions.

---

### 1. What is the defining characteristic of Agentic AI compared to traditional software and AI/ML systems?

_Agentic AI Fundamentals_

- **A.** It integrates with external APIs and tools to perform tasks
- **B.** It automates repetitive, rule-based processes with predefined triggers and actions
- **C.** It performs text predictions or classifications based on trained models
- **D.** It can autonomously plan, decide, and act toward a goal using LLMs

<details>
<summary>Show answer</summary>

**Answer: D.** It can autonomously plan, decide, and act toward a goal using LLMs

Agentic AI systems can autonomously plan, decide, and act toward goals without constant human direction. This autonomy distinguishes them from traditional software and fixed workflows.

</details>

### 2. Which statement best describes an LLM workflow?

_Agentic AI Fundamentals_

- **A.** A system where the LLM decides what actions to take next to achieve a specified goal
- **B.** A predictable pipeline where an LLM is used within a sequence of steps predefined by the developer
- **C.** A group of agents collaborating on tasks
- **D.** A system that learns new behaviors at runtime

<details>
<summary>Show answer</summary>

**Answer: B.** A predictable pipeline where an LLM is used within a sequence of steps predefined by the developer

LLM workflows are predictable pipelines where an LLM is used within a sequence of steps predefined by the developer, unlike agents which make dynamic decisions.

</details>

### 3. Why are LLM workflows typically preferred over agent-based systems in production?

_Agentic AI Fundamentals_

- **A.** They are more autonomous
- **B.** They eliminate the need for prompt engineering
- **C.** They are usually faster, cheaper, and more reliable
- **D.** They eliminate the need for human oversight

<details>
<summary>Show answer</summary>

**Answer: C.** They are usually faster, cheaper, and more reliable

Workflows offer predictability and reliability, making them faster, cheaper, and more reliable for production environments where consistency is critical.

</details>

### 4. You build a system that takes a document, inserts it into an LLM prompt asking for a summary, and returns the result. What type of system is this?

_Agentic AI Fundamentals_

- **A.** A traditional software system
- **B.** An LLM workflow
- **C.** A single-agent system
- **D.** A multi-agent system

<details>
<summary>Show answer</summary>

**Answer: B.** An LLM workflow

This is an LLM workflow - a predefined sequence where the LLM is used as one step in a fixed pipeline, not an agent making dynamic decisions.

</details>

### 5. What are the three fundamental architectural components of an AI agent?

_Agent Architecture & Components_

- **A.** Planning, reasoning, and refinement
- **B.** LLM (brain), tools (hands), and memory (recall)
- **C.** Input, processing, and output
- **D.** User interface, database, and API

<details>
<summary>Show answer</summary>

**Answer: B.** LLM (brain), tools (hands), and memory (recall)

AI agents consist of an LLM (brain for reasoning), tools (hands for actions), and memory (recall for context). These three components work together to enable autonomous behavior.

</details>

### 6. Why are tools a critical component of AI agents?

_Agent Architecture & Components_

- **A.** They make the agent faster at generating text
- **B.** They allow the agent to learn new weights during runtime
- **C.** They enable the agent to interact with external systems and data
- **D.** They replace the need for memory

<details>
<summary>Show answer</summary>

**Answer: C.** They enable the agent to interact with external systems and data

Tools give agents the ability to interact with external systems and data, transforming them from passive responders into active systems that can take real-world actions.

</details>

### 7. How do you enable an AI agent to plan steps, reason through a task, and refine its output?

_Agent Architecture & Components_

- **A.** By selecting a more advanced LLM trained on scientific literature
- **B.** By defining prompting strategies and system design choices that guide the agent's behavior
- **C.** By adding more hardware resources like state-of-the-art GPUs
- **D.** By connecting the agent to external APIs and using Model Context Protocol (MCP)

<details>
<summary>Show answer</summary>

**Answer: B.** By defining prompting strategies and system design choices that guide the agent's behavior

Agents do not gain planning or reasoning abilities automatically. These behaviors are enabled through deliberate prompting strategies and system design choices.

</details>

### 8. What is the purpose of planning behaviors like Chain-of-Thought or Self-Ask?

_Agent Architecture & Components_

- **A.** To permanently improve the model's weights
- **B.** To help the agent break complex tasks into manageable steps
- **C.** To store intermediate results in long-term memory
- **D.** To limit the response size of the LLM

<details>
<summary>Show answer</summary>

**Answer: B.** To help the agent break complex tasks into manageable steps

Planning behaviors help agents break complex tasks into manageable steps, improving reasoning quality and making the thought process more transparent and debuggable.

</details>

### 9. What is the primary purpose of the Reflection pattern in agentic systems?

_Agent Architecture & Components · preferred_

- **A.** To make the agent respond faster
- **B.** To allow the system to critique and improve its outputs before presenting them to the user
- **C.** To reduce the cost of LLM calls
- **D.** To enable multi-agent coordination

<details>
<summary>Show answer</summary>

**Answer: B.** To allow the system to critique and improve its outputs before presenting them to the user

The Reflection pattern enables self-improvement by having the system critique and refine its outputs before presenting them, leading to higher quality results.

</details>

### 10. Which framework specializes in evaluating RAG system quality?

_Agent Architecture & Components · preferred_

- **A.** pytest
- **B.** Guardrails
- **C.** RAGAS
- **D.** LangSmith

<details>
<summary>Show answer</summary>

**Answer: C.** RAGAS

RAGAS (Retrieval Augmented Generation Assessment) is specifically designed to evaluate RAG systems with metrics for retrieval quality, faithfulness, and answer relevance.

</details>

### 11. Which scenario is most likely a strongest fit for an agentic AI system?

_Use Cases & Decision Making_

- **A.** A deterministic form-filling process
- **B.** A multi-step research task that must adapt based on what it discovers
- **C.** A classification task like sentiment analysis
- **D.** A scheduled script that updates a dashboard of business KPIs

<details>
<summary>Show answer</summary>

**Answer: B.** A multi-step research task that must adapt based on what it discovers

Agentic AI excels at open-ended research tasks that require adapting based on discoveries - scenarios where the path forward isn't predetermined and requires dynamic decision-making.

</details>

### 12. When is Robotic Process Automation (RPA) typically a better choice than agentic AI?

_Use Cases & Decision Making_

- **A.** When tasks are ambiguous and dynamic
- **B.** When processes are repetitive and deterministic
- **C.** When tool selection is required
- **D.** When reasoning across sources is needed

<details>
<summary>Show answer</summary>

**Answer: B.** When processes are repetitive and deterministic

RPA is ideal for repetitive, deterministic processes with clear rules. When tasks are predictable and don't require adaptation, RPA is faster, cheaper, and more reliable than agentic systems.

</details>

### 13. When should traditional machine learning models be preferred over agentic AI?

_Use Cases & Decision Making_

- **A.** When reasoning across sources is required
- **B.** When outputs vary by user intent
- **C.** When the task is fundamentally a prediction problem
- **D.** When tool use is involved

<details>
<summary>Show answer</summary>

**Answer: C.** When the task is fundamentally a prediction problem

Traditional ML models are specifically designed for prediction problems with labeled data. They're more efficient and reliable than agentic systems for tasks like classification or regression.

</details>

### 14. Why is human-in-the-loop design important in high-stakes domains like healthcare or finance?

_Use Cases & Decision Making_

- **A.** Agentic AI cannot use tools available in these domains
- **B.** Agentic AI cannot understand domain-specific terminology
- **C.** LLM-based agents are non-deterministic and can produce incorrect or hallucinated outputs
- **D.** Use of autonomous agents is disallowed in regulated industries

<details>
<summary>Show answer</summary>

**Answer: C.** LLM-based agents are non-deterministic and can produce incorrect or hallucinated outputs

In high-stakes domains like healthcare or finance, failures can cause serious harm. Human oversight provides a safety net and accountability that autonomous systems alone cannot guarantee.

</details>

### 15. Which of the following email-related tasks best represents a good use case for agentic AI?

_Use Cases & Decision Making_

- **A.** Automatically forwarding emails based on predefined sender and keyword rules
- **B.** Classifying incoming emails into predefined categories (such as spam vs no-spam)
- **C.** Extracting phone numbers and email addresses from emails
- **D.** Reviewing a user's emails, extracting relevant context, and drafting a tailored response

<details>
<summary>Show answer</summary>

**Answer: D.** Reviewing a user's emails, extracting relevant context, and drafting a tailored response

Agentic AI is best suited for tasks that require understanding context, reasoning across multiple steps, and adapting outputs based on intent. The other options represent automation, traditional machine learning, or fixed rule-based software.

</details>

### 16. Your friend wants to build a fully autonomous stock-trading bot. What should be the FIRST concern?

_Use Cases & Decision Making_

- **A.** Infrastructure and system speed, since profitable trading often depends on low-latency execution
- **B.** Guardrails and human oversight to manage risk from non-deterministic and potentially erroneous decisions
- **C.** Plain-language understanding to interpret earnings reports and market sentiment
- **D.** Tool integration with brokerage accounts and financial data sources

<details>
<summary>Show answer</summary>

**Answer: B.** Guardrails and human oversight to manage risk from non-deterministic and potentially erroneous decisions

Autonomous systems operating in financial markets can make irreversible decisions under uncertainty. Establishing safeguards and oversight is critical before optimizing performance or capabilities.

</details>

### 17. What is the recommended approach when starting a new agentic AI project?

_Use Cases & Decision Making_

- **A.** Start by choosing the most advanced LLM available, then simplify later to reduce costs
- **B.** Start with simple workflows and introduce agents only when greater autonomy is clearly required
- **C.** Begin with a full agentic framework to future-proof the system
- **D.** Build autonomous agents first, then constrain their behavior over time

<details>
<summary>Show answer</summary>

**Answer: B.** Start with simple workflows and introduce agents only when greater autonomy is clearly required

Start simple and add complexity only when needed. This principle helps avoid over-engineering, reduces debugging challenges, and ensures you build what's actually necessary.

</details>

### 18. When is an AI agent most appropriate?

_Use Cases & Decision Making_

- **A.** Single-step or simple LLM calls with a fixed prompt
- **B.** Tasks where the input-output pattern is fully predictable and text-based
- **C.** Open-ended problems with unpredictable steps
- **D.** Tasks that can be solved reliably with a scripted workflow

<details>
<summary>Show answer</summary>

**Answer: C.** Open-ended problems with unpredictable steps

True agents shine in open-ended problems where the steps cannot be predetermined. When tasks require dynamic adaptation and decision-making, agents provide value over fixed workflows.

</details>

### 19. What is the primary role of agentic frameworks like LangChain or LlamaIndex?

_Tools, Frameworks & Infrastructure_

- **A.** Minimize prompt engineering by providing built-in reasoning and planning capabilities
- **B.** Provide pre-trained agents
- **C.** Orchestrate LLMs, tools, memory, and control flow
- **D.** Fine-tune models automatically

<details>
<summary>Show answer</summary>

**Answer: C.** Orchestrate LLMs, tools, memory, and control flow

These frameworks orchestrate the integration of LLMs with tools, memory, and control flow - handling the plumbing so developers can focus on building functionality rather than infrastructure.

</details>

### 20. Why might developers choose different tools for personal vs enterprise systems?

_Tools, Frameworks & Infrastructure_

- **A.** Enterprises prefer tools developed by large companies
- **B.** Enterprises must use open-source
- **C.** Enterprises require reliability, security, and compliance
- **D.** Personal projects cannot be deployed on cloud infrastructure

<details>
<summary>Show answer</summary>

**Answer: C.** Enterprises require reliability, security, and compliance

Enterprise systems require reliability, security, compliance, and support that personal projects don't. These requirements often necessitate different tooling choices and infrastructure.

</details>

### 21. When are raw API calls or SDKs preferable to agentic frameworks?

_Tools, Frameworks & Infrastructure_

- **A.** For enterprise applications
- **B.** For simple or lightweight use cases
- **C.** When working with proprietary LLMs such as from OpenAI or Anthropic
- **D.** Never

<details>
<summary>Show answer</summary>

**Answer: B.** For simple or lightweight use cases

For simple or lightweight use cases, frameworks can be overkill. Raw APIs/SDKs offer more control, less overhead, and simpler debugging when you don't need orchestration features.

</details>

### 22. What is the Model Context Protocol (MCP)?

_Tools, Frameworks & Infrastructure · preferred_

- **A.** A new LLM developed by Anthropic
- **B.** A standardized way to connect tools to LLMs
- **C.** An encryption protocol for securing LLM inputs and outputs
- **D.** A protocol for coordinating communication between multiple agents

<details>
<summary>Show answer</summary>

**Answer: B.** A standardized way to connect tools to LLMs

MCP provides a standardized way to connect tools and data sources to LLMs, similar to how HTTP standardized web communication. It simplifies integration and makes systems more modular.

</details>

### 23. Which statement best captures the tradeoff between cloud APIs and local LLMs?

_Tools, Frameworks & Infrastructure · preferred_

- **A.** Cloud APIs are better for agentic systems with thousands of concurrent users
- **B.** Cloud APIs are better when working with advanced LLMs; local models are better for smaller language models
- **C.** Cloud APIs are easier to start; local models offer data privacy, control and no rate limits
- **D.** Cloud APIs are used for prototyping. Local models are only for production

<details>
<summary>Show answer</summary>

**Answer: C.** Cloud APIs are easier to start; local models offer data privacy, control and no rate limits

Cloud APIs offer convenience and cutting-edge models with minimal setup. Local models provide control, privacy, and no rate limits but require more technical expertise and infrastructure.

</details>

### 24. Which of the following is NOT a primary advantage of using Ollama?

_Tools, Frameworks & Infrastructure · preferred_

- **A.** Running LLMs locally with full privacy and control
- **B.** No API rate limits or usage-based pricing
- **C.** Consistently better model quality than cloud-based APIs
- **D.** Offline usage after models are downloaded

<details>
<summary>Show answer</summary>

**Answer: C.** Consistently better model quality than cloud-based APIs

Ollama's main advantages include running models locally with full privacy and control, no API rate limits, and offline usage. It does not inherently provide better model quality.

</details>

---

## How did you do?

The suggested passing score is 80%.

**Excellent Work! Unit 1 Mastered**  
You've demonstrated strong understanding of agentic AI fundamentals. You're ready to move forward with confidence.

- You've mastered the core concepts - proceed to Unit 2
- Consider helping peers in the community who may be struggling with these topics

**Well Done! Solid Understanding**  
You have a good grasp of Unit 1 concepts. You're ready to continue to Unit 2.

- You've got the fundamentals - keep building on this foundation
- Review any questions you missed to strengthen specific areas

**Review Recommended**  
You understand some concepts but would benefit from reviewing Week 1 materials before moving forward.

- Review Lessons 1-3 on agent fundamentals and workflow distinctions
- Revisit Lesson 4 on tools and frameworks (LangChain, LlamaIndex, MCP)
- Re-watch Lesson 5 on agents vs workflows with practical examples
- Check Lesson 6 on getting free API access to LLMs for hands-on practice
- Focus on understanding when to use workflows vs agents
- Join the Discord community to discuss concepts that are unclear

**Let's Strengthen Your Foundation**  
Week 1 concepts need more review. Take time to revisit the lessons - these fundamentals are critical for the rest of the program.

- Rewatch all Week 1 video lessons carefully
- Start with Lesson 1: What is Agentic AI - ensure you understand core definitions
- Review Lesson 2: Core Components (LLM, tools, memory)
- Study Lesson 3: Real-World Applications and when to use different approaches
- Work through Lesson 4: Tools of the Trade (frameworks and evaluation)
- Master Lesson 5: Agents vs Workflows - this distinction is fundamental
- Complete Lesson 6: Getting free API access - set yourself up for hands-on work
- Take notes on the key distinctions between agents, workflows, RPA, and ML
- Reach out in Discord - the community is here to help
- Not yet enrolled? Join the program to access all materials and support
