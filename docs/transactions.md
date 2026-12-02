# Transactions

This document describes transactions in Sunset: the three levels that a database can have, the statements, what
other sessions see while a transaction is open and how two transactions keep out of each other's way, how the
changes are kept in memory and made lasting at `COMMIT`, how Sunset Studio and the shell show a transaction, and
what it costs. It ends with the decisions, what was left out and how it is tested.

## 1. Purpose and scope

Every statement of sunset is all or nothing by itself. A transaction makes a **group** of changes all or nothing:
an order and its lines, or money taken from one account and put in another, are several statements, and without
a transaction a failure of the second (a key, a lock, the connection) leaves the first in place. With several users
working in the same database through Sunset Studio, and with joins and sub-queries that make it natural to change
several tables, that is what a transaction is for.

Not every database wants transactions: a log, a cache or a simple list is fine without, and a transaction asks
something of the user (to end it). So transactions are chosen **for each database**, at one of three levels.

## 2. The three levels

| Level | Written | What it is |
|---|---|---|
| **Off** | `TRANSACTIONS OFF` | no transactions: every statement is its own, and `BEGIN` is refused. The default of every database |
| **Optional** | `TRANSACTIONS OPTIONAL` | every statement is its own, unless a transaction is begun with `BEGIN`; then the changes wait for `COMMIT` or `ROLLBACK` |
| **Always** | `TRANSACTIONS ALWAYS` | the first change of a session begins a transaction by itself, and every change waits for `COMMIT` or `ROLLBACK`. `BEGIN` is allowed and does nothing more |

```sql
ALTER DATABASE shop SET TRANSACTIONS OPTIONAL;   -- the administrator
SHOW DATABASES;                                  -- a column transactions: off, optional, always

BEGIN;                                           -- OPTIONAL: from here the changes are one
INSERT INTO orders (customer_id) VALUES (7);
INSERT INTO order_line (order_id, part_no, quantity) VALUES (31, 1001, 2);
COMMIT;                                          -- or ROLLBACK: as if nothing had been done
```

The names say what is decided: whether there are transactions, and whether one is begun by choice or always.
`OFF` reads as one setting with the other two (rather than `NONE`), and `ALWAYS` says what it does (where "implicit"
or "auto" would sound like autocommit, which is what `OFF` is).

