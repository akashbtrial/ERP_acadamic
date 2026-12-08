# Development & GitHub Workflow Guide

This repository (`akashbtrial/ERP_acadamic`) contains the architecture, PostgreSQL multi-tenant schema, workflows, and phased project plan for the **School & College ERP SaaS**.

---

## 1. Prerequisites for Phase 0 (When Ready to Code)

To run the full **Next.js + FastAPI + PostgreSQL + Redis** stack locally:

- **Docker Desktop** (recommended — runs PostgreSQL 16, Redis 7, MinIO S3, API, and Web together)
- **Node.js 20+** & `pnpm` (for `apps/web` Next.js frontend)
- **Python 3.11+** & `uv` or `poetry` (for `apps/api` FastAPI backend)

---

## 2. Planned Local Development Commands (Phase 0+)

Once `apps/api`, `apps/web`, and `docker-compose.yml` are scaffolded:

```bash
# 1. Start PostgreSQL, Redis, and MinIO (S3)
docker compose up -d postgres redis minio

# 2. Run FastAPI backend + Alembic migrations
cd apps/api
uv sync
uv run alembic upgrade head
uv run uvicorn app.main:app --reload --port 8000

# 3. Run Next.js frontend (in a new terminal)
cd apps/web
pnpm install
pnpm dev
```

---

## 3. Git Branching Strategy

- `main` — Stable, production-ready code & documentation
- `feat/phase-<N>-<name>` — Feature branches per phase (e.g., `feat/phase-0-monorepo`, `feat/phase-1-rls-auth`)
- Every PR runs GitHub Actions CI (`ruff`, `mypy`, `pytest`, `eslint`, `next build`) before merging into `main`.
