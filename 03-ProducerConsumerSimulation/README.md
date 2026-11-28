# Lab 03 — Producer / Consumer with BlockingCollection

| | |
|---|---|
| **Status** | ✅ Done |
| **Track** | Concurrent collections / Patterns |
| **Difficulty** | ⭐⭐ |
| **Project** | `03-ProducerConsumerSimulation/ProducerConsumerSimulation.csproj` |
| **Prereqs** | Labs 01–02 |

## 1. Concept

In the producer–consumer pattern, a producer and a consumer run at different speeds, and a **bounded buffer** between them decouples the two. When the buffer is full, producers block. This is **backpressure**. When it's empty, consumers block. `BlockingCollection<T>` packages the pattern up.

**Key ideas**
- A bounded capacity applies backpressure, so memory can't grow without limit.
- `CompleteAdding()` signals that no more items are coming, so consumers can drain the buffer and exit cleanly.
- `GetConsumingEnumerable()` blocks until an item arrives or adding is complete.

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `BlockingCollection<T>(boundedCapacity)` | `System.Collections.Concurrent` | Bounded, blocking wrapper over a concurrent collection | ✅ |
| `Add` / `Take` | | Blocking add and remove | ✅ (`Add`) |
| `GetConsumingEnumerable()` | | Consumes until completed | ✅ |
| `CompleteAdding()` | | Marks the end of production | ✅ |
| `TryAdd(item, timeout, token)` / `TryTake` | | Non-blocking or timed variants | ⬜ |
| `Task.WhenAny` / `Task.WhenAll` | `System.Threading.Tasks` | Coordinates the tasks | ✅ |
| `Channel.CreateBounded<T>` | `System.Threading.Channels` | Async-first modern alternative | ⬜ |
| `CancellationTokenSource` | `System.Threading` | Cooperative stop | ⬜ |

Docs: [BlockingCollection overview](https://learn.microsoft.com/dotnet/standard/collections/thread-safe/blockingcollection-overview)

## 3. What the code does

One producer adds random numbers to a buffer with capacity 5, sleeping 0.5–1.5 s between items. One consumer reads from the buffer the same way. Pressing any key calls `CompleteAdding()`. The producer's next `Add` then throws `InvalidOperationException`, and the consumer drains the remaining items and exits.

## 4. How to run

```bash
cd 03-ProducerConsumerSimulation
dotnet run
```

Press any key to stop.

## 5. Things to try

- [ ] Make the producer much faster than the consumer and watch backpressure kick in (`Add` blocks when 5 items are queued).
- [ ] Add N producers and M consumers. Does ordering still hold?
- [ ] Replace the exception-driven shutdown with a `CancellationToken` plus `TryAdd(item, timeout, token)`.
- [ ] Rewrite the lab with `System.Threading.Channels` (`await writer.WriteAsync` / `await foreach reader.ReadAllAsync()`).
- [ ] Back it with a `ConcurrentStack` instead of the default queue, so consumption is LIFO.
- [ ] Measure how many threads are blocked, using `ThreadPool.ThreadCount`, when you scale producers up.

## 6. Observations & gotchas

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] `static Random random` is shared across threads and `Random` isn't thread-safe. Use `Random.Shared` (.NET 6+).
- [ ] `Console.ReadKey()` throws when input is redirected, for example in CI.
- [ ] `Thread.Sleep` inside `Task.Run` blocks thread-pool threads. Compare with `await Task.Delay`.

## 8. Further reading

- [An introduction to System.Threading.Channels](https://devblogs.microsoft.com/dotnet/an-introduction-to-system-threading-channels/)
