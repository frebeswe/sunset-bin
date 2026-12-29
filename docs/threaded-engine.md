# The threaded engine

This document describes how a long change (an `ARCHIVE`, a big `DELETE`, a change of how a table is stored) runs on a thread of its own
beside the engine thread, so that it does not stop the clients that do not touch what it changes, and how changes of different tables
can run at the same time. It covers the problem, the rules that the design keeps, what a statement touches (its footprint), how the
engine thread decides what may start, what a statement that runs in a worker needs, what had to be made safe for several threads,
the setting, and how it is tested. It ends with the decisions and what was left out. Long reads on threads are described in
`docs/parallel-readers.md`, dividing one statement in `docs/parallel-scans.md`, and the threads of the network in `docs/io-threads.md`.

Three designs are in it. Sections 11 and 12 describe what runs. Section 11: an `UPDATE` or `DELETE` that **searches** for a long time and changes few rows has its search made
as a long read does, and only the change of the rows it found is made on the engine thread. Section 12: a change of one table, made on the engine thread, runs beside the long reads
and searches that do not touch that table, so that the barrier of `docs/parallel-readers.md` is a rule about tables and not about the whole server. Neither needs what section 6
makes safe. Sections 3 to 8 describe the whole design, which is **not built**: a long change runs in a worker, and changes of different tables run together. Section 1 holds the measurements of what runs.

## 1. Purpose and scope

Long reads run beside the engine thread (`docs/parallel-readers.md`), but **every change runs on the engine thread, alone**: while it
runs, no other client is served, and a change also waits until every long read has ended, whatever table the read is of. The changes
that take time are known:

`make bench-stall` runs one long statement of a table of a million rows while four clients read a small table by its key and two change
another small table (data in memory, so that the sync of the disk does not hide it). **The clients touch nothing of the big table.** What they
get while the statement runs, as a share of what they get in a quiet second, and the longest wait of any of them:

| Statement of the big table | Takes | Reads of the other table | Changes of the other table |
|---|---|---|---|
| `DELETE` of half of the rows | 1 232 ms | 0 %, wait 1 235 ms | 0 %, wait 1 232 ms |
| `ARCHIVE` of a quarter of the rows | 464 ms | 1 %, wait 464 ms | 1 %, wait 462 ms |
| `CREATE INDEX` | 266 ms | 0 %, wait 269 ms | 0 %, wait 267 ms |
| `ALTER TABLE ... SET STORAGE DISK` | 135 ms | 1 %, wait 135 ms | 1 %, wait 136 ms |
| `UPDATE` or `DELETE` of ten rows found by a scan, `read-threads = 0` (one part) | 55 to 59 ms | 3 to 4 % | 4 to 5 % |
| `UPDATE` or `DELETE` of ten rows found by a scan, `read-threads = 4`, in one part | 18 to 20 ms | 6 to 16 %, wait 20 ms | 6 to 22 %, wait 18 to 20 ms |
| the same, in two parts (section 11), the barrier of every table | 25 to 30 ms | 118 to 126 % (not stopped) | 4 to 11 %, wait 27 to 28 ms |
| the same, in two parts, a change waits for the tables it meets only (section 12) | 20 to 23 ms | 70 % (not stopped), wait 5 to 6 ms | **64 to 78 %**, wait 4 to 5 ms |
| a long read, `read-threads = 0` | 39 to 58 ms | 3 to 12 % | 3 to 13 % |
| a long read, `read-threads = 4`, the barrier of every table | 23 to 24 ms | 117 to 123 % (not stopped) | 0 to 16 %, wait 21 to 24 ms |
| a long read, `read-threads = 4`, section 12 | 23 to 29 ms | 73 to 81 %, wait 5 ms | **80 to 84 %**, wait 5 ms |

The rows with the barrier of every table are what `docs/parallel-readers.md` describes: a change waits for every long read, of whatever table. Section 12 replaced it. The reads of the small table keep
fewer statements than when the changes were held (the changes now use the engine thread and the cores that the reads had to themselves), but nothing waits for more than 6 ms; the statements of the engine thread itself
(`CREATE INDEX`, the `DELETE` of half of the rows, `ARCHIVE`, `SET STORAGE`) still stop every client, as before.

For that time a read by key of **another** table waits too, though the statement has nothing to do with it. A server whose changes
are short (the load of the server that was measured: no change over 73 ms in twelve hours) does not need this, and the design is
made so that it does not pay for it. A server that archives, restructures and deletes in bulk while clients work does.

The aim: a client that does not touch the tables of a long change goes on at the speed it had, whether it reads or changes, and
two long changes of different tables run at the same time.

