# Snowflake Feature Engineering & Feature Store

## Overview
This project implements an end-to-end feature engineering pipeline in Snowflake:
- Raw data extraction from SNOWFLAKE_SAMPLE_DATA
- Data cleaning
- Feature engineering and aggregation
- Feature Store-style table
- Train/test split for ML usage

## How to Run
1. Open Snowflake Snowsight.
2. Select an active warehouse (e.g., COMPUTE_WH) and role (ACCOUNTADMIN).
3. Open a SQL worksheet.
4. Copy and run `sql/Feature_Engineering.sql`.

## Folder Structure
- `sql/` – contains the full pipeline script.
- `docs/` – report, presentation, and video link.
- `screenshots/` – Snowflake UI and table previews.
- `data/` – Different Table Data.

## Feature Store Design
- Database: `FEATURE_ENG_DB`
- Raw schema: `RAW_DATA`
- Feature Store schema: `FEATURE_STORE`
- Feature table: `CUSTOMER_FEATURES`
- ML views: `CUSTOMER_FEATURES_TRAIN`, `CUSTOMER_FEATURES_TEST`

## ML Usage
Any ML tool (Python/Notebook) can query:
- `SELECT * FROM CUSTOMER_FEATURES_TRAIN`
- `SELECT * FROM CUSTOMER_FEATURES_TEST`
to load training and testing datasets.
