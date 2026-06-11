# Guwahati Flood Risk Pipeline
Brahmaputra river level analysis — Assam, 2021–2025

## What it does
Batch pipeline that ingests, validates, cleans, transforms and stores daily river level and rainfall data for the Guwahati gauge station on the Brahmaputra.

## Pipeline
Raw CSV → Validation → Cleaning → PySpark transforms → Parquet → SQLite → Visualisation

## Stack
Python · PySpark · Pandas · SQLite · Parquet · Matplotlib

## Steps
1. Generate raw data with realistic seasonal patterns and intentional quality issues
2. Validate — null check, duplicate check, outlier detection, row count reconciliation
3. Clean — drop duplicates, remove outliers, forward fill + rolling mean imputation
4. Transform with PySpark — 7-day and 30-day rolling averages, flood risk scoring, monthly aggregations
5. Store — Parquet partitioned by year, SQLite with daily readings, monthly summary, flood episodes
6. Visualise — river level trends, annual warning/danger day comparison, monthly heatmap

## Flood risk thresholds (CWC, Guwahati gauge station)
| Level | River height |
|-------|-------------|
| NORMAL | below 8.00m |
| ELEVATED | 8.00m – 10.49m |
| WARNING | 10.50m – 12.36m |
| DANGER | 12.37m and above |

## Data
Simulated daily river level and rainfall data based on publicly reported Assam flood patterns and CWC published thresholds. 2022 and 2024 modelled as high flood-risk years consistent with reported Assam flooding.

## How to run
Open `guwahati_flood_pipeline.ipynb` in Google Colab and run all cells. PySpark installs automatically in the first cell.
