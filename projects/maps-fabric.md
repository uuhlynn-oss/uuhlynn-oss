# MAPS — Data Migration Pipeline on Microsoft Fabric

**2026 · Microsoft Data School · Team Project · 🏆 Excellence Award**

## Overview

MAPS is an AI-powered data migration platform that provides both mapping and data standardization recommendations. The data pipeline supports multi-format ingestion, data profiling, and data quality checks.

My work focused on the data processing pipeline, rather than the AI recommendation or web application.

## My Contribution

- Designed and implemented the Microsoft Fabric data pipeline.
- Separated schema metadata from source data to support reusable processing across multiple file formats.
- Implemented data type inference, data profiling, and data quality checks.
- Optimized profiling and validation by reducing repeated data reads and consolidating result writes.

## Architecture

| Stage | Purpose |
| --- | --- |
| Bronze | Ingest raw data and extract schema metadata. |
| Metadata | Store schema, inferred types, profiling results, and data quality results. |
| Silver | Validate data and separate valid and quarantined records. |
| Gold | Apply approved mappings and validate data in the target model. |

## Technologies

Microsoft Fabric · PySpark · Delta Lake · OneLake · Medallion Architecture

## Scope

This overview covers my data pipeline design and implementation. AI recommendations and the web application were separate team responsibilities. The source repository is not linked while it remains private.
