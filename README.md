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

## AI-Assisted Step-by-Step Build

### 1. Create the workspace and folders

Ask the AI for a Databricks setup checklist for a lakehouse workspace. Use it to create `/Volumes` or DBFS alternatives, table names, and a clear bronze/silver/gold folder structure.

Review permissions and confirm that a personal cluster or serverless environment is enabled.

### 2. Prepare dated sample files

Ask the AI to generate three daily CSV batches with stable keys and intentional duplicate or invalid rows.

Do not use real customer data. Record the source schema in `sample_data/schema.md`.

### 3. Build Auto Loader bronze ingestion

Ask for a PySpark Auto Loader notebook that reads CSV from a cloud or sample input location, uses a checkpoint, and writes a bronze Delta table.

Review the schema inference, bad record behavior, and checkpoint path. Run the first batch only.

### 4. Inspect the bronze table

Ask the AI to suggest bronze validations for row count, source file, and load timestamp. Run the queries yourself and save the results.

### 5. Build silver cleaning

Ask for PySpark transformations that trim fields, cast types, standardize dates, remove invalid rows, and write a clean silver table.

Keep raw rejected records in a separate table or file for auditability.

### 6. Implement gold aggregation

Ask the AI to write daily store/product aggregates with documented metric definitions. Reconcile at least one aggregate back to silver.

### 7. Implement idempotent MERGE

Ask for a MERGE statement or PySpark operation keyed by date, store, and product. Prompt for matching and update conditions that prevent duplicates.

Review every key field and do not assume the AI selected a business key correctly.

### 8. Run the pipeline once

Load the first batch, process bronze to silver, and process silver to gold. Record table counts and key statistics.

### 9. Rerun the same batch twice

Ask the AI how to reprocess identical source files safely. Run the pipeline again with the same input and checkpoint behavior.

Create `rerun_evidence.md` with before and after counts and a duplicate query.

### 10. Add failure and quality checks

Ask the AI to add checks for null keys, invalid amounts, missing source files, and unmatched gold totals.

Fail the notebook or raise a clear exception when a critical check fails.

### 11. Final explanation

Ask the AI to create an architecture description and walkthrough, then verify every statement against the notebooks and results.
