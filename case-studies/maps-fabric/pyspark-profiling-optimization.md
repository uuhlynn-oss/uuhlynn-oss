# Optimizing PySpark Data Profiling

### Reducing Repeated Bronze Scans with Batched Aggregations

`PySpark` `Spark SQL` `Performance Optimization` `Benchmarking` `Regression Testing`

**Project** · [MAPS — Data Migration Pipeline](../../projects/maps-fabric.md)  
**Role** · Implementation & Performance Analysis

## 1. Executive summary

I grouped compatible statistical expressions and calculated exact distinct counts separately. On the wide dataset, profiling took less than half the original time in two local comparisons. I checked output consistency before evaluating the performance difference.

| Metric · 100,000 rows × 120 columns | Before | After | Reduction |
|---|---:|---:|---:|
| Execution time · Run 1 | 90.4 s | 41.9 s | 53.7% |
| Execution time · Run 2 | 100.6 s | 47.9 s | 52.4% |
| Spark jobs | 390 | 50 | 87.2% |
| Bronze scans | 134 | 20 | 85.1% |
| Shuffle write | 133.7 MB | 101.7 MB | 23.9% |

> **Scope** · Local Spark, synthetic Parquet input, Delta persistence excluded. These measurements do not establish equivalent improvements in Microsoft Fabric.

## 2. The performance problem

The original profiler combined basic statistics and distinct counts in one query per column. An additional query checked each applicable semantic format. Wide files led to repeated reads of the same Bronze data.

```mermaid
flowchart TB
subgraph Before["Before · Column-level execution"]
A[(Bronze)] --> B[Column 1]
A --> C[Column 2 through N]
A --> D[Semantic checks]
B --> E[Original results]
C --> E
D --> E
end
subgraph After["After · Batched aggregation"]
F[(Bronze)] --> G[Statistics · 10 columns]
F --> H[Exact distinct counts · 16 columns]
G --> I[Combined results]
H --> I
end
E --> J{Compare outputs}
I --> J
classDef style0 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
class B,C,D,G,H style0
classDef style1 fill:#DCFCE7,stroke:#16A34A,color:#14532D
class A,F,E,I style1
classDef style3 fill:#FEF3C7,stroke:#D97706,color:#78350F
class J style3
```

## 3. Counting reads

Let **C** be the number of business columns and **S** the number requiring semantic checks. Both versions first check whether the input is empty.

| Strategy | Bronze-reading actions | Wide example |
|---|---|---|
| Original | `1 + C + S` | 1 + 120 + 14 = 135 |
| Batched | `1 + ceil(C / 10) + ceil(C / 16)` | 1 + 12 + 8 = 21 |

The initial empty-input check reads only part of the input. Excluding that action gives **134 versus 20 full scans**.

## 4. Choosing a statistical batch size

I retained the expressions for nulls, empty strings, ranges, conversion validity, date parsing and semantic checks. I changed how many columns shared an aggregation.

**Wide dataset · Statistical stage only · Median of three runs**

| Columns per query | Queries | Time |
|---:|---:|---:|
| 1 | 120 | 37.3 s |
| 5 | 24 | 25.9 s |
| **10** | **12** | **24.0 s** |
| 20 | 6 | 28.7 s |
| 30 | 4 | 32.1 s |
| 40 | 3 | 31.2 s |
| 60 | 2 | 36.3 s |
| 120 | 1 | 37.2 s |

One query over all 120 columns took almost as long as 120 separate queries. **Ten columns** gave the lowest measured median for this workload.

## 5. Computing exact distinct counts

In the inspected Spark plan, multiple `countDistinct` expressions produced an `Expand` operation. Spark replicated rows across groups and included several expressions in the shuffle key.

I compared this with unpivoting a batch into pairs of **column index and value**. After deduplicating those pairs, the pipeline counts the remaining values per column. Columns without valid values receive zero.

For example, three rows containing (A, X), (B, X) and (A, Y) produce four unique pairs across two columns. Each column therefore has two distinct values.

**100,000 rows × 120 columns · Dedicated distinct-count experiment**