## 2. Rules

- **A small install is not touched.** With `read-threads = 0` (the default) nothing runs in another thread and a statement pays
  nothing for what is described here.
- **The same answers in the same order.** A client sees its statements run one after the other. A statement sees what every
  statement that came before it **and touches one of its tables** did. Two statements that touch no table in common have no order between
  them (two sessions never had one).
- **One copy of the data.** There are no versions of rows: a statement that changes a table has it alone, and a read of it waits
  (`docs/parallel-readers.md`, section 7). What is new is that "alone" is a table and not the whole server.
- **The short statements pay nothing.** A statement that is short is run on the engine thread, with no hand-over, as now.
- **What is not understood runs alone.** A statement whose footprint is not known, and every statement in a transaction, is treated
  as touching the whole database (section 3); a statement of the server (`BACKUP`, `SHUTDOWN`, `SET SERVER`, `CREATE DATABASE`) as touching all
  of it. A wrong guess costs speed and never an answer.

## 3. What a statement touches

Every statement has a **footprint**, worked out from the parsed statement and the catalog before it runs
(`sunset_stmt_footprint`, `src/engine.h`):

```
reads    the tables (and lists) that it reads
writes   the tables (and lists) that it changes
scope    TABLES (the sets above), DATABASE (all the tables of the database and its catalog), or SERVER (everything)
```

- A `SELECT` reads the tables of its `FROM` and joins, of its sub-queries and `WITH`, and of the views it names, down to the tables at the
  bottom of a view, and the lists of `IN LIST`. A table with `INCLUDING ARCHIVE` is the same table: its segments are part of it.
- An `INSERT`, `UPDATE` or `DELETE` writes its table and reads what its `WHERE`, its `SELECT` and its values read. **A foreign key adds
  the other table**: a change of a child reads the parents that it checks, and a `DELETE` or `UPDATE` of a parent writes every table that
  is cascaded into (`docs/lists-and-foreign-keys.md`, as `needs_cells` already looks at them for the locks on cells). A change through a view
  writes the table at the bottom of it.
- `ARCHIVE`, `UNARCHIVE`, `PURGE ARCHIVE`, `MERGE ARCHIVE`, `ALTER TABLE` (a column, an index, the storage, a file name), `CREATE INDEX`,
  `COPY TABLE`, `MOVE` and `LOCK` write their table (a `LOCK` of a cell is a write of that table: the cells of a table do not move while a
  statement of it runs, section 5.3); a `COPY TABLE` reads the table that it copies.
- **`DATABASE`** is for what changes the catalog or the shape of the database: `CREATE`, `DROP` and `RENAME` of a table, list, view, context or
  index, `SET CONTEXT` of the database, `ALTER DATABASE`, `USE`, and every statement of a database whose transactions are `ALWAYS`, or of a session that
  has an open transaction, or a `BEGIN`, `COMMIT` or `ROLLBACK` (a transaction is applied to the database as a whole, `Database.applied`:
  `docs/transactions.md`).
- **`SERVER`** is for `BACKUP`, `RESTORE`, `COPY DATABASE`, `CREATE DATABASE`, `DROP DATABASE`, `SET SERVER`, `SHUTDOWN` and `RESTART`.

The footprint is **conservative**: it may name a table that the statement does not touch in the end, never leave one out. In the
tests every access of a statement to a table is checked against its footprint (section 8), so that a missing table is found by the whole suite and not by a
client.

Two footprints **conflict** when one writes what the other reads or writes, when either is `DATABASE` and the other is in that
database, or when either is `SERVER`.

## 4. Who decides, and who runs

**The engine thread decides, and nothing else.** It takes the requests in the order they come (`docs/io-threads.md`, section 3), works out the footprint
of each, and keeps the list of the statements that run in workers (each with its footprint). For a request:

1. **It conflicts with a statement that runs.** It is put aside in the list of held requests (`docs/parallel-readers.md`, section 3.3), as a change
   is now when a read runs.
2. **It conflicts with a held request that came before it.** It is put aside too: it never passes a statement that it conflicts with
   (otherwise a stream of reads of a table would keep a change of it waiting for ever; this is the rule of `Api.gate` made for every table).
   A statement that conflicts with none of the held requests passes them, as a short read does now.
3. **Otherwise it starts**: on the engine thread if it is short, in a worker if it is long.

When a worker ends, the engine thread takes its answer, removes it from the list, and tries the held requests again from the front
(in the order they came, as now; the two rounds of section 3.3 of the readers are no longer needed: a change and a read of one table are in
order, and others do not wait for them). The statements of one session still run one after the other (`ApiSession.reading` becomes
"the session has a statement in a worker").

