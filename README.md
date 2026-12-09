# ArchVault

Engineering knowledge and service context API built with FastAPI, PostgreSQL, and `pgvector`.

ArchVault runs structured LLM extraction and embedding generation at write time (`POST /v1/documents/ingest`), while all search, service context, blast-radius, and hotspot queries run purely in SQL.

## Prerequisites

- Python 3.12+
- [`uv`](https://docs.astral.sh/uv/)
- Docker (or PostgreSQL 16+ with `pgvector`)

## Quick Start

```bash
# 1. Install dependencies
uv sync --python 3.12

# 2. Start PostgreSQL 16 + pgvector
docker compose up -d

# 3. Configure environment
cp .env.example .env

# 4. Seed sample data & generate embeddings (optional)
make seed
uv run python -m scripts.backfill_embeddings

# 5. Start the API + Web UI
make dev
```

- **Web UI:** `http://localhost:8000/`
- **API Docs:** `http://localhost:8000/docs`

## API Endpoints

| Method | Path | Purpose |
| :--- | :--- | :--- |
| `GET` | `/health` | API and database health check |
| `POST` | `/v1/orgs/bootstrap` | Create or update teams and services |
| `POST` | `/v1/documents/ingest` | Ingest engineering docs (dedup + AI extraction) |
| `GET` | `/v1/teams` | List teams with service and conflict counts |
| `GET` | `/v1/services` | Filter services by team or tier |
| `GET` | `/v1/services/{id}/context` | Service overview, recent docs, and conflicts |
| `GET` | `/v1/services/{id}/blast-radius` | Downstream/caller impact traversal |
| `GET` | `/v1/services/{id}/conflicts` | List service decision conflicts |
| `GET` | `/v1/documents` | Cursor-paginated document feed |
| `GET` | `/v1/documents/{id}` | Full document details and linked services |
| `GET` | `/v1/documents/{id}/similar` | Similar documents via `pgvector` cosine distance |
| `GET` | `/v1/search?q=...` | Full-text and hybrid vector search |
| `GET` | `/v1/analytics/hotspots` | Rank services by post-mortems and conflicts |

## CLI & Checks

```bash
# CLI
uv run python -m scripts.cli ingest-dir ./openspec --author dev@archvault.dev
uv run python -m scripts.cli search "latency"
uv run python -m scripts.cli hotspots
uv run python -m scripts.cli blast-radius api-gateway

# Lint, type-check, and tests
make test
make eval
```
