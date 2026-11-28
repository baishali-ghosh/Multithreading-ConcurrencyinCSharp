# Concurrency in C# — Lab Index

Labs and trials for multithreading, synchronization, TPL and async/await in .NET 8.
Lab folders are prefixed with their number (`01-…`, `02-…`) so they sort in order. Each one has a `README.md` built from [docs/EXERCISE_TEMPLATE.md](docs/EXERCISE_TEMPLATE.md), covering the concept, core APIs, how to run it, things to try, and observations.

## Progress

```
Done         ██████░░░░░░░░░░░░░░░░░░░░░░░░  5 / 26  (19%)
In progress  ██████░░░░░░░░░░░░░░░░░░░░░░░░  5 / 26  (🟡 3 + 🧪 2)
Not started  ██████████████████░░░░░░░░░░░░ 16 / 26
```

| Status | Meaning | Count |
|---|---|---|
| ✅ Done | Works, README filled in, core experiments tried | 5 |
| 🟡 In progress | Code exists, but has known issues or missing experiments | 3 |
| 🧪 Draft | Skeleton code, concept not fully demonstrated yet | 2 |
| ⬜ Not started | Planned lab, no folder yet | 16 |

## Existing labs

| # | Lab | Track | Concept | Key APIs | Level | Status |
|---|---|---|---|---|---|---|
| 01 | [01-SimpleThreadsExample](01-SimpleThreadsExample/README.md) | Threads | Creating and starting threads, non-deterministic interleaving | `Thread`, `Start`, `ManagedThreadId` | ⭐ | ✅ Done |
| 02 | [02-SimulateWorkReductionWithThreads](02-SimulateWorkReductionWithThreads/README.md) | TPL | Data parallelism with thread-local accumulators | `Parallel.For` (localInit/localFinally), `lock`, `Stopwatch` | ⭐⭐ | ✅ Done |
| 03 | [03-ProducerConsumerSimulation](03-ProducerConsumerSimulation/README.md) | Collections / Patterns | Bounded buffer and backpressure | `BlockingCollection<T>`, `CompleteAdding`, `GetConsumingEnumerable` | ⭐⭐ | ✅ Done |
| 04 | [04-BoundedBlockingQueue](04-BoundedBlockingQueue/README.md) | Synchronization | Building a blocking queue from primitives | `SemaphoreSlim`, `lock`, `Queue<T>` | ⭐⭐⭐ | 🟡 In progress |
| 05 | [05-ConnectionPoolWithBoundedQueue](05-ConnectionPoolWithBoundedQueue/README.md) | Patterns | Resource pooling and throttling (MySQL) | `BlockingCollection<T>`, `Task.WhenAll`, `MySqlConnector` | ⭐⭐⭐ | 🟡 In progress |
| 06 | [06-ServerSentEventDemo](06-ServerSentEventDemo/README.md) | async · I/O | Async I/O server and streaming responses | `HttpListener`, `CancellationTokenSource`, `Task.Delay(token)` | ⭐⭐ | ✅ Done |
| 07 | [07-TPL](07-TPL/README.md) | TPL | Tasks compared with threads, ThreadPool internals | `Task.Run`, `Task.WaitAll`, `ThreadPool.GetAvailableThreads` | ⭐ | 🧪 Draft |
| 08 | [08-ConfigureAwait](08-ConfigureAwait/README.md) | async | SynchronizationContext and context capture | `SynchronizationContext`, `ConfigureAwait` | ⭐⭐ | 🧪 Draft |
| 09 | [09-ValueTask](09-ValueTask/README.md) | async · Perf | Allocation-free synchronous fast path | `ValueTask<T>`, `AsTask` | ⭐⭐ | ✅ Done |
| 10 | [10-ImmutableCollections](10-ImmutableCollections/README.md) | Collections | Snapshot safety compared with atomic updates | `ImmutableStack<T>`, `ImmutableInterlocked`, `Parallel.Invoke` | ⭐⭐ | 🟡 In progress |

## Planned labs (roadmap)

