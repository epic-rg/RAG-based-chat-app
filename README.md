# RAG AI Agent — Production-Style PDF Intelligence Pipeline

An end-to-end **Retrieval-Augmented Generation (RAG)** system that lets users upload PDF documents, index them into a vector database, and ask grounded questions with source-aware answers.

This project combines:

- **FastAPI** for backend function hosting
- **Inngest** for reliable event-driven workflows
- **Qdrant** for semantic vector search
- **SentenceTransformers** for embeddings
- **Groq-compatible OpenAI API** for final answer generation
- **Streamlit** for a clean user-facing app

---

## ✨ Product Overview

Think of this as a lightweight “knowledge assistant” platform for internal docs:

1. Upload PDF(s)
2. Automatically chunk + embed content
3. Persist vectors in Qdrant
4. Ask natural language questions
5. Receive concise answers grounded in retrieved context

The architecture is intentionally modular so you can replace models, change vector stores, or add authentication/multi-tenant behavior as your product scales.

---

## 🧩 Core Capabilities

- **Asynchronous ingestion workflow** via Inngest events
- **Deterministic document chunk IDs** for idempotent upserts
- **Semantic retrieval** (cosine similarity) with configurable `top_k`
- **LLM response generation** constrained by retrieved context
- **Source tracking** in query responses
- **Dockerized infra** (Qdrant + API + Inngest dev server)
- **Simple UI** for non-technical users (Streamlit)

---

## 🏗️ Architecture

```text
               ┌───────────────────────┐
               │     Streamlit UI      │
               │ upload + ask question │
               └───────────┬───────────┘
                           │ sends events
                           ▼
                    ┌───────────────┐
                    │    Inngest    │
                    │ event runtime │
                    └───────┬───────┘
                            │ triggers functions
                            ▼
                    ┌───────────────┐
                    │ FastAPI app   │
                    │ (main.py)     │
                    └───────┬───────┘
                            │
          ┌─────────────────┼──────────────────┐
          │                                    │
          ▼                                    ▼
┌──────────────────────┐             ┌──────────────────────┐
│ PDF Reader + Chunker │             │  Embedding Model     │
│ (LlamaIndex)         │             │ SentenceTransformer  │
└──────────┬───────────┘             └──────────┬───────────┘
           │                                     │
           └──────────────┬──────────────────────┘
                          ▼
                  ┌───────────────┐
                  │    Qdrant     │
                  │ vector store  │
                  └───────┬───────┘
                          │ retrieved chunks
                          ▼
                 ┌──────────────────┐
                 │ Groq/OpenAI Chat │
                 │ grounded answer  │
                 └──────────────────┘
```

---

## 📁 Project Structure

```text
.
├── main.py              # Inngest-powered RAG workflows hosted in FastAPI
├── streamlit_app.py     # Upload + query UI
├── data_loader.py       # PDF loading, chunking, embeddings
├── vector_db.py         # Qdrant wrapper (upsert/search)
├── custom_types.py      # Pydantic models for workflow IO
├── docker-compose.yml   # Qdrant + API + Inngest services
├── uploads/             # Uploaded PDFs (local)
└── qdrant_storage/      # Persistent vector DB storage
```

---

## ⚙️ How the Pipeline Works

### 1) Ingestion Flow (`rag/ingest_pdf`)

Triggered when a user uploads a PDF from Streamlit.

- Reads PDF via `PDFReader`
- Splits text into overlapping chunks (`SentenceSplitter`)
- Converts chunks to embeddings (`all-MiniLM-L6-v2` by default)
- Upserts vectors + payloads into Qdrant
  - Payload includes:
    - `source` (file/source ID)
    - `text` (chunk content)
- Returns `{ "ingested": <chunk_count> }`

### 2) Query Flow (`rag/query_pdf_ai`)

Triggered when user asks a question.

- Embeds user question
- Retrieves top-k relevant chunks from Qdrant
- Builds a context block from retrieved chunks
- Sends grounded prompt to Groq/OpenAI-compatible chat completion API
- Returns:
  - `answer`
  - `sources`
  - `num_contexts`

---

## 🚀 Quick Start

## Prerequisites

- Python **3.12+**
- Docker + Docker Compose
- Groq API key (or OpenAI-compatible endpoint)

### 1) Clone and configure environment

```bash
git clone <your-repo-url>
cd rag-ai-agent
```

Create a `.env` file in the project root:

