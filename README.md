# databricks-ai-bi

![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![JSON](https://img.shields.io/badge/Lakeview-Dashboard-FF3621)

A Databricks AI/BI (Lakeview) dashboard that visualises key metrics from Databricks system tables — cost, usage, reliability, and query performance — directly from Unity Catalog without any data export.

---

## Contents

| File | Description |
|---|---|
| `aibi-costs-insights.lvdash.json` | Lakeview dashboard definition — import directly into Databricks SQL |

---

## Dashboard pages

### Business Overview
KPI tiles, daily cost and DBU trends by SKU, job and pipeline reliability, cost attribution by product, and top users/jobs by spend.

### Technical & Performance
Warehouse running ratio, CPU vs memory scatter, query duration vs rows read, P95 query duration, warehouse idle ratio, and cluster utilisation breakdown.

---

## How to import

1. In Databricks SQL go to **Dashboards → Import**
2. Upload `aibi-costs-insights.lvdash.json`
3. Apply the date range and SKU filters on the **Business Overview** page — all charts update automatically

---

## Prerequisites

- Databricks workspace with Unity Catalog enabled
- System tables enabled — `system.billing.*`, `system.query.history`, `system.compute.*`, `system.lakeflow.*`
- SQL Warehouse

---

## Customising

The dashboard is a single JSON file. To modify:

- **Datasets** — edit the `queryLines` arrays to change SQL logic or time windows
- **Layout** — adjust `x`, `y`, `width`, `height` in `pages.layout` (12-column grid)
- **New visuals** — add datasets and reference them in new widgets (counter, line, bar, pie, scatter, table)
