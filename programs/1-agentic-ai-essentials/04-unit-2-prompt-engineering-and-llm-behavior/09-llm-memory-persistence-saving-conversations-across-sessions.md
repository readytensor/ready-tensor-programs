<!-- Generated from Ready Tensor lesson Ax1KnCSIt9QI. Edit the converter, not this file. -->

# LLM Memory Persistence: Saving Conversations Across Sessions

**Program:** [Agentic AI Essentials](../README.md) · **Unit:** [Unit 2 - Prompt Engineering and LLM Behavior](./README.md) · Lesson 9 of 10  
**Authors:** Mohamed Abdelhamid, Victory Nnaji · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![AAIE-U2L8 Conversation Memory Persistence.webp](./images/09-aaie-u2l8-conversation-memory-persistence.webp)

---

[🏠 Home - All Lessons](../README.md)

[⬅️ Previous - Memory Management Strategies](./08-llm-memory-management-strategies-for-long-conversations.md)\
[➡️ Next - Unit 2 Knowledge Check](./10-unit-2-knowledge-check-prompting-reasoning-and-llm-workflows.md)

---

> [!NOTE]
>
> **TL;DR**
>
> Learn how to save and restore conversation history so users can continue where they left off. This transforms your AI assistant from a one-off tool into a true conversational partner. We’ll cover LangChain’s built-in options and show you how to build custom persistence with databases.

