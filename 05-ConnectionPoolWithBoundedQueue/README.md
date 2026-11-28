# Lab 05 — Connection Pool with a Bounded Queue

| | |
|---|---|
| **Status** | 🟡 In progress |
| **Track** | Patterns / Resource management |
| **Difficulty** | ⭐⭐⭐ |
| **Project** | `05-ConnectionPoolWithBoundedQueue/ConnectionPoolWithBoundedQueue.csproj` |
| **Prereqs** | Labs 03–04 |

## 1. Concept

A **resource pool** keeps a fixed number of expensive objects, such as DB connections, and lends them out. Callers wait when every object is in use. This caps the load on the downstream system and saves the cost of creating the object each time. The pool is a bounded producer–consumer queue in which items are *returned* rather than consumed.

**Key ideas**
- Pool size is a throttle. Too small causes queuing latency, and too large overloads the downstream system (MySQL defaults to `max_connections = 151`).
- Pre-warming (opening connections up front) avoids a thundering herd of first-time opens.
- Always return the resource with `try/finally`, or the pool leaks dry.
- Blocking `Take()` inside `async` code wastes thread-pool threads. Prefer an async wait.

See also [CONNECTION_POOL_APPLICATIONS.md](CONNECTION_POOL_APPLICATIONS.md).

## 2. Core library APIs

| Type / Method | Namespace | What it does | Used in this lab? |
|---|---|---|---|
| `BlockingCollection<T>(ConcurrentQueue<T>, bound)` | `System.Collections.Concurrent` | Pool storage plus blocking take | ✅ |
| `Take()` / `Add()` | | Borrow and return | ✅ |
| `Task.Run` / `Task.WhenAll` | `System.Threading.Tasks` | Simulate many clients | ✅ |
| `Stopwatch` | `System.Diagnostics` | Benchmark | ✅ |
| `MySqlConnection.OpenAsync` / `MySqlCommand.ExecuteNonQueryAsync` | `MySqlConnector` | Real DB work | ✅ |
| `SemaphoreSlim.WaitAsync(timeout, token)` | `System.Threading` | Async, cancellable throttle | ⬜ |
| `Channel.CreateBounded<T>` | `System.Threading.Channels` | Async pool storage | ⬜ |
| `ObjectPool<T>` | `Microsoft.Extensions.ObjectPool` | Library pool | ⬜ |

## 3. What the code does

The program offers four modes:
1. **Simulated pool**: `SimulatedConnection` with a 1 s fake `DoWork`.
2. **Real pool**: pre-warmed `DbConnection`s against local MySQL.
3. **Benchmark without a pool**: 1000 concurrent `MySqlConnection`s, left open to hit the `max_connections` limit.
4. **Benchmark with a pool**: 250 operations sharing a pool of 4 connections.

## 4. How to run

```bash
cd 05-ConnectionPoolWithBoundedQueue
dotnet run
```

Modes 2–4 need a local **MySQL** on `localhost:3306` with database `baishali_test` and user `root` without a password. Change `connectionString` in `Program.cs` to suit your setup. One way to get a database:

```bash
docker run -d --name mysql -p 3306:3306 -e MYSQL_ALLOW_EMPTY_PASSWORD=yes -e MYSQL_DATABASE=baishali_test mysql:8
```

## 5. Things to try

- [ ] Mode 3: find the exact number of concurrent connections at which MySQL starts refusing (`Too many connections`).
- [ ] Mode 4: vary `poolSize` (1, 4, 16, 64) and plot total time against pool size.
- [ ] Replace the blocking `Take()` with `SemaphoreSlim.WaitAsync` plus a `ConcurrentBag`, and compare thread-pool thread counts.
- [ ] Add a borrow timeout (`TryTake(out c, timeout)`) and report how many callers time out.
- [ ] Return connections through an `IAsyncDisposable` lease (`await using var lease = await pool.RentAsync()`).
- [ ] Compare it with ADO.NET's built-in pooling (`Pooling=true;Maximum Pool Size=N`).

## 6. Observations & gotchas

| Date | Experiment | Result / Learning |
|---|---|---|
| | | |

## 7. Known issues / TODO

- [ ] **Mode 1 hangs**: `InitializeAsync()` isn't called for the simulated pool, so the pool stays empty and `Take()` blocks forever.
- [ ] `connection.DoWork(i)` captures the loop variable `i` instead of `taskId`.
- [ ] `GetConnectionAsync`/`ReleaseConnectionAsync` are `async` but contain no `await` (they block synchronously). This causes compiler warning CS1998.
- [ ] Mode 3 never closes connections. That's intentional, to show the breakage, but it leaks.
- [ ] The "Average time per connection" label says `s` but the value is in ms.

## 8. Further reading

- [SQL Server connection pooling (ADO.NET)](https://learn.microsoft.com/dotnet/framework/data/adonet/sql-server-connection-pooling)
- [Object reuse with ObjectPool in ASP.NET Core](https://learn.microsoft.com/aspnet/core/performance/objectpool)
