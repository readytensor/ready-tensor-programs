<!-- Generated from Ready Tensor lesson hwjIdxHZGASQ. Edit the converter, not this file. -->

# Vector Databases in Practice: Building Semantic Search Systems

**Program:** [Agentic AI Essentials](../README.md) · **Unit:** [Unit 3 - Vector Databases and RAG Systems](./README.md) · Lesson 3 of 5  
**Authors:** Mohamed Abdelhamid, Victory Nnaji · **Licence:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

![AAIE-U3L3 Vector Databases in Practice.webp](./images/03-aaie-u3l3-vector-databases-in-practice.webp)

---

[🏠 Home - All Lessons](../README.md)

[⬅️ Previous - Vector Databases & Embeddings](./02-vector-databases-and-embeddings-foundations-of-semantic.md)\
[➡️ Next - Retrieval-Augmented Generation (RAG)](./04-retrieval-augmented-generation-rag-scaling-llms-with.md)

---

> [!NOTE]
>
> **TL;DR**
>
> In this hands-on lesson, you'll implement a complete vector database pipeline using real documents, embedding models, and ChromaDB. You'll learn how to chunk documents intelligently, store them as searchable vectors, and run semantic queries. This is the exact workflow that powers retrieval systems and will become the foundation for your agentic AI projects.

> [!NOTE]
>
> **Info**
>
> <h2>Resources for Reference</h2>
>
> [Unit GitHub Repository](https://github.com/readytensor/rt-agentic-ai-cert-week2)\
> 📹 Implementation Video: Embedded Below

---

# From Concept to Code

Last time, we explored why traditional search fails and how vector databases use embeddings to search by meaning. Now, it's time to put that into practice. You’ll build a retrieval system that can store and search documents using semantic similarity.

We’ll use [ChromaDB](https://www.trychroma.com/) for the vector store, and a Hugging Face embedding model (`all-MiniLM-L6-v2`) to generate the vectors. These tools are fast, open-source, and production-ready - perfect for your first vector pipeline.

---

# Step 1: Choose an Embedding Model

To get started, we need a model that turns text into vector embeddings. LangChain makes it easy to load popular models like this:

```python
from langchain_community.embeddings import HuggingFaceEmbeddings

embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
```

The model you choose controls how meaning is captured. Some models are better for short-form answers, others for technical documents, and some for multilingual tasks. For this lesson, we’re keeping it simple, but in production, model choice can make a big difference.

---

# Step 2: Prepare the Documents

Let’s define some example content. In a real system, these would be loaded from files, but we’ll keep it simple to start:

```python
from langchain_core.documents import Document

texts = [
    "Vector databases enable semantic search by storing embeddings.",
    "RAG systems combine retrieval with language model generation.",
    "Embeddings capture semantic meaning in numerical form."
]

metadatas = [
    {"topic": "databases", "type": "technical"},
    {"topic": "AI", "type": "technical"},
    {"topic": "ML", "type": "technical"}
]

documents = [
    Document(page_content=text, metadata=metadatas[i])
    for i, text in enumerate(texts)
]
```

Notice how each document also has metadata. This becomes essential when you want to filter or organize your content later.

---

# Step 3: Create the Vector Store

Now we pass the documents and embeddings to Chroma. It takes care of storing vectors and setting up a similarity index.

```python
from langchain_community.vectorstores import Chroma

vectorstore = Chroma.from_documents(documents, embeddings)
```

Chroma is embedded and easy to use. Other vector databases like Pinecone, Weaviate, or Qdrant work similarly, you just change the backend.

---

# Step 4: Search by Meaning

With everything set up, you can now perform semantic search:

```python
results = vectorstore.similarity_search_with_score("What is a RAG system?", k=2)

for doc, score in results:
    print(f"Score: {score:.3f}")
    print(f"Text: {doc.page_content}")
    print(f"Metadata: {doc.metadata}")
    print("---")
```

Output:

```
Score: 0.495
Text: RAG systems combine retrieval with language model generation.
Metadata: {'topic': 'AI', 'type': 'technical'}
---
Score: 0.938
Text: Embeddings capture semantic meaning in numerical form.
Metadata: {'topic': 'ML', 'type': 'technical'}
```

The system finds conceptually similar content regardless of exact word matches. Lower scores indicate higher similarity. So, 0.495 is more relevant than 0.938.

> [!NOTE]
>
> **Info**
>
> In the last example, our search query was "What is a RAG system?". You can see that the most relevant document was indeed about RAG. The lower the score the more relevant the document is. This is because we are using cosine distance as a similarity metric here.
>
> Note that the same functionality can be implemented without langchain. It can be done directly using the chromadb package, which gives you more control over the process. The choice of which package to choose depends on your use case.

---

# Going Beyond Toy Examples: Real Documents

Working with full-length articles or technical reports adds complexity. You can’t embed an entire 20-page document as one vector - it loses granularity and exceeds model limits. Instead, you **split documents into smaller chunks** before embedding them.

# Why Chunk Size Matters

Most embedding models handle 512 to 2048 tokens, but shorter chunks often perform better for retrieval. Think about it: when someone asks a specific question, you want to return the relevant paragraph, not the entire document.

Chunks of 300-800 tokens typically work well. They're long enough to preserve context but short enough to maintain focus on specific topics.

# How to Split Text Intelligently

LangChain provides a `RecursiveCharacterTextSplitter` utility that breaks text at natural boundaries:

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50
)

chunks = splitter.split_text(long_text)
```

The `chunk_overlap` ensures that important information at chunk boundaries isn’t lost. You don’t want a definition or code block cut in half.

---

# Complete Document Processing Pipeline

Here's how to process a real document file:

```python
def process_document_file(file_path):
    # Read the document
    with open(file_path, 'r', encoding='utf-8') as f:
        text = f.read()

    # Split intelligently
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=500, 
        chunk_overlap=50
    )
    chunks = splitter.split_text(text)

    # Create documents with metadata
    documents = [
        Document(
            page_content=chunk, 
            metadata={"source": file_path, "chunk_id": i}
        )
        for i, chunk in enumerate(chunks)
    ]

    # Create searchable vector store
    embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
    vectorstore = Chroma.from_documents(documents, embeddings)

    return vectorstore
