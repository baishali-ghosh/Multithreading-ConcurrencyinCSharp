# Lab 10 — Immutable Collections for thread safety

| | |
|---|---|
| **Status** | 🟡 In progress |
| **Track** | Collections |
| **Difficulty** | ⭐⭐ |
| **Project** | `10-ImmutableCollections/ImmutableCollections.csproj` |
| **Prereqs** | Labs 01–02 |

## 1. Concept

An immutable collection never changes. Every "mutation" returns a *new* instance that shares structure with the old one. Readers can therefore enumerate a snapshot safely without a lock. **However**, the *field* that holds the latest version is still shared mutable state: `_stack = _stack.Push(x)` is a read-modify-write, so concurrent writers can lose updates. The fix is an atomic compare-and-swap.

**Key ideas**
- Immutable means snapshot isolation for readers.
- Writers still need atomicity: use `ImmutableInterlocked` or `Interlocked.CompareExchange` in a retry loop.
- Compare with a mutable `Stack<T>`, which can corrupt its state or throw under concurrent writes without a `lock`.

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `ImmutableStack<T>.Empty` / `Push` / `Pop` / `Peek` | `System.Collections.Immutable` | Persistent stack | ✅ |
| `Stack<T>` + `lock` | `System.Collections.Generic` | Mutable comparison | ✅ (lock commented out) |
| `Parallel.Invoke` | `System.Threading.Tasks` | Run actions concurrently | ✅ |
| `ImmutableInterlocked.Push` / `TryPop` | `System.Collections.Immutable` | Atomic update of the field | ⬜ |
| `Interlocked.CompareExchange` | `System.Threading` | Hand-rolled CAS loop | ⬜ |
| `ConcurrentStack<T>` | `System.Collections.Concurrent` | Lock-free mutable alternative | ⬜ |
| `ImmutableList` / `ImmutableDictionary` + builders | `System.Collections.Immutable` | Other shapes, batch edits | ⬜ |

Docs: [System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable)

## 3. What the code does

A "text editor" pushes three strings concurrently, then undoes twice concurrently, using `ImmutableTextEditor` (an immutable stack). `MutableStack` is the `Stack<T>` version, with its lock commented out.

## 4. How to run

```bash
cd 10-ImmutableCollections
dotnet run
```

To switch implementations, swap the commented line in `Program.cs`.

## 5. Things to try

- [ ] Scale the run to 10,000 parallel `Push`es and count the final size. Are updates lost?
- [ ] Fix the lost updates with `ImmutableInterlocked.Push(ref _editorStack, text)` and `TryPop`.
- [ ] Write the same fix by hand with an `Interlocked.CompareExchange` retry loop.
- [ ] Run the mutable version without the lock at scale, and look for exceptions and a wrong count. Then restore the lock.
- [ ] Benchmark the immutable+CAS version, `Stack`+`lock`, and `ConcurrentStack`.
- [ ] Use `ImmutableList<T>.Builder` for bulk edits and compare the allocations.

## 6. Observations & gotchas

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] `_editorStack = _editorStack.Push(text)` isn't atomic, so the lab currently has a race (lost updates) to demonstrate and then fix.
- [ ] The class in `Program.cs` is named `MutableTextEditor` but uses the immutable editor. Rename it.

## 8. Further reading

- [ImmutableInterlocked](https://learn.microsoft.com/dotnet/api/system.collections.immutable.immutableinterlocked)
