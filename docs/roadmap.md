# Product Roadmap: SalesPulse

This roadmap outlines the evolution of SalesPulse from the initial command-line-driven CSV prototype to an enterprise-grade analytics platform.

---

## Version 0.1 (Current MVP)
**Goal**: Establish a functional, clean, and modular file-based batch calculations processor.
- [ ] Implement core Python domain classes (`SalesRep`, `Product`, `Transaction`).
- [ ] Implement calculations engine (Revenue, Attainment, Payouts, Dense Rankings).
- [ ] Implement `CSVRepository` data storage adapter.
- [ ] Implement CLI script with `argparse` allowing direct run commands.
- [ ] Write unit test suite testing core calculation formulas.
- [ ] Output monthly performance metrics to `data/processed/`.

---

## Version 0.2 (Data Hardening & Policies)
**Goal**: Improve operational resilience, configuration management, and validation.
- [ ] **Validation Engine**: Implement input data validator (checking for negative values, non-existent reps/products, overlapping dates).
- [ ] **YAML/JSON Configurations**: Move commission rules, multipliers, and metadata out of Python dictionaries into external YAML/JSON configuration files.
- [ ] **Multi-Month Cycles**: Support cumulative tracking across a quarter (aggregating multi-month targets).
- [ ] **CI Pipeline**: Establish GitHub actions running code formatters (`ruff`) and test suites (`pytest`) automatically on pull requests.

---

## Version 0.5 (Relational Migration & Visualization)
**Goal**: Transition to structured databases and introduce the first graphical interface.
- [ ] **PostgreSQL Adapter**: Develop the SQL repository engine implementing `BaseRepository`.
- [ ] **Database Migrations**: Set up `Alembic` to manage database schema updates.
- [ ] **Streamlit Dashboard**: Launch an interactive Streamlit UI for managers, containing:
  - Rep leaderboard charts.
  - Attainment distribution histograms.
  - Territory performance maps.
- [ ] **Batch Import Scripts**: Seed scripts to batch load historic CSV files into SQL.

---

## Version 1.0 (Production Enterprise Release)
**Goal**: Full system integration, scheduling, APIs, and AI integrations.
- [ ] **REST API Server**: Develop a FastAPI backend exposing calculation endpoints to CRMs (Veeva, Salesforce).
- [ ] **ETL Pipeline**: Orchestrate database loading using an orchestrator like Apache Airflow or Prefect.
- [ ] **Authentication & Security**: Introduce OAuth2/JWT auth to restrict user visibility (reps should only see their own payouts; managers see all).
- [ ] **AI Assistant Integration**: Embed a chat assistant mapping natural language to database queries (e.g. *"Show oncology reps that exceeded 110% quota this month"*).