**Changing the level** (`ALTER DATABASE shop SET TRANSACTIONS OFF | OPTIONAL | ALWAYS`, the administrator) is kept
in the catalog of the database. It is refused while a transaction is open in the database ("2 transactions are open:
they end first"), so that no session is left in a transaction that its database no longer has. It does not change
what has been committed.

## 3. The statements

- **`BEGIN`** (also `BEGIN TRANSACTION`, `START TRANSACTION`) begins a transaction in the session. In a database that
  is `OFF` it is refused ("the database shop has no transactions: ALTER DATABASE shop SET TRANSACTIONS OPTIONAL"), and
  so is a `BEGIN` in an open transaction ("a transaction is open: COMMIT or ROLLBACK first").
- **`COMMIT`** makes the changes of the transaction lasting and seen by everyone, at once. Its answer says what it
  held (`COMMIT (3 changes in 2 tables)`). Without a transaction it is an error in a database that is `OFF`, and says
  that there is nothing to commit in the others.
- **`ROLLBACK`** takes the changes back: the rows are as they were when the transaction began. Its answers are like
  those of `COMMIT`.
- **What is in a transaction:** the rows, changed by `INSERT`, `UPDATE`, `DELETE` and `MOVE`. The catalog is not:
  `CREATE`, `ALTER` and `DROP` of tables, indexes, lists, views and contexts are refused while a transaction is open
  ("COMMIT or ROLLBACK first: CREATE TABLE is not part of a transaction"), and so is a change of the values of a
  lookup list (`ALTER LIST ... ADD`). A `SELECT` in a transaction sees its changes.
- **A transaction belongs to the session and to one database.** A change on another database in it is refused, and a
  read of another database sees that database as committed. `USE` of another database is refused while a transaction
  is open.
- **A statement that fails in a transaction** changes nothing, as every statement, and the transaction goes on with
  what it had: the user can correct the statement, or roll back.
- **The end of a session** (`quit`, a closed connection, a session that expires, the server stopping) rolls back its
  open transaction.
- **`SHOW TRANSACTION`** says whether one is open (columns `open`, `began`, `idle_seconds`, `changes`, `tables`,
  `database`, `transactions`). **`SHOW TRANSACTIONS`** (the administrator) lists the open transactions of the database
  (`session`, `client`, `began`, `idle_seconds`, `changes`, `tables`, `implicit`).
- **Over HTTP**, an answer carries `X-Sunset-Transaction: open` while the session has a transaction, and a session
  whose transaction was rolled back by the timeout (section 5.3) is told with `409 transaction_lost`.

## 4. What others see, and how transactions keep apart

**The others see the database as it was committed** ("read committed"): a change that is not committed is seen only
by the session that made it. A statement of another session reads the committed rows; a transaction reads the
committed rows and its own changes. Each statement sees what was committed when it began, so two `SELECT`s of one
transaction can see a change that another session committed between them, as in PostgreSQL and Oracle by default.
Nothing reads a change that may be rolled back.

**Two transactions never change the same cell.** A transaction holds the **cells that it has changed**, with the cell
locks that sunset already has (`LOCK t (price) WHERE ...`), until it ends; `COMMIT` writes them all at once, whatever
cells and tables they are in. Another session can change the other cells of the same row at the same time. A
statement of another session that would change a held cell **waits** for it, as a statement waits for a locked cell:
until the transaction ends, until the lock timeout of the statement (the answer says who holds the cell), or until it
is cancelled. A deadlock is found as for locks.

- **A whole row** is held when the transaction locks it (`LOCK t WHERE id = 1` without columns, or *Edit row* in Sunset
  Studio), inserts it, deletes it or moves it: no one else changes any cell of it while the transaction is open.
- **Locks in a transaction** (`LOCK`) are held until it ends; an `UPDATE` does not let go of them as it does outside a
  transaction. `UNLOCK` lets go of a lock that has not been changed through. When the transaction ends, all the locks
  of the session end with it, also those taken before `BEGIN`.
- **Keys.** An `INSERT` (or an `UPDATE` of a key) of a key that an open transaction has put in a unique index waits for
  that transaction, and fails if it commits. A key that a transaction has freed is not free for the others until it
  commits: they see it as taken.
- **Foreign keys.** A row that refers to a parent that an open transaction deletes, moves or gives another key waits
  for it; so does the delete of a parent of a row that an open transaction has added.
- **What a statement reads** is the committed value of a cell that another transaction holds, without waiting:
  `UPDATE t SET total = price * qty` uses the committed `price` while another transaction has an uncommitted one.
- **`ON UPDATE` cells** (`updated DATE ON UPDATE NOW`, `version INT ON UPDATE VERSION`) are not held: they are worked
  out again at `COMMIT` from the committed row, so that two transactions that change two other cells of a row do not
  wait for each other, and `version` counts both changes.
- **What a row must meet as a whole** is checked again at `COMMIT`, on the row as both transactions make it: a unique
  index of several columns (one transaction changes `a`, another `b`, and together they make a key that is already
  there), and the `WITH CHECK OPTION` of a view that the change went through. If it is not met, the `COMMIT` is refused
  with the reason, and the transaction stays open to be corrected or rolled back.

## 5. How it is built

### 5.1 The changes in memory

A database is in memory while it is open, and the statements that change it run one at a time on the engine thread.
A change in a transaction is made in memory as any change is (the rows, the indexes), so that every statement (a
join, a sub-query, a view) sees it with the code that already exists, and it is **written down in the transaction**:
for each row, the table, the row as committed and as the transaction makes it, the cells that the transaction wrote,
and the cells that `ON UPDATE` rules wrote (`TxChange` in `src/tx.c`). Nothing is written to the files until `COMMIT`.

**The others see the committed state** because, before the engine runs a statement, the changes in memory are made to
be those of the session of that statement, or of none (`db_switch`, called before every statement in `tx_before` in
`src/engine.c`). When it runs a statement of another session, it takes the changes of the open transaction out of
memory (`tx_undo`: the rows are put back as they were, from what was written down) and puts them in again (`tx_redo`)
when that transaction's session runs its next statement. What is written down is cell by cell, so two transactions
that changed two cells of one row can each be taken out and put in without touching the other's. With several
transactions open at once, only the one of the session that runs is in memory. `src/table.c` makes a change in memory
only while `Table.tx` is set, and has the functions that put rows in and out of memory and write them at `COMMIT`.

A long read on a read thread reads the committed state: a switch waits for the long reads as every change does (the
barrier of `docs/parallel-readers.md`). The statements of a session with an open transaction run on the engine
thread.

### 5.2 COMMIT: lasting, and whole

`COMMIT` writes the changes of the transaction to the **journal of the database** (the file `journal` in its
directory): the records to append to each table file and the positions of the records to mark dead. The journal is
written as one file beside its place, synced and renamed into place, and that rename is the moment when the
transaction is committed; a journal is there whole or not at all, so it needs no end mark. Then the changes are
written to the files of the tables as statements write them, synced, and the journal is removed (`tx_write`).

A database that is opened with a journal writes it to the tables again before they are read (`tx_recover`). Writing
it twice is harmless: the newest record of a row wins when a table is read, and half a record that a crash left at the
end of a file is cut off first. So a crash at any moment leaves all of a transaction or none of it.

`ROLLBACK` takes the changes out of memory, from what was written down, and writes nothing.

### 5.3 Memory and time

The memory of the changes of open transactions counts against `memory-limit`. A transaction that has been idle longer
than `transaction-timeout` (a setting of the server, 10 minutes by default, 0 for none) is rolled back, and its session
is told at its next statement, so that a user who leaves Sunset Studio does not hold rows for ever. A session with an
open transaction keeps its locks past the hold limit of locks, and is not ended by its `session-timeout`
(`src/sessions.c`).

### 5.4 Measurements

A table of 100 000 rows, an `UPDATE` of the first N rows in a transaction, release build:

| Rows in the transaction | A switch (taken out for another session's statement, and put in again) | `COMMIT` | The same `UPDATE` without a transaction |
|---|---|---|---|
| 1 | 0.001 ms | 7.8 ms | 3.7 ms |
| 100 | 0.02 ms | 10.3 ms | 4.5 ms |
| 1 000 | 0.21 ms | 10.3 ms | 5.6 ms |
| 10 000 | 2.1 ms | 29.5 ms | 25.2 ms |

A switch costs about 0.2 µs for each row of the transaction, and only when statements of two sessions follow each
other. A `COMMIT` costs two syncs (the journal, then the tables) where a statement outside a transaction costs one; a
transaction of several statements syncs once for all of them, so from three statements on it is faster than the same
statements without one.

## 6. Sunset Studio and the shell

- **Sunset Studio** shows an open transaction in a bar above the result ("Transaction open since 14:02: 3 changes")
  with the buttons **Commit** and **Rollback**. In `ALWAYS` the first edit of a cell opens it; in `OPTIONAL` a button
  **Begin** is next to them, and `BEGIN` in the editor works as well. Each edit of a cell is a statement, and in a
  transaction it is part of it; the rows that a transaction holds are shown as locked to the others. The database
  chooser shows the level, and the administrator chooses it beside the database. Leaving the page, or choosing another
  database, with an open transaction asks first, in the page.
- **The shell** shows an open transaction in its prompt (`sunset(shop*)>`), and `quit` with one open asks once ("a
  transaction is open: COMMIT or ROLLBACK, or quit again to roll it back"). The shell without a server has one
  transaction of its own. `-c` and `-f` roll back a transaction that a script leaves open and say so on stderr: a
  script commits what it wants committed.

## 7. Decisions

| Question | Decision | Why |
|---|---|---|
| Levels and their names | `TRANSACTIONS OFF` (the default), `OPTIONAL`, `ALWAYS`, for each database, changed with `ALTER DATABASE` | not every database wants transactions; the names say what is decided |
| What others see | the committed state ("read committed"); a transaction sees its own changes | nothing reads what may be rolled back; what other databases do by default |
| Two sessions in the same rows | a transaction holds the cells it changes, and a whole row when it locks, inserts, deletes or moves it; another waits for a held cell (lock timeout, cancel, deadlock as for locks); `ON UPDATE` cells are worked out at `COMMIT`, and what a row must meet as a whole is checked again then | several users at once in the same rows, as the cell locks of Sunset Studio already allow |
| What is in a transaction | the rows; DDL and the values of lists are refused while one is open | the catalog is kept apart, and there is one kind of change to take back |
| A statement that fails in a transaction | it changes nothing, and the transaction goes on | the user can correct it, and nothing is lost |
| The end of a session | rolls back; an idle transaction is rolled back after `transaction-timeout` | a user who leaves does not hold rows for ever |
| Changing the level | refused while a transaction is open | no session is left in a transaction that its database no longer has |
| How the changes are kept | in memory and written down cell by cell; the others see the committed state by taking them out at a switch; at `COMMIT` a journal that is renamed into place | the code of every statement stays as it is, and a crash leaves all or none |

## 8. Not included

- Savepoints (`SAVEPOINT`, `ROLLBACK TO`).
- DDL in a transaction.
- Other isolation levels (`SERIALIZABLE`, `REPEATABLE READ`: one state for the whole transaction).
- A transaction over two databases.

## 9. Tests

- `test_transactions` (`tests/test_transactions.c`) covers the levels and their changes, every kind of change followed
  by `ROLLBACK` (rows, indexes, a unique key, a foreign key with cascade), `COMMIT` and a restart, the checks of
  `COMMIT`, two sessions and what each sees at each step, keys and parents, a deadlock, `ALWAYS`, the end of a
  session, the idle timeout, locks, long reads in other threads, and a process that dies right after its journal is
  written.
- `test_backend` covers the prompt of the shell, the browser test the bar, the level and leaving the page, and the
  parser and catalog tests the statements and the level kept after a restart.
- `make crash-test` moves money between accounts in transactions of three statements in two tables while the server is
  killed at random moments: the total never changes, and the accounts always agree with the log of moves.
