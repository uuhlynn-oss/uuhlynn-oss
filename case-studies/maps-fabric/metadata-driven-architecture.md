# Designing a Metadata-Driven Data Pipeline on Microsoft Fabric

### Separating Raw Data from Schema Definitions

`Microsoft Fabric` `PySpark` `Delta Lake` `Schema Management` `Data Architecture`

**Project** · [MAPS — Data Migration Pipeline](../../projects/maps-fabric.md)  
**Role** · Data Pipeline Design & Implementation

## 1. Engineering problem

Our previous [Databricks migration PoC](../../projects/maps-databricks.md) processed data from five known channels. Several pipeline stages depended on predefined source schemas.

When we added a new source, we had to review those assumptions even when we needed the same null counts, type checks, and quality reports.

> How can we profile a new file before deciding how its columns map to business entities?

Consider three synthetic examples of files that contain customer information.

| Format | Identifier | Name | Date of birth |
|---|---|---|---|
| CSV | customer_id = 00125 | customer_name = Alex | birth_date = 1998-05-12 |
| XLSX | client_no = 00043 | full_name = Jamie | date_of_birth = 2001/03/21 |
| JSON | memberId = 00078 | name = Taylor | dob = 1995-11-08 |

We can check for missing values and inspect data formats before deciding whether these identifiers have the same business meaning.

## 2. Architecture evolution

### Before — Source-Specific Processing

```mermaid
flowchart LR
A[Source A] --> X[Processing A] --> T[(Target)]
B[Source B] --> Y[Processing B] --> T
C[Source C] --> Z[Processing C] --> T
classDef style0 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
class X,Y,Z style0
classDef style1 fill:#DCFCE7,stroke:#16A34A,color:#14532D
class T style1
classDef style5 fill:#F1F5F9,stroke:#64748B,color:#1E293B
class A,B,C style5
```

Each source required its own setup. Duplicating similar logic across multiple paths would make changes harder to maintain.

### After — Metadata-Driven Processing

```mermaid
flowchart TB
A[CSV] --> P[Format-specific ingestion]
B[XLSX] --> P
C[TXT] --> P
D[JSON] --> P
P --> R[(Bronze records)]
R --> S[Schema extraction] --> M[(Schema definitions)]
M --> F[(File-schema mapping)]
R --> I[Type inference]
F -.-> I
I --> V[Shared profiling and validation] --> T[(Validated records)]
classDef style0 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
class P,S,I style0
classDef style1 fill:#DCFCE7,stroke:#16A34A,color:#14532D
class R,M,F,T style1
classDef style3 fill:#FEF3C7,stroke:#D97706,color:#78350F
class V style3
classDef style5 fill:#F1F5F9,stroke:#64748B,color:#1E293B
class A,B,C,D style5
```

I kept file parsing specific to each format and moved schema information into separate metadata tables.

The shared pipeline uses this metadata to select columns and evaluate values. Users still need to define business mappings.

| Area | Earlier approach | Revised approach |
|---|---|---|
| Schema | Source-specific assumptions | Explicit metadata |
| Profiling | Source-dependent setup | Shared processing stages |
| Types | Predefined interpretation | Separate inference stage |
| Maintenance | Changes across processing paths | Parser and metadata lifecycle management |

## 3. Core data model

**Bronze records.** Each uploaded file has its own Bronze table. A file ID connects the raw records to their schema.

**Schema definitions.** Each definition stores the original column order, column names, and source data types. Once registered, the definition does not change. The CSV example could have this definition.

| Schema | Position | Name | Source type |
|---|---:|---|---|
| S001 | 1 | customer_id | STRING |
| S001 | 2 | customer_name | STRING |
| S001 | 3 | birth_date | STRING |

**File-to-schema mapping.** Each file points to its current schema definition. Multiple files can share the same definition.

| File | Schema | Interpretation |
|---|---|---|
| F001 | S001 | First occurrence |
| F002 | S001 | Same structure, different records |
| F003 | S002 | Changed structure |

Delta tables store the authoritative metadata. A JSON snapshot is available for reference. The IDs in these examples are illustrative.

## 4. Schema registration and reuse

```mermaid
flowchart TB
A[Read Bronze schema] --> B[Extract ordered business columns]
B --> C[Compute structural fingerprint]
C --> D{Existing definition?}
D -->|Yes| E[Reuse schema ID]
D -->|No| F[Register immutable definition]
E --> G[(Update file mapping)]
F --> G
G --> H{Exactly one association?}
H -->|Yes| I[Continue processing]
H -->|No| J[Stop and investigate]
classDef style0 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
class A,B,C,E,F,I style0
classDef style1 fill:#DCFCE7,stroke:#16A34A,color:#14532D
class G style1
classDef style3 fill:#FEF3C7,stroke:#D97706,color:#78350F
class D,H style3
classDef style4 fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
class J style4
```

