# Olist E-Commerce Ecosystem: Advanced Relational SQL Audit & Analytics Pipeline

## 📌 Executive Summary
A comprehensive data engineering and business intelligence project optimizing the Olist Brazilian E-Commerce dataset. Transformed over 1M+ dirty, raw transactional data points into a high-performance analytics pipeline using Python, Pandas, and SQLite views.

## 🛠️ Tech Stack & Environment
* **Environment:** Jupyter / Google Colab Notebooks
* **Data Processing:** Python 3, Pandas
* **Database Engine:** SQLite (In-Memory Configuration)

## 🚨 Phase 1: Data Profiling & Structural Anomalies Uncovered
Before pipeline engineering, a programmatic data audit exposed severe systemic hazards:
* **The Geolocation Cartesian Hazard:** Isolated 261,831 exact duplicate coordinate lines threatening severe `MANY-TO-MANY` data explosions.
* **Structural Sparsity:** Quantified high missing-value thresholds within text reviews (~88% null titles) while verifying core metric integrity.
* **Fulfillment Lifecycle Gaps:** Analyzed variable completion timestamps against transactional order statuses.

## 🧹 Phase 2: Defensive Staging (Data Engineering)
Built robust SQL database schemas via `CREATE VIEW` abstractions to sanitize the raw layer without destructive mutation:
* Grouped and aggregated spatial tracking elements via `AVG()` to compress the geolocation map down to a clean 1:1 zip-code prefix matrix.
* Streamlined the product infrastructure by executing `LEFT JOIN` mapping strategies to resolve the Portuguese-to-English translation layer, using `COALESCE` handling to backfill structural missing dimensions with `'unknown'`.

## 📊 Phase 3: High-Impact Business Insights Generated
* **Fulfillment Timelines:** Identified critical operational logistics delays grouped by destination state using day-interval geometric calculations.
* **Customer Retention Profiles:** Mapped multi-order loyalty retention metrics using user-identity segmentation metrics.
* **Inventory Drivers (Pareto Principle):** Wrote advanced SQL Window functions (`SUM() OVER`) to identify the cumulative distribution of product line revenue drivers.
