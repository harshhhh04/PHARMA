# Overview: SalesPulse

SalesPulse is a specialized Pharmaceutical Sales Analytics platform designed to address critical calculations around sales performance, quota tracking, and sales force compensation. This platform is inspired by analytics workflows frequently delivered by advisory and consulting firms (e.g., ZS Associates) to pharmaceutical manufacturers.

---

## The Business Challenge

In the pharmaceutical industry, field sales representatives ("sales reps") promote products to doctors, hospitals, and pharmacies. Sales reps do not sell products directly; instead, their performance is measured using **prescriptions written (TRx/NRx)** or **wholesaler sales transactions** attributed to their territory.

Calculating incentive payouts and quota accomplishments is traditionally complex due to:
1. **Tiered Incentive Structures**: Payout rates often change non-linearly depending on whether a representative meets 80%, 100%, or 120% of their target.
2. **Product Weighting**: Different products have different strategic values, profit margins, and sales goals.
3. **Data Silos**: Sales volumes, rep lists, and product tables exist in disjointed systems or spreadsheets.
4. **Audit and Transparency Requirements**: Payout decisions must be auditable, clear, and trace back to individual daily transactions.

---

## The SalesPulse Solution

SalesPulse automates the ingestion of raw sales transactions, resolves them against product attributes and sales rep metadata, and executes business logic engines to calculate:
- **Revenue Earned**: Calculated per representative, grouped by product lines.
- **Quota Attainment**: The percentage of a rep's actual revenue relative to their target quota.
- **Incentive Payouts**: Commission calculated via tiered formulas defined by corporate incentive policy.
- **Rankings**: Sorting representatives within districts, regions, or nationwide to identify high-performers.

---

## MVP Scope (Version 0.1)

To deliver immediate business value and iterate quickly, the MVP (v0.1) is focused on a lightweight, code-only execution model:

### In Scope
- **File-based Ingestion**: Reading representative lists, product catalogs, and transaction records from standard CSVs.
- **Configurable Policies**: Using a code-based config file (e.g. JSON/Python dict) to define commission tiers and product strategic weights.
- **Core Analytics Engine**: Calculating revenue, attainment percentages, payout metrics, and rankings.
- **Consolidated Monthly Reports**: Generating a summary CSV detailing representative-level metrics (Total Sales, Attainment %, Total Payout, Rank).
- **CLI Utility**: Executable directly from terminal interfaces without dependencies on external database engines or web UI servers.

### Out of Scope (For Future Iterations)
- Graphical user interfaces (Web UI / Dashboards).
- Direct database integrations (SQL/NoSQL repositories).
- Multi-region/Multi-quarter aggregations.
- User authentication and role-based permissions.
- Live API endpoints.

---

## Future Business Expansion

SalesPulse is architected to facilitate future transitions to an enterprise-grade platform. The architectural boundaries guarantee that adding the following features will require zero rewrite of the core business calculators:
- **PostgreSQL Data Warehousing**: Swapping CSV repositories for relational database queries.
- **Streamlit Dashboards**: Creating executive summaries and visual charts.
- **REST APIs**: Allowing CRM systems (like Veeva or Salesforce) to fetch performance data.
- **AI Executive Assistants**: Enabling queries like "Who is the top performing rep in the oncology division?" via Large Language Models.
