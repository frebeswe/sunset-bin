# I/O threads

This document describes how the server moves network work off the engine thread: what a statement costs and which
parts of it can move, the rules that the design keeps, the threads and what each owns, the hand-over between them,
what moved out of the engine thread, how one code path serves both no threads and many, how Mbed TLS is made safe for
threads, the setting, and the measurements. It ends with the decisions, what was left out and how it is tested.
Running long reads beside the engine thread is described in `docs/parallel-readers.md`, and the server as a whole in
`docs/remote.md`.

## 1. Purpose: what a statement costs

Without I/O threads the server is one thread: it accepts, runs the TLS handshakes, decrypts, reads HTTP and JSON,
parses SQL, runs the statement, writes the JSON of the answer and encrypts it. Instructions in the server for one
`SELECT` of one row by primary key:

| Work | Plain HTTP | TLS | Can run outside the engine thread? |
|---|---|---|---|
| TLS read and write (records, AES-GCM) | 0 | 22 000 | yes |
| HTTP reading and the header of the answer | 8 000 | 8 000 | yes |
| JSON of the request, `read_exec_args` | 5 000 | 5 000 | yes (reads no shared state) |
| SQL: lexer and parser | 9 500 | 9 500 | yes (pure) |
| Session, locks, binding, the engine | 11 000 | 11 000 | **no** |
| JSON of the answer (`result_to_json`) | 6 500 | 6 500 | yes, if the result is handed over |
| Glue, log, answer queue | about 9 000 | about 9 000 | partly |
| **Total** | about 49 000 | about 71 000 | |

Not in the table is a **TLS handshake** (ECDHE and a signature): about **0.8 ms for the server** and 1.2 ms for the client,
for TLS 1.3 and 1.2 alike (`make bench-threads`, a laptop under WSL2, release build). That is about fifty small
statements, and in one thread it stops every other client while it runs: a hundred clients that connect at once would
stall the whole server for about 80 ms, the largest single stall that it has.

**The cost of a hand-over** between threads is the sleeping and waking, not the hand-over itself. Handing a request to
another thread and getting the answer back, with the engine thread asleep on a condition and the I/O thread asleep in
`poll`, takes **about 52 to 55 µs**, three times the work of the statement. If both sides spin for a while before they
sleep and a side wakes the other only when it sleeps, it takes **about 0.1 µs** (section 3.1).

If everything that can move does, about 16 000 instructions are left for the engine thread, against 49 000 or 71 000.

## 2. Rules

- **A small install is not touched.** `io-threads = 0` (the default) is one thread, with no queue, no locks and no extra
  wake-ups. A single client must not get slower.
- **The same answers.** The setting changes speed, never what an answer says or in which order the statements of one
  connection run. The same tests run in both modes.
- **One binary, set in `server.conf`**, like the other settings of the server. No build option.
- **The engine stays one thread** for changes, and needs no locking. Only what does not touch the engine moves out.
- **No unbounded growth.** A connection has at most one request in flight, so the queue between the threads never holds
  more than `max-connections` jobs.
- **An honest ceiling.** Writes are limited by the disk or by group commit, not by these threads, and one engine thread
  still runs every change.

## 3. The threads and what each owns

```
 clients ──TLS/HTTP──▶ I/O thread 1 ─┐                     ┌─▶ I/O thread 1 ──▶ clients
 clients ──TLS/HTTP──▶ I/O thread 2 ─┼─▶ job queue ─▶ ENGINE THREAD ─▶ answers ─┼─▶ I/O thread 2 ──▶ clients
 listener ───────────▶ I/O thread 1 ─┘     (one, FIFO)   sessions, locks,       └─▶ ...
   (accepts, admission)                                   engine, group commit
```

**The engine thread** (the main thread, which calls `server_step`) owns the engine, the API (sessions, tokens, clients,
locks), the parked requests, group commit and `api_tick`. It never touches a socket, a connection or a TLS object. It
takes the jobs in the order in which they came.

**The I/O threads** (`io-threads` of them, each with its own `poll` loop): a connection lives in exactly one I/O thread
from accept to close. That thread owns its socket, its TLS state, its input and output buffers and its timers (header
time, idle time, handshake time). It does the handshake, decrypts, reads the HTTP request with `http_parse`, prepares
the statement (section 4), and writes and encrypts the answers.

