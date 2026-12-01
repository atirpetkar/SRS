# SRS — Learning OS

A content-agnostic practice loop with spaced-repetition (SRS) scheduling.

Project name in `pyproject.toml` is `learning-os` (v1.0.0). It is a FastAPI service with a Postgres/SQLAlchemy backend, Alembic migrations, and a Typer CLI (`learning-os`).

## Stack

- Python >= 3.12
- FastAPI + Uvicorn, SQLAlchemy, Alembic, PostgreSQL
- Pydantic Settings, Structlog, Typer, Rich
- Tests: pytest + pytest-asyncio, httpx

## Layout

- `api/` — FastAPI app (`main.py`, `v1/`, config, infra)
- `cli/` — `learning-os` command-line entry point
- `migrations/` — Alembic migrations
- `tests/` and `test_*.py` — API surface, edge-case, security-validation, and integration-workflow tests

## Setup

Requires Python 3.12+ and Postgres. Install with `uv` (see `uv.lock` / `pyproject.toml`):

```bash
uv sync
```

## Status

September 2025 work in progress — building the SRS and test features. Not a finished product.

## License

MIT — see LICENSE.
