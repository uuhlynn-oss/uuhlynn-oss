# MAPS — Data Migration Pipeline on Microsoft Fabric

**2026 · Microsoft Data School · Team Project · 🏆 Excellence Award**

MAPS helps users migrate data from different sources into a common data model. The platform uses AI to suggest field mappings. Users review and approve the mappings before the pipeline transforms the data.

`Microsoft Fabric` `PySpark` `Delta Lake` `OneLake` `Azure SQL`

| Project | Details |
|---|---|
| Period | October – December 2026 |
| Team | 6 members · Microsoft Data School Final Project |
| My role | Data Pipeline Architecture & Implementation |
| Recognition | Team Excellence Award |
| Source availability | Selected code, tests, and Fabric Git demo are public. The original team repository is private. |

[Architecture](#architecture) · [My contributions](#my-contributions) · [Engineering case studies](#engineering-case-studies) · [Results](#results)

## Overview

Our earlier [Azure Databricks migration PoC](maps-databricks.md) required predefined source schemas.

For MAPS Fabric, I separated raw records from schema metadata. This allowed files with different layouts to share the same profiling and validation logic. The platform also suggests ways to standardize the data.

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

The pipeline stores raw data in the Bronze layer and manages schema metadata separately. It then profiles the data, checks its quality, and applies approved mappings.

Dashed lines show dependencies between components and integrations with the application. The diagram simplifies the physical interfaces.

| Layer | Responsibility |
|---|---|
| Bronze | Ingest files and preserve source records |
| Metadata | Manage schema definitions, inferred types, profiles and quality results |
| Silver | Store validated records eligible for transformation |
| Gold | Load transformed records aligned with the approved target model |

## My contributions

- **Pipeline architecture and ingestion.** I designed the processing flow from Bronze to export. I implemented ingestion for CSV, XLSX, TXT, and JSON files and separated raw records from reusable schema definitions.
- **Data profiling and quality.** I implemented type inference, column profiling, and data quality checks. I also quarantined invalid records and reduced repeated Spark scans.
- **Mapping and integration.** I worked with the web team to define how the application and pipeline exchange data. I implemented the logic to apply approved mappings and kept Gold loading separate. The pipeline could load data from multiple sources into a common target.
- **Testing and performance.** I developed component and regression tests. I compared aggregation strategies, batch sizes, and caching approaches to identify performance bottlenecks.

Other team members developed the web application and AI recommendations. The [team application repository](https://github.com/c-m1ne/Microsoft-DataSchool-3rd-Project) documents those components. We maintained the Fabric pipeline separately.

> **Implementation scope** · This case study covers the project implementation and selected engineering experiments. The team updated the repository after the final presentation. I could not confirm whether the presentation environment included some experimental changes to data quality storage and mapping logic.

<a name="selected-implementation"></a>

## Public Implementation and Validation

The full MAPS Fabric team project remains in a private development repository. The public repository packages selected components so reviewers can inspect the code and run the schema registration tests locally.

**Schema registration.** All nine unit tests passed on Python 3.11.9. The tests use simulated Delta writes.

**Fabric demo.** `PL_MAPS_DEMO` is a separate demo based on the original pipeline. Its Python syntax and JSON definitions were checked locally. Importing and running this demo in a fresh Fabric workspace is still pending validation.

[View the public MAPS Fabric repository →](https://github.com/uuhlynn-oss/maps-fabric-pipeline) · [View Fabric demo setup and verification status →](https://github.com/uuhlynn-oss/maps-fabric-pipeline#fabric-git-demo)

## Engineering case studies

### 01 · Metadata-driven pipeline architecture

**How can we process files with different schemas without rewriting the profiling logic?**

I separated file identity from schema identity and defined how the pipeline registers, reuses, and validates schemas.

[Read the architecture case study →](../case-studies/maps-fabric/metadata-driven-architecture.md)

### 02 · PySpark profiling optimization

**How can we reduce repeated data scans while keeping the results accurate?**

I grouped statistical calculations into batches and computed exact distinct counts separately.

[Read the performance case study →](../case-studies/maps-fabric/pyspark-profiling-optimization.md)

## Results

| Metric · 100,000 rows × 120 columns | Baseline | Optimized | Reduction |
|---|---:|---:|---:|
| Execution time · Run 1 | 90.4 s | 41.9 s | 53.7% |
| Execution time · Run 2 | 100.6 s | 47.9 s | 52.4% |
| Spark jobs | 390 | 50 | 87.2% |
| Bronze scans | 134 | 20 | 85.1% |
| Shuffle write | 133.7 MB | 101.7 MB | 23.9% |

The baseline and optimized versions produced matching results in the recorded tests on narrow datasets, wide datasets, and boundary values.

> These benchmarks used synthetic data on local Spark and excluded Delta writes. Performance improvements on Microsoft Fabric have not been independently verified.

## Limitations and next steps

- Test schema compatibility across more business domains.
- Benchmark the full pipeline on Microsoft Fabric, including Delta writes.
- Evaluate parallel loading for independent files.
- Resolve remaining local test failures and environment dependencies.
- Complete automated deployment across workspaces.

---

[← GitHub Profile](https://github.com/uuhlynn-oss) · [LinkedIn](https://www.linkedin.com/in/bolyun-kim/) · [Technical Blog](https://velog.io/@uuhlynn/posts)