| # | Lab (suggested folder) | Track | Concept | Key APIs | Level | Status |
|---|---|---|---|---|---|---|
| 11 | `11-RaceConditionsAndLocks` | Synchronization | Lost updates, critical sections | `lock`, `Monitor.Enter/TryEnter`, `System.Threading.Lock` (.NET 9) | ⭐ | ⬜ |
| 12 | `12-InterlockedAndMemoryModel` | Synchronization | Atomic operations, `volatile`, reordering | `Interlocked.*`, `Volatile.Read/Write` | ⭐⭐ | ⬜ |
| 13 | `13-SignalingPrimitives` | Synchronization | Waiting for events and phases | `ManualResetEventSlim`, `AutoResetEvent`, `CountdownEvent`, `Barrier` | ⭐⭐ | ⬜ |
| 14 | `14-ReaderWriterLock` | Synchronization | Many readers, one writer | `ReaderWriterLockSlim` | ⭐⭐ | ⬜ |
| 15 | `15-Deadlocks` | Synchronization | Reproducing, detecting and avoiding deadlocks | lock ordering, `Monitor.TryEnter(timeout)` | ⭐⭐ | ⬜ |
| 16 | `16-CancellationAndTimeouts` | async | Cooperative cancellation | `CancellationToken`, `CreateLinkedTokenSource`, `CancelAfter`, `Task.WaitAsync` | ⭐⭐ | ⬜ |
| 17 | `17-AsyncAwaitFundamentals` | async | The state machine, and bridging callbacks to tasks | `TaskCompletionSource<T>`, `async void` pitfalls | ⭐⭐ | ⬜ |
| 18 | `18-Channels` | Collections | Async producer–consumer pipelines | `Channel.CreateBounded`, `ReadAllAsync`, `BoundedChannelFullMode` | ⭐⭐ | ⬜ |
| 19 | `19-ConcurrentCollections` | Collections | Thread-safe dictionary, queue and bag | `ConcurrentDictionary.GetOrAdd/AddOrUpdate`, `ConcurrentQueue`, `ConcurrentBag` | ⭐⭐ | ⬜ |
| 20 | `20-PLINQAndParallelForEachAsync` | TPL | Declarative and async data parallelism | `AsParallel`, `WithDegreeOfParallelism`, `Parallel.ForEachAsync` | ⭐⭐ | ⬜ |
| 21 | `21-AsyncThrottling` | Patterns | Bounded fan-out of I/O calls | `SemaphoreSlim.WaitAsync`, `Task.WhenAll`, `HttpClient` | ⭐⭐ | ⬜ |
| 22 | `22-AsyncStreams` | async | Streaming results lazily | `IAsyncEnumerable<T>`, `await foreach`, `[EnumeratorCancellation]` | ⭐⭐ | ⬜ |
| 23 | `23-ThreadLocalAndAsyncLocal` | Threads | Per-thread and per-flow state | `ThreadLocal<T>`, `AsyncLocal<T>`, `[ThreadStatic]` | ⭐⭐ | ⬜ |
| 24 | `24-RateLimiting` | Patterns | Token bucket, sliding and fixed windows | `System.Threading.RateLimiting` | ⭐⭐ | ⬜ |
| 25 | `25-DataflowPipeline` | Patterns | Actor-style pipelines | `TransformBlock`, `ActionBlock`, `BufferBlock`, `LinkTo` | ⭐⭐⭐ | ⬜ |
| 26 | `26-DiagnosingConcurrency` | Tooling | Starvation, deadlocks and contention in the wild | `dotnet-counters`, `dotnet-dump`, `dotnet-trace`, Parallel Stacks | ⭐⭐⭐ | ⬜ |

## Suggested learning path

1. **Threads and basics:** 01 → 07 → 11 → 12
2. **Synchronization:** 13 → 14 → 15 → 04
3. **Collections and patterns:** 03 → 19 → 10 → 18 → 05
4. **Parallelism:** 02 → 20
5. **async/await:** 17 → 16 → 08 → 09 → 22 → 06 → 21
6. **Advanced:** 23 → 24 → 25 → 26

## How to run a lab

Prerequisite: [.NET SDK 8.0](https://dotnet.microsoft.com/download/dotnet/8.0) or later.

```bash
cd <LabFolder>
dotnet run
```

Or run it from the repo root:

```bash
dotnet run --project <LabFolder>
```

For timing experiments, run in Release mode:

```bash
dotnet run -c Release --project <LabFolder>
```

> Run labs **by project folder**. The root `dotnetPractice.csproj` globs every `.cs` file under the repo, and `dotnetPractice.sln` only lists one project, so running `dotnet build` at the root won't build the labs cleanly.

## How to add or update a lab

1. Create the project:

   ```bash
   dotnet new console -n <LabName> -o NN-<LabName> -f net8.0
   ```

2. Copy [docs/EXERCISE_TEMPLATE.md](docs/EXERCISE_TEMPLATE.md) to `NN-<LabName>/README.md` and fill it in.
3. Move the lab's row from **Planned** to **Existing labs**, or add a new row, and set its status.
4. Update the counts and the progress bars at the top. Each `█` is roughly 1/30 of the total.
5. As you work through **Things to try**, tick the boxes and record results in **Observations**. Mark the lab ✅ once the core experiments are done and the known issues are resolved or documented.