**Short or long.** A read is long by the estimate that is used now (`select_cost`, 20 000 rows). A change is long when it is one of
`ARCHIVE`, `UNARCHIVE`, `PURGE ARCHIVE`, `MERGE ARCHIVE`, `COPY TABLE`, `CREATE INDEX` or an `ALTER TABLE` of a table of more than 20 000 rows, or
an `INSERT`, `UPDATE` or `DELETE` that is estimated to touch more than 20 000 rows (the estimate of the `WHERE` as for a `SELECT`, and the rows of a `VALUES` list or a
`SELECT`). A long statement goes to a worker if there is a free one; with none free, it waits as a held request does.

**Short changes run on the engine thread, one after the other, and a long change of other tables runs beside them.** Two short changes never
run at the same time: they take microseconds, and the hand-over would cost more than it gives. What runs at the same time is a long statement in a
worker and what the engine thread does, and long statements in several workers.

## 5. What a statement in a worker needs

### 5.1 A copy of the engine for each statement

A read has one already (`make_view`, `docs/parallel-readers.md`, section 3.4). A change gets the same: the struct `Sunset` is copied for the
statement, with its database, session, context, deadline and its own cache of `ROW_CONTEXT` paths. Everything the copy points to is shared:
the databases, the sessions, the lock table, the settings. What a statement writes in `Sunset` itself (`cur`, `deadline`, `rowctx`, `stmt_now`,
`subq`) is the copy's. The fields that a change writes **in the engine** and that are not the statement's (`group`, `backup`, `shell_tx`, the list of
open databases) belong to statements whose footprint is `DATABASE` or `SERVER`, which run alone.

### 5.2 What a change of one table touches besides the table

Where the engine keeps a count or a list that every statement may change, it is made safe for two threads (section 6). What a statement
does to a table (rows, indexes, the file, the stamp index, the list of rows, the archive segments, `next_rowid`, the sequences of its columns) is its
own: the footprint is what keeps two statements from it. After a change the statement **prepares the indexes of the tables it wrote** and no others
(`prepare_reads`, now for the whole database).

### 5.3 The locks on cells

A change looks at the locks of other sessions on the cells of its table and may take its own (`needs_cells`, `session_gate_is_clear_for`).
A `LOCK` and an `UNLOCK` of a table are a write of the table (section 3), so the cells of a table are fixed while a statement of it runs. The lock table is
one structure for every table, so it has **a mutex that is held for the length of a look-up or an insert, never over a statement**; a statement
that waits for a lock does not hold anything (it is put aside as now, `SUNSET_WOULD_BLOCK`).

### 5.4 The catalog

Some changes write the catalog (a segment is added, the storage or a file name of a table changes). The catalog is one file for the database, written from
what the tables say. So a database has **a mutex for the catalog**: a statement changes the fields of its table that the catalog holds and writes the
catalog under it (the swap of a new table file and the catalog line that names it stay one step, as they are now), and the catalog is never written
while a table's fields are half changed. The statements that change the catalog without a table (`CREATE TABLE`, ...) have the footprint
`DATABASE` and do not run beside any other.

## 6. What had to be made safe

The code was gone through for what a change shares with the other statements (the list was checked by the tests of section 8; a place
that was missed is a data race, which ThreadSanitizer reports):

1. **The counts of memory** (`table_memory`, `index_memory`, `tx_memory`, what `sunset_memory_used` adds up and `memory-limit` looks at) are
   relaxed atomics. The limit is checked against a sum that other threads change as it is made, so a statement may go over the limit by what
   the others add at that moment (and not by more: each checks it as it goes).
2. **Group commit** (`Sunset.group`: the count of statements that have left their sync for `sunset_flush`) and the count of syncs (`sync_calls`) are atomics.
3. **The lock table and the catalog** have the mutexes of 5.3 and 5.4.
4. **`prepare_reads`** works on the tables that the statement wrote (5.2).
5. **The globals of the sorts.** A comparison function that has to see a column or a direction through a global (`top_bound_desc`, `cmp_seg_table`
   and others that the search found) takes it from the thread (`_Thread_local`) or from an argument (`qsort_r`).
6. **The session** of a statement in a worker is pinned, as for a read (`session_pin`): it does not expire and is freed by the last unpin.
7. **The log and the counters of the server** are written by the engine thread when the answer is taken, as for a read.
8. **A table is written by one statement**, by the footprint: what its code assumes (no two threads in `table_insert`, `index_add`) stays true.

## 7. The setting

