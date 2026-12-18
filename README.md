# E-Commerce Logistics & Supply Chain SQL Audit

## Executive Summary
End-to-end logistics and supply chain audit on the `E-commerce_Delivery_Shipping_Data_2026` dataset using **PostgreSQL (DBeaver)**, **Power Query**, and **Excel**. Rather than stopping at descriptive counts, the project pairs multi-step SQL (CTEs, window functions, conditional aggregation) with commercial and operational diagnostics to isolate **controllable vs. structural bottlenecks** across warehouses, product returns, and delivery timelines.

Headline takeaways:
- **Network & Warehouses:** Volume is concentrated in Warehouse 1 (7,597 orders), efficiency benchmarking points to Warehouse 10, and Warehouses 8–9 carry distance-driven cost pressure.
- **Returns & Margin Risk:** `Product Defect` is the #1 return reason in every single category (12/12), and revenue leaders (`Electronics`, `Home & Kitchen`, `Automotive`) also carry the heaviest defect-return exposure.
- **Delivery Delays:** Late deliveries sit in a narrow, year-round band (**55.48%–57.74%**), pointing to **in-house network/SLA design** rather than seasonal spikes.

## Dataset, Grain & Scope
- **Source table:** `deliveries` (from *E-commerce Delivery & Shipping Data 2026* — add Kaggle link here; raw CSV omitted from repo).
- **Analytical grain:** Order-level records aggregated to warehouse, `(product_category, return_reason)`, and monthly (`DATE_TRUNC('month', order_date)`) grains depending on the audit question.
- **Scope note:** This repository documents the completed audit modules (carrier trade-offs, warehouse benchmarking, return diagnostics, and monthly delay trends) and the business-case framing behind each recommendation.

## Tech Stack & SQL Patterns Used
- **PostgreSQL & DBeaver:** Querying, inspection, and Data Output verification.
- **CTEs (`WITH`):** Staging filtered or aggregated grains before computing ratios, ranks, or deltas.
- **Window Functions:** `RANK() OVER (PARTITION BY ... ORDER BY ...)`, `SUM() OVER (PARTITION BY ...)`, `LAG() OVER (ORDER BY ...)`, and rolling `AVG() OVER (ORDER BY ... ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)`.
- **Conditional Aggregation:** `COUNT(CASE WHEN ... THEN ... END)` for inline rates without losing denominator context.
- **Excel & Power Query:** Upstream data cleaning, validation, and cross-checks.
