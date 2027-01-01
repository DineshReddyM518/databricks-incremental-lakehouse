# Incremental Databricks Lakehouse

## Overview

Build an incremental retail lakehouse in Databricks using Auto Loader. Data will move through bronze, silver, and gold layers with idempotent MERGE logic.

## Objectives

- Ingest daily CSV files with Auto Loader.
- Store raw input in a bronze Delta table.
- Clean and validate bronze data into silver.
- Aggregate silver data into a gold sales table.
- Implement MERGE so rerunning a batch does not create duplicates.
- Demonstrate incremental loading with checkpoints.
- Add data quality checks and simple audit metrics.

## Deliverables

- Auto Loader bronze notebook or script
- Silver transformation notebook or script
- Gold aggregation and MERGE logic
- Schema and table definitions
- Sample CSV batches
- Data quality checks
- Duplicate-proof rerun evidence
- Architecture and execution screenshots

## Recommended Tables

- `retail_bronze.sales_raw`
- `retail_silver.sales_clean`
- `retail_gold.sales_daily`
- Optional `retail_gold.store_daily`

## Suggested Workflow

1. Upload multiple dated CSV files to a sample input location.
2. Configure Auto Loader with a checkpoint location and schema location.
3. Load raw records into a bronze Delta table.
4. Deduplicate, cast fields, and apply data quality rules in silver.
5. Aggregate sales into a gold table.
6. Use MERGE with a stable business key.
7. Reprocess the same files twice.
8. Compare row counts and duplicate counts after both runs.

## Acceptance Criteria

- Bronze preserves raw source data.
- Silver has a stable, typed schema.
- Gold contains documented daily metrics.
- The same source batch can be rerun safely.
- Duplicate checks prove the final row count remains unchanged.
- Checkpoint behavior is documented.