```env
# LLM settings
GROQ_API_KEY=your_groq_api_key
GROQ_OPENAI_BASE_URL=https://api.groq.com/openai/v1
GROQ_CHAT_MODEL=llama-3.1-8b-instant

# Embeddings
EMBED_MODEL=sentence-transformers/all-MiniLM-L6-v2
EMBED_DIM=384

# Vector DB
QDRANT_URL=http://localhost:6333
QDRANT_COLLECTION=docs

# Streamlit -> Inngest API polling endpoint
INNGEST_API_BASE=http://127.0.0.1:8288/v1
```

### 2) Start infrastructure services

```bash
docker compose up -d
```

This starts:

- `qdrant` at `http://localhost:6333`
- `api` (FastAPI) at `http://localhost:8000`
- `inngest` dev server at `http://localhost:8288`

### 3) Run the Streamlit app

In a separate terminal:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
pip install -e .
streamlit run streamlit_app.py
```

Open the URL Streamlit prints (typically `http://localhost:8501`).

---

## 🧪 End-to-End Usage

1. Open Streamlit app
2. Upload one or more PDFs
3. Wait for “Triggered ingestion” confirmation
4. Ask a question (e.g., “What models are discussed in this document?”)
5. Review answer + source list

---

## 🔌 API & Event Contracts

### Ingestion Event

**Event name:** `rag/ingest_pdf`

```json
{
  "pdf_path": "absolute/path/to/file.pdf",
  "source_id": "optional-source-name"
}
```

### Query Event

**Event name:** `rag/query_pdf_ai`

```json
{
  "question": "Your question",
  "top_k": 5
}
```

### Query Output

```json
{
  "answer": "Grounded answer",
  "sources": ["file_a.pdf", "file_b.pdf"],
  "num_contexts": 5
}
```

---

## 🛠️ Configuration Reference

| Variable | Purpose | Default |
|---|---|---|
| `GROQ_API_KEY` | API key for LLM provider | _(required)_ |
| `GROQ_OPENAI_BASE_URL` | OpenAI-compatible base URL | `https://api.groq.com/openai/v1` |
| `GROQ_CHAT_MODEL` | Chat model name | `llama-3.1-8b-instant` |
| `EMBED_MODEL` | SentenceTransformer embedding model | `sentence-transformers/all-MiniLM-L6-v2` |
| `EMBED_DIM` | Embedding vector dimension | `384` |
| `QDRANT_URL` | Qdrant endpoint | `http://localhost:6333` |
| `QDRANT_COLLECTION` | Collection name | `docs` |
| `INNGEST_API_BASE` | Inngest API base for run polling | `http://127.0.0.1:8288/v1` |

---

## 🧱 Tech Stack

- **Backend orchestration:** Inngest + FastAPI
- **Embeddings:** SentenceTransformers
- **Vector database:** Qdrant
- **Document parsing/chunking:** LlamaIndex
- **LLM answering:** Groq (OpenAI-compatible SDK)
- **Frontend:** Streamlit
- **Containerization:** Docker Compose

---

## 🔍 Troubleshooting

### No answer or empty context

- Ensure ingestion has completed before querying
- Confirm `QDRANT_URL` and collection name are correct
- Check that `EMBED_DIM` matches your embedding model output

### Inngest run times out in Streamlit

- Verify Inngest dev server is running on `:8288`
- Check API is reachable at `http://localhost:8000/api/inngest`
- Increase timeout in `wait_for_run_output()` if needed

### LLM errors

- Verify `GROQ_API_KEY`
- Ensure `GROQ_CHAT_MODEL` is available in your account
- Confirm `GROQ_OPENAI_BASE_URL` is valid

---

## 🔐 Production Hardening Ideas

To evolve this into a production-grade platform:

- Add authentication + tenant isolation
- Store document metadata (owner, tags, timestamps)
- Introduce hybrid search (keyword + vector)
- Add citations with chunk-level confidence scores
- Implement ingestion deduplication/versioning
- Add retries/dead-letter handling and observability dashboards
- Deploy with managed Qdrant + autoscaled API workers

---

## 🗺️ Roadmap

- [ ] Multi-document collections/workspaces
- [ ] Conversation memory + follow-up query rewriting
- [ ] Re-ranking for better retrieval precision
- [ ] Admin dashboard for ingestion status and data governance
- [ ] Evaluation suite (faithfulness/retrieval metrics)

---

## 📜 Author

 --**Raghav**

---