**Accepting.** The listener is polled by the first I/O thread. It does the admission control: the count of connections
in all and from each address, shared by all threads (`IoShared`), with 429 for a connection that is refused. It hands
each new socket to the I/O threads in turn, through the link. A thread that sleeps in `poll` is woken through a wake-up
pipe (`plat_wake`: a self-pipe on POSIX, a loopback pair on Windows). The number of a connection has the index of its
thread in its top byte, so that an answer finds its way, and a counter, so that the number of a closed connection is
never reused.

### 3.1 The job and the answer

These are the only things that cross between threads (`src/link.c`):

- **A job** (I/O thread to engine thread): the bytes of the request, head and body, copied, so that the job owns them
  (`http_request_rebase` points the parsed request into the copy, and the input buffer of the connection is free at
  once); the parsed `HttpRequest`; the prepared statement (section 4); the peer address; the certificate fingerprint; the
  number of the connection; and the time of arrival.
- **An answer** (engine thread to I/O thread): the status, the body, the extra headers, whether to close, and what the
  log line needs. The I/O thread formats the HTTP header, encrypts and writes.
- **An abandon** (I/O thread to engine thread): the client of a parked job has gone (`api_abandon`).

The events (jobs and abandons) go into one list under a mutex, and the engine thread waits for them on a condition. For
each I/O thread there is a list of answers and a list of new sockets, each under a mutex, a wake-up pipe, and the flags
`asleep` and `kicked`. **A side is woken only when it sleeps**: an I/O thread calls `link_io_prepare_sleep` just before
`plat_poll`, which marks it as asleep and looks once more whether something came, and a poster wakes it through the
pipe only if it is marked; a poster signals the engine thread only if it sleeps. **A thread that has just been busy
spins for 50 µs before it sleeps** (`LINK_SPIN_US`), so that under load nobody sleeps and a hand-over costs a fraction of
a microsecond instead of 50; a server with little to do sleeps at once and burns no processor. The spinning is what makes
the threads pay at all: without it every statement would cost three times as much.

The engine thread takes all waiting jobs at once, runs them in order, and hands the answers back to each I/O thread in
one batch (`link_flush_answers`: one lock and at most one wake-up for each I/O thread, not one for each statement). It
sleeps with a timeout that is the next of: a parked request's deadline, the end of the group-commit window, and the next
`api_tick`.

### 3.2 Parked requests and group commit

- A statement that has to wait for a lock stays in the engine thread's list of parked jobs (it holds the job, not a
  connection). It is tried again, in order of arrival, whenever something may have changed. If the client goes away, the
  I/O thread sends an abandon.
- Group commit: the engine thread keeps the finished answers of writes in its own list, calls `sunset_flush` once when
  the window ends, and then hands them over. A connection whose request waits, for a lock or for the sync of the disk, is
  watched for a close; a client that closes while its answer is held makes the answer unwanted, and it is forgotten.

### 3.3 Settings that change online

What an I/O thread needs (the HTTP limits, the timeouts, the connection limits) is read from a copy that the engine
thread replaces under a mutex when a number is changed online (`SET SERVER`); each I/O thread copies it at the start of
a turn when its version number has changed. The API's own limits stay with the engine thread.

### 3.4 Stopping

On `SHUTDOWN` or a signal, the engine thread sets `stopping`, answers the parked jobs with 503, flushes, and asks the
I/O threads to stop (a flag and a kick). It waits until every I/O thread has seen the stop and written what it had, and
no job or answer is on its way, or two seconds have passed. `server_close` then ends the threads and joins them. The
sequence and the messages are those of the server with no threads.

## 4. What moved out of the engine thread

Everything up to and including the parsing of the statement runs on the I/O thread:

- **Sockets, TLS and HTTP** (section 3).
- **The request**: `api_prepare` (`src/api.c`) reads the JSON of a request to execute, checks its fields, finds out
  whether the text holds one statement, and parses it. The I/O thread calls it when it makes the job (`post_request` in
  `src/netio.c`), and the job carries the result (`Job.prep`, an `ApiPrepared`). The engine thread
  (`api_handle_prepared`) then only looks up the session, checks that it is not busy, and runs the statement. The same
  function serves `io-threads = 0` (the call is made when the job is made, on the one thread) and the tests
  (`api_handle` prepares the request itself when it is given none).
  - **The order of the answers is unchanged.** What was wrong with the body is kept in the prepared request and told
    after the session is looked up: 404 `no_session` and 409 `session_busy` come before 400.
  - **Limits:** `api_prepare` reads two numbers of the configuration (the default and the longest lock timeout) through
    atomics (`ApiLimits`), which `api_set_config` updates; nothing else is shared.
  - **A stranger gets little of an I/O thread.** A body longer than 16 KiB is not prepared there: the engine thread does
    it after the token has been checked. A shorter body costs about 10 µs of an I/O thread, not much more than reading it.
  - **A request that waits for a lock** keeps its prepared request, but a parsed statement is used once (binding the
    parameters changes it), so a retry parses the text again.