| Method | Batch size | Time | Shuffle write |
|---|---:|---:|---:|
| countDistinct | 1 | 82.8 s | 74 MB |
| countDistinct | 8 | 37.1 s | 92 MB |
| countDistinct | 16 | 28.8 s | 105 MB |
| countDistinct | 40 | 29.8 s | 152 MB |
| Unpivot | 8 | 24.1 s | 94 MB |
| Unpivot | 16 | 19.4 s | 102 MB |
| Unpivot | 40 | 18.5 s | 107 MB |

These isolated timings come from separate experiments. They cannot be summed to reconstruct the full profiling time.

## 6. Testing larger inputs

The 40-column unpivot was slightly faster at 100,000 rows. I increased the input to **400,000 rows × 120 columns** before choosing a configuration.

| Method | Batch size | Run 1 | Run 2 | Shuffle write |
|---|---:|---:|---:|---:|
| **Unpivot** | **16** | **23.9 s** | **27.2 s** | **356 MB** |
| Unpivot | 40 | 35.4 s | 38.4 s | 379 MB |
| Unpivot | 120 | 56.4 s | 61.3 s | 218 MB |
| countDistinct | 16 | 29.7 s | 39.3 s | 372 MB |

The 120-column unpivot recorded 4.1 GB of memory spill and 318 MB of disk spill. Neither 16 nor 40 recorded spill in these runs. I selected **16 columns** because it performed well on both input sizes and was faster on the larger dataset.

The isolated distinct-count step wrote more shuffle data than the single-column alternative (102 vs. 74 MB). Across the complete profiler, changing the statistical aggregation also reduced intermediate data, bringing total shuffle write down from 133.7 to 101.7 MB.

## 7. Complete profiling comparison

Windows 11 · Intel Core i7-1165G7 · 15.7 GB RAM · Spark `local[8]` · 2 GB driver · adaptive execution enabled · 200 shuffle partitions.

The synthetic Parquet files included records outside the target batch and file selection. The narrow input had three semantic checks and the wide input had fourteen.

| Workload | Before | After | Reduction |
|---|---:|---:|---:|
| 1M rows × 8 columns · Median of 3 runs | 25.9 s | 21.5 s | 17.0% |
| 100K rows × 120 columns · Run 1 | 90.4 s | 41.9 s | 53.7% |
| 100K rows × 120 columns · Run 2 | 100.6 s | 47.9 s | 52.4% |

| Metric | Narrow · Before → After | Wide · Before → After |
|---|---:|---:|
| Jobs | 32 → 7 | 390 → 50 |
| Full scans | 11 → 2 | 134 → 20 |
| Records read | 13.2M → 2.4M | 16.1M → 2.4M |
| Shuffle write | 71.7 → 52.5 MB | 133.7 → 101.7 MB |

Row-level work such as semantic pattern matching accounted for more of the narrow workload. Fewer reads translated into a smaller time improvement there.

## 8. Regression testing

I compared the original and revised outputs, excluding the profiling timestamp.

| Scenario | Recorded result |
|---|---|
| Narrow input | No differences across 24 compared fields |
| Wide input | No differences in two comparisons |
| Boundary values | No differences across 36 test columns |
| ANSI mode | Matching results in tested configurations |

Cases included NULLs, whitespace, invalid dates, conversion failures, all-null columns, NaN, timestamps and Boolean values. I also checked that a completed check with zero matches remained distinguishable from a check that never ran.

The output schema, exact distinct counts and single Delta commit per file were retained in the design. The local test substituted metadata access and persistence, so it did not measure Delta write performance.

## 9. Limits and next steps

Timing variation sometimes exceeded 30% under similar local conditions. I compared alternatives within each experiment. The selected batch sizes depend on data distribution, available memory and expression complexity.

I would repeat the comparison on Fabric with Delta writes enabled, a fixed runtime and comparable capacity conditions. The main lesson from these tests was to check output equivalence, shuffle and spill alongside the timing. The configuration with the fewest queries was often slower.

---

[← MAPS Fabric Overview](../../projects/maps-fabric.md) · [Metadata-Driven Pipeline Architecture](metadata-driven-architecture.md)
