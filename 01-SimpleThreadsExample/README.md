# Lab 01 — Simple Threads

| | |
|---|---|
| **Status** | ✅ Done |
| **Track** | Threads |
| **Difficulty** | ⭐ |
| **Project** | `01-SimpleThreadsExample/ConsoleApp1.csproj` |
| **Prereqs** | None |

## 1. Concept

A `Thread` is the lowest-level unit of concurrent execution in .NET. Each dedicated thread has its own stack and is scheduled by the OS, so two threads running the same method interleave in an unpredictable order.

**Key ideas**
- Creating a thread doesn't run it. Calling `Start()` does.
- The OS scheduler decides the interleaving, so output order is **non-deterministic**.
- Foreground threads keep the process alive. Background threads (`IsBackground = true`) don't.
- `ManagedThreadId` identifies which thread is running a piece of code.

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `new Thread(ThreadStart)` | `System.Threading` | Creates a dedicated OS thread | ✅ |
| `Thread.Start()` | `System.Threading` | Schedules the thread to run | ✅ |
| `Thread.CurrentThread.ManagedThreadId` / `Environment.CurrentManagedThreadId` | `System.Threading` / `System` | Id of the current managed thread | ✅ |
| `Thread.Join()` | `System.Threading` | Blocks until the thread finishes | ⬜ |
| `Thread.IsBackground` | `System.Threading` | Background vs foreground thread | ⬜ |
| `Thread.Sleep(ms)` | `System.Threading` | Gives up the CPU for a while | ⬜ |
| `ParameterizedThreadStart` | `System.Threading` | Passes state into a thread | ⬜ |

Docs: [Using threads and threading](https://learn.microsoft.com/dotnet/standard/threading/using-threads-and-threading)

## 3. What the code does

`PrintThreadId.cs` starts two threads that both run `WriteThreadId()`, which prints `<threadId>:<i>` for `i = 0..99`. The main thread then blocks on `Console.ReadLine()`. In the output, lines from the two thread ids are interleaved.

## 4. How to run

```bash
cd 01-SimpleThreadsExample
dotnet run
```

Press **Enter** to exit.

## 5. Things to try

- [ ] Run it several times and compare the interleaving between runs.
- [ ] Replace `Console.ReadLine()` with `thread1.Join(); thread2.Join();`.
- [ ] Set `IsBackground = true` on both threads and remove the `ReadLine`/`Join`. What happens to the output?
- [ ] Add a shared `int counter` that both threads increment 1,000,000 times. Is the final value 2,000,000? (Preview of Lab: Interlocked / lock.)
- [ ] Pass the loop count as a parameter using a lambda or `ParameterizedThreadStart`.
- [ ] Start 1,000 threads and measure the time and memory, then compare with `Task.Run` (preview of the TPL lab).

## 6. Observations & gotchas

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] Remove the leftover `"Hello, World!"` template line.

## 8. Further reading

- [Thread class](https://learn.microsoft.com/dotnet/api/system.threading.thread)
- [Foreground and background threads](https://learn.microsoft.com/dotnet/standard/threading/foreground-and-background-threads)
