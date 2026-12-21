# Data warehouse and Power BI report

**Course:** Foundations of Data Engineering, HAMK, autumn 2026
**Team:** four students
**Course grade:** 5 out of 5

## The task
Turn the case company's customer, contract and invoice data into a warehouse that managers can query, and answer questions about margins with a report.

## How it works
```mermaid
flowchart LR
  A[Source files] --> B[Staging, SQL Server]
  B --> C[Warehouse: 4 dimensions, 2 facts]
  C --> D[7 reporting views]
  D --> E[6-page Power BI report]
```

The warehouse holds 14,784 invoices, 293 contracts and 91 customers.

## My part
A classmate and I worked together on:
- seven SQL reporting views
- the six-page Power BI report
- documentation of the architecture and star schema

Two teammates built the staging, the ETL and the warehouse load.

## A decision worth explaining
The report reads from SQL views and does not join the warehouse tables itself. Each calculation is defined once in SQL, so every page uses the same figure.
