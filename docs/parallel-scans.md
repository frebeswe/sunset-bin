# Parallel scans

This document describes how one large statement is divided among the read threads that are idle: who helps, how the
work is cut into chunks and claimed, which parts of a statement are divided, how the answer and its errors stay the same
as in one thread, what a helper needs, how it fits with the barrier of the read threads, and the measurements that decided
what is divided and what is not. It ends with the decisions, what was left out and how it is tested. The read threads
themselves are described in `docs/parallel-readers.md`.

## 1. Purpose and scope

The read threads let statements run beside each other, but one statement runs in one thread, so a client that asks one
large question waits for one core to read the table. One client, no server (`make bench-scale`), a table of a million
rows, in one thread:

| Statement | Time | What it does |
|---|---|---|
| `COUNT(*) WHERE n > x` (no index) | 23 ms | reads every row, tests the condition |
| `COUNT(*) WHERE val LIKE '%9'` | 50 ms | the same, with a dearer test |
| `SELECT id, val WHERE n = 3` (1 % match) | 25 ms | the same, and gives the 1 % |
| `ORDER BY val LIMIT 10` (no index) | 12 ms | reads every row, keeps the first ten |
| `SELECT *` (the whole table) | 81 ms | reads every row, makes the answer |

That is about 23 ns a row for a plain condition, and the same work for every row: no row needs what another finds. Four
clients that each scan a table of 300 000 rows with four read threads take 8.2 ms a scan each, and one client alone 7.8
ms, so the memory of the computer does not limit four cores.

So **a scan of a large table is divided among the cores that have nothing else to do**, gives the same rows in the same
order, and costs nothing when the cores are busy.

## 2. Rules

- **A small install is not touched.** Nothing is new in `server.conf`. With `read-threads = 0` (the default) nothing is
  divided, and with one read thread there is nobody to help. Only `read-threads = N` with N of 2 or more gives a statement
  helpers.
- **The same answers, the same order, the same errors.** A divided statement gives exactly the rows that the statement in
  one thread gives, in the same order, and the same error. The setting changes speed only.
- **No cost when busy.** A statement is helped only by read threads that have nothing else to do; a read thread with a
  statement of its own takes that first. So four scanners on four read threads run as without division, and one scanner on
  four threads gets all four.
- **Short statements pay nothing.** Only a scan of at least two chunks (section 3.2) is divided. A read by key does not know
  that this exists.
- **One binary, no new thread, no new setting.** The helpers are the read threads.
- **A change runs alone on the engine thread**; only the search for its rows is divided (section 3.3).

## 3. Design

### 3.1 Who helps: the read threads that are idle

A long read runs on a read thread, its owner. While it runs, any other read thread that is idle can take a part of its
scan. So the pool of read threads is also the crew, and `read-threads` says both how many long reads run at once and how
many cores one of them can have. A read thread does this, in this order, and sleeps only when neither finds anything:

1. take the next long read that is waiting (a statement of its own);
2. take a chunk of a job that another thread owns.

The order matters: a new statement is never kept waiting for a chunk that would have been taken anyway, and a chunk is
short, so a thread that is helping is free again after a fraction of a millisecond. A statement that arrives while the
threads help waits for at most one chunk.

**Layers.** `src/engine.c` knows nothing about threads. It is given a hook (`sunset_set_crew(s, hooks)`), where the hook
runs `n` chunks of work with a function and a pointer and returns when all of them have run. Without a hook, or for a
statement that does not run on a read thread, the chunks are a loop in the caller's thread. The hook is in
`src/readers.c`, which holds the threads, and the crew itself in `src/crew.c` (`CrewJob`, `crew_claim`,
`crew_stop_after`, `crew_run`).

### 3.2 Chunks, claiming, and the owner takes part

A scan of `n` rows is divided into **chunks of a fixed number of rows**, 16 384 (`SCAN_CHUNK_ROWS`, about 0.4 ms of work
for a plain condition; the tests can set a smaller size with `ServerConfig.scan_chunk_rows`), not into one part for each
core. The chunks are claimed one by one:

