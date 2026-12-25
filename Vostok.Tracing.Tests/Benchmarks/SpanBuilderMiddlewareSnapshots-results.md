# SpanBuilder: comparison with the original middleware snapshot pattern

Measured on 2026-12-25. The middleware's snapshot ordering is identical in both
variants; only the SpanBuilder implementation changes.

- **Before:** `SpanBuilderBeforeOptimization`, a copy of the original implementation.
  Annotation updates use immutable dictionary versions.
- **After:** the optimized `SpanBuilder`. Annotation updates modify exclusively owned
  storage in place and preserve published snapshots through copy-on-write.

Both variants use the same linked collections implementation and identical arguments.
The benchmark was `SpanBuilderMiddlewareSnapshotsBenchmarks`, launched from the
NUnit Explicit fixture `SpanBuilder_Benchmarks` through BenchmarkDotNet.
The baseline implementation and comparison benchmark sources were removed after
measurement. Their workload, configuration and results are recorded below.

The workload creates the builder and its three initial annotations, writes Kind,
takes the early prefix snapshot, appends request/enrichment annotations, optionally
takes the response-header snapshot, appends two response annotations, and disposes
the builder (including its final snapshot). AnnotationCount includes defaults.

This models a child span. A root span would take one additional prefix snapshot
in both implementations. OnStarting normally sees the header already present and
does not take another snapshot. Argument strings are prepared in GlobalSetup.
There are no overwrites or equality no-ops in this workload.

The timing is the CPU-bound builder lifecycle, not the entire ASP.NET middleware
and not an isolated SetAnnotation call. URL/string formatting, boxing, Guid
creation, actual AsyncLocal scope publication/restoration, HTTP features and
networking are excluded. Both builders use the same empty IDisposable scope.
GC/allocation costs of the measured lifecycle are included. Results describe
this workload and do not measure complete InvokeAsync timings or production CPU.

The measurements used an NUnit Explicit launcher with BenchmarkDotNet running out
of process. MediumRun used two process launches, ten warmup iterations and fifteen
measurement iterations per launch. Focused runs selected 12 and 24/36 annotations,
respectively, using the same MediumRun settings. The tables include the initial
ShortRun and the subsequent MediumRun measurements.

## Initial ShortRun (all sizes)

```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.3 LTS (Noble Numbat)
11th Gen Intel Core i7-11850H 2.50GHz, 1 CPU, 16 logical and 8 physical cores
.NET SDK 10.0.302
  [Host]   : .NET 8.0.13 (8.0.13, 8.0.1325.6609), X64 RyuJIT x86-64-v4
  ShortRun : .NET 8.0.13 (8.0.13, 8.0.1325.6609), X64 RyuJIT x86-64-v4

Job=ShortRun  Arguments=/p:TargetFrameworks=net8.0  IterationCount=3  
LaunchCount=1  WarmupCount=3  

```
| Method | AnnotationCount | ResponseHeader | Mean       | Error     | StdDev   | Ratio | RatioSD | Gen0   | Gen1   | Allocated | Alloc Ratio |
|------- |---------------- |--------------- |-----------:|----------:|---------:|------:|--------:|-------:|-------:|----------:|------------:|
| **Before** | **12**              | **False**          |   **550.6 ns** | **348.31 ns** | **19.09 ns** |  **1.00** |    **0.04** | **0.0944** |      **-** |   **1.16 KB** |        **1.00** |
| After  | 12              | False          |   520.4 ns | 337.21 ns | 18.48 ns |  0.95 |    0.04 | 0.0916 |      - |   1.13 KB |        0.97 |
|        |                 |                |            |           |          |       |         |        |        |           |             |
| **Before** | **12**              | **True**           |   **511.1 ns** | **177.97 ns** |  **9.75 ns** |  **1.00** |    **0.02** | **0.0973** |      **-** |    **1.2 KB** |        **1.00** |
| After  | 12              | True           |   544.5 ns | 293.14 ns | 16.07 ns |  1.07 |    0.03 | 0.0944 |      - |   1.16 KB |        0.97 |
|        |                 |                |            |           |          |       |         |        |        |           |             |
| **Before** | **24**              | **False**          | **1,070.0 ns** | **635.68 ns** | **34.84 ns** |  **1.00** |    **0.04** | **0.1945** |      **-** |   **2.41 KB** |        **1.00** |
| After  | 24              | False          |   963.7 ns |  96.27 ns |  5.28 ns |  0.90 |    0.03 | 0.1698 |      - |    2.1 KB |        0.87 |
|        |                 |                |            |           |          |       |         |        |        |           |             |
| **Before** | **24**              | **True**           | **1,074.4 ns** |  **53.57 ns** |  **2.94 ns** |  **1.00** |    **0.00** | **0.1984** |      **-** |   **2.44 KB** |        **1.00** |
| After  | 24              | True           | 1,000.4 ns |  67.46 ns |  3.70 ns |  0.93 |    0.00 | 0.1793 |      - |   2.21 KB |        0.91 |
|        |                 |                |            |           |          |       |         |        |        |           |             |
| **Before** | **36**              | **False**          | **1,794.8 ns** | **435.39 ns** | **23.87 ns** |  **1.00** |    **0.02** | **0.3586** | **0.0057** |    **4.4 KB** |        **1.00** |
| After  | 36              | False          | 1,727.0 ns | 453.29 ns | 24.85 ns |  0.96 |    0.02 | 0.2956 | 0.0038 |   3.63 KB |        0.82 |
|        |                 |                |            |           |          |       |         |        |        |           |             |
| **Before** | **36**              | **True**           | **1,785.5 ns** | **421.47 ns** | **23.10 ns** |  **1.00** |    **0.02** | **0.3605** | **0.0057** |   **4.43 KB** |        **1.00** |
| After  | 36              | True           | 1,730.0 ns | 396.64 ns | 21.74 ns |  0.97 |    0.02 | 0.3033 | 0.0038 |   3.73 KB |        0.84 |

