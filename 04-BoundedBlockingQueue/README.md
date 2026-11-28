# Lab 04 — Bounded Blocking Queue (from primitives)

| | |
|---|---|
| **Status** | 🟡 In progress |
| **Track** | Synchronization |
| **Difficulty** | ⭐⭐⭐ |
| **Project** | `04-BoundedBlockingQueue/BoundedBlockingQueueWithSemaphore.csproj` |
| **Prereqs** | Lab 03 (see the library version first) |

## 1. Concept

This lab rebuilds what `BlockingCollection` does, using only low-level primitives. It's the classic LeetCode 1188 problem. You need two kinds of coordination:
- **Mutual exclusion**, so the internal queue isn't corrupted. Use a `lock`.
- **Condition signalling**: wait while full, and wait while empty. Use two counting semaphores, or `Monitor.Wait`/`Monitor.PulseAll`.

**Key ideas**
- The `slots` semaphore starts at `capacity` and the `items` semaphore starts at `0`.
- Take the semaphore *outside* the lock, or you deadlock.
- The order of operations is: wait on a semaphore, lock, mutate, unlock, release the other semaphore.

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `SemaphoreSlim(initial)` / `Wait()` / `Release()` | `System.Threading` | Counting semaphore | ✅ |
| `lock` (`Monitor.Enter/Exit`) | `System.Threading` | Mutual exclusion | ✅ |
| `Queue<T>` | `System.Collections.Generic` | Non-thread-safe backing store | ✅ |
| `Monitor.Wait` / `Monitor.PulseAll` | `System.Threading` | Condition-variable alternative | ⬜ |
| `SemaphoreSlim.WaitAsync()` | `System.Threading` | Async (non-blocking) wait | ⬜ |
| `Thread` / `Task.Run` | | Producers and consumers | ✅ |

Docs: [SemaphoreSlim](https://learn.microsoft.com/dotnet/api/system.threading.semaphoreslim) · [Monitor.Wait](https://learn.microsoft.com/dotnet/api/system.threading.monitor.wait)

## 3. What the code does

The program reads LeetCode-style operations and arguments from stdin, creates the queue, and runs each `enqueue`/`dequeue` through `Task.Run`. `BoundedBlockingQueue` uses an enqueue semaphore (capacity), a dequeue semaphore (0), and a `lock` around a `Queue<int>`.

## 4. How to run

```bash
cd 04-BoundedBlockingQueue
dotnet run
```

Example input:

```
3
4
"BoundedBlockingQueue","enqueue","enqueue","enqueue","dequeue","dequeue","dequeue","enqueue"
3,1,0,2,,,,3
```

Expected output: `Output: [1,0,2]`

## 5. Things to try

- [ ] Actually run the producers and consumers **concurrently**, on N producer and M consumer threads, instead of awaiting each operation in sequence.
- [ ] Re-implement with `Monitor.Wait`/`PulseAll`, using a single lock and no semaphores. Why must it be `while (full) Wait()` rather than `if`?
- [ ] Move `enqueueSemaphore.Wait()` *inside* the lock and reproduce the deadlock.
- [ ] Add `EnqueueAsync`/`DequeueAsync` using `WaitAsync` and a `CancellationToken`.
- [ ] Stress test it: 8 producers × 10k items and 8 consumers. Assert that every item is seen exactly once and that `size()` never exceeds the capacity.
- [ ] Benchmark it against `BlockingCollection<int>` and a bounded `Channel<int>`.

## 6. Observations & gotchas

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] Each operation is `await`ed in sequence, so the queue never sees real contention, and the producer/consumer thread counts are read but unused.
- [ ] A `dequeue` on an empty queue (when ops are run in sequence) blocks forever.
- [ ] The `buffer` array field is unused.
- [ ] Nullable warnings on `Console.ReadLine()` and `queue = null`.

## 8. Further reading

- LeetCode 1188 — Design Bounded Blocking Queue
- Joseph Albahari, *Threading in C#*, the "Signaling with Wait and Pulse" chapter
