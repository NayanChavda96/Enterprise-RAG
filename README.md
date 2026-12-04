# Enterprise Agentic RAG (Scalable Pipeline)

A production-grade, enterprise-level RAG system built with **LangGraph**, **Groq**, and **Jina AI Embeddings/Reranker**. The system distinguishes between technical "True Data" and random "Noisy Data" using semantic re-ranking, history-aware planning, and NeMo Guardrails for input/output safety.

## Key Features

- **Agentic Intelligence**: LangGraph for cyclic reasoning, multi-step planning, and conversation memory.
- **Guardrails**: NeMo Guardrails gate blocks off-topic, jailbreak, and injection inputs before any retrieval.
- **High-Speed LLM Inference**: Powered by **Groq** (`openai/gpt-oss-120b`) for low-latency planning and answer synthesis.
- **Enterprise Search**: Qdrant Cloud for high-performance vector search + Jina AI Reranker API for semantic reranking.
- **Jina AI Embeddings**: `jina-embeddings-v3` (1024-dim) via Jina API, with local `mxbai-embed-large-v1` fallback.
- **Local Document Parsing**: PDF, HTML, TXT, DOCX, PPTX parsed entirely on-device — no external OCR service.
- **Observability**: Full trace nesting with **Pydantic Logfire** and **LangSmith** across every agent node.
- **Metrics**: Prometheus `/metrics` endpoint with custom RAG and guardrails counters.
- **Synchronous `/query`**: The LangGraph pipeline runs directly inside the `/query` endpoint and returns the final answer.
- **API Key & Rate Limiting**: Optional bearer-token auth and in-memory (or Upstash Redis-backed) rate limiting.
- **Evaluation Suite**: RAGAS-powered eval pipeline (6 metrics) with a dedicated Streamlit demo app and a headless `evals/run_evals.py` script.

---

## Agent Intelligence Flow

```mermaid
graph TD
    User((User)) --> UI[Streamlit UI]
    UI --> API[FastAPI /query]
    API --> Guard{NeMo Guardrails}
    Guard -->|Blocked| UI
    Guard -->|Pass| Planner{Planner Node}
    Planner -->|Conversational| Responder[Responder Node]
    Planner -->|Technical| Retriever[Retriever Node]
    Retriever --> Reranker[Jina AI Reranker API]
    Reranker --> Responder
    Responder --> UI
    Responder -.-> Memory[(LangGraph MemorySaver)]
```

---

## Project Structure

```text
├── app/
│   ├── agents/
│   │   └── nodes/       # Planner, Retriever, Responder LangGraph nodes
│   ├── gateway/         # LLM client configured for Groq inference
│   ├── guardrails/      # NeMo Guardrails input/output filtering
│   ├── ingestion/
│   │   ├── chunking/    # Paragraph-based text splitter (1500 char max)
│   │   └── loaders/     # Local parsers — PDF (pypdf), HTML, TXT, DOCX, PPTX
│   ├── services/
│   │   └── retrieval/   # Jina AI embeddings + Qdrant search + Jina AI reranking
│   ├── config.py        # Centralized environment variable management
│   └── main.py          # FastAPI entrypoint — guardrails gate + /query endpoint
├── assets/              # Demo screenshots and visual media
├── evals/               # RAGAS evaluation suite + Streamlit 3-tab demo
├── ui/                  # Streamlit chat interface with reasoning step transparency
├── processed_data/      # Auto-generated — parsed & chunked JSON output per document
├── DOCS/                # Architectural and operational guides
├── DATA/                # Sample datasets (True vs Noisy documentation)
├── Dockerfile           # Container definition (retained for reference)
└── requirements.txt     # Pinned dependencies
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Orchestration | LangChain + LangGraph |
| LLMs | Groq (`openai/gpt-oss-120b`) |
| Guardrails | NeMo Guardrails |
| Vector DB | Qdrant Cloud |
| Reranking | Jina AI Reranker API (`jina-reranker-v3`) |
| Embeddings | Jina AI `jina-embeddings-v3` (1024-dim) + local mxbai fallback |
| Document Parsing | pypdf + pdfplumber (local, no OCR service) |
| Persistence & Cache | In-Memory (optional Neon Postgres + Upstash Redis) |
| Observability | Pydantic Logfire + LangSmith |
| Evaluation | RAGAS + custom Tool Correctness (Jaccard) |

---

# Quickstart: Running Enterprise Agentic RAG

## Prerequisites
- Python 3.12+ and [`uv`](https://docs.astral.sh/uv/) installed
- API keys for **Groq**, **Jina AI**, and **Qdrant Cloud**

---

## 1. Install Dependencies
```bash
uv sync
```
*(Optional)* Install document parsers for `.docx`, `.pptx`, and fallback PDF tables:
```bash
uv pip install unstructured python-docx python-pptx pdfplumber
```

---

## 2. Configure Environment Variables
Create a `.env` file in the project root:

```env
# LLM (Groq)
GROQ_API_KEY=your_groq_api_key
MAX_CONTEXT_CHARS=6000
LLM_MODEL=openai/gpt-oss-120b