```
owner (a read thread)                  helper (an idle read thread)
─────────────────────                  ────────────────────────────
make the job: n chunks; chunk 0 is the owner's, next = 1
put it in the list of jobs  ─────────► sees the job when it looks for work
run chunk 0                            loop: c = next++  (atomic)
loop: c = next++  (atomic)                   if c >= n: leave the job
      if c >= n: break                       if a statement waits for a thread: leave the job
      run chunk c, keep its result           run chunk c, keep its result
wait until every chunk that was
claimed has been run
take the job out of the list
put the results together, in the order of the chunks
```

- **No deadlock.** The owner runs chunks itself, so a job is finished even if no helper ever comes (all the threads busy,
  one read thread only). A helper waits for nothing but the lock of the list of jobs, and a claimed chunk is a chunk that is
  being run, so the owner's wait for the claimed chunks ends. No thread waits for a thread that waits.
- **Balanced by itself.** A slow chunk (a dear condition, rows that are cold in memory) does not hold the others: a fast
  thread takes the chunks that are left.
- **A short wait to put it together.** The results are in a list indexed by chunk, so the owner puts them together in row
  order without sorting. The wait is at most one chunk of work after the others are done.
- **Lifetime.** A helper counts itself in the job (under the lock of the list) before it takes a chunk, and out when it has
  run it. The owner takes the job out of the list and waits until the count is 0 before it uses the results and frees the
  job. A helper that comes late finds no job.
- **Small scans are not divided.** A scan of fewer than 2 chunks (32 768 rows) runs in the owner: dividing it costs a
  hand-over of tens of microseconds and gains less than that (section 5.1).

### 3.3 What is divided

All of it is the same loop of `src/engine.c`, run over a stretch of rows instead of the whole table.

| Part of a statement | Where | Divided in | What a chunk gives |
|---|---|---|---|
| The scan of a table for a condition | `find_matches` (`scan_divided`, `scan_chunk`) | a stretch of rows | the positions that match, in order |
| `COUNT(*)` with a condition | `exec_select` | the same | a number: no list of positions is made |
| `ORDER BY ... LIMIT k` of rows found by a scan | `top_rows` (`scan_top_divided`) | the same | the best `OFFSET + LIMIT` rows of the chunk (at most 10 000) |
| The rows of the answer: the values of the columns | `exec_select` (`fill_divided`, `fill_chunk`) | a stretch of the rows given | the cells of those rows, in place in the answer |
| The text of the answer in every format but `table` | `result_to_json_crew` (`src/resultjson.c`), `format_result_crew` (`src/format.c`), `text_rows_crew` (`src/textcrew.c`) | a stretch of 8 192 rows of the answer | the text of those rows, in a buffer of its own |
| The groups of a `GROUP BY`, an aggregate or `DISTINCT` | `group_matches` | a stretch of the matches | the groups of the chunk, merged in order (`docs/grouping.md`, section 3.1) |
| The joined rows of a join (not `RIGHT`, `FULL`) | `join_divided` | a stretch of the rows of the first table | the joined rows of the chunk with their values, in a block, put together in order (`docs/joins.md`, section 3.3) |
| The search of `UPDATE` and `DELETE` | `exec_update`, `exec_delete` | a stretch of rows | the positions that match |

- **`ORDER BY ... LIMIT`.** The heaps of the chunks are put together and sorted. The order of two rows is their keys and
  then their position, so the rows are the same as the sort of all of them gives, also with many equal keys.
- **The rows of the answer.** The cells of the answer are allocated at once (zero is NULL), and each chunk fills its own
  place. It is divided when at least 32 768 rows are given and the select list has no value that is new each time.
- **The text of the answer.** Each chunk writes the text of its rows in a buffer of its own, and the owner puts the texts
  together, with the commas or line breaks between rows, into the answer. The text is byte for byte that of one thread:
  `json` writes `[` first, `]` last and a comma after every row but the last of the whole answer (the index of a row is the
  global one, so a chunk knows); `yaml` writes `---` first; `xml` the declaration and `<result>` first and `</result>`
  last; CSV its header line first. The `table` format needs the widest value of each column before the first row, and is
  the format of the command line: it is made in one thread. The text is divided only on a reader thread (`result_reply` in
  `src/api.c` gives the crew to the formats there, `ApiReaderHooks.crew`); the engine thread's short statements do not
  use it.
