# MAPS — Data Migration Pipeline on Microsoft Fabric

**2026 · Microsoft Data School · Team Project · 🏆 Excellence Award**

A metadata-driven data pipeline for an AI-powered migration platform that helps users standardize heterogeneous source data, review mapping recommendations, and transform records into an approved target model.

`Microsoft Fabric` `PySpark` `Delta Lake` `OneLake` `Azure SQL`

| Project | Details |
|---|---|
| Period | October – December 2026 |
| Team | 6 members · Microsoft Data School Final Project |
| My role | Data Pipeline Architecture & Implementation |
| Recognition | Team Excellence Award |
| Source availability | Private · Public engineering case studies |

[Architecture](#architecture) · [My contributions](#my-contributions) · [Engineering case studies](#engineering-case-studies) · [Results](#results)

## Overview

Our earlier [Azure Databricks migration PoC](maps-databricks.md) depended on predefined source structures. For MAPS Fabric, I separated source records from schema metadata so that different file layouts could share profiling and validation logic.

The platform combines this pipeline with AI-generated standardization and mapping recommendations. Users review the proposed mappings before the pipeline applies them.

## Architecture

```mermaid
flowchart TB
A["CSV · XLSX · TXT · JSON"] --> B[Web upload and review] --> C[(ADLS Gen2 landing)]
subgraph Fabric["Microsoft Fabric · Data processing"]
F1[Bronze ingestion] --> F2[Schema management and type inference] --> F3[Data profiling] --> F4{Quality validation}
F4 -->|Valid| F5[(Silver)]
F4 -->|Exceptions| Q[(Isolation)]
F5 --> F6[Mapping execution] --> F7[(Gold)] --> F8[Target export]
F2 -.-> M[(Metadata Lakehouse)]
F3 -.-> M
F4 -.-> M
end
C --> F1
M -.-> D[AI recommendations]
D -.-> E{Human approval}
B -.-> E
E -.->|Approved mapping| F6
F8 --> T[(Azure SQL)]
classDef style0 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
class F1,F2,F3,F6,F8 style0
classDef style1 fill:#DCFCE7,stroke:#16A34A,color:#14532D
class C,F5,F7,M,T style1
classDef style2 fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
class D style2
classDef style3 fill:#FEF3C7,stroke:#D97706,color:#78350F
class E,F4 style3
classDef style4 fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
class Q style4
classDef style5 fill:#F1F5F9,stroke:#64748B,color:#1E293B
class A,B style5
```

Dashed connections represent logical dependencies and application-level integration. Physical interfaces are simplified for clarity.

| Layer | Responsibility |
|---|---|
| Bronze | Ingest files and preserve source records |
| Metadata | Manage schema definitions, inferred types, profiles and quality results |
| Silver | Store validated records eligible for transformation |
| Gold | Load transformed records aligned with the approved target model |

## My contributions

- **Architecture and ingestion.** I designed the processing flow from Bronze to export, implemented four file ingestion paths and separated raw records from reusable schema definitions.
- **Profiling and quality.** I implemented value-based type inference, column profiles, validation checks and record isolation. I reduced repeated Spark scans and compared outputs across implementations.
- **Mapping and integration.** I coordinated interfaces with the web team, implemented approval-aware mapping and separated Gold loading from mapping execution. Multiple sources could contribute to a common target.
- **Testing.** I developed component and regression tests and compared aggregation strategies, batch sizes and caching behavior.

Other team members developed the web application and AI recommendations. The [team application repository](https://github.com/c-m1ne/Microsoft-DataSchool-3rd-Project) documents those components. We maintained the Fabric pipeline separately.

> **Implementation scope** · These documents cover project development and selected engineering experiments. The later repository reconstruction differs from the presentation deployment. Deployment of the experimental DQ storage changes and some mapping refinements remains unconfirmed.

## Engineering case studies

### 01 · Metadata-driven pipeline architecture

How can we process a new file layout without duplicating profiling logic? I separated file identity from structural identity and defined how the pipeline registers, reuses and validates schema associations.

[Read the architecture case study →](../case-studies/maps-fabric/metadata-driven-architecture.md)

### 02 · PySpark profiling optimization

How can we reduce repeated reads while preserving exact results? I batched statistical expressions and evaluated distinct-value calculations separately.

[Read the performance case study →](../case-studies/maps-fabric/pyspark-profiling-optimization.md)

## Results

| Metric · 100,000 rows × 120 columns | Before | After | Reduction |
|---|---:|---:|---:|
| Execution time · Run 1 | 90.4 s | 41.9 s | 53.7% |
| Execution time · Run 2 | 100.6 s | 47.9 s | 52.4% |
| Spark jobs | 390 | 50 | 87.2% |
| Bronze scans | 134 | 20 | 85.1% |
| Shuffle write | 133.7 MB | 101.7 MB | 23.9% |

The revised implementation matched the baseline in the recorded narrow, wide and boundary-value comparisons.

> Local Spark measurements used synthetic data and excluded Delta result persistence. Equivalent performance changes on Fabric remain unverified.

## Limitations and next steps

I would test schema compatibility across additional domains, benchmark the complete Fabric workflow, and evaluate parallel loads for independent files. Some local tests remained dependency-sensitive or failed. End-to-end automated deployment across workspaces was incomplete.

---

[← GitHub Profile](https://github.com/uuhlynn-oss) · [LinkedIn](https://www.linkedin.com/in/bolyun-kim/) · [Technical Blog](https://velog.io/@uuhlynn/posts)