```

This pipeline transforms any text file into a searchable knowledge base. Users can now ask natural language questions and get relevant chunks back, regardless of the exact words they use.

---

# What About Performance and Persistence?

In-memory databases like FAISS or temporary Chroma instances are great for prototyping. But for production, you’ll likely want persistent storage that survives restarts and scales across machines. Many vector DBs support both modes. For example, Chroma, Qdrant, Weaviate, and others offer disk-backed or distributed configurations.

You’ll also need to think about update strategies. If you add new documents, do you re-embed everything? Can your DB support real-time updates? What happens if your embedding model changes?

There are no universal answers, just trade-offs. But now you know how the pieces work, and what questions to ask.

# 🎥 See It in Action: Real Implementation Decisions

In this video, you’ll learn how vector databases are used in real production systems to power semantic search and recommendations. We break down the most important architectural decisions — from database selection to embeddings, chunking, and similarity metrics — and show how these choices impact performance, cost, and developer experience.

[![Watch on YouTube: Vector Databases Design Choices](https://img.youtube.com/vi/RkKO9_lP4co/hqdefault.jpg)](https://www.youtube.com/watch?v=RkKO9_lP4co)

---

# Why This Matters for Agentic AI

This system becomes the foundation for retrieval-based reasoning. Whenever an AI agent needs external knowledge, this is the pipeline that gets it.

You’re not just matching keywords. You’re mapping meaning - translating fuzzy, natural questions into precise, relevant context that your language model can reason over. It’s the difference between static, reactive systems and dynamic, intelligent ones.

This is the memory layer of agentic AI. Get it right, and everything you build on top becomes smarter, more reliable, and more useful.

# Conclusion

You've just built a complete semantic retrieval system from scratch. You understand how to convert documents into searchable embeddings, how chunking strategies affect retrieval quality, and what considerations matter for production deployments.

**The foundation is built:** This pipeline becomes the memory layer for every agentic AI system you'll create. The quality of your retrieval directly determines how intelligently your AI agents can access and use knowledge.

**Something to explore:** Experiment with different chunk sizes and embedding models using your own documents. Notice how these choices affect both relevance and specificity of search results.

---

[🏠 Home - All Lessons](../README.md)

[⬅️ Previous - Vector Databases & Embeddings](./02-vector-databases-and-embeddings-foundations-of-semantic.md)\
[➡️ Next - Retrieval-Augmented Generation (RAG)](./04-retrieval-augmented-generation-rag-scaling-llms-with.md)

---

---

[⬅️ Previous: Vector Databases & Embeddings: Foundations of Semantic Search](./02-vector-databases-and-embeddings-foundations-of-semantic.md) · [📚 Contents](../README.md) · [Next: Retrieval-Augmented Generation (RAG): Scaling LLMs with External Knowledge ➡️](./04-retrieval-augmented-generation-rag-scaling-llms-with.md)
