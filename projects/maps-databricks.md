# MAPS — Data Migration Architecture on Azure Databricks

**2026 · Microsoft Data School · Team Project · Proof of Concept**

## Overview

An AI-assisted data migration PoC that integrates data from multiple customer service channels into a common target data model.

## My Contribution

- Designed and implemented data pipelines for ingestion, validation, and integration.
- Designed entity integration logic, including identifiers and relationships in the target data model.
- Implemented metadata-driven processing and automated data quality checks.

## Architecture

| Layer | Purpose |
| --- | --- |
| Bronze | Ingest and preserve source data. |
| Silver | Profile, validate, and clean data. |
| Gold | Integrate entities into the target model and validate the results. |

## Technologies

Azure Databricks · Azure Data Factory · PySpark · Delta Lake

## Scope

This case study describes my data engineering work. The original project source code is not shared here.
