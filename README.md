# Cong Hoi Phan

**Senior Data Engineer** — Designing reliable data platforms, deterministic CDC pipelines, and analytics-ready dimensional warehouses.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-conghoiphan-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/conghoiphan/)

---

## Core Engineering Focus

- **Medallion & Lakehouse Architecture:** Metadata-driven ingestion with standardized Bronze landing, conformed Silver current/historical state, and Gold Kimball Star Schema marts.
- **CDC & Incremental Correctness:** Deterministic LSN-based event ordering, soft-delete tombstones, out-of-order replay safety, and automated incremental vs. full-refresh parity verification.
- **Dimensional Modeling:** Strict point-in-time Slowly Changing Dimensions (SCD Type 2), conformed/role-playing dimensions, and clear grain guarantees across order and payment lifecycles.
- **Data Quality, Governance & Reliability:** Atomic batch ingestion with rollback and audit logging, fixed-point financial precision, PII isolation/pseudonymization, and Finance reconciliation with root-cause analysis.

---

## Technical Stack

| Domain | Technologies |
|---|---|
| **Languages & Transformation** | SQL, Python, dbt (Core, Snapshots, Incremental Models, Singular & Schema Tests) |
| **Storage & Analytical Engines** | DuckDB, BigQuery, PostgreSQL |
| **Cloud & Orchestration (GCP)** | Cloud Storage (GCS), Datastream, Pub/Sub, Dataflow, Cloud Composer (Airflow), Dataplex |
| **Engineering Practices** | Schema Evolution, Idempotency & Parity Testing, Data Contracts, Lineage & Operational Runbooks |

---

## Featured Project

### [Jaffle Shop — CDC & Medallion Analytics Warehouse](https://github.com/hoipc-de/jaffle-shop-cdc-dbt)

End-to-end CDC ingestion and dbt transformation platform built across **Bronze → Silver → Gold** on DuckDB, paired with a production GCP reference architecture:

- **Metadata-Driven Atomic Ingestion (`Python` + `DuckDB`):** Declarative YAML configuration, standardized column normalization, technical lineage (`dp_partition`, `dp_batch_id`, `dp_record_hash`), additive schema evolution, and transactional rollback + audit logging (`dp_ingestion_runs`, `dp_ingestion_log`).
- **Deterministic CDC & Strict SCD Type 2 (`dbt`):** `last_lsn`-ordered Silver incremental state with soft-delete tombstones, shared temporal enrichment (`slv_orders_enriched`), and strict point-in-time SCD2 matching (`dim_customers_history`).
- **Finance Precision & Reconciliation:** Integer-cents fixed-point aggregation (`DECIMAL(18,2)`), full source-to-mart reconciliation (`$93,556` vs. Finance `$95,315` across Apr 10–16, pinpointing the exact Apr 13 10:00–14:00 UTC payment capture gap), and PII schema separation (`gold_pii`).
- **Verified Correctness:** `149 PASS, 4 WARN, 0 ERROR` across `153` dbt build tasks, `6/6` ingestion unit tests, `0` diffs across Full-Refresh / Idempotency / Replay+Full-Refresh verification, and `100%` dbt Docs column coverage (`212/212` model columns).

---

## Connect

- **LinkedIn:** [linkedin.com/in/conghoiphan](https://www.linkedin.com/in/conghoiphan/)
- **Location:** Vietnam
