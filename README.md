# SalesPulse

> **Pharmaceutical Sales Analytics Platform**  
> *A clean, modular Python-based analytics platform to calculate quota attainment, incentive payouts, and performance rankings for sales representatives.*

---

## Table of Contents
1. [Overview](#overview)
2. [Key Features (MVP)](#key-features-mvp)
3. [Architecture & Flow](#architecture--flow)
4. [Project Structure](#project-structure)
5. [Getting Started](#getting-started)
6. [Documentation Index](#documentation-index)
7. [License](#license)

---

## Overview
SalesPulse is an analytics application designed to solve complex commission, quota, and ranking workflows common in the pharmaceutical sales industry. Built with a focus on domain-driven clean architecture, SalesPulse isolates business calculations from external interfaces, making it simple to transition from CSV-based storage to SQL databases and REST APIs in future iterations.

For a detailed business overview, see the [Overview Document](docs/overview.md).

---

## Key Features (MVP)
- **Data Ingestion**: Reads sales transactions, representative profiles, and product catalogs from local CSV files.
- **Quota Attainment Engine**: Computes performance percentages against predefined quotas.
- **Incentive Calculation**: Calculates payouts using configurable, tiered commission rules.
- **Representative Rankings**: Orders sales representatives by performance using business-defined priority metrics.
- **Performance Reporting**: Generates a consolidated monthly performance summary.

---

## Architecture & Flow
SalesPulse utilizes a layered architecture separating core business logic (domain policies) from data delivery mechanisms:

```
[CSV Inputs] ---> [Data Access Repository] ---> [Core Engine (Domain Rules)] ---> [CLI / Report Generator] ---> [CSV/Console Output]
```

Future versions will swap out the data-access layer for a PostgreSQL repository and the CLI layer for a Streamlit dashboard or FastAPI endpoints, without modifying the underlying domain rules. 

For full architectural details and design decisions, check the [Architecture Guide](docs/architecture.md).

---

## Project Structure
The repository is structured to separate source code, configuration, data files, and documentation:

```text
salespulse/
├── data/                  # Input datasets and generated reports
│   ├── raw/               # Immutable source CSV files (reps, products, transactions)
│   └── processed/         # Output CSV reports and performance logs
├── docs/                  # Project specifications, designs, and roadmaps
├── src/                   # Python application source code
│   └── salespulse/        
│       ├── cli/           # CLI execution entry points
│       ├── config/        # Environment configurations & business policies
│       ├── core/          # Pure domain models and business calculators
│       └── data/          # File and database repository interfaces
├── tests/                 # Unit, integration, and performance benchmarks
├── .gitignore             # Standard Python exclusions
├── pyproject.toml         # Package definition and linting configuration
└── README.md              # Project introduction and setup guide
```

Read more in the [Project Structure Document](docs/project-structure.md).

---

## Getting Started

### Prerequisites
- Python 3.11+
- Virtual environment tool (e.g. `venv`, `uv`, or `poetry`)

### Installation & Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/your-org/salespulse.git
   cd salespulse
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. Install the package in editable mode with development dependencies:
   ```bash
   pip install --upgrade pip
   pip install -e .[dev]
   ```

### Execution Example
Once implemented, run the CLI utility to process reports:
```bash
python -m salespulse.cli.run_report \
  --reps data/raw/representatives.csv \
  --products data/raw/products.csv \
  --transactions data/raw/transactions.csv \
  --output data/processed/monthly_report_june_2026.csv
```

---

## Documentation Index
The detailed specifications and plans are split into modular files:
- [docs/overview.md](docs/overview.md) – Product description, business problem statement, and scope.
- [docs/architecture.md](docs/architecture.md) – Component design, database transitions, and data flow.
- [docs/data-model.md](docs/data-model.md) – Data schemas and relationships.
- [docs/business-rules.md](docs/business-rules.md) – Math formulas and configuration for calculations.
- [docs/project-structure.md](docs/project-structure.md) – Codebase design, python version, coding styles, linting configs.
- [docs/roadmap.md](docs/roadmap.md) – Feature progression list from v0.1 to v1.0.

---

## License
This project is licensed under the MIT License - see the LICENSE file for details.
