# Lab 09 — ValueTask vs Task

| | |
|---|---|
| **Status** | ✅ Done |
| **Track** | async/await · Performance |
| **Difficulty** | ⭐⭐ |
| **Project** | `09-ValueTask/ValueTask.csproj` |
| **Prereqs** | Lab 07 |

## 1. Concept

`Task<T>` is a class, so every async method that returns one allocates, even when the result is already known (a cache hit, a buffered read). `ValueTask<T>` is a **struct** that can hold either the result directly or a `Task`/`IValueTaskSource`, which removes the allocation on the synchronous fast path.

**Key ideas**
- Use `ValueTask` when the method *usually* completes synchronously and it's on a hot path.
- A `ValueTask` must be awaited **once**. Don't await it twice, `.Result` it before it completes, or `WhenAll` it without calling `.AsTask()`.
- `Task<T>` remains the right default. `ValueTask` is an optimisation.

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `ValueTask<T>(T result)` | `System.Threading.Tasks` | Synchronous result without allocation | ✅ |
| `async ValueTask<T>` method | | Async path | ✅ |
| `ValueTask<T>.AsTask()` | | Convert for multi-await or `WhenAll` | ⬜ |
| `ValueTask<T>.IsCompletedSuccessfully` | | Check the fast path | ⬜ |
| `Task.FromResult(T)` | | The `Task` equivalent (allocates, except for some cached values) | ⬜ |
| `IValueTaskSource<T>` / `ManualResetValueTaskSourceCore<T>` | `System.Threading.Tasks.Sources` | Pooled async completions | ⬜ |

Docs: [Understanding the Whys, Whats, and Whens of ValueTask](https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/)

## 3. What the code does

`GetAsyncValue(isReady)` returns `new ValueTask<int>(45)` synchronously when the value is ready. Otherwise it awaits `MethodAsync()`, which returns `13` after 1 s.

## 4. How to run

```bash
cd 09-ValueTask
dotnet run
```

## 5. Things to try

- [ ] Benchmark 1M calls of a cached path returning `Task<int>` versus `ValueTask<int>` with **BenchmarkDotNet** and `[MemoryDiagnoser]`.
- [ ] Await the same `ValueTask` twice and observe what happens.
- [ ] Use `Task.WhenAll` over several `ValueTask`s (it needs `.AsTask()`).
- [ ] Build a small cache (`ConcurrentDictionary`) whose `GetAsync` returns a `ValueTask`.
- [ ] Stretch: implement a reusable awaitable with `ManualResetValueTaskSourceCore<T>`.

## 6. Observations & gotchas

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] A comment says "Should return 42" but the code returns `45`.
- [ ] There's a stray `;;` and a leftover `"Hello, World!"`.

## 8. Further reading

- [ValueTask<TResult>](https://learn.microsoft.com/dotnet/api/system.threading.tasks.valuetask-1)