The pool of `read-threads` is the pool of the workers: the same threads run long reads, the parts of a divided scan and long changes (one thread for a
long change, which does not divide). No new setting, and `read-threads = 0` means that every statement runs on the engine thread as before. Use at most the
cores minus the I/O threads minus one, as now. **Not decided:** whether the name should become `work-threads`; it is left, since a rename breaks a
`server.conf` for nothing.

## 8. Tests

- **The footprint is checked by the whole suite.** In a test build every access of a statement to a table (`db_find_table`, `need_table`, the lookup of a
  list or a view) is looked at against the footprint that the statement was given, and a table that is not in it is an error that stops the test
  (`SUNSET_TEST_FOOTPRINT=1`, on in `make test`). The statements of every test, whatever they test, prove that the footprint is wide enough.
- `tests/test_footprint.c`: the footprint of every kind of statement by itself (views over views, sub-queries, `WITH`, joins, foreign keys with
  cascades in both directions, a change through a view, lists, `INSERT ... SELECT`, a statement in a transaction, the statements of the server), and
  that two statements conflict as they should.
- `tests/test_workers.c`: a long `DELETE`, `ARCHIVE`, `ALTER` and `SET STORAGE` of one table run in workers while the main thread reads and changes
  **other** tables (the answers are those of the same statements run one after the other), and while it reads and changes the **same** table (the held
  statements start after, in order, and see what the change did); two long changes of different tables at the same time; a statement of a session
  that waits for the end of its own long change; a session that is closed, or ends, while its change runs; `statement-timeout` in a long change;
  a change of a table that a foreign key reaches.
- The whole suite runs with 2 read threads and a limit of 1 row for "long" (`SUNSET_TEST_READ_THREADS=2`, as for reads), alone and with 2 I/O threads, under
  ThreadSanitizer (`make MODE=tsan test`), in the fuzz test and in `make crash-test` (the server killed in the middle of a long change in a worker).
- `make bench-workers` measures what a long change does to the others: the clients of `make bench` reading and changing other tables while one
  client runs a `DELETE` of 500 000 rows, an `ARCHIVE` and a `SET STORAGE DISK`, with `read-threads = 0` (they stop for the whole time) and with 2 and 4.

## 9. Decisions

| Question | Decision | Why |
|---|---|---|
| Who decides what runs | the engine thread, alone, in the order of the requests | no lock for the decision; the order of the statements of a table is the order of the requests |
| What keeps two statements apart | a footprint of tables, worked out before the statement runs, conservative, checked by the whole test suite | a lock taken as a statement goes would have to be tried against every access of the code; this is one place, and a missing table is found at once |
| Reads and changes of one table | still alone: a change waits for the reads of its table, and a read waits for the change | versions of rows are a different, much bigger design; this takes away the waiting for tables that have nothing to do with it |
| A request that conflicts with a held request | waits behind it | the rule of `Api.gate`, for every table; without it a stream of reads keeps a change waiting for ever |
| Where short changes run | on the engine thread, one after the other | they take microseconds; a hand-over takes 50 µs; two at a time would need every counter safe for every statement, for nothing |
| Which changes are long | the archive statements, `COPY TABLE`, `CREATE INDEX`, `ALTER TABLE` of a big table, and the changes that are estimated to touch more than 20 000 rows | the ones that were measured to take a second or more; the limit is the one of the reads |
| Transactions | a statement in a transaction, and every statement of a database with `ALWAYS`, has the whole database as its footprint | a transaction is applied to the database as a whole; this is what runs now, and a transaction that knows its tables is a design of its own |
| The pool | the one of `read-threads` | a long change is one more long statement; a second setting would have to be told apart from it |
| The copy of the engine for a change | the same as for a read | the code of a statement reads its session, context and deadline from `Sunset`; a copy is how a read already runs in a thread |
| A change that searches long and changes few rows | the search runs as a long read and the change on the engine thread; the search counts as a read that runs until its change has been made, and there is one at a time (section 11) | the search is what takes the time (section 1), it is a read already, and the engine thread then does no work that has not been made safe |
| What a change waits for | the long reads and open searches whose tables it writes, and no others (section 12) | the barrier made every change wait for every read, whatever the table, though the two share nothing |
| What a read counts the memory from | the memory in use when it was handed over | the count of an index is made from its blocks, which a change on the engine thread writes; walking them from a reader would be a race, and the limit is a limit of kind |
| What `ended` means | the thread has set it when it is done with the tables; a change does not wait for the engine thread to take the answer | the answer is taken at the next turn; waiting for that would hold a change for a turn that nothing needs |
| Which changes are table-wise | an `INSERT`, `UPDATE` or `DELETE` of a plain table, of a session with no transaction, in a database with none open and not `ALWAYS`; every other statement has the whole server as its footprint | these are the statements that clients make all the time and whose footprint is cheap and certain; the rest keeps the rule that is now, which is right |
| The order of held requests | a request never passes a held request that it conflicts with, and passes the others; the two rounds stay, and a long read that the first round holds is not noted | this is the rule of `Api.gate`, for each table; it keeps a stream of reads of one table from holding a change of it for ever, and does not hold the other tables; without the rounds a scan in the middle of a round of writers cut it |
| What `sunset_memory_used` is | a sum of atomics that is not taken at one moment | the limit is a limit of kind, and an exact sum would need a lock on every insert |

