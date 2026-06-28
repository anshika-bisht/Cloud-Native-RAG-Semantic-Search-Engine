# Cloud-Native RAG Semantic Search Engine

A modular Retrieval-Augmented Generation (RAG) backend built with Python 3.12 and FastAPI. It lets you upload PDF documents, index them into a vector database, and ask questions in plain English to get grounded, context-aware answers.

## Why I Built This

Most RAG tutorials rely on high-level frameworks like LangChain that hide what is actually happening under the hood. I built this project to implement the full pipeline from scratch (PDF parsing, sentence-aware chunking, embeddings, vector retrieval, and API routing) and understand the trade-offs at each step.

I also wanted the backend to stay flexible instead of being locked into one vendor. By separating the core RAG logic from the database and model code, the app can run either on cloud free tiers (Qdrant Cloud, Neon Postgres, Groq/Gemini) or completely locally using Docker, FAISS, and Ollama.

## What It Does

- **Cloud or Local Setup:** Run with managed services (Qdrant Cloud, Neon Postgres, Groq/Gemini API) or spin up everything locally with Docker Compose.
- **Swappable Vector Stores:** Switch between `Qdrant` (primary) and `FAISS` (local fallback) through environment variables.
- **Swappable LLM Providers:** Switch between `Groq` (for low latency), `Gemini` (for larger context windows), or local `Ollama` without changing the core RAG logic.
- **Context-Aware Chunking:** Uses a sliding-window chunker with `tiktoken` that respects sentence boundaries so chunks do not cut off mid-thought.
- **Hybrid PDF Ingestion:** Uses `PyMuPDF` for standard PDFs and falls back to `pdfplumber` for complex layouts. Checks SHA-256 file hashes to avoid indexing duplicate documents.
- **Async REST API:** Built with FastAPI, exposing 10 endpoints for document upload, semantic search, document management, and query history.
- **Latency Tracking:** Logs timing breakdowns separately for embedding generation, vector retrieval, and LLM inference.

## Architecture

The codebase separates API routes, core RAG services, and external integrations (databases and LLM providers). Core services talk to abstract interfaces (`VectorStore` and `LLMProvider`), so swapping infrastructure only requires changing configuration.

```mermaid
graph TD
    %% Presentation Layer
    subgraph Presentation ["Presentation Layer (FastAPI)"]
        API[("REST Endpoints\n(/upload, /query, /history)")]
        DI["Strategy Factory\n(Dependency Injection)"]
    end

    %% Application Layer
    subgraph Application ["Application / Service Layer"]
        RAG["RAG Orchestrator\n(RAGOrchestrator)"]
        Parser["Document Parser\n(DocumentParser)"]
        Chunker["Semantic Chunker\n(SemanticSlidingWindowChunker)"]
    end

    %% Domain Interfaces
    subgraph Domain ["Domain Interfaces"]
        IVector["VectorStore"]
        ILLM["LLMProvider"]
    end

    %% Infrastructure Implementations
    subgraph Infrastructure ["Infrastructure Implementations"]
        Qdrant[("Qdrant Cloud")]
        FAISS[("FAISS (Local)")]
        PG[("PostgreSQL\n(Neon / Supabase)")]
        Groq["Groq API"]
        Gemini["Gemini API"]
        Ollama["Ollama (Local)"]
    end

    %% Flow
    API --> DI
    DI --> RAG
    
    RAG -->|Uploads| Parser
    RAG -->|Parses| Chunker
    RAG -->|Depends on| IVector
    RAG -->|Depends on| ILLM
    
    IVector -.->|Implemented by| Qdrant
    IVector -.->|Implemented by| FAISS
    ILLM -.->|Implemented by| Groq
    ILLM -.->|Implemented by| Gemini
    ILLM -.->|Implemented by| Ollama
```

## Tech Stack

- **Core:** Python 3.12+, AsyncIO
- **Backend:** FastAPI, Uvicorn, Pydantic Settings
- **Databases:** PostgreSQL (SQLAlchemy, Alembic), Qdrant Cloud, FAISS
- **AI / Document Processing:** Sentence-Transformers, Groq API, Gemini API, Ollama, PyMuPDF, pdfplumber, Tiktoken
- **Tooling & Deployment:** Docker, Make, Pytest

## Local Setup

### 1. Clone and initialize
```bash
git clone [https://github.com/anshika-bisht/Cloud-Native-RAG-Semantic-Search-Engine.git](https://github.com/anshika-bisht/Cloud-Native-RAG-Semantic-Search-Engine.git)
cd Cloud-Native-RAG-Semantic-Search-Engine
make init
```

### 2. Set up the virtual environment

**Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
make install
```

**Windows:**
```powershell
python -m venv venv
.\venv\Scripts\activate
make install
```

### 3. Configure environment variables
Copy `.env.example` and fill in your credentials (`DATABASE_URL`, `QDRANT_API_KEY`, and `GROQ_API_KEY` or `GEMINI_API_KEY`):
```bash
cp .env.example .env
```

### 4. Run database migrations
```bash
make migrate
```

### 5. Start the server
```bash
make dev
```
The API runs at `http://localhost:8000`, and Swagger docs are available at `http://localhost:8000/api/v1/docs`.

## Docker Deployment

The Dockerfile uses multi-stage builds with a non-root user and slim base image. You can run the app in two modes (requires Docker Engine and Docker Compose v2+).

### Mode A: Full Local Stack (App + Postgres + Qdrant)
Spins up local containers for PostgreSQL and Qdrant so no external cloud accounts are needed.

1. Configure `.env` for local container connections (see `.env.example`).
2. Start the stack:
```bash
docker compose --profile local up --build -d
```
Database migrations run automatically via `entrypoint.sh` on startup.

### Mode B: Cloud Mode (App Only)
Use this if you are connecting to managed Neon/Supabase PostgreSQL and Qdrant Cloud.

1. Add your cloud database and Qdrant credentials to `.env`.
2. Start the API container:
```bash
docker compose up --build -d
```

### Volumes and Logs
PostgreSQL and Qdrant persist data in Docker volumes (`postgres_data` and `qdrant_data`), and uploaded files are stored in `./uploads`.

```bash
# View logs
docker compose --profile local logs -f

# Stop containers and wipe persistent volumes
docker compose --profile local down -v
```

## API Usage

### Upload a document
```bash
curl -X POST "http://localhost:8000/api/v1/upload" \
  -H "accept: application/json" \
  -H "Content-Type: multipart/form-data" \
  -F "files=@sample_documents/report.pdf"
```

### Run a semantic query
```bash
curl -X POST "http://localhost:8000/api/v1/query" \
  -H "accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What are the key findings in the report?",
    "top_k": 3
  }'
```

### Check system metrics
```bash
curl -X GET "http://localhost:8000/api/v1/metrics"
```

## Testing and Benchmarks

```bash
# Run unit tests
make test

# Measure chunking throughput, embedding speed, and FAISS vs Qdrant latency
make bench
```

## License

MIT License