- **The search of a change.** While `UPDATE` and `DELETE` run, every read thread is idle (the barrier has seen to it), so
  the search for the rows to change is divided. The changing of the rows stays on the engine thread, in order.

**What stays in the owner:**

- A statement with `LIMIT` and no `ORDER BY` stops at the first rows that it needs, and its scan is usually short (it finds
  them soon, or uses an index). Dividing it would read chunks that are not needed.
- A condition with a value that is new each time it is worked out (`RANDOM()`, `GUID()`, and the other values that sunset
  makes that are not the same for the whole statement): a divided scan would draw the random numbers in another order.
  `NOW()` and the other values that are the same in the whole statement are fine (`expr_repeatable`).
- `EXPLAIN` does not run the statement.
- A range of an index: the lookups are too small to divide (section 5.6).

### 3.4 The same answer

- **The order.** Chunk `c` holds the rows `[c·C, (c+1)·C)`. The results are put together in the order of the chunks, so the
  positions are in row order, as the scan in one thread makes them. Row ids are never reused and the rows are in the order
  of their ids, so row order is the order of the array.
- **Errors.** A scan in one thread stops at the first row whose condition fails (a division by zero, a wrong type in
  `WHERE a / b > 1`) and gives that error. A chunk that fails notes its error and the number of the chunk; chunks with a
  higher number are not started (`crew_stop_after`; the ones that run are let finish, they are short), and chunks with a
  lower number run to the end, since one of them may fail too, and then its error is the one that one thread gives. At the
  end the error of the lowest chunk is the answer. So the error is the first one in row order, whatever the threads do.
- **The time limit.** Each chunk looks at the clock as the loop in one thread does (every 1 024 rows). The first that finds
  the time up gives `ERR_STATEMENT_TIMEOUT`, and the others stop at their next look. The message does not say which row.
- **`max-rows` and `max-answer`** apply to the answer after it has been put together.
- **Contexts.** Whether a row is in a context that the statement sees (`row_seen`) is part of the loop, so every chunk does
  its own. The index of contexts that `scan_by_context` uses is not divided: it already reads only the rows of the contexts
  that are seen.

### 3.5 What a helper needs

A chunk runs the same code as the owner, in another thread, with:

- **A view of its own**: the copy of `Sunset` that a long read has (`docs/parallel-readers.md`, section 3.4), made again for
  each helper with an empty cache of `ROW_CONTEXT` paths, which is written while a row is tested. The databases and tables
  that the copies point to are shared and only read.
- **The same environment of values**: `NOW()` is the same in the whole statement, so the helper sets the environment of the
  owner with the owner's time (the pointers in `GenEnv` are to the owner's strings, which live until the job is done) and
  its own view. The environment is per thread.
- **An `Err` of its own and a place in the list of results.** Nothing is written that another chunk reads.
- **The statement tree**, which is bound in the owner before the scan and only read while rows are tested (`expr_test`
  takes a `const Expr *`).

Everything else that a scan touches (the rows, the stamps of the rows, the lists of `IN LIST`) is only read while a read
runs: that is what the barrier of the read threads holds, and why a divided scan is safe.

### 3.6 How it fits with the read threads

- **The barrier.** A change waits until no read runs. A divided read is one read until it has finished: its owner does not
  return before every chunk has run, so the count stays above 0 while any helper works, and a helper never starts after the
  owner has finished.
- **A change that waits** holds the long reads that come after it (`docs/parallel-readers.md`, section 3.3). A helper that is
  running a chunk of a read that started before it finishes the chunk, which is short.
- **The order of a session**, the held statements and `API_HOLD` are unchanged: the statement is one statement to
  everything outside `src/engine.c` and `src/readers.c`.
- **Stopping the server.** The server waits for the reads that run, and a read waits for its chunks, so the threads are not
  ended while a chunk runs.
- **The statement timeout** bounds the time that a divided statement holds the threads, as it bounds any statement.
- **Memory.** Each chunk makes a list of positions (8 bytes for each row that matches), put together at the end: at most
  twice 8 bytes for each matching row, and nothing for `COUNT(*)`. The text of the answer is written twice (in the buffers
  of the chunks and in the answer).