## 10. Not included

- **Reads of a table that a statement is changing** (versions of rows, `docs/parallel-readers.md`, section 7) and **several writers of one table**.
- **Transactions that run beside others.** A transaction that names its tables as it goes, and applies its changes at its `COMMIT` to
  those tables only, is the next step for a server that runs `ALWAYS`; until then such a database runs its statements one at a time.
- **`BACKUP`, `COPY DATABASE` and `RESTORE` beside a long change.** They start when no statement runs and are held behind a
  long change as every `SERVER` statement is (the files of a backup are those of one moment, `docs/backup.md`).
- **Stopping a long change that has begun.** `statement-timeout` and a closed session stop it as they stop a statement now; a change in a worker
  is not cancelled by a client that goes away.
- **Dividing a long change among threads** (a `DELETE` of 500 000 rows on four threads). The search for the rows can be divided, as
  `docs/parallel-scans.md` does for `UPDATE` and `DELETE`; the change itself is one thread.

## 11. The search of a change as a read

### 11.1 What takes the time

An `UPDATE` or a `DELETE` has two parts. The **search** finds the rows that meet the `WHERE` (`find_matches`); it only reads the table. The
**change** checks the rows (`check_writable`, the cells that other sessions have locked, the keys, the foreign keys), writes the new rows, the indexes and
the file, and commits. For a client whose code searches in a clumsy way and changes few rows, the search is all of the time: the measurements of
section 1 for ten rows found by a scan take 55 ms with `read-threads = 0` and 20 ms with 4, and the change of ten rows takes microseconds. For a change of many rows the
change is most of the time (`docs/parallel-scans.md`, section 5.4: the search is 2 % of an `UPDATE` of 410 000 rows), and this section does nothing for it;
section 4 is what does.

### 11.2 The two parts

An `UPDATE` or a `DELETE` is run in two parts when all of this is so (`sunset_search_prepare`):

- the server has read threads, and the statement is of a table, with a `WHERE`, of a session that has no transaction, in a database that has none open and does not run `ALWAYS`;
- it is not through a view, not of a table of the system (`$`), and its `WHERE` has no sub-query (the sub-query would be worked out again by the change);
- the search is estimated to look at more rows than a long read does (20 000: `select_cost` of a `SELECT` with the same `WHERE`).

Any other statement is run in one part, as it is.

1. **The search, in a reader thread.** The statement goes to the reader threads as a long read does: a copy of `Sunset` for it (`make_view`), the session pinned, and `API_READ`. The thread binds the `WHERE`, plans it and calls `find_matches`;
   the search divides itself among the read threads that are idle, as that of a long `SELECT` does. What it makes is the list of the positions of the rows (`PosList`); nothing is written.
2. **The change, on the engine thread.** When the thread is done, the engine thread takes the list in `finish_reads`, as it takes a read, and runs the statement as the ordinary way runs it
   (`sunset_session_exec_stmt`: the checks of the session, the transaction, the journal, the sync) with one difference: `exec_update` and `exec_delete` take the rows from the list
   (`Sunset.found`, `matches_of`) and do not search. The answer is made by the engine thread, as for every change.

The code of the statement is the code that is now: the two functions differ in one call. The hand-over costs about the same as that of a long read.

### 11.3 What keeps the rows where the search saw them

The list holds positions of rows, and they are only right while the table is not changed (a `DELETE` can also change the tables that a foreign key reaches). So:

- **A search counts as a read that runs until its change has been made**, not only until its thread has returned. The server adds the open searches to the reads that the API asks about (`readers_running_hook`), and a change that waits for the reads
  (`wait_for_readers`) makes the change of a search that has ended before it goes on (`readers_wait_hook`). Every change, the jobs of the queue and `POST /v1/contexts` wait for that, as they wait for the reads.
- **A search is held by a search that it meets.** A second `UPDATE` or `DELETE` that would be made in two parts is held, in the order of the requests, until the change of the first has been made if the two touch a table in common (12.3, rule 5): its change would otherwise
  be made on a table that the first had changed. Searches of different tables run together.
