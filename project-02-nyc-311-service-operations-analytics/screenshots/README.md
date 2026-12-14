# Execution evidence

- [Lakehouse structure](lakehouse_final_structure.png)
- [Pipeline layout](incremental_orchestrator_pipeline.png) and [successful execution](incremental_orchestrator_success.png)
- [Bronze reconciliation](bronze_final_reconciliation.png) (actual-count manifest matches; expected-count checks require review)
- [Silver data quality](silver_data_quality_summary.png)
- [Late arrivals watermark](late_arrivals_watermark.png), [updated records watermark](updated_records_watermark.png) and [checkpoint/MERGE](updated_records_checkpoint_and_merge.png)
- [Gold incremental execution](gold_incremental_execution.png)
- [Gold fact and dimensions](gold_layer_fact_and_dimension_counts.png)
- [Silver/Gold key reconciliation](silver_gold_key_reconciliation.png)
- [Structural integrity](gold_layer_reconciliation_and_referential_integrity.png), [validation summary](gold_layer_final_validation_summary.png) and [business rules](gold_layer_business_rules_validation.png)

Screenshots are point-in-time evidence. The final Silver validation output is also available in the [validation notebook](../notebooks/07_final_validation.ipynb).
