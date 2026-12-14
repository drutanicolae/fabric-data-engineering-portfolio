# Notebooks

| Notebook | Purpose |
|---|---|
| [01_initial_backfill](01_initial_backfill.ipynb) | Historical Bronze ingestion |
| [02_late_arrivals](02_late_arrivals.ipynb) | Incremental discovery of newly created records |
| [03_updated_records_silver](03_updated_records_silver.ipynb) | Optimized update detection and Silver MERGE |
| [03_updated_records_silver_legacy](03_updated_records_silver_legacy.ipynb) | Earlier implementation, retained for comparison |
| [04_gold_model](04_gold_model.ipynb) | Initial Gold star schema and version setup |
| [05_silver_data_quality](05_silver_data_quality.ipynb) | Silver quality profiling |
| [06_gold_incremental](06_gold_incremental.ipynb) | CDF-based Gold updates |
| [07_final_validation](07_final_validation.ipynb) | Reconciliation, integrity and business checks |
| [08_one_time_bronze_repair](08_one_time_bronze_repair.ipynb) | One-time recovery, not a recurring job |

The recurring processing path uses 02, optimized 03 and 06. Backfill, initial Gold setup and repair are not routine refresh steps. Review bootstrap requirements and environment-specific Fabric paths before running; use a single writer. The validation notebook contains recorded outputs, including unresolved Bronze reconciliation findings.