### 3.7 The threshold, and what the client sees

A statement is divided when its scan has at least two chunks. Whether it runs on a read thread at all is decided by the
estimate of the read threads (`docs/parallel-readers.md`, section 3.1). A wrong guess costs speed and never an answer: a
scan that is divided without need pays a hand-over of some tens of microseconds, and one that is not divided runs in one
thread. Helpers are used only when they are free, so the threshold protects only the statement from its own overhead.

The client sees nothing: the same JSON, CSV and table text. `EXPLAIN` does not say that a scan is divided, since it does
not know which threads will be free. `SHOW SERVER SETTINGS` has no row of its own. The start-up report of `sunset serve`
says that the read threads also divide scans when `read-threads` is 2 or more.

## 4. A COUNT(*) that does not read rows

A related change: `COUNT(*) WHERE id > x` on the key of a table of a million rows took 23 ms, since a range of more than a
quarter of a table is read row by row. When every part of the condition is `column <op> constant` and one index covers all
of them, the answer is the number of entries in the range (`plan_is_exact`, `plan_count` in `src/engine.c`): 3 µs. So the
measurements below use a `COUNT(*)` with a condition that no index covers.

## 5. Measurements

`make bench-scan` (`bench/bench_scan.c`): a table of a million rows, one client, no server, the statements run as long
reads with 1 to 16 read threads (the thread that runs the statement is one of them). The smallest of five runs, in
milliseconds, and how many times faster than with 1 thread, on a laptop with 8 cores and 16 threads (AMD Ryzen 7 8845HS)
under WSL2. The computer varies from one day to the next (a plain scan of the table was 22 ms on one and 30 ms on another),
so the times are for comparison within a table.

### 5.1 Scans and ORDER BY ... LIMIT

| Statement | 1 | 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|
| `COUNT(*) WHERE n > 50` (no index) | 29.7 | 13.6 (2.2x) | 8.1 (3.7x) | 5.0 (5.9x) | 5.3 (5.6x) |
| `COUNT(*) WHERE val LIKE '%9'` | 51.6 | 26.7 (1.9x) | 15.1 (3.4x) | 9.5 (5.4x) | 8.2 (6.3x) |
| `SELECT id, val WHERE n = 3` (1 % of the rows) | 31.5 | 16.7 (1.9x) | 9.2 (3.4x) | 6.9 (4.6x) | 6.4 (4.9x) |
| `ORDER BY val LIMIT 10` (no index) | 13.7 | 8.6 (1.6x) | 5.1 (2.7x) | 3.7 (3.7x) | 3.6 (3.8x) |
| `ORDER BY n DESC, id LIMIT 100` | 13.6 | 8.9 (1.5x) | 5.0 (2.7x) | 3.5 (3.9x) | 3.8 (3.6x) |
| `WHERE n > 90 ORDER BY val LIMIT 10` | 37.6 | 14.2 (2.6x) | 7.7 (4.9x) | 4.7 (8.0x) | 4.1 (9.2x) |

- 4 threads give 3.7 times for `COUNT(*)`, and 8 threads 5.9 times.
- **A cheap condition stops at about 5 ms from 8 threads.** `n > 50` is a compare of two numbers on each row, and what limits
  it is the memory: 40 MB of rows. A dearer condition (`LIKE`) goes on a little longer, to 6.3 times with 16 threads. More
  threads than 8 are for dear conditions.
- **`ORDER BY ... LIMIT`** over a scan is almost all the comparing of the keys of a million rows with the worst of the best
  so far; it is 2.7 times as fast with 4 threads and 3.7 with 8, and with a condition (so that much of the work is the scan)
  4.9 and 8.0 times.
- **The size of a chunk does not matter between 4 096 and 65 536 rows** (`COUNT(*)` with 4 threads: 6.9, 6.8 and 7.1 ms;
  1 024 rows: 7.9 ms; 262 144 rows: 7.6 ms), so it is 16 384.
