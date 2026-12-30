# MAPS — Data Migration PoC on Azure Databricks

### AI-Assisted Mapping and Metadata-Driven Data Integration

**September 2026 · Microsoft Data School · 4-person team · Proof of Concept**

Five insurance customer service channels stored similar information using different column names, formats, and business codes.

Our team built a migration pipeline to profile the data, check its quality, and combine records into a common data model.

`Azure Databricks` `Azure Data Factory` `PySpark` `Delta Lake` `ADLS Gen2` `Unity Catalog`

[Architecture](#architecture) · [My contributions](#my-contributions) · [Engineering decisions](#engineering-decisions) · [Validation](#results-and-validation) · [Evolution to Fabric](#evolution-to-microsoft-fabric)

> **Documentation-only case study** · I contributed to pipeline design and implementation. All examples use synthetic data. The original source code, internal configuration, and project datasets remain private.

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

Azure Data Factory loaded source files into the Bronze layer. Databricks Workflows coordinated data profiling, quality checks, mapping, and Gold validation.

Delta Lake stored the records, and Unity Catalog organized the data assets. Run IDs linked mapping and validation results to each workflow execution.

The dashed links illustrate issue reporting and the broader team's recommendation workflow. The PoC did not enforce approval across every mapping execution.

| Layer | Responsibility |
|---|---|
| Bronze | Preserve ingested records |
| Silver | Retain eligible cleansed source records |
| Gold | Integrate standardized customer, contract, product and service entities |
| Metadata | Store rules, mapping definitions and execution context |
| Quarantine | Retain records that require investigation |

## My contributions

- **Data ingestion.** I helped configure ADLS Gen2 storage and data layers. I configured channel-based pipelines in Azure Data Factory using Copy Activity and ForEach and contributed to Databricks notebook integration.
- **Data profiling and quality.** I implemented column profiling and rule-based validation. I also contributed to rule versioning and record-level issue reporting and investigated duplicate results across runs.
- **Mapping and integration.** I refactored the metadata-driven mapping logic and contributed to customer integration, ID generation, Gold validation, and rerun handling.
- **Verification.** I compared transformed records with reference results and investigated errors in later pipeline stages.

The team lead defined the business requirements, policies, and target data model. Other team members developed the AI recommendations and review application.

## Engineering decisions

### 1. Separate mapping rules from execution logic

The three examples below represent the same business concepts differently.

| Channel | Name field | Date field | Example value |
|---|---|---|---|
| Inbound | customer_name | birth_date | 19980512 |
| Salesforce | full_name | date_of_birth | 1995-11-08 |
| Website | name | dob | 2001/03/21 |

The mapping metadata defines the source field, target field, and transformation rule. All three name fields can map directly to the same target field. Dates require different parsing rules depending on their original format.

This approach reduced duplicate processing logic. Each new source still required mapping metadata and a review of its schema.

### 2. Automatically correct only predictable errors

A missing required ID and an unknown business code require different responses. Automatically changing an ambiguous code could alter its meaning.

| Policy outcome | Intended behavior |
|---|---|
| BLOCK | Prevent affected records from proceeding under the applicable rule |
| WARN | Record a concern according to policy |
| REVIEW | Preserve an ambiguous value for assessment |
| ALLOW | Permit processing |

These labels summarize the policy. Severity names differed across artifacts, and final threshold alignment remains unverified.

The pipeline corrected a value only when a predefined rule produced a predictable result and preserved its business meaning. It then validated the corrected value again.

For example, the pipeline can standardize a known date format. An invalid date does not tell us which date the user intended. Unknown codes remain visible for review.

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

### 3. Track rule versions and pipeline runs

The number of rejected records can change when the input changes, the rules change, or both. I helped link rule-level results and record-level issues to rule versions and run IDs.

Keeping previous results helps the team investigate errors. Consumers must select the intended run to distinguish earlier results from unintended duplicates.

### 4. Separate mapping errors from target validation errors

A missing reference value does not always invalidate the entire record. For selected lookup failures, the pipeline recorded the issue and kept the candidate record. Target validation then determined whether the record could enter the Gold layer.

This made the cause of the error visible. The pipeline saved candidate records and quarantined records in separate transactions. A failure between those writes could leave inconsistent results.

### 5. Preserve customer relationships during reruns

Creating new customer IDs on every run can break relationships with existing contracts and interactions. The intended design reused existing IDs and assigned new IDs only to new customers.

I contributed to this integration logic. The Gold layer used primary keys to replace affected records.

We did not independently verify ID stability, rollback, and consistency across all rerun scenarios.

## AI-assisted mapping and human review

The data quality engine applied predefined rules and flagged records for review. The AI component suggested field mappings for the Gold-to-target workflow. Users could review those suggestions in a separate application.

Flagging a record did not automatically start an approval workflow.

## Results and validation

The project connected ingestion, profiling, cleansing, mapping, and Gold validation. The project team recorded the following comparisons.

| Target | Recorded result |
|---|---|
| Customer | Output and history information matched |
| Contract | Output and history information matched |
| Product | Output matched |
| Product reference data | **189 of 189 reference entries matched** |

The original cloud environment has been retired. I could not recheck the complete comparison scripts or test coverage.

The 189 records represent one recorded validation check. They do not establish the accuracy of the entire migration. No independently verified performance benchmark is available.

## Limitations and improvements

Automated regression tests for data quality covered only part of the workflow. My next priorities would be to standardize severity levels, improve recovery after partial writes, define expected behavior for reruns, and add reproducible test cases.

## Evolution to Microsoft Fabric

```mermaid
flowchart TB
A["Azure Databricks PoC<br/>Five Predefined Channels"]
B["Metadata-Driven Mapping<br/>Data Quality & Integration"]
C["Engineering Lessons<br/>Schema Dependencies<br/>Limited Processing Reuse"]
D["Microsoft Fabric<br/>Reusable Pipeline Architecture"]
E["Schema Management<br/>Type Inference & Profiling"]
F["Approved Mapping<br/>Gold Loading & Export"]
A --> B
B -.-> C
C -.-> D
D --> E --> F
classDef style0 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
class A,B,D,E style0
classDef style1 fill:#DCFCE7,stroke:#16A34A,color:#14532D
class F style1
classDef style3 fill:#FEF3C7,stroke:#D97706,color:#78350F
class C style3
```

The Databricks PoC showed where the pipeline depended on predefined schemas. I used those lessons when designing the next pipeline on Microsoft Fabric.

Dashed lines show how the design evolved. No data moved between the two environments through these links.

| Databricks PoC constraint | Fabric design response |
|---|---|
| Five known channels required source preparation | Format-specific parsers for CSV, XLSX, TXT and JSON |
| Processing depended on predefined structures | Separate raw records and reusable schema definitions |
| Known source types guided transformation | Preserve values and infer types explicitly |
| Recommendation and execution had separate responsibilities | Check mapping authorization and separate Gold loading |
| Functional comparison dominated testing | Add regression comparisons and local Spark profiling experiments |

The team evaluated Fabric as the project requirements expanded. We did not run a controlled performance or cost comparison between the two platforms.

**Key takeaway** · Define how the pipeline handles invalid records, how it executes mapping rules, and how reruns affect existing data and relationships.

### Continue exploring MAPS

- [Microsoft Fabric pipeline overview](maps-fabric.md)
- [Metadata-driven pipeline architecture](../case-studies/maps-fabric/metadata-driven-architecture.md)
- [PySpark profiling optimization](../case-studies/maps-fabric/pyspark-profiling-optimization.md)

---

[← GitHub Profile](https://github.com/uuhlynn-oss) · [LinkedIn](https://www.linkedin.com/in/bolyun-kim/) · [Technical Blog](https://velog.io/@uuhlynn/posts)
