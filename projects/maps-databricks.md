# MAPS — Data Migration PoC on Azure Databricks

### AI-Assisted Mapping & Metadata-Driven Data Integration

**September 2026 · Microsoft Data School · 4-person team · Proof of Concept**

Five insurance customer service channels stored similar business information under different field names, formats and codes. Our team built a migration workflow to profile those sources, check data quality and integrate records into a common target model.

`Azure Databricks` `Azure Data Factory` `PySpark` `Delta Lake` `ADLS Gen2` `Unity Catalog`

[Architecture](#architecture) · [My contributions](#my-contributions) · [Engineering decisions](#engineering-decisions) · [Validation](#results-and-validation) · [Evolution to Fabric](#evolution-to-microsoft-fabric)

> **Documentation-only case study** · I contributed to data pipeline design and implementation. All example records are synthetic. This document excludes original source code, internal configuration and project datasets.

## Architecture

```mermaid
flowchart TB
A[Inbound calls] --> S[(ADLS Gen2 landing)]
B[Outbound calls] --> S
C[Salesforce] --> S
D[Website complaints] --> S
E[Chatbot] --> S
S --> F[Azure Data Factory · ForEach and Copy]
subgraph DB["Azure Databricks · Processing workflow"]
BZ[(Bronze)] --> P[Profiling] --> Q{Quality and cleansing}
Q -->|Eligible| SL[(Silver)]
Q -->|Exceptions| DQ[(DQ exceptions)]
SL --> ME[Mapping execution]
ME -->|Candidates| GV{Gold validation}
ME -.-> ER[(Mapping issues)]
GV -->|Valid| GL[(Gold)]
GV -->|Invalid| GQ[(Gold quarantine)]
end
F --> BZ
GL -.-> AI[AI-assisted mapping] -.-> HR{Human review} -.-> T[(Target integration)]
classDef style0 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
class F,P,ME style0
classDef style1 fill:#DCFCE7,stroke:#16A34A,color:#14532D
class S,BZ,SL,GL,T style1
classDef style2 fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
class AI style2
classDef style3 fill:#FEF3C7,stroke:#D97706,color:#78350F
class Q,GV,HR style3
classDef style4 fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
class DQ,ER,GQ style4
classDef style5 fill:#F1F5F9,stroke:#64748B,color:#1E293B
class A,B,C,D,E style5
```

Azure Data Factory moved source files into Bronze. Databricks Workflows coordinated profiling, quality checks, mapping and Gold validation. Delta Lake stored the records, and Unity Catalog organized the data assets. Workflow run identifiers connected mapping and Gold results to their executions.

The dashed links illustrate issue reporting and the broader team's recommendation workflow. The PoC did not enforce approval across every mapping execution.

| Layer | Responsibility |
|---|---|
| Bronze | Preserve ingested records |
| Silver | Retain eligible cleansed source records |
| Gold | Integrate standardized customer, contract, product and service entities |
| Metadata | Store rules, mapping definitions and execution context |
| Quarantine | Retain records that require investigation |

## My contributions

- **Ingestion.** I helped configure ADLS Gen2 storage and data layers. I configured channel-based ingestion using Azure Data Factory Copy Activity and ForEach, and contributed to Databricks notebook integration.
- **Profiling and quality.** I implemented column profiling and rule-based validation, contributed to versioned rules and record-level issue reporting, and investigated duplicate results across runs.
- **Mapping and integration.** I refactored metadata-driven mapping execution and contributed to customer integration, identifier generation, Gold validation and rerun handling.
- **Verification.** I compared transformed outputs with existing reference results and investigated downstream processing errors.

The team lead defined business requirements, the target model and policies. Other team members developed AI recommendations and the review application. My focus was translating the requirements into processing components.

## Engineering decisions

### 1. Separate mapping definitions from execution

The three examples below represent the same business concepts differently.

| Channel | Name field | Date field | Example value |
|---|---|---|---|
| Inbound | customer_name | birth_date | 19980512 |
| Salesforce | full_name | date_of_birth | 1995-11-08 |
| Website | name | dob | 2001/03/21 |

Mapping metadata specifies the source field, target field and transformation. The three name fields can map directly to a common customer name. The dates require format-specific parsing.

A shared execution path reduced duplication for known sources. Each new source still needed metadata preparation and explicit assumptions about its schema.

### 2. Limit automatic cleansing to predictable changes

A missing required identifier and an unknown business code call for different responses. Correcting an ambiguous code automatically could change its business meaning.

| Policy outcome | Intended behavior |
|---|---|
| BLOCK | Prevent affected records from proceeding under the applicable rule |
| WARN | Record a concern according to policy |
| REVIEW | Preserve an ambiguous value for assessment |
| ALLOW | Permit processing |

These labels summarize the policy. Severity names differed across artifacts, and final threshold alignment remains unverified.

Automatic corrections required an explicit deterministic rule, preserved business meaning and a second validation pass. For example, a known date format can be normalized. An invalid calendar date cannot establish the intended date. Unknown codes remain visible for investigation.

```mermaid
flowchart TB
A[(Source)] --> B{Quality rules}
B -->|Eligible| F[(Silver)]
B -->|Violation| C{Safe correction?}
C -->|Yes| D[Cleansing] --> E{Revalidation}
E -->|Valid| F
E -->|Invalid| G[(Issues or quarantine)]
C -->|No| G
F --> H[Mapping execution]
H -.-> I[(Mapping issues)]
H --> J[(Target candidates)] --> K{Target validation}
K -->|Valid| L[(Gold)]
K -->|Invalid| M[(Gold quarantine)]
classDef style0 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
class D,H style0
classDef style1 fill:#DCFCE7,stroke:#16A34A,color:#14532D
class A,F,J,L style1
classDef style3 fill:#FEF3C7,stroke:#D97706,color:#78350F
class B,C,E,K style3
classDef style4 fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
class G,I,M style4
```

This simplified view shows the exception paths. Actual routing depends on policy and thresholds.

### 3. Retain rule and execution history

A change in the number of rejected records can come from a new rule, a different input or both. I worked on processing that associates rule versions and execution identifiers with rule-level results and record-level issues.

Retaining prior executions supports investigation. It also requires consumers to select the intended run. A repeated result needs enough context to distinguish historical evidence from accidental duplication.

### 4. Separate mapping issues from target failures

An unresolved code lookup can leave other attributes intact. For selected lookup failures, the pipeline recorded the issue and preserved the candidate for further assessment. Target validation then determined whether the candidate could enter Gold.

This kept the cause of a transformation problem visible. It also created intermediate states to manage. Candidate and quarantine writes were separate transactions, leaving recovery after a partial write as an open issue.

### 5. Protect entity relationships during reruns

Regenerating customer identifiers on every run can invalidate dependent contract and interaction records. The intended behavior was to reuse existing identifiers and allocate new ones only for new customers. I contributed to the integration logic. Gold processing included primary-key-based replacement of affected records.

Complete identifier stability, rollback and consistency across all rerun scenarios were not independently verified.

## AI-assisted mapping and human review

The data quality engine applied deterministic rules. AI suggestions supported field interpretation in the broader Gold-to-target workflow, where users could review proposed mappings. A quality flag requiring review did not imply an interactive approval step in the DQ engine.

## Results and validation

The project connected ingestion, profiling, cleansing, mapping and Gold validation. Project records document these comparisons.

| Target | Recorded result |
|---|---|
| Customer | Output and history information matched |
| Contract | Output and history information matched |
| Product | Output matched |
| Product reference data | **189 of 189 reference entries matched** |

The original cloud environment has been retired. The full comparison scripts and coverage could not be revalidated. The 189 entries describe one reference check. They do not establish an overall accuracy rate. No independently verified performance benchmark is available.

## Limitations and improvements

Automated quality regression coverage was limited. I would prioritize consistent severity definitions, failure recovery across related writes, explicit rerun contracts and reproducible test fixtures. The next iteration also addressed structural assumptions about the inputs.

## Evolution to Microsoft Fabric

```mermaid
flowchart LR
subgraph DB["Databricks PoC"]
A[Known sources] --> B[Predefined metadata] --> C[Profiling and DQ] --> D[Mapping] --> E[Gold validation]
end
subgraph FB["Fabric project"]
F[Multi-format ingestion] --> G[Reusable schemas] --> H[Type inference and profiling] --> I[Quality validation] --> J[Approved mapping] --> K[Gold and export]
end
B -.->|Schema abstraction| G
C -.->|Shared processing| H
D -.->|Approval contract| J
classDef style0 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
class B,C,D,G,H style0
classDef style1 fill:#DCFCE7,stroke:#16A34A,color:#14532D
class K style1
classDef style3 fill:#FEF3C7,stroke:#D97706,color:#78350F
class E,I,J style3
classDef style5 fill:#F1F5F9,stroke:#64748B,color:#1E293B
class A,F style5
```

Dashed lines represent design lessons carried between projects. The two environments did not exchange records through these links.

| Databricks PoC constraint | Fabric design response |
|---|---|
| Five known channels required source preparation | Format-specific parsers for CSV, XLSX, TXT and JSON |
| Processing depended on predefined structures | Separate raw records and reusable schema definitions |
| Known source types guided transformation | Preserve values and infer types explicitly |
| Recommendation and execution had separate responsibilities | Check mapping authorization and separate Gold loading |
| Functional comparison dominated testing | Add regression comparisons and local Spark profiling experiments |

The team evaluated Fabric for the expanded workflow. We did not run a controlled cost or performance comparison between platforms. The improvements describe engineering choices made as requirements changed.

**What carried forward:** define how each stage handles bad data, give mapping metadata an execution contract, and validate relationships and rerun behavior alongside successful completion.

### Continue exploring MAPS

- [Microsoft Fabric pipeline overview](maps-fabric.md)
- [Metadata-driven pipeline architecture](../case-studies/maps-fabric/metadata-driven-architecture.md)
- [PySpark profiling optimization](../case-studies/maps-fabric/pyspark-profiling-optimization.md)

---

[← GitHub Profile](https://github.com/uuhlynn-oss) · [LinkedIn](https://www.linkedin.com/in/bolyun-kim/) · [Technical Blog](https://velog.io/@uuhlynn/posts)
