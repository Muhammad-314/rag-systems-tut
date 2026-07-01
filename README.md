# RAG Learning Implementations

This repository contains my hands-on implementations of different Retrieval-Augmented Generation (RAG) approaches as part of my learning journey.

The goal is to understand how different RAG architectures work by implementing them rather than treating them as black boxes.

> **Note**
>
> This repository is intended for learning and experimentation. It is not designed for production use.
>
> Most of the implementations were built while following and learning from Krish Naik's tutorials.

---

# Implementations

## 1. Traditional Vector-Based RAG

A standard RAG pipeline that retrieves semantically similar document chunks using embeddings and a vector database.

### Pipeline

```
Documents
      │
      ▼
Document Loading
      │
      ▼
Text Chunking
      │
      ▼
Sentence Transformer Embeddings
      │
      ▼
FAISS Vector Store
      │
      ▼
Similarity Search
      │
      ▼
Retrieved Context
      │
      ▼
Groq LLM
      │
      ▼
Generated Response
```

### Features

- Multi-format document loading
  - PDF
  - TXT
  - CSV
  - DOCX
  - Excel
  - JSON
- Text chunking
- Sentence Transformer embeddings
- FAISS vector database
- Semantic similarity search
- Context-aware answer generation

---

## 2. PageIndex Vectorless RAG

An implementation of PageIndex's reasoning-based RAG approach that retrieves information without using embeddings, chunking, or a vector database.

Instead of semantic vector search, the document is organized into a hierarchical tree structure that an LLM reasons over to retrieve relevant sections.

### Workflow

```
PDF
   │
   ▼
PageIndex Upload
   │
   ▼
Hierarchical Tree Construction
   │
   ▼
LLM Tree Reasoning
   │
   ▼
Relevant Sections
   │
   ▼
Answer Generation
```

### Features

- No vector database
- No embeddings
- No document chunking
- Tree-based document indexing
- Reasoning-based retrieval
- Suitable for structured documents

---

# Technologies Used

- Python
- LangChain
- FAISS
- Sentence Transformers
- Hugging Face Embeddings
- Groq API
- OpenAI API
- PageIndex

---

# What I Learned

Working on these implementations helped me understand:

- The overall RAG workflow
- Document preprocessing
- Chunking strategies
- Embedding generation
- Semantic retrieval
- FAISS indexing
- Context injection into LLMs
- Differences between vector-based and vectorless retrieval
- Tree-based document reasoning
- When different retrieval approaches may be appropriate

---

---

# Disclaimer

This repository is a collection of learning implementations created to better understand Retrieval-Augmented Generation (RAG). The implementations are educational and are not intended to represent production-ready systems.

---

# Acknowledgements

Many thanks to **Krish Naik** for the educational content that inspired these implementations and helped me better understand modern RAG techniques.