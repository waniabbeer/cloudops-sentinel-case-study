# Architecture Diagram

## System Overview and Security Boundaries

![CloudOps Sentinel Complete Architecture](./architecture-diagram.jpg)

The diagram below shows all runtime components and data flows of **CloudOps Sentinel**, along with the target security boundaries where **Sign-In** and **Sensitive-Data Masking** happen.

> **Implementation Status Note:** The core FastAPI application, ingestion pipeline, LangGraph Self-RAG workflow, Pinecone retrieval, Tavily web fallback, and SQLite persistence/auditing are implemented and verified. **Sign-In (Authentication)** and **Sensitive-Data Masking (PII/Secret Redaction)** are **not yet implemented in code** and are explicitly labeled below as **Planned Security Boundaries** to show their exact architectural placement.

```mermaid
flowchart TB
    Engineer["On-Call Engineer / Operator (Browser UI)"]

    subgraph Edge["Access & Authentication Boundary (Planned)"]
        SignIn["Sign-In & Session Gate (Planned: SSO / OIDC / API Auth Middleware)"]
    end

    subgraph App["Application Tier (Implemented: FastAPI + Uvicorn)"]
        UI["Static Console & Upload UI (index.html, app.js, styles.css)"]
        API["FastAPI Endpoints (/api/chat, /api/upload, /api/audits)"]
        Ingest["Ingestion Pipeline (Load PDF/TXT/MD/DOCX -> 800-char Chunks + SHA-256 IDs)"]
        Graph["LangGraph Self-RAG Engine (Contextualize -> Decide -> Retrieve -> Grade -> Generate -> IsSUP -> Revise -> IsUSE)"]
    end

    subgraph Masking["Data Privacy & Redaction Boundary (Planned)"]
        MaskChat["Sensitive-Data Masking Filter (Planned: Redact API keys, tokens, PII before LLM/Search/Logs)"]
        MaskIngest["Ingestion Scrubber (Planned: Strip secrets/credentials before Embedding & Vector Upsert)"]
    end

    subgraph External["External AI, Vector & Search Services"]
        OpenAI["OpenAI API (gpt-5-mini & text-embedding-3-large 3072D)"]
        Pinecone["Pinecone Serverless (Index: cloudops-sentinel-openai-self-rag-3072)"]
        Tavily["Tavily Search API (Controlled External Fallback)"]
    end

    subgraph Storage["Local Persistence (Implemented: SQLite)"]
        Checkpointer["LangGraph SqliteSaver (data/langgraph_memory.sqlite)"]
        AuditDB["Audit Log DB (data/audit.db - rag_audit table)"]
    end

    Engineer -->|"HTTPS Request / Runbook Upload"| SignIn
    SignIn -->|"Authenticated Operator Context (Planned)"| UI
    UI -->|"POST /api/chat (question, thread_id)"| API
    UI -->|"POST /api/upload (multipart file)"| API

    API -->|"1. File Upload"| MaskIngest
    MaskIngest -->|"2. Scrubbed Text (Planned)"| Ingest
    Ingest -->|"3. Embed Chunks (3072D)"| OpenAI
    Ingest -->|"4. Upsert Vectors + Metadata"| Pinecone

    API -->|"A. Incident Query + thread_id"| MaskChat
    MaskChat -->|"B. Masked Prompt (Planned)"| Graph
    Graph <-->|"C. Load / Commit Thread State"| Checkpointer
    Graph -->|"D. Semantic Retrieval (top_k=5)"| Pinecone
    Graph <-->|"E. Grading, Rewriting, Generation, IsSUP, IsUSE"| OpenAI
    Graph -->|"F. Fallback Only When Internal Docs Fail IsUSE"| Tavily
    API -->|"G. Persist Route, Sources, Trace, IsSUP, IsUSE"| AuditDB
    API -->|"H. Verified Response + Citations + Trace"| UI
```

---

## Component & Data Flow Breakdown

| Stage | Component | Current State | Responsibility |
| :--- | :--- | :--- | :--- |
| **1. Sign-In Boundary** | Auth Gateway / Middleware (`Planned`) | Not implemented (`app.py` routes are open) | Authenticate on-call engineers via SSO/OIDC before granting access to `/`, `/api/chat`, `/api/upload`, and `/api/audits`; map authenticated user identity into audit logs. |
| **2. Sensitive-Data Masking** | Pre-Egress Redaction Filter (`Planned`) | Not implemented (raw text sent directly) | Detect and mask credentials (`sk-*`, bearer tokens, DB passwords), customer PII, and internal-only hostnames **before** payloads leave the app to OpenAI, Pinecone, or Tavily, and before writing to SQLite. |
| **3. Document Ingestion** | `src/ingestion.py` + `src/vectorstore.py` | Implemented | Parses `.pdf`, `.txt`, `.md`, and `.docx`; splits into 800-character chunks (160 overlap); computes deterministic SHA-256 chunk IDs; embeds with `text-embedding-3-large` (3072D) and upserts to Pinecone. |
| **4. Self-RAG Orchestration** | `src/self_rag.py` (LangGraph) | Implemented | Loads thread context from SQLite, contextualizes follow-ups, decides if retrieval is needed, retrieves from Pinecone, grades chunk relevance, rewrites weak queries (up to 2 internal / 2 web retries), falls back to Tavily when internal evidence fails, and enforces `IsSUP` (max 2 revisions) and `IsUSE` checks. |
| **5. Persistence & Audit** | `data/langgraph_memory.sqlite` & `src/db.py` | Implemented | Checkpoints multi-turn state by `thread_id` and records every query, route, verification status, sources, and step-by-step execution trace in `rag_audit`. |

---

## Where Sign-In and Sensitive-Data Masking Happen

1. **Sign-In (`Edge -> Application`):** Intercepts every browser and API request **before** FastAPI route handlers execute. In production, this prevents unauthorized users from querying internal runbooks, inspecting incident audit trails, or uploading poisoned documents into the Pinecone namespace.
2. **Sensitive-Data Masking (`Application -> External APIs & Storage`):** Sits at two choke points inside the backend:
   - **Pre-LLM / Pre-Search Masking (`MaskChat`):** Runs on `question` (which often contains pasted production logs, stack traces, or env snippets) **before** calling `contextualize_question`, `OpenAI`, `Tavily`, or logging to `rag_audit` / `langgraph_memory.sqlite`.
   - **Pre-Ingestion Masking (`MaskIngest`):** Runs on uploaded runbooks and postmortems **before** generating OpenAI embeddings or storing chunks in Pinecone so secrets are never persisted in the vector index.