## MediumRun (12 annotations)

```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.3 LTS (Noble Numbat)
11th Gen Intel Core i7-11850H 2.50GHz, 1 CPU, 16 logical and 8 physical cores
.NET SDK 10.0.302
  [Host]    : .NET 8.0.13 (8.0.13, 8.0.1325.6609), X64 RyuJIT x86-64-v4
  MediumRun : .NET 8.0.13 (8.0.13, 8.0.1325.6609), X64 RyuJIT x86-64-v4

Job=MediumRun  Arguments=/p:TargetFrameworks=net8.0  IterationCount=15  
LaunchCount=2  WarmupCount=10  

```
| Method | AnnotationCount | ResponseHeader | Mean     | Error    | StdDev   | Ratio | RatioSD | Gen0   | Allocated | Alloc Ratio |
|------- |---------------- |--------------- |---------:|---------:|---------:|------:|--------:|-------:|----------:|------------:|
| **Before** | **12**              | **False**          | **512.1 ns** | **14.30 ns** | **20.96 ns** |  **1.00** |    **0.06** | **0.0944** |   **1.16 KB** |        **1.00** |
| After  | 12              | False          | 523.1 ns | 19.34 ns | 28.35 ns |  1.02 |    0.07 | 0.0916 |   1.13 KB |        0.97 |
|        |                 |                |          |          |          |       |         |        |           |             |
| **Before** | **12**              | **True**           | **510.6 ns** |  **6.27 ns** |  **9.39 ns** |  **1.00** |    **0.03** | **0.0973** |    **1.2 KB** |        **1.00** |
| After  | 12              | True           | 505.5 ns |  3.03 ns |  4.05 ns |  0.99 |    0.02 | 0.0944 |   1.16 KB |        0.97 |

## MediumRun (24 and 36 annotations)

