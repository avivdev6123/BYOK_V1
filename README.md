# BYOK Router — Bring Your Own Key LLM Gateway

A FastAPI backend that profiles incoming prompts, deterministically routes them to the best-fit LLM provider/model, executes the call (with automatic fallback), and tracks cost and usage — plus a Streamlit chat UI for trying it end-to-end. Built as a capstone project during an intensive AI Engineering program.

## What it does

Most apps that call multiple LLM providers hard-code which model handles which request. BYOK does this automatically:

1. **Profile** — an incoming prompt is classified by Gemini into a structured intent (task type, whether it needs web/code, desired output format, urgency, confidence).
2. **Route** — a deterministic scoring engine ranks candidate models from a catalog against that profile's constraints (cost, latency, capability) and picks the best match, with a ranked fallback chain.
3. **Execute** — the chosen model is called through a unified provider adapter (Gemini, OpenAI, or Anthropic). If the top pick fails or errors, BYOK automatically retries down the fallback chain instead of failing the request.
4. **Track** — every request's token usage and cost are logged, with an endpoint to query usage/cost analytics.

Users bring their own provider API keys (hence "BYOK") rather than routing through a shared key, so cost and quota stay on their own accounts.

## Architecture

```
app/
├── api/v1/        FastAPI route handlers (HTTP layer only — no business logic)
├── db/            SQLAlchemy models + session (SQLite)
├── providers/     Provider adapter pattern — one adapter per LLM vendor behind a common interface
├── schemas/       Pydantic request/response contracts
├── services/      Business logic: profiling, routing, completion orchestration, cost estimation
└── main.py        App wiring, CORS, router registration
ui/chat.py         Streamlit chat client (auth, key management, live chat against the API)
docs/              Milestone-by-milestone design docs and system context
tests/unit/        pytest suite (profiler, router, completion pipeline, cost, validation)
```

The service layer is kept independent of FastAPI — routes are a thin HTTP layer over `services/`, and each LLM vendor is isolated behind a shared `ProviderAdapter` interface (`app/providers/base.py`), so adding a new provider doesn't touch routing or completion logic.

## Tech stack

FastAPI · Pydantic v2 · SQLAlchemy 2.0 (SQLite) · Google Gemini / OpenAI / Anthropic SDKs · Streamlit · pytest + pytest-asyncio · ruff

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/v1/prompts` | Ingest and profile a prompt |
| `GET` | `/v1/prompts` / `/v1/prompts/{id}` | List / fetch a profiled prompt |
| `POST` | `/v1/route` | Run deterministic routing on a profile |
| `POST` | `/v1/completions` | Profile → route → execute, with fallback |
| `GET` | `/v1/usage` | Cost and usage analytics |
| `POST` | `/v1/auth/*` , `/v1/keys/*` | User auth and per-provider API key management |

## Running it locally

```bash
# 1. Install dependencies
pip install -e ".[dev]"

# 2. Configure provider keys
cp .env.example .env
# fill in GEMINI_API_KEY / OPENAI_API_KEY / ANTHROPIC_API_KEY

# 3. Run the API
make run          # uvicorn app.main:app --reload

# 4. (optional) Run the chat UI
make ui           # streamlit run ui/chat.py

# 5. Run tests
make test          # pytest, with coverage
```

## Project status

Built incrementally as a series of milestones (see `docs/MILESTONE_*.md` for the design write-up of each):

| Milestone | Status | Scope |
|---|---|---|
| 1 | ✅ | Prompt ingestion + persistence |
| 2 | ✅ | Gemini-based prompt profiling, validated against a strict JSON schema |
| 3A | ✅ | Model catalog + deterministic routing/scoring engine |
| 3B | ✅ | Full completion pipeline: route → execute → fallback |
| 4 | ✅ | Auth, per-user provider API key management, Streamlit UI redesign |
| 5+ | Planned | Cost & policy enforcement, safety/compliance, learning-based routing |

20 unit tests cover the profiler, router, completion pipeline (happy path, fallback, errors), cost estimation, and schema validation.
