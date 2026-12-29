# Parallel readers

This document describes how the server runs long reads on reader threads beside the engine thread, so that a long
`SELECT` does not stop every other client. It covers the problem that this solves, the rules that the design keeps,
how a statement is classified, the barrier that keeps changes and reads apart, how a change that has to wait is put
aside without holding the engine thread, what a reader needs and what had to be made safe for several threads to
read at once, the setting, and the measurements. It ends with the decisions, what was left out and how it is tested.
Dividing one statement among several threads is described in `docs/parallel-scans.md`, and the threads that handle
the network in `docs/io-threads.md`.

## 1. Purpose and scope

The engine is one thread, so a statement that runs for 8 ms stops every other client for 8 ms. Ten clients were
measured: eight read one row by the primary key, and the others (the "scanners") run `SELECT COUNT(*) FROM big WHERE
n > x` in a loop on a table that no index helps (a laptop with 16 cores under WSL2, release build, plain HTTP,
`make bench` with `SUNSET_BENCH_SLOW=k`). With the engine thread alone, the eight clients that read by key got:

| Load | Statements by key | Median | 99 % |
|---|---|---|---|
| No scanner | 66 000 / s | 0.1 ms | 0.3 ms |
| 1 scanner, 300 000 rows (a scan takes 8 ms) | 1 075 / s | 8.0 ms | 11.4 ms |
| 2 scanners, 300 000 rows | 475 / s | 16.6 ms | 22.8 ms |
| 4 scanners, 300 000 rows | 199 / s | 29.5 ms | 39.2 ms |
| 1 scanner, 1 000 000 rows (27 ms) | 329 / s | 27.4 ms | 31.5 ms |

One scanner makes a read by key 80 times slower and cuts the throughput of the others 60 times: the others wait for
the longest statement. I/O threads do not help (with two of them the median was 14.8 ms against 15.4 ms with two
scanners), since the engine thread is the one that is busy, not the network. `statement-timeout` (30 s by default)
bounds how long one statement may hold the engine, but 30 s is far too long to be the answer.

The aim: the short statements stay at about 0.1 ms whatever the scanners do, and the scans run beside each other on
the other cores.

## 2. Rules

- **A small install is not touched.** `read-threads = 0` (the default) has no reader threads and no extra work for a
  statement.
- **The same answers in the same order.** A client sees its statements run one after the other, and a statement sees
  what the statements before it (of any client) did. The setting changes speed only.
- **A statement that changes anything runs alone.** Only reads run beside each other. A change waits until the reads
  that run have finished. There are no snapshots and no versions of rows: the engine keeps one copy of the data.
- **The short statements pay nothing.** A read by key stays on the engine thread, with no hand-over (a hand-over costs
  about 50 µs when the threads sleep, three times a statement by key: `docs/io-threads.md`, section 1).
- **One binary, and a setting in `server.conf`.**

## 3. Design

### 3.1 Who runs what

The engine thread takes the jobs in order (`docs/io-threads.md`, section 3). For each statement it decides one of
three classes, from the parsed statement and the size of the tables (`sunset_stmt_class` in `src/engine.h`):

| Class | Statements | Where it runs |
|---|---|---|
| **Short read** | `SELECT` that is expected to take a short time, `EXPLAIN`, `SHOW`, `DESCRIBE` | the engine thread |
| **Long read** | `SELECT` that is expected to look at many rows | a reader thread |
| **Change** | everything else: `INSERT`, `UPDATE`, `DELETE`, DDL, `LOCK`, `MOVE`, `SET`, ... | the engine thread, alone |

"Expected to look at many rows" is a rough estimate (`select_cost`, a few binary searches); a read is long when it is
more than `LONG_READ_ROWS`, 20 000 rows, about 1 ms. The estimate is:

- the rows that the statement sees, when the plan scans them (no index, or a stretch of an index that is more than a
  quarter of the table: README, "Indexes and query planning");