```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.3 LTS (Noble Numbat)
11th Gen Intel Core i7-11850H 2.50GHz, 1 CPU, 16 logical and 8 physical cores
.NET SDK 10.0.302
  [Host]    : .NET 8.0.13 (8.0.13, 8.0.1325.6609), X64 RyuJIT x86-64-v4
  MediumRun : .NET 8.0.13 (8.0.13, 8.0.1325.6609), X64 RyuJIT x86-64-v4

Job=MediumRun  Arguments=/p:TargetFrameworks=net8.0  IterationCount=15  
LaunchCount=2  WarmupCount=10  

```
| Method | AnnotationCount | ResponseHeader | Mean       | Error     | StdDev    | Median     | Ratio | RatioSD | Gen0   | Gen1   | Allocated | Alloc Ratio |
|------- |---------------- |--------------- |-----------:|----------:|----------:|-----------:|------:|--------:|-------:|-------:|----------:|------------:|
| **Before** | **24**              | **False**          | **1,050.2 ns** |  **27.51 ns** |  **39.45 ns** | **1,034.0 ns** |  **1.00** |    **0.05** | **0.1945** |      **-** |   **2.41 KB** |        **1.00** |
| After  | 24              | False          |   975.7 ns |  26.19 ns |  39.20 ns |   961.7 ns |  0.93 |    0.05 | 0.1698 |      - |    2.1 KB |        0.87 |
|        |                 |                |            |           |           |            |       |         |        |        |           |             |
| **Before** | **24**              | **True**           | **1,057.4 ns** |   **7.34 ns** |  **10.28 ns** | **1,057.4 ns** |  **1.00** |    **0.01** | **0.1984** |      **-** |   **2.44 KB** |        **1.00** |
| After  | 24              | True           |   991.9 ns |   9.45 ns |  12.93 ns |   989.6 ns |  0.94 |    0.01 | 0.1793 |      - |   2.21 KB |        0.91 |
|        |                 |                |            |           |           |            |       |         |        |        |           |             |
| **Before** | **36**              | **False**          | **1,816.4 ns** |  **16.23 ns** |  **22.75 ns** | **1,813.0 ns** |  **1.00** |    **0.02** | **0.3586** | **0.0038** |    **4.4 KB** |        **1.00** |
| After  | 36              | False          | 1,693.3 ns |  11.54 ns |  16.54 ns | 1,692.0 ns |  0.93 |    0.01 | 0.2956 | 0.0038 |   3.63 KB |        0.82 |
|        |                 |                |            |           |           |            |       |         |        |        |           |             |
| **Before** | **36**              | **True**           | **1,920.9 ns** |  **36.55 ns** |  **50.03 ns** | **1,907.5 ns** |  **1.00** |    **0.04** | **0.3586** | **0.0038** |   **4.43 KB** |        **1.00** |
| After  | 36              | True           | 1,970.8 ns | 205.28 ns | 294.41 ns | 1,813.1 ns |  1.03 |    0.15 | 0.3033 | 0.0038 |   3.73 KB |        0.84 |

The 36-annotation header-enabled After sample in this run has a large standard
deviation (294 ns, about 15%) and a mean well above its median. The confidence
intervals overlap. A focused repeat of this scenario is recorded below.

## Focused MediumRun repeat (36 annotations, header enabled)

```

BenchmarkDotNet v0.15.8, Linux Ubuntu 24.04.3 LTS (Noble Numbat)
11th Gen Intel Core i7-11850H 2.50GHz, 1 CPU, 16 logical and 8 physical cores
.NET SDK 10.0.302
  [Host]    : .NET 8.0.13 (8.0.13, 8.0.1325.6609), X64 RyuJIT x86-64-v4
  MediumRun : .NET 8.0.13 (8.0.13, 8.0.1325.6609), X64 RyuJIT x86-64-v4

Job=MediumRun  Arguments=/p:TargetFrameworks=net8.0  IterationCount=15  
LaunchCount=2  WarmupCount=10  

```
| Method | AnnotationCount | ResponseHeader | Mean     | Error     | StdDev    | Ratio | RatioSD | Gen0   | Gen1   | Allocated | Alloc Ratio |
|------- |---------------- |--------------- |---------:|----------:|----------:|------:|--------:|-------:|-------:|----------:|------------:|
| Before | 36              | True           | 1.863 μs | 0.0453 μs | 0.0664 μs |  1.00 |    0.05 | 0.3605 | 0.0057 |   4.43 KB |        1.00 |
| After  | 36              | True           | 1.731 μs | 0.0226 μs | 0.0325 μs |  0.93 |    0.04 | 0.3033 | 0.0038 |   3.73 KB |        0.84 |

The focused repeat used the same workload and MediumRun configuration.
The After mean is lower (about 1731 ns vs 1863 ns), with non-overlapping 99.9%
confidence intervals. The slowdown in the first run did not reproduce.

## Interpretation

With the original middleware's early snapshots preserved, 12 annotations are
approximately CPU-neutral: without a header the new mean is 11 ns (+2.2%) higher,
with overlapping confidence intervals; with a header it is 5 ns (-1.0%) lower.
The preliminary ShortRun +6.5% slowdown with a header did not reproduce in MediumRun.
For the tested 24/36-annotation append workloads, the more stable MediumRun pairs
show about 6–7% lower means. Array growth restores exclusive ownership even when
an early snapshot was taken. These measurements cover the specified append
workloads and runtime; custom Equals callbacks and overwrites were not measured.
