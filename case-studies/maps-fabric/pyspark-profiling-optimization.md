# Optimizing PySpark Data Profiling

### Reducing Repeated Bronze Scans with Batched Aggregations

`PySpark` `Spark SQL` `Performance Optimization` `Benchmarking` `Regression Testing`

**Project** · [MAPS — Data Migration Pipeline](../../projects/maps-fabric.md)  
**Role** · Implementation & Performance Analysis

## 1. Executive summary

The original profiler scanned the same data many times. I grouped column statistics into batches and calculated exact distinct counts separately.

In two local tests on 100,000 rows and 120 columns, the optimized version reduced runtime by **52–54%**. The number of Spark jobs dropped from **390 to 50**.

I checked that both versions produced matching results in the recorded regression tests before comparing performance.

| Metric · 100,000 rows × 120 columns | Baseline | Optimized | Reduction |
|---|---:|---:|---:|
| Execution time · Run 1 | 90.4 s | 41.9 s | 53.7% |
| Execution time · Run 2 | 100.6 s | 47.9 s | 52.4% |
| Spark jobs | 390 | 50 | 87.2% |
| Bronze scans | 134 | 20 | 85.1% |
| Shuffle write | 133.7 MB | 101.7 MB | 23.9% |

> **Benchmark scope** · Local Spark with synthetic Parquet data. The tests excluded Delta writes. These results do not establish the same performance improvement on Microsoft Fabric.

## 2. The performance problem

The original profiler ran a separate query for each column. Each query calculated basic statistics and exact distinct counts.

Additional queries checked whether values matched expected formats. As the number of columns increased, Spark repeatedly scanned the same Bronze data.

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

## 3. Measuring repeated data scans

Let **C** be the number of business columns and **S** be the number of columns that require additional format checks. Both versions first check whether the input is empty.

| Strategy | Bronze-reading actions | Wide example |
|---|---|---|
| Original | `1 + C + S` | 1 + 120 + 14 = 135 |
| Batched | `1 + ceil(C / 10) + ceil(C / 16)` | 1 + 12 + 8 = 21 |

The initial empty-input check reads only part of the data. Excluding that check, the number of full scans dropped from **134 to 20**.

## 4. Choosing a batch size for statistics

I kept the existing checks for nulls, empty strings, ranges, type conversions, dates, and expected formats. I changed how many columns Spark processed in each aggregation query.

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

Processing all 120 columns in one query took almost as long as running 120 separate queries. I selected a batch size of **10 columns** because it had the lowest median runtime for this workload.

## 5. Computing exact distinct counts

The Spark execution plan showed an `Expand` operation when a query contained multiple `countDistinct` expressions. This operation created additional rows, and the shuffle key included several expressions.

I tested an alternative using unpivot, which converts columns into rows. The optimized version processes each batch in four steps.

1. Convert the batch into pairs of **column index and value**.
2. Remove duplicate pairs.
3. Count the remaining valid values for each column.
4. Return zero for columns with no valid values.

For example, three rows containing (A, X), (B, X) and (A, Y) produce four unique pairs across two columns. Each column therefore has two distinct values.

**100,000 rows × 120 columns · Separate benchmark for distinct counts**

| Method | Batch size | Time | Shuffle write |
|---|---:|---:|---:|
| countDistinct | 1 | 82.8 s | 74 MB |
| countDistinct | 8 | 37.1 s | 92 MB |
| countDistinct | 16 | 28.8 s | 105 MB |
| countDistinct | 40 | 29.8 s | 152 MB |
| Unpivot | 8 | 24.1 s | 94 MB |
| Unpivot | 16 | 19.4 s | 102 MB |
| Unpivot | 40 | 18.5 s | 107 MB |

These timings come from separate experiments. Adding them together would not give the full profiling time.

## 6. Testing larger inputs

An unpivot batch size of 40 performed slightly better on 100,000 rows. I repeated the experiment with **400,000 rows × 120 columns** before choosing the final configuration.