- otherwise the width of the stretch of the index, for all the contexts that the statement sees;
- with a `LIMIT` (and no `ORDER BY`, or one that an index gives) and a condition that the index covers all of, 4 times
  `OFFSET + LIMIT`, since the search stops there; with a part of the condition that the index does not cover, the whole
  estimate, since the rows that meet it may be few;
- 0 for `COUNT(*)` with no condition, since the number is known;
- for joins, groupings, views and sub-queries, the rules of those documents (`docs/joins.md`, section 3.3;
  `docs/grouping.md`, section 3; `docs/views.md`, section 4; `docs/subqueries.md`, section 3.5), and for the archive of a
  table `docs/archiving.md`, section 4.3.

`EXPLAIN`, `SHOW`, `DESCRIBE`, a `SELECT` with no table, a statement of a session that has ended, and one for a
database that is not open (the ordinary way opens it) are short. A statement in an open transaction runs on the engine
thread (`docs/transactions.md`, section 5.1). A wrong guess costs speed and never an answer: a long read runs the same
code as a short one.

### 3.2 The barrier

Only the engine thread starts a reader, so a short statement takes no lock. What keeps reads and changes apart is a
rule for the changes (`src/readers.c`, `src/server.c`, `src/api.c`):

- the engine thread counts the reads that run (`readers_running`), from the hand-over until the statement and its
  answer have been made (not until the answer is written to the network);
- a **change** runs only when the count is 0: the API asks the pool (`ApiReaderHooks`) just before it runs a statement
  for which `sunset_stmt_is_change` is true, and before `POST /v1/contexts`, which makes a context. If a read runs, the
  change is put aside (section 3.3);
- a **read** may run at any time, on the engine thread or on a reader.

So while a reader runs, nothing is being changed: the rows, the indexes and the catalogs that it reads stand still.
(This is the rule for a change of the whole server. A change of one table, an `INSERT`, `UPDATE` or `DELETE`, waits only for the reads that touch that table, and runs beside the others:
`docs/threaded-engine.md`, section 12. What this section says of "a change" and "the count" holds for every other change.)
Statements by key go on running on the engine thread beside the readers. A change that waits is not treated unfairly: it
waits for the reads that started before it, and each of them ends by its statement timeout at the latest.

**The order of a session.** The reads that have run are answered by the engine thread in the order in which they
finished (`finish_reads`, at the start of every turn: `api_read_finish` lets the session go and `sunset_read_finish`
unpins it). While a read of a session runs, a statement of that session (`ApiSession.reading`) gets `API_HOLD` from the
API, and the server keeps it in a list of held requests (`behind`) in the order in which it came. When a read has been
answered, the list is tried again from the front, so the statements of a session start one after the other as always
(one of them may be a long read again, and those after it wait again). The statements of other sessions are not held.
A session that is closed or ends while its read runs is freed by the last unpin; the read is answered all the same.

**What a reader thread does:** it runs the statement (`sunset_read_run`) and makes the answer (`api_read_run`: the
JSON, CSV or table text, and the check of `max-answer`), which can cost as much as the statement. The engine thread only
does the bookkeeping and puts the answer on the link. A finished read wakes a sleeping engine thread
(`link_wake_engine`); with `io-threads = 0` there is no one to wake (the thread sleeps in `poll`), and the engine thread
looks again after 1 ms while a read runs.

**Stopping:** waiting requests and requests held behind a read are answered with 503; the reads that run are answered
(the server waits for them, by the statement timeout at the latest, then closes).

### 3.3 A change that waits does not hold the engine thread

If the engine thread itself waited at the barrier, every statement behind the change would wait with it, and with long
reads and writers together the short reads would be as slow as with no reader threads (section 5.2). So the API answers
`API_HOLD` for a change that finds a read running, and the server keeps the request in its list of held requests, in the
order in which the requests came. The rules, all in `handle_execute`:

- The **short reads** of other sessions go on at once: a short read that passes a change that has not run is as if it
  had come first (two sessions have no order between them), and it changes nothing.
- The **statements of the session of the change** stay behind it (`ApiSession.deferred` holds the request), by the same
  rule as for a session that has a read running.
- A **change** that comes while another waits finds a read running too, and waits behind it: the changes run in the
  order in which they came.
- A **long read** that comes while a change waits stays behind it (`Api.gate`). Otherwise a stream of overlapping scans
  would keep the count above 0 and the change would wait for ever (without the gate, four scanners left the writers 6
  statements a second).
- Whenever a read has ended, and also in a turn where nothing runs but requests are held, the server tries the held
  requests again **in two rounds**: first the changes, with every long read staying where it is
  (`api_retry_begin(api, true)`), then the rest. A change and a long read of different sessions have no order, and with
  the changes first a round of writers is not cut in two by a scan that came in the middle of the list (with one round,
  3 writers of 6 got through each time; with two, all 6). The answers of the reads that ended are sent after the rounds.
- A request that has waited for a lock and is tried again is not put aside: it waits at the barrier (this is rare). So
  does `POST /v1/contexts`.

### 3.4 What a reader needs

A statement runs against a `Sunset` that holds what is particular to it: the session, the context and its stamp, the
deadline, the answer limits (`struct Sunset` in `src/engine.c`).

- `sunset_read_prepare` (on the engine thread) makes **a copy of that struct** for the statement, with its database, its
  session and its context worked out (`resolve_context`), and an empty cache of `ROW_CONTEXT` paths of its own. The
  databases and tables that the copy points to are shared and only read. It returns NULL for every statement that is not
  a long read, and those run with `sunset_session_exec_stmt`.
- `sunset_read_run` (on any thread) sets the deadline of the statement and the per-thread environment of the values that
  sunset makes (`gen`), and runs `exec_select` on the copy.
- `sunset_read_finish` (on the engine thread) lets the session go and frees the read. What the API does around a
  statement (counting, the log line) is done by the engine thread, so no bookkeeping is shared.
- **The session is pinned** while its read runs (`session_pin`): it does not expire (`sessions_expire` skips it), a
  `session_close` of it only ends it and the last `session_unpin` frees it, and `session_is_busy` tells the engine thread
  that no other statement of that session may start before the read has ended.

### 3.5 What makes a read safe in several threads

A read must change nothing that another reader can see. The code was gone through for this, and these are the places
that had to be made safe:

1. **The indexes changed when they were read.** `starts` (the position of the first entry of each block of an `Index`
   or a `StampIndex`) was built at the first read after a change, and a cache remembered the last block read. Now
   `index_prepare` and `stampix_prepare` build `starts`; the engine calls them (`prepare_reads`, through
   `db_prepare_reads` and `table_prepare_reads`) when a statement that may change data is done (`stmt_only_reads` says
   which statements only read), also after one that failed half way, and when a database is opened. A read of an index
   that is not prepared is still right but slow (it counts the blocks), so a missed `prepare` costs speed and never an
   answer. The cache of the last block is a relaxed atomic: a wrong guess only costs a search.
2. **The values that sunset makes had shared state** (`NOW()`, `GUID()`, `UUID_V7()`, `ROW_CONTEXT`): the environment of
   the statement that runs, the pool of random bytes and the cache of the host name are per thread; the clock that never
   goes back (`ms_clock`) is an atomic; the counter of `UUID_V7` is guarded by a flag (a spin lock of a few
   instructions). An id never gets a time earlier than the last one made, also when one thread has made 4 096 ids in one
   millisecond and the clock has not moved on.
3. **The cache of `ROW_CONTEXT` paths** in `Sunset` is per copy (section 3.4).
4. **`expr_bind` changes the parsed statement**, but each statement has its own.
5. **The rest of the static data** is written only by changes (`sync_calls` in `src/table.c`), constant, or in code that
   no statement reaches.
