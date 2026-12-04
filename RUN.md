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