The JSON of the answer is made on the engine thread for short statements; a long read makes its answer on its reader
thread (`docs/parallel-readers.md`, section 3.2). Moving the answer of short statements to the I/O threads was tried and
measured, and left out (section 10).

## 5. One code path for 0 and N threads

`io-threads = 0` is not a second implementation. The I/O part and the engine part talk through the same job and answer
lists in both cases; with no threads the hand-over is a direct call on the same thread, with no lock taken and no
wake-up (`link_new(nio, false)`). The whole test suite therefore checks the split, and turning threads on changes who
runs each side, not what it does.

| File | Side | What |
|---|---|---|
| `src/netio.c`, `netio.h` | I/O | the listener, the connections (reading, waiting, writing), TLS, `http_parse`, `api_prepare`, writing, the timers of connections, the limits of accepting |
| `src/server.c` | engine | the API, dispatching, parked jobs, group commit, `api_tick`, stopping; the public interface (`server_start`, `server_step`, ...) |
| `src/link.c`, `link.h` | between | `Job`, `Answer`, the list of events (jobs and abandons, in order) and the lists of answers |
| `src/serverlog.c`, `serverlog.h` | both | the log lines, one call each |

The I/O side is not called `io.c`: with `-Isrc`, a file of that name would hide the system `<io.h>` that the `dirent.h`
of MinGW includes.

`server_step` runs one turn of both: the I/O side waits, accepts, writes, reads and posts jobs; the engine side runs them
in order and posts answers; the I/O side writes them; then come the pipelined requests behind them (up to eight rounds),
the timers of both sides, the retry of parked requests, the end of a group-commit window, and the sweep of closed
connections. With threads, the engine thread runs `server_step` the same way but waits for jobs on the link instead of
for sockets.

**What is safe on an I/O thread.** The lexer, the parser, the JSON, the HTTP and the result-to-JSON code have no mutable
globals (the cache of the date in `src/http.c` is per thread). The values that sunset makes (`src/gen.c`) are only used
while a statement runs. `plat_gmtime` is used in place of `gmtime`, which is not safe for threads. The TLS context is told
whether to ask for client certificates only when the answer changes. The clock of the server (`ServerConfig.now`, which
the tests replace with a fake) is safe for threads, and the fake clocks of the tests are atomic. The log is one
`fprintf` for each request.

## 6. Mbed TLS with threads

Several I/O threads run handshakes at the same time, and TLS 1.3 uses the PSA interface of Mbed TLS, which has global
state (the key store, the random generator). So the library is built with `MBEDTLS_THREADING_C` and
`MBEDTLS_THREADING_PTHREAD`, on POSIX **and on Windows**: the Windows build is MinGW-w64, whose winpthreads provide
`pthread.h` and are linked in statically, so no `MBEDTLS_THREADING_ALT` is needed. Sunset's own threads, locks and
conditions are native Win32 in `src/platform_windows.c`. The shared TLS context is only read after it is made, which the
library allows, and each connection's TLS state is used by one thread only. With `io-threads = 0` the behaviour is the
same; the library's locks are taken but never contended.

## 7. The setting

`server.conf` only, with no flag, like group commit:

| Setting | Default | Meaning |
|---|---|---|
| `io-threads` | `0` | 0: one thread does everything. N (1 to 64): N I/O threads and the engine thread. Takes effect at a restart. |

It shows in `SHOW SERVER SETTINGS` (with "restart" as the way to change it) and in `--show-config`, `--init-config` and
`--update-config` like the other settings. Guidance, also in the comment of the file: 0 for a few clients or plain HTTP
on a small computer; 1 when TLS is the cost; more only with many clients and cores; never more than the cores minus one.
`cpu-affinity` keeps meaning the whole process.

**A cost to know:** a single client that sends a statement now and then, with sleeping threads in between, pays two
wake-ups for every statement: about 40 to 50 µs more than the 15 µs that the statement takes. Spinning removes most of it
for a client that is busy. So threads are slower for one occasional client and faster for many.

## 8. Measurements

