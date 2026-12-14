# Wavely Podcasts — Data Engineering Capstone

## Project Overview

An end-to-end data engineering pipeline for processing and analyzing podcast listening events using PySpark and Medallion Architecture.

Developed as part of the Creative Hub Data Engineering — Module 1 Capstone A.

**Author:** Leon Cana

## Business Objectives

- Identify which podcast shows receive the most listening hours.
- Determine which podcast categories have the highest average completion rates.
- Analyze daily listening activity across different device types.

## Technology Stack

- Python
- PySpark
- Apache Spark
- Apache Parquet
- Jupyter Notebook
- Git and GitHub

## Source Data

The dataset covers podcast listening activity from September 1–7, 2026.

| Dataset | Records |
|---|---:|
| Shows | 12 |
| Episodes | 244 |
| Listening events | 10,715 |

The source data consists of two reference CSV files and seven daily listening CSV files.

## Data Architecture

The pipeline follows the Medallion Architecture:

**Raw CSV → Bronze → Silver → Gold**

Invalid listening events are redirected from Silver processing to a separate Quarantine layer.

### Bronze Layer

- Ingests all raw listening records using an explicit string schema.
- Adds source filename and ingestion timestamp metadata.
- Preserves duplicate and invalid source records.
- Stores raw data in Parquet format.

### Silver Layer

- Removes exact duplicate records.
- Detects conflicting primary keys.
- Converts raw values into appropriate data types.
- Standardizes device values.
- Validates reference data and relationships.
- Enriches listening events with episode and show information.
- Separates valid and invalid records.
- Stores validated data in Parquet, partitioned by listening date.

### Quarantine

Invalid records are preserved with their original values, source metadata and rejection reasons for debugging and traceability.

| Rejection reason | Records |
|---|---:|
| Negative listening duration | 42 |
| Nonexistent episode | 31 |
| Listening before publication | 27 |
| Total | 100 |

### Gold Layer

Three analytical tables are generated from validated Silver data.

| Table | Granularity | Rows |
|---|---|---:|
| show_performance | Per show | 12 |
| category_completion | Per category | 12 |
| daily_device | Per date and device | 28 |

All Gold tables are stored in Parquet format.

## Data Quality Results

| Metric | Records |
|---|---:|
| Bronze records | 10,715 |
| Duplicate copies removed | 103 |
| Quarantined records | 100 |
| Valid Silver records | 10,512 |

Record reconciliation:

**10,715 = 103 + 100 + 10,512**

The pipeline implements seven automated data quality checks:

1. Listening ID uniqueness.
2. Valid listening values.
3. Quarantine rejection reasons.
4. Duplicate metadata consistency.
5. Bronze–Silver record reconciliation.
6. Gold listening count reconciliation.
7. Gold listening seconds reconciliation.

All seven checks passed. A failed check raises an exception and stops pipeline execution.

## Business Findings

### Show Performance

Startup Stories received the most listening hours, followed by Vienna Calling and Data Bytes.

| Show | Listening hours |
|---|---:|
| Startup Stories | 569.91 |
| Vienna Calling | 535.62 |
| Data Bytes | 504.65 |

### Category Completion

Sports achieved the highest average event completion rate at 52.02%, while Culture had the lowest at 49.51%.

Completion is calculated as the average proportion of episode duration listened to per event.

### Device Activity

Mobile devices accounted for approximately 60.22% of all validated listening events and were the dominant device type throughout the seven-day period.

Overall listening activity:

- 10,512 validated listening events.
- 15,478,176 listening seconds.
- 4,299.49 listening hours.

## Pipeline Execution

The pipeline is orchestrated through the run_pipeline() function, which executes Bronze ingestion, Silver processing, Gold aggregation and automated data quality checks in sequence.

All output datasets use overwrite mode to support repeatable full-refresh processing.

## Idempotency

The pipeline was executed repeatedly over the same source data.

The original idempotency test confirmed consistent total listening counts.

An enhanced test compared the logical contents of all six output datasets:

- Bronze listens
- Silver listens
- Quarantine listens
- Show performance
- Category completion
- Daily device

All six comparisons passed.

Run-specific ingestion timestamps were excluded and floating-point values were normalized for comparison.

## How to Run

1. Clone this repository.
2. Configure a Python environment with PySpark and a compatible Java installation.
3. Open capstone_A_podcasts.ipynb from the repository root.
4. Select the configured Python environment.
5. Run the notebook cells in order.

The notebook downloads the required source datasets automatically and generates the Bronze, Silver, Quarantine and Gold outputs locally.

## Assumptions and Limitations

- Listening events before episode publication are considered invalid.
- Only the four recognized device categories are accepted.
- Category completion is an event-level average, not a user-level completion rate.
- The pipeline uses full-refresh processing rather than incremental ingestion.
- The enhanced idempotency test verifies logical data consistency rather than physical file identity.
- Parquet outputs are not published transactionally across all layers.

## Project Status

Implementation, data validation, business aggregations and idempotency testing completed successfully.