The pipeline creates a schema fingerprint from **column position, column name, and source data type**, in the original order. It excludes generated system columns.

| Change | Reuse the definition? |
|---|---|
| Different filename, values or row count | Yes |
| Different nullability alone | Yes, under the current policy |
| Added or renamed business column | No |
| Reordered columns | No |
| Changed source type | No |

Including column order helps the pipeline interpret each field consistently. The trade-off is that reordering columns creates a new schema definition.

Two files can have the same schema but contain data with different business meanings.

## 5. Reprocessing and metadata consistency

I implemented schema registration and retry handling during the November 2026 project.

The pipeline generates a stable ID for the same schema. It also uses a Delta transaction ID to prevent a retry from inserting the same registration rows twice after a successful commit.

| Scenario | Behavior |
|---|---|
| Existing structure on a new file | Reference the registered definition |
| Reprocessed file | Update its current association |
| Changed structure | Retain the old definition and register the new one |
| Missing or ambiguous association | Halt dependent processing |
| Conflicting historical definitions | Surface the conflict for investigation |

These safeguards cover specific retry scenarios. Concurrent writes can still require retries, and different writer versions can create conflicting registrations. Existing conflicts require investigation.

### What changes when a file is processed again?

A **schema definition** describes a file's columns. It uses the original column order, column names, and source data types to identify the schema. A **file-to-schema mapping** records which definition a file currently uses. Multiple files can share one definition.

The IDs below are synthetic. The table illustrates the implemented behavior.

| Scenario | Schema definition | File-to-schema mapping |
|---|---|---|
| `F001` arrives with a new schema | Register `S001`. | Link `F001` to `S001`. |
| `F002` arrives with the same schema and different records | Reuse `S001`. | Link `F002` to `S001`. |
| Registration is retried after the `S001` write commits | Reuse `S001`. If the same registration write is issued again, it uses the same Delta transaction identity. | Resolve the file's mapping in a separate step. |
| `F001` is reprocessed with reordered columns | Register `S002` if that structure is new. Keep `S001`. | Update `F001` to point to `S002`. `F002` still points to `S001`. |
| A required mapping is missing or ambiguous | Check the existing metadata for conflicts. | Stop dependent processing until the mapping can be resolved. |

#### Retry scope

The registration code derives a stable schema ID from the schema fingerprint. The Delta write uses a fingerprint-based `txnAppId` and a fixed `txnVersion`. This makes retries of the same committed schema-definition write idempotent.

File-to-schema mapping is a separate write. If a run stops after registration commits, a retry can find the existing schema definition and continue to the mapping step. A missing or ambiguous mapping stops dependent processing. The two writes do not form a single transaction. The recorded checks do not establish correctness for every concurrent upload or mixed-version writer scenario.

```text
Read the file's ordered column metadata
                  |
         Build a schema fingerprint
                  |
      +-----------+-----------+
      |                       |
 Definition exists      New structure
      |                       |
 Reuse its ID           Register with stable ID
      |                 and Delta transaction identity
      +-----------+-----------+
                  |
     Update the file-to-schema mapping
                  |
     Continue only if the mapping resolves
```

## 6. Preserving raw values and inferring types

I preserved the original values during ingestion and inferred data types in a separate step. Later checks can compare each raw value with its proposed interpretation.

| Raw value | Interpretation risk |
|---|---|
| `000123` | Numeric conversion removes leading zeros from an identifier |
| `2026-02-30` | A plausible format hides an invalid date |
| `001-200` | A classification code can be misinterpreted |
| `12.50` | Conversion can change the original representation |

Type inference depends on sampling and validation rules. The pipeline keeps the original value for later review.

## 7. Engineering trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Separate metadata | Shared processing | Lookups and consistency checks |
| Immutable definitions | Stable references | Lifecycle management |
| File-level Bronze tables | Clear file boundaries | More storage objects |
| Preserve raw values | Inspectable conversions | Additional parsing and validation |

## 8. Results and next steps

The pipeline processed CSV, XLSX, TXT, and JSON files using shared profiling and validation logic. I have not verified reuse across other business domains.

I would next test how the pipeline handles added, renamed, and reordered columns and measure how registration behaves during concurrent uploads. The next case study examines the cost of profiling files with many columns.

---

[← MAPS Fabric Overview](../../projects/maps-fabric.md) · [Next — PySpark Profiling Optimization →](pyspark-profiling-optimization.md)
