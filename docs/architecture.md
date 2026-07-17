# Architecture Guide: SalesPulse

SalesPulse is designed using **Clean Architecture** principles. The project prioritizes decoupling the core business rules from data storage details, output formats, and execution frameworks.

---

## Architectural Layers

```mermaid
graph TD
    subgraph "External Layer (Adapters)"
        CLI[Command Line Interface]
        CSV[CSV Repository]
        PostgreSQL[PostgreSQL Repository (Future)]
    end

    subgraph "Core Layer (Domain & Use Cases)"
        Rules[Incentive Policy Engine]
        Calc[Performance Calculators]
        Entities[Domain Entities: Rep, Product, Transaction]
    end

    %% Dependency rules
    CLI --> Calc
    CSV --> Entities
    PostgreSQL --> Entities
    Calc --> Entities
    Calc --> Rules

    style Core Layer (Domain & Use Cases) fill:#e1f5fe,stroke:#039be5,stroke-width:2px;
    style External Layer (Adapters) fill:#f5f5f5,stroke:#9e9e9e,stroke-width:2px;
```

### 1. The Core Domain Layer (`salespulse/core`)
This layer represents the heart of the application. It has zero external dependencies and does not know where data comes from (CSV, database, or API) or how the reports are displayed.
- **Domain Entities**: Pure Python dataclasses modeling the core concepts (`SalesRep`, `Product`, `Transaction`).
- **Calculators (Services)**: Standard Python classes executing calculations (`RevenueCalculator`, `AttainmentCalculator`, `PayoutCalculator`, `RankingCalculator`).
- **Incentive Policy**: Classes defining how payout percentages are computed against quotas.

### 2. The Data Access Layer (`salespulse/data`)
This layer is responsible for persistence operations (reading and writing data).
- **Abstract Interfaces**: Defines an abstract base class `BaseRepository` (using python's `abc` module) establishing the contract for loading/saving data.
- **Adapters**: Concrete implementations of `BaseRepository`.
  - `CSVRepository` (MVP): Reads data from CSVs and map them to domain entities.
  - `PostgreSQLRepository` (Future): Reads data from SQL tables via an ORM or raw SQL connector.

### 3. The CLI Layer (`salespulse/cli`)
The orchestration entrypoint of the application.
- Uses `argparse` to parse target files, run dates, and rules paths.
- Resolves dependencies (instantiates the `CSVRepository` and the required `Calculators`).
- Triggers the use cases, collects calculated outputs, and passes them back to the repository for export.

---

## Data Flow Sequence

The step-by-step lifecycle of an analytics run:

```
[User CLI Call] 
       │
       ▼
1. CLI entrypoint parses args ──► 2. CSVRepository loads files
                                              │
                                              ▼
4. CLI triggers Calculators  ◄── 3. Parse CSV rows into Domain Entities
   (Revenue, Attainment, Payout, Rank)
       │
       ▼
5. Aggregate results into PerformanceReport Entity
       │
       ▼
6. CSVRepository writes output file ──► [Processed CSV Output]
```

---

## Scalability & Future Transitions

The architecture is explicitly constructed to support changes in infrastructure without rewriting business logic:

### Migrating to PostgreSQL
1. Create a new file `src/salespulse/data/postgres_repository.py` subclassing `BaseRepository`.
2. Implement SQL queries or SQLAlchemy models to fetch records.
3. Update the CLI injection block to instantiate `PostgreSQLRepository` instead of `CSVRepository`.
4. *Core domain code remains completely untouched.*

### Migrating to a Web API (FastAPI)
1. Add `FastAPI` to the project.
2. Create endpoints inside a new package `src/salespulse/api/`.
3. The API controllers will call the exact same calculators inside `src/salespulse/core/` and return the outputs as JSON.

### Adding Streamlit
1. Add `streamlit` as a development dependency.
2. Build interactive widgets that consume the repo and domain calculator classes directly to display interactive charts.