- **The smallest scan that pays is about 0.7 ms of work.** A table of 40 000 rows (1.9 ms for `LIKE`, 0.9 ms for `n > 50` in
  one thread) is 2.1 times as fast divided; a table of 20 000 rows (a scan of 0.4 ms) with chunks of 4 096 rows gains
  nothing, since the hand-over costs as much as is gained. Hence two chunks, 32 768 rows.

### 5.2 The rows of the answer and its text

The same bench, first for the engine alone (as a reader thread runs a statement), then with the JSON text of the answer
made too (`SUNSET_BENCH_JSON=1`), which is what the server does on the same thread:

| Statement | 1 | 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|
| `SELECT id WHERE n < 10` (100 000 rows) | 31.9 | 16.3 (2.0x) | 9.7 (3.3x) | 6.2 (5.1x) | 8.1 (3.9x) |
| `SELECT * WHERE n >= 0` (1 000 000 rows) | 72.3 | 33.2 (2.2x) | 22.4 (3.2x) | 23.8 (3.0x) | 23.3 (3.1x) |
| the same with the JSON text, 100 000 rows | 38.3 | 21.3 (1.8x) | 13.4 (2.9x) | 9.2 (4.2x) | 10.5 (3.6x) |
| the same with the JSON text, 1 000 000 rows | 186.7 | 146.5 (1.3x) | 109.2 (1.7x) | 81.4 (2.3x) | 63.9 (2.9x) |

- The rows of the answer of `SELECT *` are 40 to 47 ms of its 72 ms in one thread (the scan is 27 ms); without dividing them
  the statement got 1.4 times at most, as Amdahl's law gives, and with them 3.2 times with 4 threads.
- The JSON text of a million rows is about 106 ms in one thread and about 40 ms with 16. The rest is the copy into the
  answer and the memory of the buffers: every byte is written twice, and the pages of 80 MB are new. Copying the chunks into
  their places in parallel was tried and gave the same times, so the owner copies.

The other formats (`SUNSET_BENCH_FORMAT=csv|jsonl|json|yaml|xml`, the text in the time):

| Statement | 1 | 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|
| CSV, 100 000 rows | 36.7 | 19.7 (1.9x) | 11.2 (3.3x) | 7.2 (5.1x) | 7.8 (4.7x) |
| CSV, 1 000 000 rows | 174.7 | 117.5 (1.5x) | 83.5 (2.1x) | 58.3 (3.0x) | 50.3 (3.5x) |
| JSON Lines, 100 000 rows | 37.6 | 21.2 (1.8x) | 11.4 (3.3x) | 8.8 (4.3x) | 9.5 (4.0x) |
| JSON Lines, 1 000 000 rows | 257.9 | 193.5 (1.3x) | 143.0 (1.8x) | 107.8 (2.4x) | 89.1 (2.9x) |
| `json`, 100 000 rows | 37.5 | 22.5 (1.7x) | 13.7 (2.7x) | 9.3 (4.0x) | 9.5 (3.9x) |
| `json`, 1 000 000 rows | 254.4 | 208.0 (1.2x) | 151.2 (1.7x) | 111.8 (2.3x) | 92.5 (2.8x) |
| `yaml`, 100 000 rows | 40.5 | 21.9 (1.8x) | 12.7 (3.2x) | 8.4 (4.8x) | 9.1 (4.5x) |
| `yaml`, 1 000 000 rows | 349.7 | 219.6 (1.6x) | 158.0 (2.2x) | 115.9 (3.0x) | 92.7 (3.8x) |
| `xml`, 100 000 rows | 39.8 | 22.4 (1.8x) | 13.6 (2.9x) | 9.6 (4.1x) | 9.9 (4.0x) |
| `xml`, 1 000 000 rows | 290.8 | 231.3 (1.3x) | 171.3 (1.7x) | 133.1 (2.2x) | 107.1 (2.7x) |

### 5.3 What it costs the others when the cores are few