6. **A read takes no lock on a cell** (`exec_select` does not look at the sessions' locks), so a reader reads nothing in
   the lock tables.
7. **The files of an archive are read at a position** (`plat_pread`, a read that does not move the position of the file),
   so that two readers, or the threads of one grouping over an archive (`docs/archiving.md`, section 4.3), can read one
   segment at the same time. A segment is never written after it is made.

## 4. The setting

`read-threads = N` in `server.conf` (it takes effect at a restart, like `io-threads`, and has no flag): 0 is off (the
default), and 1 to 64 is the number of reader threads. It is shown by `SHOW SERVER SETTINGS` and `--show-config`, and
written by `--init-config` and `--update-config`. Use at most the cores of the computer minus the I/O threads minus one.
The same threads also divide single statements (`docs/parallel-scans.md`).

`ServerConfig.long_read_rows` (not in `server.conf`) moves the limit of 20 000 rows, for the tests: with
`SUNSET_TEST_READ_THREADS=2` every `SELECT` that looks at more than one row goes to the readers.

## 5. Measurements

### 5.1 Long reads beside short ones

The ten clients of section 1 (`make bench` with `SUNSET_BENCH_SLOW=k SUNSET_BENCH_READ_THREADS=n`; a table of 300 000
rows, a scan of 8 ms), for the eight clients that read by key and for the scanners:

| Scanners | `read-threads` | Reads by key | Median | 99 % | The scans |
|---|---|---|---|---|---|
| 1 | 0 | 1 210 / s | 7.3 ms | 9.2 ms | 134 / s (7.4 ms each) |
| 1 | 2 | **68 900 / s** | **0.1 ms** | 0.2 ms | 128 / s (7.8 ms) |
| 1 | 4 | 69 800 / s | 0.1 ms | 0.2 ms | 125 / s (8.0 ms) |
| 4 | 0 | 208 / s | 28.5 ms | 31.6 ms | 139 / s (28.8 ms) |
| 4 | 2 | **65 500 / s** | **0.1 ms** | 0.1 ms | 271 / s (14.7 ms) |
| 4 | 4 | 56 000 / s | 0.1 ms | 0.2 ms | 487 / s (8.2 ms) |

- The short statements stay at 0.1 ms and 56 000 to 70 000 statements a second whatever the scanners do, 60 to 300 times
  better than with the engine thread alone.
- The scans run beside each other: with four scanners and two threads each scan takes 14.7 ms (two at a time), with four
  threads 8.2 ms (all four at once), and they get through 3.5 times as many.
- With four read threads the short statements lose some (56 000 against 65 500): the cores of the laptop are shared with
  the ten client threads of the test.
- Without scanners, having the threads costs nothing that shows: 76 000 against 78 500 reads by key a second, and 29 600
  against 30 300 for a read of 100 rows by index (within the noise of the test).

The limit of 20 000 rows was kept and not made a setting: with scans of 8 ms the others were helped fully, and a table
of 20 000 to 100 000 rows scans in 0.5 to 3 ms, which the engine thread can bear.

### 5.2 Reads and writes together

The same clients with writers (`SUNSET_BENCH_DIR=/dev/shm`, so that the disk does not hide the wait; one `UPDATE` of an
own row runs 51 500 times a second without scanners, with or without read threads; one thread for each client). The
first row has two scanners, four clients reading by key and four updating; the others have only scanners and writers.
"Holding" is a design where the engine thread waits at the barrier; "put aside" is the design of section 3.3:

| Load | `read-threads` | Holding: statements | median | Put aside: statements | median |
|---|---|---|---|---|---|
| 2 scanners, 4 by key and 4 updating | 2 | 1 845 / s | 7.5 ms | **27 200 / s** | **0.1 ms** |
| | 4 | 1 843 / s | 7.2 ms | **27 100 / s** | **0.1 ms** |
| 1 scanner, 9 updating clients | 2 | 1 340 to 2 100 / s | 7.4 to 8.1 ms | 1 060 to 1 630 / s | 7.4 to 8.2 ms |
| 4 scanners, 6 updating clients | 2 | 420 to 750 / s | 14.4 to 15.6 ms | 280 to 420 / s | 14.6 to 21 ms |
| | 4 | 1 110 to 1 280 / s | 1.4 to 1.8 ms | 360 to 720 / s | 8.2 to 15 ms |

- **The reads by key stay at 0.1 ms** when writers are in the mix: the engine thread does not wait at the barrier, so
  they pass the writer that waits. The statements a second are the reads by key and the updates together; the updates
  themselves still wait for the scans that run.
- **The writers go at the pace of the scans.** A write cannot be done while a scan runs (there are no versions of rows),
  so with a scan always running every writer gets one statement a scan or two, about 1 000 to 1 600 a second against
  51 500 without scanners. These rows vary by a factor of two from run to run in both designs (they depend on whether the
  writers' next statements reach the server before the next scan does, a matter of microseconds).
- A server that mostly reads, or whose writes come in bursts (a batch job at night), gets what section 5.1 shows.

## 6. Decisions

| Question | Decision | Why |
|---|---|---|
| Which reads go to a reader | the long ones, by an estimate of the rows they look at | sending every `SELECT` is simpler, but every read by key would pay a hand-over |
| How changes and reads are kept apart | a change runs only when no read runs | asking readers to stop and start again is more complex, and a long read could then never finish among many changes |
| The limit for "long" | 20 000 rows, not a setting | scans of 8 ms were fully helped, and shorter scans the engine thread can bear |
| A change that finds a read running | put aside in the list of held requests, without holding the engine thread; long reads that come after it wait behind it; held requests tried in two rounds, changes first | the reads by key with writers in the mix went from 7.5 ms to 0.1 ms, writers are not starved by overlapping scans, and a round of writers is not cut in two |
| The answer of a long read | made on the reader thread | making the text can cost as much as the statement |
| The setting | `read-threads` in `server.conf`, 0 by default, restart only | a small install is not touched |

## 7. Not included

- **Reads that run beside a change** (versions of rows). The barrier is simple and does not slow a server that mostly
  reads; a server with long reads and many writes together would want more, and that is a different design.
- **A grace for the writers**: a scan that has been held would start some 100 µs after the changes that waited, so that
  the writers' next statements could get in before it. It would give the writers more than one statement a scan, at the
  cost of a delay for the scans, and it is a policy that a user may want to choose.
- **`read-threads = auto`**, chosen from the cores of the computer.

## 8. Tests

- `test_readers` (`tests/test_readers.c`) has six threads read an index by position and by bound, and an index of
  contexts, in rounds, between changes that the main thread makes (before and after `prepare`), while ids are made at the
  same time, and compares the answers with a model; with the lazy build of an index put back into a read,
  ThreadSanitizer reports a data race at once. It also checks the class of 27 statements, and runs 20 long reads at a
  time in threads (two sessions, one a client of a context, `ROW_CONTEXT`) beside the short statements of the engine
  thread and between changes, with the same answers as when each is run alone; and a session closed while its read runs
  is freed by the finish (under AddressSanitizer).
- `test_long_reads` (in `tests/test_server.c`) runs 30 000 rows with 4 readers and a writer, rounds of reads before and
  after a change, the format made in the reader, a held statement of a session and a session closed under a read; it
  fails under ThreadSanitizer when the barrier is left out.
- `test_change_waits_for_reads` (in `tests/test_api.c`) checks with hooks that say how many reads run: the change is held
  and the API does not wait; a short read goes through; a long read, another change and the next statement of the session
  stay behind; the two rounds.
- The whole suite also runs with 2 read threads, alone and with 2 I/O threads (`make test`), under ThreadSanitizer
  (`make MODE=tsan test`), in the fuzz test and in `make crash-test`.
