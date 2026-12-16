# Evaluation Report

## 1. Evaluation Scope & Test Set Size

- **Test Set Size:** `n = 6` end-to-end queries logged in the application's SQLite audit database (`data/audit.db`, table `rag_audit`), evaluated alongside setup, ingestion, and runtime integration testing.
- **Knowledge Base Under Test:**
  - `documents/checkout-api-runbook.md`
  - `documents/deployment-rollback-sop.md`
  - `documents/payments-high-cpu-runbook.md`
  - `uploads/novacore_company_information.pdf`
- **Model & Retrieval Configuration:** `gpt-5-mini`, `text-embedding-3-large` (`3072` dimensions), Pinecone (`top_k = 5`), `max_support_retries = 2`, `max_retrieval_rewrites = 2`, `max_web_rewrites = 2`, and Tavily internet search fallback.

---

## 2. Aggregate Metrics (From `rag_audit`, `n = 6`)

| Metric | Observed Result | Notes |
| :--- | :--- | :--- |
| **Total Logged Queries** | **6** | Audit IDs `#1` through `#6` |
| **Usefulness Pass Rate (`IsUSE = useful`)** | **6 / 6 (100.0%)** | All 6 final responses directly addressed the query |
| **Full Grounding Rate (`IsSUP = fully_supported`)** | **5 / 6 (83.3%)** | Run `#4` remained `partially_supported` at retry cap |
| **Internal-First Resolution (`Private Runbooks`)** | **5 / 6 (83.3%)** | Answered without external web calls |
| **Controlled Web Fallback (`Internet Search`)** | **1 / 6 (16.7%)** | Activated only when internal rewrites failed `IsUSE` (Run `#3`) |
| **Grounding Self-Correction Triggered (`revise`)** | **3 / 6 (50.0%)** | Upgraded `partially_supported` -> `fully_supported` in Runs `#2` & `#3` |

---

## 3. Results Table (`data/audit.db`)

| ID | Timestamp (UTC) | Prompt Summary | Route | Web Used | `IsSUP` | `IsUSE` | Trace Steps | Observed Behavior |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- | :---: | :--- |
| **1** | `2026-09-10 15:34:20` | Checkout API 502 errors after deployment | Private Runbooks | No | `fully_supported` | `useful` | 8 | 5/5 internal chunks relevant on first pass; zero retries needed. |
| **2** | `2026-09-10 15:39:33` | Payments service CPU > 90% procedure | Private Runbooks | No | `fully_supported` | `useful` | 10 | 4/5 chunks relevant; initial draft `partially_supported`, fixed by 1 revision pass. |
| **3** | `2026-09-10 15:50:03` | Latest steps for Kubernetes `ImagePullBackOff` | Internet Search | Yes | `fully_supported` | `useful` | 34 | Internal KB failed `IsUSE` across 2 query rewrites; Tavily fallback returned 5/5 relevant web docs, revised once to `fully_supported`. |
| **4** | `2026-09-10 15:57:44` | NovaCore Technologies Remote Work Policy (follow-up contextualized) | Private Runbooks | No | `partially_supported` | `useful` | 12 | 3/5 internal chunks relevant; stayed `partially_supported` after exhausting `max_support_retries=2`. |
| **5** | `2026-11-02 07:05:34` | Checkout API 502 errors after deployment | Private Runbooks | No | `fully_supported` | `useful` | 8 | Reproduced clean 8-step internal runbook resolution on 3072D index. |
| **6** | `2026-11-02 07:23:20` | `test incident` (API smoke check) | Private Runbooks | No | `fully_supported` | `useful` | 8 | Verified live FastAPI `/api/chat` + LangSmith + SQLite persistence after env fixes. |

---

## 4. Failures Found and Fixed

### Failure 1: Stale Shell Environment Variable Overriding `.env` API Key
- **Symptom:** Running `data_ingestion.py` failed with `openai.AuthenticationError: 401 - Incorrect API key provided`, even after replacing `OPENAI_API_KEY` inside `.env` and verifying the new key returned `200 OK` against `https://api.openai.com/v1/models`.
- **Root Cause:** `src/config.py` called `load_dotenv()` with the default `override=False`, allowing an expired `OPENAI_API_KEY` exported in the local shell environment to silently take precedence over `.env`.
- **Fix:** Updated `src/config.py` to `load_dotenv(override=True)` and re-ran `data_ingestion.py`, successfully embedding and indexing all 8 runbook chunks.

### Failure 2: Pinecone Index Dimension Mismatch (`1024` vs. `3072`)
- **Symptom:** Initial ingestion raised `RuntimeError: Pinecone index 'cloudops-sentinel-openai-self-rag' has dimension 1024, but text-embedding-3-large is configured for 3072`.
- **Root Cause:** An existing Pinecone index under that name had been provisioned at 1024 dimensions, which cannot be altered in-place to accept 3072-dimension `text-embedding-3-large` vectors.
- **Fix:** Retained the dimension guard in `ensure_index()` (`src/vectorstore.py`) to fail fast rather than corrupt vectors, configured a dedicated 3072-dimension index (`cloudops-sentinel-openai-self-rag-3072`), and verified clean index creation and document upsert.

### Failure 3: Malformed LangSmith Tracing Endpoint (`hhtps://`)
- **Symptom:** Every `/api/chat` execution emitted repeated `Failed to multipart ingest runs: ValueError: api_url must start with 'http://' or 'https://'` errors in server logs.
- **Root Cause:** `LANGSMITH_ENDPOINT` in `.env` contained a scheme typo (`hhtps://api.smith.langchain.com`).
- **Fix:** Corrected the URL scheme to `https://api.smith.langchain.com` and restarted the server, verified cleanly via Run `#6`.

### Failure 4: Internal Retrieval Loop Latency & Bounded Fallback on Out-of-KB Incidents (Audit Run `#3`)
- **Symptom:** When asked about Kubernetes `ImagePullBackOff` errors (not covered in internal runbooks), the workflow looped through 3 internal retrieval attempts (`2/5`, `1/5`, `3/5` relevant chunks) and 3 `IsUSE = not_useful` verdicts before reaching Tavily web search—expanding the execution trace to **34 steps**.
- **Root Cause:** Because `decide_retrieval` defaults to internal retrieval first and `grade_relevance` evaluates at the topic level, partial keyword overlap triggered `max_retrieval_rewrites = 2` and repeated `revise_answer` cycles before falling back to web search.
- **Fix / Mitigation Verified:** Bounded retry caps (`max_retrieval_rewrites=2`, `max_support_retries=2`) prevented infinite loops and successfully transitioned Run `#3` to Tavily web search, producing a `fully_supported` and `useful` answer. *(Note: Run `#4` showed a remaining edge case where a broad multi-topic policy query stayed `partially_supported` after exhausting `max_support_retries=2`; tightening topic-gap routing and adding explicit gap disclaimers when `support_status != fully_supported` is tracked as next work.)*

### Failure 5: Stale Browser Asset Caching & Missing Operator War-Room Export
- **Symptom:** UI theme updates in `static/styles.css` did not appear in the browser due to aggressive static caching, and incident resolutions lacked a structured format for pasting into Slack war rooms.
- **Root Cause:** Static `<link>` and `<script>` tags in `templates/index.html` had no cache-busting versioning, and `static/app.js` only rendered static text without copy controls.
- **Fix:** Added query-string versioning (`?v=3`) in `templates/index.html` and implemented 1-click **Copy for Slack** (pre-formatted with route, `IsSUP`, and cited sources) and **Copy Raw** buttons in `static/app.js`.