| Method | Batch size | Run 1 | Run 2 | Shuffle write |
|---|---:|---:|---:|---:|
| **Unpivot** | **16** | **23.9 s** | **27.2 s** | **356 MB** |
| Unpivot | 40 | 35.4 s | 38.4 s | 379 MB |
| Unpivot | 120 | 56.4 s | 61.3 s | 218 MB |
| countDistinct | 16 | 29.7 s | 39.3 s | 372 MB |

The 120-column batch reported 4.1 GB of memory spill and 318 MB of disk spill. The 16-column and 40-column batches reported no spill in these runs.

I selected **16 columns** because it performed well on both datasets and was faster on the larger input.

The optimized distinct-count step wrote more shuffle data than the single-column baseline (102 vs. 74 MB). However, batching the statistical calculations reduced intermediate data. Total shuffle write across the complete profiler dropped from 133.7 MB to 101.7 MB.

## 7. Full profiling benchmark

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

Runtime fell by 17.0% on the narrow dataset and 52–54% on the wide dataset. The narrow workload spent a larger share of time checking individual values, so reducing scans had a smaller effect on total runtime.

### How to read the benchmark

I compared two ways to profile the same synthetic Parquet input. The baseline ran a query for each column and ran extra queries for applicable format checks. The optimized version grouped statistics into batches of 10 columns and calculated exact distinct counts separately in batches of 16.

The tests ran on a single machine using Spark `local[8]`, a 2 GB driver, adaptive query execution, and 200 shuffle partitions. The benchmark excluded writes to Delta Lake.

| Evidence | Recorded result | What it shows |
|---|---|---|
| Two wide-input comparisons · 100,000 rows × 120 columns | 90.4 → 41.9 s and 100.6 → 47.9 s | Profiling runtime fell by 53.7% and 52.4% in the two recorded comparisons. |
| Spark jobs and full Bronze scans | 390 → 50 jobs and 134 → 20 full scans | The optimized profiler ran fewer jobs and reread Bronze data fewer times. The full scan count excludes the initial check for empty input. |
| Records read and shuffle write | 16.1M → 2.4M records and 133.7 → 101.7 MB | Spark read fewer records across repeated scans and wrote less shuffle data over the full profiling run. |
| Narrow-input comparison · 1 million rows × 8 columns | 25.9 → 21.5 s, median of three runs | The smaller runtime reduction of 17.0% shows how the benefit varied with the workload. |
| Output comparison | No differences across 24 compared fields on narrow input, two matching wide-input comparisons, and no differences across 36 boundary-value test columns | The outputs matched in the recorded tests after excluding the profiling timestamp. |

Local runtime sometimes varied by more than 30% under similar conditions. The figures above describe the recorded comparisons. A repeatable benchmark would use the same input and Spark settings for both versions, compare outputs before timing, and capture job counts, scans, shuffle, and spill alongside runtime.

## 8. Regression testing

I compared the baseline and optimized outputs after excluding the profiling timestamp.

| Scenario | Recorded result |
|---|---|
| Narrow input | No differences across 24 compared fields |
| Wide input | No differences in two comparisons |
| Boundary values | No differences across 36 test columns |
| ANSI mode | Matching results in tested configurations |

The tests covered nulls, whitespace, invalid dates, failed conversions, all-null columns, NaN values, timestamps, and Boolean values. I also verified that the pipeline could distinguish a completed check with zero matches from a check that never ran.

The design kept the same output schema, exact distinct counts, and one Delta commit per file. The local test used substitutes for metadata access and storage, so it did not measure Delta write performance.

## 9. Limitations and next steps

Runtime sometimes varied by more than 30% under similar local conditions. I compared alternatives within each experiment. The best batch size depends on data distribution, available memory, and query complexity.

I would repeat the benchmark on Fabric with Delta writes enabled, a fixed runtime version, and comparable compute capacity.

**Key takeaway** · Fewer queries did not always mean faster execution. I evaluated runtime, shuffle, spill, and output accuracy together.

---

[← MAPS Fabric Overview](../../projects/maps-fabric.md) · [Metadata-Driven Pipeline Architecture](metadata-driven-architecture.md)
