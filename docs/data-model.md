# Data Model: SalesPulse

This document defines the schemas for input CSV files, output performance logs, and their logical relationships. The data model is normalized to ensure a direct, 1-to-1 migration to a SQL relational database in the future.

---

## Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    REPRESENTATIVE ||--o{ TRANSACTION : "executes"
    PRODUCT ||--o{ TRANSACTION : "is_sold_in"

    REPRESENTATIVE {
        string rep_id PK
        string first_name
        string last_name
        string territory
        numeric monthly_quota
        string status
    }

    PRODUCT {
        string product_id PK
        string name
        string category
        numeric unit_price
        numeric margin_weight
    }

    TRANSACTION {
        string transaction_id PK
        string rep_id FK
        string product_id FK
        integer units_sold
        date transaction_date
    }
```

---

## Input Schemas

### 1. Representatives (`representatives.csv`)
Represents the sales force structure. Every sales representative has a targeted monthly sales quota.

| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `rep_id` | String | Primary Key, Unique | Unique identifier for the representative (e.g. `REP001`) |
| `first_name` | String | Not Null | Representative's first name |
| `last_name` | String | Not Null | Representative's last name |
| `territory` | String | Not Null | Geographical territory name (e.g. `NORTHEAST-A`) |
| `monthly_quota` | Numeric | >= 0 | Targeted monthly sales revenue in USD |
| `status` | String | Enum (`ACTIVE`, `INACTIVE`) | Current status of the representative |

### 2. Products (`products.csv`)
The catalog of pharmaceutical products sold. 

| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `product_id` | String | Primary Key, Unique | Unique identifier for the product (e.g. `PROD01`) |
| `name` | String | Not Null | Product brand name |
| `category` | String | Not Null | Medical field (e.g., `Cardiology`, `Oncology`) |
| `unit_price` | Numeric | > 0 | Unit price in USD |
| `margin_weight` | Numeric | > 0, Default `1.0` | Commission multiplier based on priority/margins |

### 3. Transactions (`transactions.csv`)
Individual lines recording product unit sales allocated to a specific representative.

| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `transaction_id` | String | Primary Key, Unique | Unique transaction identifier |
| `rep_id` | String | Foreign Key | References `representatives.rep_id` |
| `product_id` | String | Foreign Key | References `products.product_id` |
| `units_sold` | Integer | > 0 | Quantity of units sold in this transaction |
| `transaction_date`| Date | YYYY-MM-DD, Not Null | Date of transaction execution |

---

## Output Schema

### Performance Report (`monthly_performance_report.csv`)
The final calculated summary compiled at the end of the monthly analytics cycle.

| Column | Type | Calculation | Description |
| :--- | :--- | :--- | :--- |
| `rep_id` | String | Source: `representatives.rep_id` | Representative ID |
| `rep_name` | String | `first_name` + " " + `last_name` | Complete representative name |
| `total_units_sold` | Integer | `sum(units_sold)` | Total volume of units sold across all lines |
| `total_revenue` | Numeric | `sum(units_sold * unit_price * margin_weight)` | Weighted revenue generated |
| `monthly_quota` | Numeric | Source: `representatives.monthly_quota` | Targeted quota for the month |
| `attainment_pct` | Numeric | `(total_revenue / monthly_quota) * 100` | Percentage of quota achieved |
| `incentive_payout` | Numeric | Configurable policy lookup on `attainment_pct` | Total dollar incentive paid |
| `performance_rank` | Integer | Dense rank ordered by `attainment_pct` DESC | Performance rank within team |

---

## Relational Database Mapping Notes

For future migrations to PostgreSQL:
- **Indices**: Non-clustered indexes should be created on foreign key columns (`transactions.rep_id` and `transactions.product_id`) as well as `transactions.transaction_date` to support fast range aggregations.
- **Constraints**: Set foreign key constraints (`ON DELETE RESTRICT`) to prevent deleting products or representatives with existing transactions.
- **Precision**: Store currency amounts (`unit_price`, `monthly_quota`, `total_revenue`, and `incentive_payout`) in the SQL database using the `NUMERIC(15, 2)` format (not floats) to avoid precision errors in financial auditing.
