# wavely-capstone-podcasts
End-to-end podcast analytics pipeline using PySpark and Medallion Architecture.

# Wavely Podcasts — Data Engineering Capstone

## Project Overview

An end-to-end data engineering project developed as part of Creative Hub's Data Engineering Module 1.

The project aims to build a reliable podcast analytics pipeline using PySpark and Medallion Architecture, transforming raw listening events into validated, business-ready datasets.

## Business Objectives

- Identify podcast shows with the highest total listening hours.
- Analyse podcast completion rates by category.
- Track daily podcast listening activity by device.

## Dataset

The project uses the Wavely podcast dataset provided in the course repository:

- `shows.csv`
- `episodes.csv`
- Seven daily listening event CSV files (September 1–7, 2026).

[Original course repository](https://github.com/alinafazliu/data-engineering-modul-1)

## Pipeline Architecture

| Layer | Purpose |
|---|---|
| Bronze | Raw data ingestion and source metadata |
| Silver | Cleaning, type conversion, deduplication and validation |
| Quarantine | Invalid records and rejection reasons |
| Gold | Business-level aggregations and analytical datasets |

## Technologies

- Python
- PySpark
- Apache Spark
- Apache Parquet
- Jupyter Notebook
- Git and GitHub

## Data Quality

The pipeline will implement data quality checks, referential integrity validation, record reconciliation and idempotency verification.

## Project Status

- [ ] Data exploration
- [ ] Bronze ingestion
- [ ] Silver transformations
- [ ] Quarantine
- [ ] Gold business tables
- [ ] Data quality checks
- [ ] Pipeline orchestration
- [ ] Idempotency verification
- [ ] Business results and documentation

**Status:** In development.

## Course

Creative Hub — Data Engineering Module 1

Capstone A: Wavely Podcasts