- **A change that waits ahead of it holds it too** (`Api.gate`): a search is a long read for that rule, so a stream of searches does not keep a change waiting for ever. The statements of its session follow it.
- **Reads go on**, of every table, also of the table that the search is of: nothing is written until the change. A long read that began while the search ran may be reading the table still when the
  search ends, so **the change is made when no read runs that meets it** (12.3, rule 6): it waits in the list of the server until that read has ended, and the reads of its tables that come meanwhile stay behind it.

**When the change cannot be made at once the statement is run in one part.** If the search fails with anything but `ERR_STATEMENT_TIMEOUT` (which is its answer), the statement is asked for again and run the ordinary way, which gives the error it should
(a search does the checks in another order than a change). If the change finds a cell locked by another session (`SUNSET_WOULD_BLOCK`) nothing has been written, and the statement is asked for again in the same way and waits for the lock as it does now.
The session is told to run its next statement in one part (`ApiSession.whole`), and the request goes first in the list of the held requests, before the statements of its session that have waited for it.

### 11.4 What it needs

- **Nothing that section 6 lists.** The thread runs the code of a read, and nothing is written outside the statement's copy. The change is on the engine thread, which is alone.
- **The estimate of the search** is `select_cost` of a copy of the statement that reads like a `SELECT` (no `LIMIT`, no `ORDER BY`, the live rows).
- **The deadline** is that of each part: the search has the `statement-timeout` and the change has it again (`run_stmt` sets it). A statement may take twice the limit in the worst case, but never keeps another statement waiting for more than one.
- **The cells.** `gate_cells` and `session_gate` are in the second part and see the locks as they are then.
- **A session** has one statement at a time (`ApiSession.reading`), through both parts, and is pinned from the hand-over to the answer. A session that is closed meanwhile has its change answered with an error (the session has ended) and nothing is written.
- **The answer is held for the sync** as that of any change (group commit): the engine thread counts the syncs that the change deferred, as `dispatch` does.

### 11.5 What it gives

The search no longer holds the engine thread, so what the engine thread serves goes on: the short reads and the statements by key of every table, and the long reads.
The changes of **other** tables are not held by the search either (section 12).
A change that finds many rows is not helped (11.1).

`make bench-stall`, 1 000 000 rows, `read-threads = 4`, ten rows found by a scan:

| Statement | Takes | Reads of the other table | Changes of the other table |
|---|---|---|---|
| `UPDATE`, in one part (before) | 20 ms | 16 %, wait 20 ms | 22 %, wait 18 ms |
| `DELETE`, in one part (before) | 18 ms | 6 %, wait 20 ms | 6 %, wait 20 ms |
| `UPDATE`, in two parts | 25 ms | **126 % (not stopped)**, wait 4 ms | 4 %, wait 27 ms |
| `DELETE`, in two parts | 30 ms | **118 % (not stopped)**, wait 7 ms | 11 %, wait 28 ms |

The statement itself takes 5 to 12 ms longer (the hand-over, and the search competes with the clients for the threads). With `read-threads = 0` nothing changes: the statement is run in one part.

### 11.6 Tests

- `tests/test_api.c`: `test_search_in_two_parts` runs nine statements (a scan, a range of the index, an `IN` list, parameters, no row, every row, with `UPDATE` and `DELETE`) on two databases, one with the limit of a long read at 1 row and one
  at a million, and the answers and the rows after each are the same; `test_search_holds_changes`: while a search runs, a second search and a change are held, the statements of its session follow it, a short read of another session is answered and sees the
  old rows, and the change is made when the search is finished; `test_search_waits_for_a_lock`: a cell locked by another session makes the statement run in one part, wait, and go on after the `UNLOCK`.
- `tests/test_server.c`: `test_search_of_a_change` with four writers (two search a group and add 1, two add to one row) and a reader at the same time, six rounds, the sums checked at the end, and a session that is closed while its search runs. It runs with the
  I/O threads and under ThreadSanitizer. `test_long_reads` makes its `UPDATE` and `DELETE` in two parts too. `test_search_with_readers` runs searches of a table while long reads of the same table run, 40 rounds;
  only ThreadSanitizer sees what is wrong if the change is made while a read scans (the engine thread writes rows that a reader thread reads).
- The whole suite with 2 read threads and a limit of 1 row (`SUNSET_TEST_READ_THREADS=2`, `make test`) makes every `UPDATE` and `DELETE` with a `WHERE` of more than one row in two parts: `test_server`, `test_backend`, `test_client` and `test_fuzz`.
- `make bench-stall` is the measurement of 11.5.

## 12. Changes beside reads of other tables