A laptop with 16 logical cores under WSL2, release build, `make bench` with `SUNSET_BENCH_IO_THREADS=N`,
`SUNSET_BENCH_CLIENTS=32`, and the clients in 4 threads of their own (`SUNSET_BENCH_CLIENT_THREADS=4`), so that they do not
take the time of the server. `SELECT` of one row by primary key, statements a second, with sockets, TLS and HTTP on the
I/O threads:

| | 0 threads | 1 | 2 | 4 |
|---|---|---|---|---|
| plain HTTP, 32 clients | 76 000 | 93 000 | **129 000** | 89 000 |
| TLS, 32 clients | 64 000 | 74 000 | **122 000** | 87 000 |

About 1.7 times (plain) and 1.9 times (TLS) with two threads, as the profile of section 1 predicts for that part. The
cores are shared with the clients of the test, so four I/O threads, four client threads and the engine thread compete for
them: more threads are not better, and what is best depends on the cores that are free.

With the request also prepared on the I/O threads (section 4; 2 I/O threads, 4 client threads, group commit): a `SELECT`
by primary key went from 70 000 to 104 000 a second, and about 100 rows by index from 22 700 to 32 500. With
`io-threads = 0` this gains nothing, since the same thread does the same work.

One client, one statement after the other (median about 0.05 ms): plain HTTP 12 300 a second with no threads and 12 600
with threads (the spinning hides the hand-over); TLS 22 300 and 12 100, where the second hand-over costs a lone TLS client
about 40 µs a statement (section 7). 100 new TLS clients at the same moment, all answered: 299 ms with no thread, 229 ms
with two and 164 ms with four (the clients' own handshakes are in the same figure, in threads on the same cores).

## 9. Decisions

| Question | Decision | Why |
|---|---|---|
| Mbed TLS and threads | the library's threading on, with pthreads also on Windows | keeping all TLS in one thread would give TLS a one-thread ceiling, and handshakes would still queue behind each other |
| What moves to the I/O threads | sockets, TLS, HTTP, and the reading and parsing of the request | together the largest part of the work that touches no shared state |
| The answer of a short statement | made on the engine thread | moving it was measured and gave nothing (section 10) |
| The hand-over | lists under mutexes, a wake-up only for a side that sleeps, and 50 µs of spinning before sleeping | the cost of a hand-over is the sleeping and waking |
| One or two implementations | one: the same lists, with direct calls when there are no threads | the whole test suite checks the split |
| The setting | `io-threads`, a number in `server.conf`, 0 by default, restart only | a small install is not touched |

## 10. Not included

- **The answer made on the I/O thread** (`api_finish`: the result to JSON and the size limit). It was built and measured:
  the engine thread did 18 % fewer instructions for a statement by key and 45 % fewer for about 100 rows, but the bench did
  not move (1 to 4 % better, within noise), and with 6 to 8 I/O threads it was 3 to 10 % slower for 100 rows, since every
  answer then carries a larger record and a `Result` that changes threads. The engine thread is not the ceiling on that
  computer, so a second way to make an answer was not kept. It is worth trying again only if a profile shows the engine
  thread as the limit with many cores.
- **`io-threads = auto`** (the cores divided by two, at most 8) and a preset (`profile =`).
- **Pinning the engine thread to a core of its own** and the I/O threads to the rest.

## 11. Tests

- `make test` runs `test_server`, `test_backend`, `test_client` and `test_fuzz` a second time with two I/O threads
  (`SUNSET_TEST_IO_THREADS=2`), and so does `make MODE=tsan test` under ThreadSanitizer. The API, HTTP and engine tests do
  not depend on the threads. The threaded tests do not depend on time: they check answers and order (the statements of
  one connection stay in order, a parked request goes on when the lock is released, a disconnect while parked frees the
  lock queue, group commit holds and releases). A test that moves the fake clock in every round (`test_ten_clients`) has
  long idle and session times, since with threads an answer takes more rounds.
- `test_link` runs the link with three posting threads and two sleeping ones, also under ThreadSanitizer.
- `test_threads` tests the threads, mutexes, conditions and wake-ups of the platform layer, and `test_tls` runs six
  threads of handshakes and transfers; ThreadSanitizer is clean, and reports races in the random generator and the PSA key
  store when the library's locking is turned off.
- `make fuzz` and `make crash-test` (a `kill -9` during writes) also run with two I/O threads and with group commit.
- `make bench` takes `SUNSET_BENCH_IO_THREADS`, and has a case of 100 clients that connect at once and a case of one
  client; `make bench-threads` measures a handshake and a hand-over.
