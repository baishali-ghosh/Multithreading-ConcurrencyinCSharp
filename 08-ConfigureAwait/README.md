# Lab 08 — SynchronizationContext & ConfigureAwait

| | |
|---|---|
| **Status** | 🧪 Draft |
| **Track** | async/await |
| **Difficulty** | ⭐⭐ |
| **Project** | `08-ConfigureAwait/ConfigureAwait.csproj` |
| **Prereqs** | Lab 07 |

## 1. Concept

When an `await` completes, the continuation is posted back to the captured **`SynchronizationContext`**, if one exists. UI apps (WPF, WinForms, MAUI) and legacy ASP.NET have one, so the code resumes on the UI or request thread. Console apps and ASP.NET Core don't. `ConfigureAwait(false)` tells the awaiter **not** to capture the context. Library code should use it, both to avoid needless context hops and to avoid the classic `.Result` deadlock.

**Key ideas**
- In a console app `SynchronizationContext.Current` is `null`, so continuations run on any thread-pool thread.
- Deadlock recipe: a single-threaded context, plus `.Result`/`.Wait()`, plus an `await` that captures the context.
- `ConfigureAwait(false)` affects *only* that one await.
- .NET 8 adds `ConfigureAwaitOptions` (`ForceYielding`, `SuppressThrowing`).

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `SynchronizationContext.Current` | `System.Threading` | The ambient context | ✅ |
| `Environment.CurrentManagedThreadId` | `System` | Shows the thread hop | ✅ |
| `Task.ConfigureAwait(bool)` | `System.Threading.Tasks` | Opt out of context capture | ⬜ |
| `Task.ConfigureAwait(ConfigureAwaitOptions)` | | .NET 8 options | ⬜ |
| `SynchronizationContext.SetSynchronizationContext` | | Install a custom context | ⬜ |
| `TaskScheduler.Current` | | The other thing `await` captures | ⬜ |

Docs: [ConfigureAwait FAQ](https://devblogs.microsoft.com/dotnet/configureawait-faq/)

## 3. What the code does

The program prints whether a `SynchronizationContext` exists, before and after an `await Task.Delay(1000)`, and the thread id inside the async method. In a console app the context is `null` both times.

## 4. How to run

```bash
cd 08-ConfigureAwait
dotnet run
```

## 5. Things to try

- [ ] Print the thread id before and after each `await`. Does it change?
- [ ] Write a tiny single-threaded `SynchronizationContext` (a `BlockingCollection` work queue plus a pump loop) and install it.
- [ ] Inside that context, reproduce the **`.Result` deadlock**.
- [ ] Fix the deadlock with `ConfigureAwait(false)` in the inner method, then fix it properly with async all the way.
- [ ] Try `await task.ConfigureAwait(ConfigureAwaitOptions.ForceYielding)` and `SuppressThrowing`.

## 6. Observations & gotchas

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] The lab doesn't call `ConfigureAwait` yet. Add the custom-context deadlock demo.

## 8. Further reading

- Stephen Cleary, [Don't Block on Async Code](https://blog.stephencleary.com/2012/07/dont-block-on-async-code.html)
- [Parallel Computing: It's All About the SynchronizationContext](https://learn.microsoft.com/archive/msdn-magazine/2011/february/msdn-magazine-parallel-computing-it-s-all-about-the-synchronizationcontext)
