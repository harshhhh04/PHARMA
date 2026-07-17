# Project Structure & Coding Standards: SalesPulse

This document details the layout of the SalesPulse codebase, mapping directory structures to their respective responsibilities, and establishing the coding standards required for the project.

---

## Repository Layout

```text
salespulse/
├── .gitignore             # Git exclusions
├── pyproject.toml         # Package definition, metadata, and tool configuration
├── README.md              # Project introduction
├── data/                  # Storage folder for files (ignored by Git except .gitkeep)
│   ├── raw/               # Immutable source CSV lists
│   └── processed/         # Generated output summaries & logs
├── docs/                  # Architectural definitions & specifications
│   ├── architecture.md
│   ├── business-rules.md
│   ├── data-model.md
│   ├── overview.md
│   ├── project-structure.md
│   └── roadmap.md
├── src/                   # Main source code directory
│   └── salespulse/        # Root package namespace
│       ├── __init__.py
│       ├── cli/           # Adapters: entrypoint scripts and command parsers
│       ├── config/        # Adapters: settings management & policy files
│       ├── core/          # Domain: entities, interfaces, and calculators
│       └── data/          # Adapters: CSV repositories & base interfaces
└── tests/                 # Package test suite (mirrors src/ structure)
```

---

## Future Expected Directories

As the project scales, the following directories will be added:
- `alembic/` – Relational database schema migration scripts.
- `docker/` – Dockerfiles and compose setups for containerization (e.g. Postgres container).
- `src/salespulse/api/` – FastAPI endpoints for exposing use-cases to REST interfaces.
- `src/salespulse/dashboard/` – Streamlit application modules for visual analytics.

---

## Coding Standards

To ensure maintainability, code readability, and seamless collaboration, all developers must adhere to the following standards:

### 1. Python Version
- **Target Version**: **Python 3.11+**
- *Rationale*: Leverages fast execution, native `tomllib` support for configuration file parsing, and improved static type checks (like `Self` and PEP 604 union types).

### 2. Dependency & Package Management
- Standardize on `pyproject.toml` (PEP 621 compliance) for defining project metadata and managing packages.
- Tool preference: `uv` or `poetry` for environment management.
- Dependencies are grouped into `dependencies` (core runtime) and `optional-dependencies` (dev/testing).

### 3. Naming Conventions
Follow standard PEP 8 naming guidelines:
- **Modules and Packages**: `snake_case` (e.g., `revenue_calculator.py`, `salespulse`)
- **Classes**: `PascalCase` (e.g., `CSVRepository`, `RevenueCalculator`)
- **Functions and Variables**: `snake_case` (e.g., `calculate_payout()`, `total_revenue`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `DEFAULT_COMMISSION_RATE`)

### 4. Code Formatting & Linting
We enforce automated code styling using **Ruff** (a fast, comprehensive rust-based linter/formatter).
- **Rule set**: Extends Ruff's standard configurations (including rules from `Pyflakes`, `pycodestyle`, `isort`, and `flake8-bugbear`).
- **Line Length**: Capped at **88 characters** (matching Black standard).
- **Imports**: Alphabetically grouped: standard library imports first, third-party libraries second, local imports third.

### 5. Type Hints
- **Strongly Encouraged**: Every function and class method signature must contain explicit type hints to prevent logical runtime errors and assist IDE autocomplete features.
- Example:
  ```python
  def calculate_attainment(self, revenue: float, quota: float) -> float:
      ...
  ```

### 6. Testing Guidelines
- Testing framework: **pytest**.
- **Location**: All tests belong in the `/tests` folder, mirroring the path of the source module being tested (e.g., test logic for `src/salespulse/core/payout.py` resides in `tests/core/test_payout.py`).
- **Target**: Maintain a minimum test coverage of **80%** on the `core` package before merging to the `main` branch.