### 12.1 What waited

A change waited until **no** long read ran (`docs/parallel-readers.md`, section 3.2), and so did the change of a search. The tables of the read and of the change were not looked at. The
measurements of section 1 show the price: while a long read or a search ran on a big table (20 to 30 ms), the changes of **another** small table got 0 to 16 % of what they get in a quiet moment,
and waited 20 to 28 ms. A short change on the engine thread, of one table, and a read in a thread, of others, do not touch the same data. Section 12 makes the barrier a rule about **tables**.

Only a change that runs on the engine thread beside a read in a thread is at issue: two changes are never run at the same time (section 4), and a short read runs on the engine thread, so it never
runs beside a change. What is new is a footprint (section 3) for the reads in threads and for the changes that may run beside them, and the rule that tells whether the two meet (`src/footprint.c`).

### 12.2 What a statement touches

A footprint is a set of **names of tables and lists** of one database (a name is kept as `database`, a separator and the name; a view counts for itself and for the tables and lists at the bottom of it), for what a
statement reads and for what it writes, or one of two flags: it reads something that cannot be named (`all_r`), or it is the **whole server** (`all_w`).

- **A read in a thread** (a long `SELECT`, and the search of an `UPDATE` or `DELETE`) has the tables that it reads: those of its `FROM` and joins, of its sub-queries and `WITH`, of the SELECTs in its `FROM`,
  of the parts of a `UNION`, and of the views that it names, down to the tables at the bottom (`sunset_read_footprint`); an archive is part of its table. It is worked out when the statement is handed over (a walk of the tree and of the
  definitions of the views, small beside the estimate of the cost that is made then). A view that does not parse, or is deeper than the engine reads, and a table of the system (`$`), is `all_r`: it meets every writer.
- **A change that may run beside a read** has the tables that it **writes**: its table, and for a `DELETE` every table that a foreign key can write through it (the tables of the keys that refer to it and cascade, and theirs again:
  `fk_links_to`; a shared parent never cascades, `docs/lists-and-foreign-keys.md`; a table that cascades into itself ends the walk). What it reads (the parents that it checks, the lists of its columns, the tables of a sub-query in its
  `WHERE` or `VALUES`, the `SELECT` of an `INSERT ... SELECT`) is in the footprint too, for the order of the changes among themselves; a read of the same table does not meet a read.
  These statements are an `INSERT`, `UPDATE` or `DELETE` of a plain table (not a view, not `$`, not `BY QUEUE`), of a session that has no transaction, in a database that has none open and is not `ALWAYS` (`sunset_change_footprint`).
  The search of 11.2 has the same footprint, from the time it is handed over until its change has been made, since the rows that it found are only right while those tables stand still (11.3).
- **Every other change** (`CREATE`, `DROP`, `ALTER`, `ARCHIVE`, `COPY`, `LOCK`, `MOVE`, `SET`, `BACKUP`, a statement in a transaction, a name that is not a table, the queue, `POST /v1/contexts`, a change through a view) is the
  **whole server**: it meets every read, and waits until none runs, as it did. A wrong guess costs speed and never an answer: a footprint that is wider than it need be only holds a change that could have gone.

**Two footprints meet** when one writes a name that the other reads or writes, or when one is the whole server and the other touches anything; two reads never meet, and a `SELECT` of no table meets nobody.

### 12.3 Who waits for whom

The API keeps the list of the reads that are open (a long read from its hand-over until it has been answered, a search until its change has been made), each with its footprint and a flag that the thread sets when it has
ended (`ended`: it is done with the tables, so a change may run though the engine thread has not taken the answer yet). The count that the API asks the server for (`ApiReaderHooks.running`) is used only where a statement
has to wait for **every** read (a request that waited for a lock and is asked again, the queue, `POST /v1/contexts`): that is the whole server.

1. **A change runs at once** on the engine thread if no read that is open and has not ended reads what it writes, and no search that is open meets it.
2. **Otherwise it is put aside** (`API_HOLD`) with its session behind it, and the API notes what it touches for the round.
3. **A request never passes a request that is put aside and that it meets.** A long read or a search that meets one is held behind it, a change is held behind one that it meets (the footprints of section 3: one reads or writes what the other writes).
   A request that meets none goes on. A short read passes all: it is as if it came first, and it changes nothing.
4. **When a read has ended**, the held requests are asked again in the order they came, in **two rounds** as before: first the changes go on and every long read stays where it is (`api_retry_begin(api, true)`), then the rest. The
   list of what the held requests touch is made anew at the start of each round, so that a request meets only those ahead of it. A long read that waits only because of the first round is not noted: a change may pass it
   (otherwise a scan in the middle of a round of writers of its own table would cut the round: the reason for the two rounds, `docs/parallel-readers.md`, section 3.3).
