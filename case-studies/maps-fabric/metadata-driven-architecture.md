# Designing a Metadata-Driven Data Pipeline on Microsoft Fabric

### Separating Source Records from Schema Definitions

`Microsoft Fabric` `PySpark` `Delta Lake` `Schema Management` `Data Architecture`

**Project** · [MAPS — Data Migration Pipeline](../../projects/maps-fabric.md)  
**Role** · Data Pipeline Design & Implementation

## 1. Engineering problem

Our earlier [Databricks migration PoC](../../projects/maps-databricks.md) processed five known channels. Several stages assumed specific source structures. Adding another source meant revisiting those assumptions even when we needed the same null counts, type checks and quality reports.

> How can we profile unfamiliar files before deciding how their fields map to business entities?

Consider three synthetic representations of a customer record.

| Format | Identifier | Name | Date of birth |
|---|---|---|---|
| CSV | customer_id = 00125 | customer_name = Alex | birth_date = 1998-05-12 |
| XLSX | client_no = 00043 | full_name = Jamie | date_of_birth = 2001/03/21 |
| JSON | memberId = 00078 | name = Taylor | dob = 1995-11-08 |

We can measure completeness and inspect value formats before deciding whether the three identifiers have the same business meaning.

## 2. Architecture evolution

### AS-IS — Source-dependent processing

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

This model illustrates the maintenance risk of duplicating logic across source-specific processing paths.

### TO-BE — Metadata-driven processing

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

I kept format-specific parsing at ingestion and separated the structural description of a file from its records. The shared pipeline can use this description to select columns and evaluate values. Business mappings still require explicit decisions.

| Area | Earlier approach | Revised approach |
|---|---|---|
| Schema | Source-specific assumptions | Explicit metadata |
| Profiling | Source-dependent setup | Shared processing stages |
| Types | Predefined interpretation | Separate inference stage |
| Maintenance | Changes across processing paths | Parser and metadata lifecycle management |

## 3. Core data model

**Bronze records.** Each uploaded file has its own Bronze table. File identifiers connect the preserved values to their structural context.

**Schema definitions.** Each immutable definition records the ordered business columns. For example, the CSV above could register as follows.

| Schema | Position | Name | Source type |
|---|---:|---|---|
| S001 | 1 | customer_id | STRING |
| S001 | 2 | customer_name | STRING |
| S001 | 3 | birth_date | STRING |

**File-schema mapping.** Each file has a current association. Two different files can share one definition.

| File | Schema | Interpretation |
|---|---|---|
| F001 | S001 | First occurrence |
| F002 | S001 | Same structure, different records |
| F003 | S002 | Changed structure |

Delta tables hold the authoritative metadata. A JSON snapshot is available for reference. The identifiers above are illustrative.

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

The fingerprint covers **position, column name and source data type** in original order. Generated system columns are excluded.

| Change | Reuse the definition? |
|---|---|
| Different filename, values or row count | Yes |
| Different nullability alone | Yes, under the current policy |
| Added or renamed business column | No |
| Reordered columns | No |
| Changed source type | No |

Keeping position in the definition makes positional interpretation predictable. It also creates distinct definitions for reordered files that a business user might consider equivalent. Structural identity alone cannot establish semantic equivalence.

## 5. Reprocessing and metadata consistency

I implemented schema registration and retry handling during the November 2026 project. A stable identifier gives repeated registration attempts the same logical identity. A matching Delta transaction identifier prevents a retry of a committed registration from adding the same rows again.

| Scenario | Behavior |
|---|---|
| Existing structure on a new file | Reference the registered definition |
| Reprocessed file | Update its current association |
| Changed structure | Retain the old definition and register the new one |
| Missing or ambiguous association | Halt dependent processing |
| Conflicting historical definitions | Surface the conflict for investigation |

These safeguards cover specific retry cases. Mixed writer versions can still create inconsistent registrations. Existing conflicts require investigation, and unrelated concurrent writes can require retries.

## 6. Source representation and type inference

I preserved original representations during ingestion and inferred types in a separate stage. This lets downstream checks compare the value with its proposed interpretation.

| Raw value | Interpretation risk |
|---|---|
| `000123` | Numeric conversion removes leading zeros from an identifier |
| `2026-02-30` | A plausible format hides an invalid date |
| `001-200` | A classification code can be misinterpreted |
| `12.50` | Conversion can change the original representation |

Sampling and rule coverage limit the reliability of inference. The pipeline retains the original value for inspection.

## 7. Engineering trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Separate metadata | Shared processing | Lookups and consistency checks |
| Immutable definitions | Stable references | Lifecycle management |
| File-level Bronze tables | Clear file boundaries | More storage objects |
| Preserve raw values | Inspectable conversions | Additional parsing and validation |

## 8. Outcome and next steps

I used this design to process supported CSV, XLSX, TXT and JSON inputs. Reuse across arbitrary new business domains remains unverified.

I would next test schema evolution policies for additive changes, renames and reordering, then measure registration behavior under concurrent uploads. The next case study examines the cost of applying common profiling logic across wide schemas.

---

[← MAPS Fabric Overview](../../projects/maps-fabric.md) · [Next — PySpark Profiling Optimization →](pyspark-profiling-optimization.md)
