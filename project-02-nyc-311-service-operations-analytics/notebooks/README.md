# Notebooks

The three Fabric notebook exports below represent the current implementation used by the incremental pipeline.

| Notebook | Responsibility |
|---|---|
| 01_NYC_311_Initial_Backfill.ipynb | One-time historical extraction and Bronze initialization. |
| 02_NYC_311_Late_Arrivals.ipynb | Detects newly created source records using Socrata :created_at and a dedicated watermark. |
| 03_NYC_311_Updated_Records_Silver.ipynb | Detects changes using :updated_at, matches records to Bronze, and applies current-state changes to Silver with Delta MERGE. |

The recurring pipeline runs notebooks 02 and 03 in sequence. Notebook 01 is a one-time backfill and is not part of the daily pipeline.

The notebooks expect the configured Fabric workspace and Lakehouse, including their Bronze and metadata paths. Keep credentials and environment-specific secrets out of exported notebooks.