5. **A search** is held while its footprint meets that of an open search or of a request that waits ahead of it: searches of different tables run together, and a search of a table that no other search touches is not held by one of another.
6. **The change of a search** is made when no read that has not ended reads what it writes. If one does when the search ends, the search is kept (`API_FINISH_WAIT`: nothing is done, the job waits in a list of the server, the session stays behind it)
   and the change is made when that read has ended; the long reads and searches that meet it and come meanwhile are held behind it (rule 3). The engine thread does not wait; the server tries the list again whenever a read has ended.

### 12.4 What a change shares with the reads of other tables

A change writes the rows, indexes, file, stamp index, row list and counters of **its own tables** (the footprint is what keeps a read from them). What it shares with a reader thread that reads **other** tables:

1. **The memory in use** (`sunset_memory_used`) is added up from the rows and indexes of every table of every database, by the reads that check `memory-limit` (`check_memory`). The count of an index is made from its blocks
   (`index_memory` walks `chunks`), so it is not a number that can be made an atomic. A read in a thread therefore counts from **the memory in use when it was handed over** (`Sunset.mem_base`, taken by the engine thread, which writes
   nothing then) plus what the read itself takes; it does not walk the tables. The limit is a limit of kind, as section 6 says: a read may go over it by what the changes add while it runs.
2. **`prepare_reads`** after a change looks at every table, but it writes only to an index whose list of blocks is not ready (`index_prepare`), and that is a table that the change wrote. A table that a read reads is ready.
3. **The rest** was gone through for a write outside the tables of a statement: the catalog of the contexts changes only with `CREATE CONTEXT` and the like (the whole server), the lock table and the sessions are not read by a read
   (`docs/parallel-readers.md`, section 3.5, item 6), the log, the group commit and the counters of the server are the engine thread's, and the `sync` of the table files is made on the engine thread. The tests of 12.6 under
   ThreadSanitizer found nothing else.

Nothing of section 6 beyond this is needed: no statement runs in a worker, so the code of a change is not run in two threads.

### 12.5 What it gives

A client that reads or changes a table that no long read or search touches goes on at its own speed, while a long read, a search, or the change of a search of other tables runs. A change of a table that a read touches waits
for that read, as before, and what waits does not hold the engine thread. A long change on the engine thread (a `DELETE` of half of a big table) still stops everything while it runs; that is sections 4 and 5.
`make bench-stall`, 1 000 000 rows, `read-threads = 4` (the table of section 1): the changes of the other small table keep 64 to 84 % of what they get in a quiet second while a long read or a search of `big` runs, and the longest
wait of any of them is 4 to 5 ms (before: 0 to 16 %, 21 to 28 ms). The reads of the small table keep 70 to 81 %: the changes now take the engine thread and the cores that they had to themselves.

### 12.6 Tests

- `tests/test_footprint.c`: the rule that two footprints meet (two reads never, a writer and a reader of one table, the same name in another database, the whole server, a read of everything), and the footprint of every kind of statement:
  joins, sub-queries in the items and in the `WHERE`, `UNION`, a `SELECT` as a table, a view of a view, a view of a `UNION`, `WITH`, `$`; an `INSERT`, `UPDATE`, `DELETE` with the parents and the lists that they read; a cascade through two levels and one
  that reaches itself; and that a view, a table that is not there, `$`, `CREATE`, `ALTER`, `DROP`, `ARCHIVE`, a statement in a transaction and one of a database that runs `ALWAYS` are the whole server.
- `tests/test_api.c`: `test_tables_meet` (a change of `b` goes while a long read of `a` runs and a change of `a` is held; a request is held behind a held change that it meets and goes past one that it does not; a read through a view and one with
  a sub-query hold the changes of their tables; a read of a child holds the `DELETE` of its parent and not the `INSERT`; a change that is not of a plain table and a change through a view meet every read),
  `test_searches_meet` (searches of two tables run together; the change of a search waits for a long read that began meanwhile and the reads of its table stay behind it; a short read goes on), and the earlier tests as they were.
- `tests/test_server.c`: `test_tables_beside_reads` (changes and searches of `ta` and `tb` and long reads of both at once, with I/O threads and under ThreadSanitizer, the sums checked) and `test_search_with_readers` (the reads and the search of one table).
  The whole suite under ThreadSanitizer, with 2 read threads and a limit of 1 row for "long" (`SUNSET_TEST_READ_THREADS=2`), is what finds a write that the footprint does not name.
- `make bench-stall` is the measurement of 12.5.
