# Lab 02 — Work Reduction with Parallel.For

| | |
|---|---|
| **Status** | ✅ Done |
| **Track** | TPL / Data parallelism |
| **Difficulty** | ⭐⭐ |
| **Project** | `02-SimulateWorkReductionWithThreads/SimulateWorkReductionWithThreads.csproj` |
| **Prereqs** | Lab 01 |

## 1. Concept

**Data parallelism** splits a CPU-bound loop across cores. The hard part is combining the partial results without contention. `Parallel.For` with **thread-local state** lets each worker accumulate privately and take the lock only once, when it merges at the end.

**Key ideas**
- Speedup is bounded by core count and by the serial fraction of the work (Amdahl's law).
- Taking a lock on every iteration kills the speedup. Thread-local accumulators avoid that.
- Floating-point addition isn't associative, so the parallel result can differ slightly in the last digits.
- Warm-up runs remove JIT and tiering noise from the timings.

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `Parallel.For(from, to, localInit, body, localFinally)` | `System.Threading.Tasks` | Parallel loop with per-worker state | ✅ |
| `lock` / `Monitor` | `System.Threading` | Mutual exclusion for the merge step | ✅ |
| `Stopwatch` | `System.Diagnostics` | High-resolution timing | ✅ |
| `ParallelOptions.MaxDegreeOfParallelism` | `System.Threading.Tasks` | Caps the number of workers | ⬜ |
| `Interlocked.Add` / `Interlocked.CompareExchange` | `System.Threading` | Lock-free merge | ⬜ |
| `Partitioner.Create(from, to, rangeSize)` | `System.Collections.Concurrent` | Range chunking to cut per-item overhead | ⬜ |
| PLINQ `AsParallel().Sum()` | `System.Linq` | Declarative alternative | ⬜ |

Docs: [How to write a Parallel.For loop with thread-local variables](https://learn.microsoft.com/dotnet/standard/parallel-programming/how-to-write-a-parallel-for-loop-with-thread-local-variables)

## 3. What the code does

It computes `Σ sin(x)·cos(x)` over 10M points × 100 iterations twice, once in a plain `for` loop and once with `Parallel.For` plus thread-local sums merged under a lock. It prints both results and both elapsed times.

## 4. How to run

```bash
cd 02-SimulateWorkReductionWithThreads
dotnet run -c Release
```

Use `-c Release`, because Debug timings are misleading. The run is CPU-heavy and takes some seconds.

## 5. Things to try

- [ ] Record the speedup and compare it with `Environment.ProcessorCount`.
- [ ] Move the `lock` into the loop body, so every iteration locks. Measure the slowdown.
- [ ] Remove the lock entirely, so the merge is `result += localResult` with no protection. Do results become wrong?
- [ ] Set `MaxDegreeOfParallelism` to 1, 2, 4 and so on, and plot the time.
- [ ] Use `Partitioner.Create(0, totalNumbers)` with `Parallel.ForEach` and compare.
- [ ] Re-write it as a PLINQ one-liner and compare readability and speed.
- [ ] Make the work tiny (`iterations = 1`). When does parallel become *slower* than serial?

## 6. Observations & gotchas

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] Print the speedup ratio and the core count directly.

## 8. Further reading

- [Data parallelism (TPL)](https://learn.microsoft.com/dotnet/standard/parallel-programming/data-parallelism-task-parallel-library)
- [Potential pitfalls in data and task parallelism](https://learn.microsoft.com/dotnet/standard/parallel-programming/potential-pitfalls-in-data-and-task-parallelism)
