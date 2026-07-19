# 🎥 YouTube Video Q&A using Retrieval-Augmented Generation (RAG)

Build an intelligent AI assistant that can answer questions about any YouTube video by using its transcript instead of relying solely on the LLM's internal knowledge.

This project demonstrates an end-to-end **Retrieval-Augmented Generation (RAG)** pipeline using **LangChain**, **FAISS**, **Hugging Face Embeddings**, **Groq LLM**, and the **YouTube Transcript API**.

---

## 📌 Project Overview

Large Language Models often hallucinate when asked about specific YouTube videos because they do not have access to the video's content.

This project solves that problem by:

1. Extracting the transcript from a YouTube video.
2. Splitting the transcript into manageable chunks.
3. Converting each chunk into semantic embeddings.
4. Storing embeddings inside a FAISS vector database.
5. Retrieving only the most relevant transcript sections for a user's question.
6. Supplying the retrieved context to an LLM to generate an accurate answer.

The result is a chatbot that answers questions based only on the video transcript.

---

## 🚀 Features

- ✅ Extract transcripts directly from YouTube videos
- ✅ Automatic text chunking for long transcripts
- ✅ Semantic search using sentence embeddings
- ✅ FAISS vector database for fast retrieval
- ✅ Retrieval-Augmented Generation (RAG)
- ✅ Groq-powered Llama 3.3 (70B) for answer generation
- ✅ LangChain Runnable pipeline implementation
- ✅ Prompt engineering to minimize hallucinations

---

# 🏗️ Project Architecture

```text
                 YouTube Video
                       │
                       ▼
          YouTube Transcript API
                       │
                       ▼
            Video Transcript (Text)
                       │
                       ▼
      RecursiveCharacterTextSplitter
                       │
                       ▼
             Text Chunks
                       │
                       ▼
      HuggingFace Embeddings
      (all-MiniLM-L6-v2)
                       │
                       ▼
            FAISS Vector Store
                       │
             User Question
                       │
                       ▼
               Retriever
                       │
             Relevant Chunks
                       │
                       ▼
              Prompt Template
                       │
                       ▼
         Groq Llama-3.3-70B LLM
                       │
                       ▼
              Final Answer
```

---

# 🛠️ Technologies Used

| Category | Tools / Libraries |
|----------|-------------------|
| Programming Language | Python |
| LLM Framework | LangChain |
| LLM | Groq (Llama 3.3 70B Versatile) |
| Embedding Model | sentence-transformers/all-MiniLM-L6-v2 |
| Embedding Library | Hugging Face Embeddings |
| Vector Database | FAISS |
| Transcript Extraction | YouTube Transcript API |
| Text Chunking | RecursiveCharacterTextSplitter |
| Output Parsing | StrOutputParser |
| Pipeline Composition | RunnableParallel, RunnableLambda, RunnablePassthrough |

---

# 📂 Project Workflow

### Step 1 — Extract YouTube Transcript

The application fetches the transcript from a YouTube video using its video ID.

Example:

```
Video ID
↓

Transcript
```

---

### Step 2 — Split the Transcript

The transcript is divided into overlapping chunks.

```python
chunk_size = 1000
chunk_overlap = 200
```

This preserves context while enabling efficient retrieval.

---

### Step 3 — Generate Embeddings

Each chunk is converted into a dense vector representation using:

```
sentence-transformers/all-MiniLM-L6-v2
```

These embeddings capture semantic meaning rather than exact keyword matches.

---

### Step 4 — Build the Vector Database

The embeddings are stored inside a **FAISS** vector store for efficient similarity search.

```
Transcript Chunks
        ↓
Embeddings
        ↓
FAISS Index
```

---

### Step 5 — Retrieve Relevant Context

When a user asks a question:

```
"What is DeepMind?"
```

The retriever searches the vector database and returns only the most relevant transcript sections.

---

### Step 6 — Prompt the LLM

A custom prompt instructs the LLM to answer strictly from the retrieved transcript.

Example:

```
You are a helpful assistant.

Answer ONLY from the provided transcript.

If the information is unavailable,
respond that you don't know.
```

This significantly reduces hallucinations.

---

### Step 7 — Generate the Final Answer

The retrieved transcript context and the user's question are sent to the **Groq Llama 3.3 70B** model, which generates a context-aware response.

---

# 📦 Libraries Used

Install the required dependencies:

```bash
pip install langchain
pip install langchain-community
pip install langchain-core
pip install langchain-groq
pip install langchain-huggingface
pip install langchain-text-splitters
pip install faiss-cpu
pip install sentence-transformers
pip install youtube-transcript-api
```

---

# 📁 Repository Structure

```
.
├── youtube_rag.ipynb
├── README.md
└── requirements.txt
```

---

# 🎯 Learning Outcomes

This project demonstrates several core concepts in modern Generative AI:

- Retrieval-Augmented Generation (RAG)
- Semantic Search
- Vector Databases
- Text Embeddings
- Prompt Engineering
- LangChain Pipelines
- Runnable Architecture
- Large Language Model Integration
- Context-Aware Question Answering

---

# 💡 Potential Enhancements

- Support multiple YouTube videos
- Streamlit or Gradio web interface
- Conversation memory for multi-turn interactions
- Hybrid retrieval (BM25 + FAISS)
- Metadata filtering
- Citation of transcript timestamps
- Support for multilingual transcripts
- Persistent vector storage
- Agentic workflow using LangGraph

---

# 📚 Skills Demonstrated

This project showcases practical experience with:

- Retrieval-Augmented Generation (RAG)
- LangChain Framework
- FAISS Vector Database
- Hugging Face Embeddings
- Large Language Models (LLMs)
- Groq API Integration
- Prompt Engineering
- Semantic Search
- Document Chunking
- Information Retrieval
- End-to-End Generative AI Application Development

---

## ⭐ Why This Project?

This project highlights how modern Generative AI systems combine **information retrieval** with **large language models** to deliver grounded, context-aware responses. It demonstrates the complete RAG workflow—from transcript extraction and semantic indexing to retrieval and LLM-based answer generation—making it an excellent reference for students learning GenAI and recruiters evaluating practical LLM application development skills.