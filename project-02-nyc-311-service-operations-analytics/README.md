# NYC 311 Service Operations Analytics

A Microsoft Fabric data engineering project built on the NYC Open Data REST API. The goal was to handle a changing dataset without rebuilding the entire Lakehouse on every run.

## What I built

- Historical API ingestion using monthly partitions, composite keyset pagination, retries and resumable checkpoints.
- Separate incremental engines for late arrivals (`:created_at`) and record updates (`:updated_at`).
- Silver Delta MERGE by `unique_key`, followed by a Gold star schema and incremental processing through Delta Change Data Feed.
- Fabric orchestration, data-quality profiling and reconciliation checks.

## Results (December 2026)

| Metric | Result |
|---|---:|
| Bronze records at recorded checkpoint | 23,468,827 |
| Silver records | 23,457,299 |
| Gold fact records | 23,457,299 |
| Gold dimensions | 6 |
| Missing Silver/Gold keys (both directions) | 0 |
| Gold structural checks passed | 32/32 |
| Gold business checks passed | 29/29 applicable |
| Silver validation checks passed | 5/5 |

Silver covers 2020-01-01 through 2026-12-11. Gold and Silver were reconciled at Delta version 22. No violations were found by the applicable Gold checks; one rule had no applicable rows.

Bronze matches its stored actual-count manifest and has no duplicate or null keys. The expected-count manifest is incomplete for December, and Bronze has 11,528 more rows than the recorded Silver snapshot. Full source-to-Silver reconciliation is not established.

## Execution evidence

![Incremental orchestrator](screenshots/incremental_orchestrator_pipeline.png)

![Successful pipeline run](screenshots/incremental_orchestrator_success.png)

[Gold validation](screenshots/gold_layer_final_validation_summary.png) · [Business rules](screenshots/gold_layer_business_rules_validation.png) · [All screenshots](screenshots/)

## Repository

[Architecture](docs/architecture.md) · [Notebooks](notebooks/) · [Pipeline exports](pipelines/) · [Development logs](docs/)

The deliverable is the data platform, not a report. Power BI and semantic models are outside the final scope. The historical pipeline export predates the final Gold activity; see the pipeline notes.

**Source:** [NYC 311 Service Requests](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9) ([API](https://data.cityofnewyork.us/resource/erm2-nwe9.json)).
