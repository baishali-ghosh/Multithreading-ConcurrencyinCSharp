# Lab 07 — Task Parallel Library basics & the ThreadPool

| | |
|---|---|
| **Status** | 🧪 Draft |
| **Track** | TPL |
| **Difficulty** | ⭐ |
| **Project** | `07-TPL/TPL.csproj` |
| **Prereqs** | Lab 01 |

## 1. Concept

A `Task` is a *promise of work*, not a thread. `Task.Run` queues work to the **ThreadPool**, which reuses a set of worker threads and grows it with a hill-climbing algorithm. Tasks add composition (`WhenAll`, continuations), exception propagation, and cancellation on top of raw threads.

**Key ideas**
- `Task.Run` means "run this on the thread pool". It doesn't create a thread.
- `Task.WaitAll` / `.Wait()` / `.Result` **block** the caller. `await` doesn't.
- The pool has worker threads (CPU work) and I/O completion-port threads.
- Blocking pool threads (`Task.Delay(1000).Wait()`) causes **thread-pool starvation** under load.

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `Task.Run(Action)` | `System.Threading.Tasks` | Queue work to the pool | ✅ |
| `Task.WaitAll(...)` | | Block until all finish | ✅ |
| `ThreadPool.GetAvailableThreads` | `System.Threading` | Inspect pool capacity | ✅ |
| `ThreadPool.GetMinThreads` / `SetMinThreads` | | Tune pool injection | ⬜ |
| `ThreadPool.ThreadCount` / `PendingWorkItemCount` | | Live pool stats | ⬜ |
| `Task.WhenAll` / `WhenAny` | | Non-blocking composition | ⬜ |
| `ContinueWith` | | Continuations | ⬜ |
| `Task.Factory.StartNew(..., TaskCreationOptions.LongRunning)` | | Dedicated thread | ⬜ |
| `AggregateException` | `System` | Multiple failures | ⬜ |

Docs: [Task-based asynchronous programming](https://learn.microsoft.com/dotnet/standard/parallel-programming/task-based-asynchronous-programming)

## 3. What the code does

The program runs two tasks: one prints a string and the other "works" for 1 s while blocking its thread. It waits for both, then prints how many worker and IOCP threads are available.

## 4. How to run

```bash
cd 07-TPL
dotnet run
```

## 5. Things to try

- [ ] Start 100 tasks that each do `Task.Delay(1000).Wait()`. Time it and watch `ThreadPool.ThreadCount` grow slowly, which is starvation.
- [ ] Repeat with `await Task.Delay(1000)` and compare.
- [ ] Call `ThreadPool.SetMinThreads(200, 200)` and repeat the blocking test.
- [ ] Throw inside a task. What do `WaitAll` and `await Task.WhenAll` surface (`AggregateException` versus the first exception)?
- [ ] Chain work with `ContinueWith` and then with `await`, and compare readability.
- [ ] Compare `Task.Run` with `TaskCreationOptions.LongRunning` for a 10 s CPU loop.

## 6. Observations & gotchas

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] Rename the placeholder `Action x` printing `"Sdd"` to something meaningful.
- [ ] Add the starvation experiment as a menu option.

## 8. Further reading

- [The managed thread pool](https://learn.microsoft.com/dotnet/standard/threading/the-managed-thread-pool)
- [Debug ThreadPool starvation](https://learn.microsoft.com/dotnet/core/diagnostics/debug-threadpool-starvation)
