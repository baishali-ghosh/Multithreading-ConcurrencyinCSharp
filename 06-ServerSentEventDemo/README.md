# Lab 06 — Server-Sent Events (async I/O server)

| | |
|---|---|
| **Status** | ✅ Done |
| **Track** | async/await · I/O |
| **Difficulty** | ⭐⭐ |
| **Project** | `06-ServerSentEventDemo/ServerSentEventDemo.csproj` |
| **Prereqs** | async/await basics |

## 1. Concept

An I/O-bound server shouldn't hold a thread per connection while it waits. With `async`/`await`, the thread goes back to the pool during every `await` (network write, delay), so a few threads can serve many long-lived connections. **SSE** is a simple one-way stream from the server: an HTTP response with `Content-Type: text/event-stream` that stays open while the server keeps writing `event:`/`data:` lines.

**Key ideas**
- Fire-and-forget per client (`_ = HandleClientAsync(...)`) keeps the accept loop free.
- Use `CancellationTokenSource(TimeSpan)` for timeouts, and pass the token into `Task.Delay`.
- Flush after each event, or the client sees nothing until the buffer fills.

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `HttpListener` / `GetContextAsync()` | `System.Net` | Minimal HTTP server | ✅ |
| `StreamWriter.WriteLineAsync` / `FlushAsync` | `System.IO` | Async writes | ✅ |
| `CancellationTokenSource(TimeSpan)` | `System.Threading` | Timeout | ✅ |
| `Task.Delay(ms, token)` | `System.Threading.Tasks` | Cancellable wait | ✅ |
| `OperationCanceledException` | `System` | Cancellation signal | ✅ |
| `IAsyncEnumerable<T>` + `await foreach` | `System.Collections.Generic` | Natural model for event streams | ⬜ |
| ASP.NET Core `Results.ServerSentEvents` (.NET 10) | `Microsoft.AspNetCore.Http` | Built-in SSE | ⬜ |

## 3. What the code does

The program listens on `http://localhost:5000/`. For each client it streams 10 "deployment step" events, 2 s apart, followed by a `complete` event. Pass `timeout` to cancel each stream after 10 s. `index.html` is an `EventSource` client.

## 4. How to run

```bash
cd 06-ServerSentEventDemo
dotnet run
```

To run with the simulated timeout:

```bash
dotnet run -- timeout
```

Then open `index.html` in a browser, or run:

```bash
curl -N http://localhost:5000/
```

## 5. Things to try

- [ ] Open 50 `curl -N` clients at once and watch the process's thread count (`dotnet-counters monitor`).
- [ ] Swap `await Task.Delay` for `Thread.Sleep` and repeat the 50-client test. What happens to throughput?
- [ ] Detect a client disconnect (catch the write `IOException`) and log it.
- [ ] Refactor the event source into an `IAsyncEnumerable<string>`.
- [ ] Add an `id:` field plus `Last-Event-ID` resume support.
- [ ] Port it to ASP.NET Core minimal APIs.

## 6. Observations & gotchas

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] The `CancellationTokenSource` isn't disposed.
- [ ] Fire-and-forget hides exceptions. Consider tracking the tasks.

## 8. Further reading

- [MDN: Using server-sent events](https://developer.mozilla.org/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [Cancellation in managed threads](https://learn.microsoft.com/dotnet/standard/threading/cancellation-in-managed-threads)
