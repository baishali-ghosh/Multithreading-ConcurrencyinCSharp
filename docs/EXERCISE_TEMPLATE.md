# Lab NN — <Exercise Name>

> Copy this file to `NN-<LabName>/README.md` when starting a new lab, where `NN` is the lab number (zero-padded, e.g. `18-Channels`), then add a row to [INDEX.md](../INDEX.md).

| | |
|---|---|
| **Status** | ⬜ Not started · 🧪 Draft · 🟡 In progress · ✅ Done (pick one) |
| **Track** | Threads · Synchronization · TPL · async/await · Collections · Patterns · I/O |
| **Difficulty** | ⭐ / ⭐⭐ / ⭐⭐⭐ |
| **Project** | `NN-<LabName>/<Project>.csproj` |
| **Prereqs** | Labs that should be done first |

## 1. Concept

One or two paragraphs: what problem does this concept solve, and when would you reach for it?

**Key ideas**
- …
- …

**Mental model / diagram** (optional)

```
producer ──► [ bounded buffer ] ──► consumer
```

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `Thread.Start()` | `System.Threading` | … | ✅ |
| `…` | | | ⬜ |

Docs: link to the Microsoft Learn page(s).

## 3. What the code does

Short walkthrough of `Program.cs`, the important types/methods, and expected output.

## 4. How to run

```bash
cd NN-<LabName>
dotnet run
```

Inputs / arguments / external dependencies (database, browser, ports):
- …

Sample output:

```
…
```

## 5. Things to try

Experiments that break, stretch, or measure the code. Tick them off as you go.

- [ ] **Break it:** remove the lock / sync primitive and observe the failure.
- [ ] **Measure it:** time it with `Stopwatch`, vary thread/task counts.
- [ ] **Swap it:** re-implement with an alternative primitive and compare.
- [ ] **Edge case:** cancellation, exceptions, empty/full conditions.
- [ ] **Stretch:** …

## 6. Observations & gotchas

Write down what actually happened when you ran the experiments: surprises, bugs found, numbers measured.

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] …

## 8. Further reading

- …