> [!NOTE]
>
> **Info**
>
> <h2>Resources for Reference</h2>
>
> [Unit GitHub Repository](https://github.com/readytensor/rt-agentic-ai-cert-week3)

---

# The Persistence Problem

In the previous lesson, we managed memory within a single conversation session. But what happens when a user closes their browser and comes back tomorrow? Without persistence, every conversation starts from scratch.

The solution is to save conversation history to storage that survives beyond the current session.

---

# LangChain’s Built-in Persistence

LangChain provides simple persistence options to get started quickly:

## File-based Storage

```python
import os
from dotenv import load_dotenv
from langchain_groq import ChatGroq
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_community.chat_message_histories import FileChatMessageHistory

load_dotenv()

llm = ChatGroq(model="llama-3.1-8b-instant")

# Setup File Persistence
# This loads existing history from the JSON file
file_history = FileChatMessageHistory("chat_history_user123.json")

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful research assistant."),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}"),
])

user_input = "What are VAEs?"

formatted_prompt = prompt.format_messages(
    history=file_history.messages, 
    input=user_input
)

response = llm.invoke(formatted_prompt)

# Save the new messages to the file history
file_history.add_user_message(user_input)
file_history.add_ai_message(response.content)

print(f"\nAI Response:\n{response.content}")

```

✅ **Best for:** small-scale apps, development, or testing\
❌ **Not great for production** — doesn’t handle concurrent users well

## SQLite Storage

For more robust persistence, LangChain supports SQLite:

```python
import os
from dotenv import load_dotenv
from langchain_groq import ChatGroq
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_community.chat_message_histories import SQLChatMessageHistory

load_dotenv()

# Initialize Groq LLM
llm = ChatGroq(model="llama-3.1-8b-instant")

# Setup SQLite Persistence
# This stores history in a local SQL database called chat_history.db
sql_history = SQLChatMessageHistory(
    session_id="user123_session456",
    connection_string="sqlite:///chat_history.db"
)

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful research assistant."),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}"),
])

user_input = "Tell me more about VAE use cases."

# Format prompt with existing SQL history
formatted_prompt = prompt.format_messages(
    history=sql_history.messages, 
    input=user_input
)

response = llm.invoke(formatted_prompt)

# Save new messages to SQL history
sql_history.add_user_message(user_input)
sql_history.add_ai_message(response.content)

print(f"\nAI Response:\n{response.content}")

```

✅ **Best for:** small teams, prototypes, or simple production setups\
❌ **Limitations:** SQLite’s concurrency limits make it less suitable for high-scale applications

---

## Custom Database Persistence

For production applications, you’ll usually build custom persistence integrated with your existing user system. This lets you:

✅ Save full conversation transcripts for compliance and debugging\
✅ Include the **system prompt** alongside user/assistant turns for reproducibility\
✅ Add extra metadata for analytics, audit trails, and more

Here’s a **simple example**:

```python
import json
from datetime import datetime

class DatabaseChatMemory:
    def __init__(self, user_id, session_id, db_connection):
        self.user_id = user_id
        self.session_id = session_id
        self.db = db_connection

    def save_message(self, role: str, content: str):
        """Save a single message (including system prompt) to the database."""
        self.db.execute("""
            INSERT INTO chat_messages (user_id, session_id, role, content, timestamp)
            VALUES (%s, %s, %s, %s, %s)
        """, (self.user_id, self.session_id, role, content, datetime.now()))

    def load_conversation(self) -> list:
        """Load the full conversation (including system prompt) in order."""
        result = self.db.execute("""
            SELECT role, content FROM chat_messages
            WHERE user_id = %s AND session_id = %s
            ORDER BY timestamp ASC
        """, (self.user_id, self.session_id))
        return [{"role": row[0], "content": row[1]} for row in result]
```

Schema for this table:

```sql
CREATE TABLE chat_messages (
    id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    session_id VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL,  -- 'system', 'user', or 'assistant'
    content TEXT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

✅ **Best for:** production apps that need to **scale** and **track** conversations — while also meeting **compliance, security, and reproducibility** requirements.

> [!TIP]
>
> **Persistence Options**
>
> ✅ **Note:** While we showed an example using SQL tables (Postgres, MySQL, SQLite), you can also use **NoSQL options like MongoDB, DynamoDB, or Firestore** if they fit your existing infrastructure better. The key idea is to **persist the conversation data in any reliable storage** so you can **restore and continue** sessions seamlessly.

---

> [!NOTE]
>
> **Info**
>
> <h3>Why We’re Keeping It Light on Memory Persistence</h3>
>
> We’re keeping this lesson light on persistent memory because we’ll go much deeper into it in **Mastering AI Agents program** when we explore **LangGraph**. LangGraph comes backed by a built-in persistence layer called **checkpointers**. Checkpointers allow you to save the **entire state of a graph** including memory, intermediate steps, and more.
>
> This has two key benefits:\
> ✅ **Human-in-the-loop workflows** — Let humans pause and resume agent workflows without losing context.\
> ✅ **Memory across interactions** — For conversations, any new messages can be sent to that checkpoint, which retains all prior memory.
>
> So while we’re showing you the basics here, remember that LangGraph will handle this for you in production-ready workflows.

---

# Real-World Considerations

When building persistent memory for production, consider:

✅ **Data retention policies** — Don’t store everything forever.\
✅ **Privacy and compliance** — Some conversations may need to be encrypted, deleted, or redacted for compliance reasons.\
✅ **Performance** — Index by user_id and session_id for fast queries.\
✅ **Session management** — Let users view, restart, or delete their conversations.\
✅ **Raw transcript storage** — Even if you’re using trimming or summarization for the live conversation, consider **saving the raw chat transcript separately** for compliance, audit, or regulatory reasons. But be sure to **redact sensitive info** before saving!

---

> [!CAUTION]
>
> **Critical Security Warning**
>
> <h3>Protecting Sensitive User Data</h3>
>
> When persisting conversations, **never store sensitive personal information (PII)** like:
>
> - Credit card numbers, CVVs, or full account numbers
> - Social Security Numbers or government IDs
> - Passwords or authentication tokens
> - Health information or medical records
> - Precise location data
>
> **Best practices:**\
> ✅ Implement PII detection and redaction **before** saving messages to storage\
> ✅ Use masking (e.g., show only last 4 digits: `****1234`) for reference numbers if needed\
> ✅ Train your team and users to avoid sharing sensitive data in chat\
> ✅ Implement automated scanning to detect and flag PII that slips through
>
> Even with encryption and compliance measures, the safest approach is to **not store sensitive data at all**. If your application requires handling PII, consult with security and legal teams to implement proper safeguards.

---

# Key Takeaways

✅ **Persistence** turns your assistant from a stateless tool into a trusted partner\
✅ **LangChain** makes it easy to get started with file-based or SQLite storage\
✅ **Custom DBs** give you full control for production and compliance\
✅ This is your bridge to **smarter, more engaging experiences**

This completes our deep dive into memory management. Next, we'll explore how to build **RAG-based AI Assistant systems with vector databases** for handling larger knowledge bases.

---

[🏠 Home - All Lessons](../README.md)

[⬅️ Previous - Memory Management Strategies](./08-llm-memory-management-strategies-for-long-conversations.md)\
[➡️ Next - Unit 2 Knowledge Check](./10-unit-2-knowledge-check-prompting-reasoning-and-llm-workflows.md)

---

---

[⬅️ Previous: LLM Memory Management: Strategies for Long Conversations](./08-llm-memory-management-strategies-for-long-conversations.md) · [📚 Contents](../README.md) · [Next: Unit 2 Knowledge Check: Prompting, Reasoning & LLM Workflows ➡️](./10-unit-2-knowledge-check-prompting-reasoning-and-llm-workflows.md)