# Embeddings & Reranker (Jina AI)
JINA_API_KEY=your_jina_api_key

# Vector DB (Qdrant Cloud)
QDRANT_CLUSTER_ENDPOINT=[https://your-cluster.cloud.qdrant.io](https://your-cluster.cloud.qdrant.io)
QDRANT_API_KEY=your_qdrant_api_key

# Persistence & Cache (Leave blank for in-memory mode, or add Neon/Upstash URLs)
NEON_DB_URL=
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=

# API Safety
RAG_API_KEY=
RATE_LIMIT_PER_MINUTE=20

# Observability (Optional)
LOGFIRE_TOKEN=
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=[https://api.smith.langchain.com](https://api.smith.langchain.com)
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=Enterprise RAG

# Frontend Target
BACKEND_URL=http://localhost:8000
```

---

## 3. Ingest Documents into Qdrant
Parse documents in `DATA/`, chunk text, generate 1024-dim embeddings, and index vectors into Qdrant:
```bash
uv run python -m app.ingestion.processor DATA --wipe
```

---

## 4. Launch the Application

**Terminal 1 — FastAPI Backend:**
```bash
uv run uvicorn app.main:app --reload --port 8000
```

**Terminal 2 — Streamlit UI:**
```bash
uv run streamlit run ui/app.py
```

---

## 5. Run Evaluations (Optional)
With the FastAPI server running on `:8000`:
```bash
uv run python -m evals.run_evals
```

---

## 6. Demo & Screenshots

### Live Walkthrough (Video)

https://github.com/user-attachments/assets/your-uploaded-video-id

### Screenshots

**1. Data Ingestion & Qdrant Indexing**
![Data Ingestion](assets/ingestion-output.png)

**2. Streamlit UI — Technical Retrieval & Reasoning Steps**
![Technical Query Demo](assets/streamlit-technical-query.png)

**3. Guardrails Block & LangSmith Observability Trace**
![Guardrails and LangSmith Trace](assets/guardrails-langsmith-trace.png)

---

*Built for High-Scale Enterprise Document Intelligence.*

https://github.com/user-attachments/assets/6ab12024-57e7-4fa8-b7a9-f908837a1123

<img width="1208" height="364" alt="guardrails-enforcement" src="https://github.com/user-attachments/assets/85d081e7-5751-4378-9a12-ec5f74d8b4a5" />

<img width="1211" height="546" alt="conversational-memory" src="https://github.com/user-attachments/assets/fd53d3ee-ab46-4e65-a8c6-33a16854bb51" />

<img width="1508" height="825" alt="logfire-observability" src="https://github.com/user-attachments/assets/8a1419e4-a406-48c3-90ac-c0d5c7d549f9" />

<img width="1512" height="827" alt="langsmith-trace" src="https://github.com/user-attachments/assets/10cd1cd4-f0d4-4e5d-bbc3-4a0f6079fac7" />