A divided scan uses the read threads that are idle, which are the cores that are idle only when the number of read threads
is within the cores of the computer (at most the cores minus the I/O threads minus one). The server and ten clients were
run on the same computer (16 hardware threads in all, so the clients' own threads compete for the cores): one client scans
a table of 300 000 rows over and over (a scan of 8 ms), nine read by key, `read-threads` 4.

| | scans not divided | scans divided |
|---|---|---|
| scans a second | 122 (8.2 ms each) | 317 (3.2 ms each) |
| reads by key a second, median 0.3 ms in both | 31 800 | 26 500 (minus 17 %) |

The scans got through 2.6 times as many, and the short statements, which stay on the engine thread, lost a sixth of their
rate to the threads that now work for the scan: the read threads are idle threads, not idle cores. On a computer whose
clients are elsewhere it does not show; where it does, fewer read threads are the answer. Without read threads (the
default) nothing is different: the engine alone and the server with ten clients are within the noise of a server that
cannot divide (8 runs each, medians within 0.90 to 1.09).

### 5.4 The search of a change

`make bench-change` (`bench/bench_change.c`): a table of a million rows, no index on the column that is searched, the
engine alone, no sync after a statement. `COUNT(*)` with the condition is the search alone; the `UPDATE` and `DELETE` have
the same condition. Milliseconds, with the search in one thread and divided among 4 and 8 threads:

| Condition (rows it finds) | `COUNT(*)` | `UPDATE`, 1 thread | 4 threads | 8 threads | `DELETE`, 1 thread | 4 threads | 8 threads |
|---|---|---|---|---|---|---|---|
| `n = 3` (10 000) | 26.3 | 57.9 | 38.5 (1.5x) | 37.0 (1.6x) | 140.0 | 127.4 | 108.4 |
| `n > 90` (90 000) | 24.4 | 292.9 | 317.0 | 303.9 | 423.3 | 413.4 | 418.5 |
| `n >= 50` (410 000) | 22.2 | 1 033.6 | 1 109.8 | 1 145.2 | 1 544.1 | 1 718.6 | 1 651.3 |

With 4 threads the search of 26 ms is about 6 ms, and an `UPDATE` of 10 000 rows goes from 58 to 38 ms. A change that finds
many rows spends its time on the rows (about 3 µs a row for an `UPDATE`, 4 to 12 for a `DELETE`, which also writes a mark
for each row in the file); the search is 11 % of it for 90 000 rows and 2 % for 410 000, so those do not change. The gain
is for `UPDATE` and `DELETE` on a large table, by a column with no index, that find few rows; the engine thread is then also
held for less time.

### 5.5 Joins and grouping

The measurements of divided joins and groupings are in `docs/joins.md` (section 3.4) and `docs/grouping.md` (section 3.2).

### 5.6 The range of an index

A range of up to a quarter of a table is read through the index (a wider one is a scan). It is not divided, because a timing
of its parts showed that the lookups are small: for 200 000 entries the lookups of the rows are 2 to 3 ms. What made a range
slow was elsewhere, and both causes were removed without threads:

- **The positions are merged, not sorted.** The entries of a group of equal keys are in the order of the rows, so the
  positions of a range are a few runs that are each in order (`grp < 2`: two runs; `id <= x`: one). `sort_positions` finds
  the runs and merges them two at a time; a range over many groups is as fast as a sort.
- **A range that is exactly the condition is not tested again** (`plan_is_exact`): every part of the condition is a bound of
  the range, so every row of the range meets it.

| Statement (rows) | 1 | 4 | 8 |
|---|---|---|---|
| `id <= 50000` (5 %) | 1.9 | 1.0 | 1.3 |
| `id <= 200000` (20 %) | 9.6 | 3.3 | 3.1 |
| `grp = 3` (10 %, every tenth row) | 16.3 | 8.5 | 7.6 |
| `grp < 2` (20 %, two groups) | 27.3 | 9.4 | 7.4 |
| `id <= 300000` (30 %, a scan: the index is not used) | 33.9 | 11.5 | 8.9 |

With a sort and a second test, `grp < 2` took 53 ms in one thread, more than a scan of the whole table. What is left of its
27 ms is the making of the answer (divided) and reading rows that are far apart in memory (`grp = 3` is every tenth row).
A hand-over would cost about what the lookups do.

## 6. Decisions

| Question | Decision | Why |
|---|---|---|
| Who divides | the read threads, with no new setting | the same number serves the one statement that has the computer to itself and the many that share it; a server with few statements gives its threads to the one that is large. A separate setting could be added later without changing the rest |
| How the work is cut | chunks of a fixed size, claimed one by one, the owner taking part | the same speed on a quiet computer, and the only way that stays right when a thread is slow or taken; no deadlock |
| The size of a chunk, and the smallest scan that is divided | 16 384 rows, and 2 chunks | measured: the size does not matter between 4 096 and 65 536 rows, and a scan under about 0.7 ms gains nothing |
| A statement with `LIMIT` and no `ORDER BY` | not divided | it usually stops early; dividing it would read chunks that are not needed |
| A change | the search for its rows is divided, the change is not | the read threads are idle while a change runs; the search is most of a change that finds few rows in a large table without an index |
| The text of the answer | divided on a reader thread, in every format but `table` | the text of a large answer was the largest part left in one thread |
| A range of an index | not divided; merged positions and no second test instead | the lookups are 2 to 3 ms of a range; the time was in the sort and the test |

## 7. Not included

- Dividing the changing of the rows of `UPDATE` and `DELETE` (the new rows, the file, the indexes: 3 to 12 µs a row, all in
  one thread).
- Dividing a statement on the engine thread (`read-threads = 0`): there are no threads to give. A server with large scans
  and no read threads should set `read-threads`.
- Reads that run beside a change (versions of rows).
- A divided `LIMIT` without `ORDER BY`, which would stop claiming when the first chunks have given enough rows. It would
  help a rare condition (the whole table read for ten rows) and waste work on the others.
- Dividing the text of the `table` format.

## 8. Tests

- `test_crew` (`tests/test_crew.c`) tests the crew alone, with 1 to 16 threads and under ThreadSanitizer: every chunk runs
  once, the results are in order, the first failure in the order of the chunks is the one found, the owner finishes a job
  when every thread is busy, a helper leaves a job for a statement that waits (at most one chunk later), and 40 pools with 4
  owners and 60 jobs each leave nothing behind.
- `test_scan` (`tests/test_scan.c`) runs the same statements divided and not divided, with chunks of 3 rows to 100 000 and
  1 to 8 threads, on tables with NULLs, contexts, shared tables and deleted rows, and compares the answers: scans and
  `COUNT(*)`; `ORDER BY ... LIMIT` (many equal keys, `OFFSET`, a `LIMIT` as large as the table, an expression and an error
  in the order, three contexts); the rows of the answer (the whole table, values worked out in the list, `ROW_CONTEXT`, an
  error in the list, a client in a context); changes on a table and on a copy without the crew; and the joins and groupings
  of their documents. A statement with an error in one row gives the message of one thread whatever the number of threads,
  and one that runs out of time gives the same code. Also under ThreadSanitizer.
- `test_result_to_json_crew` (in `tests/test_json.c`) and `test_crew_formats` (in `tests/test_format.c`) compare the text of
  every format made in chunks with the text made in one thread, byte for byte: every kind of value, the four CSV delimiters,
  commas, quotes and line breaks in text, chunks of 1 row to more than the table, 1 to 8 threads. Every JSON answer of the
  server tests with read threads, where a chunk is 8 rows, is also checked exactly.
- `test_index_range_rows` (in `tests/test_engine.c`) compares 14 conditions on ranges of indexes, each with no `LIMIT`,
  `LIMIT 5`, `LIMIT 5 OFFSET 7` and a large `LIMIT`, against the same statement on a copy of the table with no index, before
  and after deletes and after keys have changed.
- With `TEST_READ_CONFIG` a chunk is 8 rows, so the whole suite with read threads divides every scan of 16 rows or more.
  `test_long_reads` runs two readers with writers waiting at the barrier, under ThreadSanitizer. `make crash-test` runs with
  divided scans, and `windows/test-read-threads.ps1` on Windows.
- The tests were checked by breaking the code on purpose; each of these was caught: the owner not waiting for its helpers;
  a chunk claimed twice; `crew_stop_after` doing nothing; a helper not leaving for a statement that waits; the results put
  together in the wrong order; a chunk run twice; the error of the highest chunk taken instead of the lowest; the comma at
  the end of a chunk in `json`; no tail in `xml`; no head in `yaml`; the runs of a range not merged; every range
  taken as exact.
