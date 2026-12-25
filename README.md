# Hiring Brid — Backend API & AI Agents

**Author:** Aniket Vadar

Python backend and multi-agent runtime for **Hiring Brid**, powered by Starlette, LangGraph, DeepAgents, and **Google Gemini** (`google_genai:gemini-3.5-flash-lite` by default).

## Architecture
The backend runs as a dual-process system sharing one Docker image:
- **`backend` (`server.api.server:app`, port `8000`):** HTTP/SSE/WebSocket server, custom artifact files API (`/files/*`), usage quota API (`/usage`), agent availability (`/agents/available`), auth middleware, and graph workers.
- **`core-server` (`python -m server.core_server`, gRPC port `50052`):** Internal persistence and orchestration plane owning PostgreSQL migrations, threads, runs, checkpoints, store, crons, Redis work queue, and replayable event streams.

### Agents
- **`career_agent` (`agents/career_agent/`):** 5-stage interview preparation orchestrator:
  1. Intake (CV, JD, timeline, context)
  2. Document parsing via LlamaCloud (`parse_document`) and URL extraction (`extract_jd`)
  3. Company & role recon (`hiring-recon` subagent via Tavily or TinyFish)
  4. Tailored resume PDF (`resume-tailor` subagent via `rendercv`/Typst) & interview prep doc (`interview-coach` subagent)
  5. Day-of interview battlecard PDF (`weasyprint`)
- **`analytics_agent` (`agents/analytics_agent/`):** Read-only ClickHouse analyst that inspects product usage, run reliability, and estimated LLM spend without accessing document or chat bodies.

## Tech Stack
- **Runtime:** Python 3.14+, managed with `uv`
- **API:** Starlette, Uvicorn, gRPC, SSE
- **AI / Agents:** `langchain`, `langgraph`, `deepagents`, `langchain-google-genai` (default: `google_genai:gemini-3.5-flash-lite`)
- **Parsing & PDFs:** `llama-cloud`, `rendercv[full]` (Typst), `weasyprint`
- **Web Search:** Tavily or TinyFish
- **Data & Storage:** PostgreSQL 18 (`pgvector`), Redis 8, S3-compatible object store (`obstore` — SeaweedFS locally, Cloudflare R2 / AWS S3 in production)

## Setup & Local Development

### Prerequisites
- Python 3.14+ and `uv` (or Docker Compose)
- PostgreSQL 18, Redis 8, and an S3-compatible object store (all included in the root `docker-compose.yml`)

### Create Virtual Environment
```bash
uv sync
```

### Required Environment Variables
Set these in the repository root `.env` (never commit secrets):

| Variable | Required | Description |
| --- | --- | --- |
| `GOOGLE_API_KEY` | **Yes** | Google Gemini API key (default model for all agents & subagents) |
| `LLAMA_CLOUD_API_KEY` | **Yes** | LlamaCloud API key for parsing PDF/DOC/DOCX uploads |
| `WEB_SEARCH_PROVIDER` | **Yes** | `tavily` (default) or `tinyfish` |
| `TAVILY_API_KEY` / `TINYFISH_API_KEY` | **Yes** | Key for the selected web research provider |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_URI` | **Yes** | PostgreSQL connection settings |
| `OBJECT_STORE_ENDPOINT`, `OBJECT_STORE_BUCKET`, `OBJECT_STORE_ACCESS_KEY`, `OBJECT_STORE_SECRET_KEY` | **Yes** | S3-compatible object storage for uploads & rendered PDFs |
| `LANGGRAPH_AUTH`, `AUTH_JWKS_URL`, `AUTH_JWT_ISSUER`, `AUTH_JWT_AUDIENCE` | Multi-user only | JWT verification against the frontend's Better Auth JWKS |
| `QUOTA_*` | Optional | Rolling 24h/7d run and USD limits in multi-user mode |
| `SANDBOX_PROVIDER` | Optional | `none` (default), `local`, or `e2b` |

### Run with Docker Compose
From the repository root:
```bash
docker compose up -d --build backend core-server postgres redis object-store object-store-init
```
Health check: `http://localhost:8129/ok`

### Run Unit Tests
```bash
uv run pytest
```
Integration tests (`-m integration`) require live Postgres and Redis services.

## Key API Routes
- **Health & Meta:** `GET /`, `GET /ok`, `GET /info`, `GET /metrics`, `GET /docs`, `GET /openapi.json`
- **Custom App (`agents/files_api.py`):**
  - `GET /agents/available`
  - `GET /usage`
  - `GET /files/list`, `GET /files/read`, `POST /files/upload`, `PUT /files/write`, `DELETE /files/delete`
- **Agent Server:** `/assistants/*`, `/threads/*`, `/runs/*`, `/runs/crons/*`, `/store/*`, `/threads/{thread_id}/stream/events` (REST + WebSocket)

## Project Structure
```text
backend/
├── agents/
│   ├── analytics_agent/   # Read-only warehouse analyst agent
│   ├── career_agent/      # Main career prep agent, subagents, tools, skills
│   ├── auth.py            # EdDSA JWT auth + owner-scoping handlers
│   ├── files_api.py       # S3-backed artifact HTTP API + /usage + /agents/available
│   └── usage.py           # Token metering & rolling-window quota enforcement
├── server/
│   ├── api/               # Starlette HTTP/SSE/WebSocket server
│   ├── core_server/       # gRPC persistence & queue data plane
│   ├── grpc_common/       # Protobuf stubs and conversion helpers
│   └── runtime*/          # Database, checkpoint, store, and queue adapters
├── storage/migrations/    # Raw SQL migrations applied by core-server at boot
├── tests/                 # Unit and integration tests
├── vendor/typst_packages/ # Offline Typst fontawesome cache for resume PDFs
├── Dockerfile
└── pyproject.toml
```
