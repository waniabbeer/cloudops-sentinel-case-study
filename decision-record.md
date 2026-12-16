# One-Page Decision Record: CloudOps Sentinel Self-RAG Architecture

**Status:** Implemented (v2.0 prototype) · **Scope:** Self-RAG incident-response backend, vector ingestion, persistence, and operator console.

---

## 1. Context

On-call engineers need rapid, trustworthy guidance during production outages. A standard LLM wrapper risks inventing commands or mixing unverified public advice with internal SOPs, while a rigid internal-only search fails whenever an incident involves external platform errors not yet documented in company runbooks.

---

## 2. What We Chose

1. **Stateful Self-RAG Graph (LangGraph) with Bounded Self-Correction:**
   - Implemented an explicit state machine (`contextualize -> decide_retrieval -> retrieve -> grade -> generate -> support (IsSUP) -> revise -> usefulness (IsUSE)`) with strict caps (`max_retrieval_rewrites=2`, `max_web_rewrites=2`, `max_support_retries=2`).
   - **Why:** Prevents silent hallucinations by separating relevance grading, factual grounding (`IsSUP`), and answer utility (`IsUSE`) while guaranteeing bounded execution time.

2. **Private-First Retrieval (`text-embedding-3-large` 3072D + Pinecone Serverless) with Controlled Web Fallback (Tavily):**
   - Always queries the private `incident-runbooks` namespace first and invokes Tavily only if internal retrieval and query rewrites fail `IsUSE`.
   - **Why:** Keeps internal SOPs and safety rules (e.g., rollback prerequisites, CPU limit policies) authoritative while still resolving novel infrastructure errors.

3. **Deterministic Chunk IDs (`SHA-256`) in Ingestion (`src/ingestion.py`):**
   - Chunk IDs are derived from `{filename}|{position}|{content}`.
   - **Why:** Makes repeated CLI (`data_ingestion.py`) and UI (`/api/upload`) runs idempotent instead of creating duplicate vectors.

4. **SQLite for Both LangGraph Checkpointing and Audit Logging:**
   - Used `SqliteSaver` (`data/langgraph_memory.sqlite`) for multi-turn `thread_id` persistence and a dedicated `rag_audit` table (`data/audit.db`) for route, source, and trace logging.
   - **Why:** Zero external database setup for local and single-node Docker deployment while keeping the storage interface swappable.

5. **FastAPI + Lightweight Vanilla HTML/CSS/JS Console:**
   - Single-container Docker runtime serving Jinja templates, static assets, and typed Pydantic API contracts (`/api/chat`, `/api/upload`, `/api/audits`).
   - **Why:** Fast iteration, clean OpenAPI validation, and minimal operational footprint.

---

## 3. What We Rejected and Why

| Alternative | Why We Rejected It |
| :--- | :--- |
| **Single-Shot Naive RAG (`Retrieve -> Generate`)** | Generates plausible-sounding steps even when retrieved chunks are irrelevant; provides no grounding check or query-rewrite recovery. |
| **Unconditional Hybrid Search (Internal + Web on Every Query)** | Pollutes authoritative company rollback/escalation procedures with generic internet blog advice and increases external data exposure. |
| **Local In-Memory / File FAISS Store** | Requires rebuilding or syncing index files across container restarts and lacks managed serverless metadata filtering. |
| **PostgreSQL + Full OAuth2 + React SPA in v1** | Added significant infrastructure and build complexity before validating the core Self-RAG routing, grading, and persistence loop. |

---

## 4. What We Would Change With More Time

1. **Enforce Sign-In & Sensitive-Data Masking (Security Hardening):** Add SSO/OIDC authentication middleware at the FastAPI edge and a pre-egress PII/secret redaction filter before sending user prompts or uploaded files to OpenAI, Pinecone, Tavily, or SQLite.
2. **Replace SQLite with Managed PostgreSQL:** Migrate LangGraph checkpoints and `rag_audit` off local disk so stateless PaaS containers (e.g., Render / App Platform) retain memory and audit history across redeployments.
3. **Expand Automated Evaluation & Latency Controls:** Build a 30–50 prompt CI benchmark (covering out-of-scope traps, conflicting runbooks, and multi-turn follow-ups), stream responses via SSE to hide multi-step LLM latency, and add an explicit warning banner whenever `support_status != fully_supported` (as seen in Audit Run `#4`).
