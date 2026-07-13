# Medallion ETL Project Rules

This repository implements a standardized Python Medallion Architecture (Bronze -> Silver -> Gold).

## Core Commands
- Run Full Pipeline: `python src/main.py`
- Run Ingestion (Bronze): `python src/bronze/ingest.py`
- Run Cleansing (Silver): `python src/silver/transform.py`
- Run Aggregation (Gold): `python src/gold/aggregate.py`
- Environment Setup: `poetry install`
- Run Code Checks: `ruff check .`
- Execute Validation Tests: `pytest`

## Architectural Expectations
- **Isolation:** Never let a Gold transformation query Bronze data directly. All data *must* flow sequentially: **Bronze -> Silver -> Gold**.
- **Idempotency:** Pipelines must be idempotent. Re-running a stage with the same inputs must yield identical results without duplicating data.

## Scaffolding & Multi-Agent Workflows
- **Spec-driven implementation:** We use a structured, phase-based SDLC workflow. All high-level features must start with a proposal (`specs/proposal.md`), shift into design (`specs/design.md`), and break down into an execution plan (`specs/tasks.md`) before editing your Python ETL code.
- **Vibe-coding protection:** If a task is complex or involves multiple layers of the Medallion architecture, prompt the user to initialize the phase specs first rather than diving directly into writing script files.