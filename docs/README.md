# Sunset documentation

This directory holds the design documents of Sunset and a few pages for reading in a browser. The design documents describe how
each part was built and why: what it is for, how it works, the decisions that were taken, what was left out, and how it is tested.
The [README](https://github.com/frebeswe/sunset/blob/main/README.md) in the root of the project is the reference: how to build and run Sunset, every command, the SQL language,
every setting. The design documents explain what the reference does not.

## Where to start

- To **use** Sunset: the [README](https://github.com/frebeswe/sunset/blob/main/README.md), starting with "Building and running" and "The command line", and
  [examples/README.md](https://github.com/frebeswe/sunset/blob/main/examples/README.md), which starts the demo database and has things to try.
- To **understand** Sunset, read the documents below in this order. The first two are the base that the others stand on.

## The design documents

### How the data is kept and found

| Document | What it covers |
|---|---|
| [storage.md](storage.md) | The data directory and its files, a database as its text files, the names of the files and the binary form of the catalog, the table file and the index file, what a statement writes and when it is synced, how the schema is changed without leaving a half-changed database, opening and closing, and what a crash can leave and how it is repaired. |
| [disk-rows.md](disk-rows.md) | A table that keeps its rows in its file instead of in memory: `SET STORAGE DISK`, the file of version 3 whose texts end with a NUL, how a row is read where it lies in the mapped file, how the rows that are added are mapped, opening, closing and compacting a piece at a time, changing the columns, and what it cannot do. |
| [disk-indexes.md](disk-indexes.md) | The indexes of a table on disk kept in a mapped file of their own: the blocks of the index in slots that are changed in place, the texts of the keys, how an entry is read where it lies, how a stop in the middle is known, building an index and putting it back in memory, and what it cannot do. |
| [disk-contexts.md](disk-contexts.md) | The index of the contexts of a table on disk kept in a file of its own: an index with no columns, the name of its file, opening, changing and closing it, and how it follows the table when the table is renamed, copied or dropped. |
| [disk-rowlist.md](disk-rowlist.md) | The list of the rows of a table on disk kept in a file instead of in memory: an index of the kind "rows" with entries of 32 bytes, a row made when it is asked for, the rows whose values are in memory for a while, finding and changing, opening, closing, and what changes in the program. |
| [planner.md](planner.md) | What an index holds, how it is kept in memory, how an index is chosen for a condition, and the ways in which rows are read: ranges, lookups, counts from the index and pages in the order of an index. |
| [backup.md](backup.md) | A backup of a running server: what it holds, how it is made while others read and write, what waits for it, `BACKUP`, `SHOW BACKUPS` and `RESTORE`, backups on a schedule by the queue, and how a database is put back. |
| [copy.md](copy.md) | `COPY TABLE` and `COPY DATABASE`: a table or a database made of another, the name that a copy gets, what it holds (keys, indexes, the archive), that it never writes over anything, how the files are copied and what becomes of the jobs of a copied queue. |

### Several parties and several clients

| Document | What it covers |
|---|---|
| [remote.md](remote.md) | The server and its API, sessions, locks on single cells and how statements wait for them, the settings of the server, group commit, the memory limit, TLS, and the clients: the terminal, the local shell that finds a server, and Sunset Studio. |
| [clients.md](clients.md) | The clients for programming languages in `clients/`: what they do for a program (login, keeping the session, logging in again, errors, transactions, parameters, many rows as arrays), why there is one thin client for each language, the Python client, and what reading 1 000 000 rows costs. |
| [contexts.md](contexts.md) | Keeping the data of different parties apart in one database: contexts, shared tables, tokens and grants, issuers, registered clients, and how lookup lists and foreign keys behave in contexts. |
| [transactions.md](transactions.md) | The three levels of transactions of a database, what other sessions see, how two transactions keep apart, and how a commit is made lasting. |
| [queue.md](queue.md) | Statements that the server runs by itself: `BY QUEUE` and its schedules, `CREATE JOB`, the tables `$queue` and `$queue_runs`, whose rights a job runs with, what happens when a run fails, is blocked or is cut off, the settings, and the Job queue tab of Sunset Studio. |

### The language

| Document | What it covers |
|---|---|
| [types.md](types.md) | The types `INT`, `REAL`, `TEXT`, `CHAR(n)` and `DATE`, `NULL` and three-valued logic, how values are compared and converted, and dates: how they are written, how a date written with less than all of it is a period, and calculating with dates and intervals. |
| [sql-front-end.md](sql-front-end.md) | How the text of a statement becomes a tree: the lexer, the parser and the places of errors, parameters, how expressions are bound and worked out, where the front end ends and the engine begins, and the limits of a statement. |
| [tables.md](tables.md) | Tables, primary keys, unique and other indexes, and what each change of `ALTER TABLE` does, costs, waits for and refuses. |
| [values.md](values.md) | The values that sunset makes (the time, ids, random numbers, who and where), `DEFAULT` and its counters, and `ON UPDATE`. |
| [functions.md](functions.md) | Functions of text, numbers and dates, `CASE`, `CAST`, `||`, and how a day is written. |
| [grouping.md](grouping.md) | Aggregates, `GROUP BY` and `HAVING`, `DISTINCT`, and `IN (a, b, c)`. |
| [joins.md](joins.md) | The five kinds of join, how the joined rows are found, and the rule that decides which rows of different contexts are joined. |
| [subqueries.md](subqueries.md) | Sub-queries as values, `IN` and `EXISTS`, a `SELECT` as a table, `UNION`, `INTERSECT` and `EXCEPT`, and how a sub-query that uses the outer row is made into one read. |
| [with.md](with.md) | `WITH`: a name for a query, where a name is known, how the parser puts its query in the place of the name, how the limits count each use, `WITH RECURSIVE` (what the parts can be, how it is run, its limits), and what is left out (sharing a result). |
| [lists-and-foreign-keys.md](lists-and-foreign-keys.md) | Lookup lists (type, order, the blank, when a value is checked, changing and renaming a list, reading one) and foreign keys (what they refer to, the check of a row, `DELETE` and the cascade, the key of a row that is referred to, the index, transactions). |
| [views.md](views.md) | Views, how they are run and merged into the statement that reads them, and what happens when what they read is changed. |
| [writable-views.md](writable-views.md) | Writing through a view, `WITH CHECK OPTION`, and editing the rows of a view in Sunset Studio. |

### Speed and threads

| Document | What it covers |
|---|---|
| [io-threads.md](io-threads.md) | Moving sockets, TLS and the reading of requests off the engine thread. |
| [parallel-readers.md](parallel-readers.md) | Running long reads on threads of their own, beside the engine thread, and keeping changes and reads apart. |
| [threaded-engine.md](threaded-engine.md) | The search of an `UPDATE` or `DELETE` as a long read, with its change on the engine thread (built), and changes of one table beside the reads of other tables (built: the barrier is a rule about tables), and the proposal for long changes on threads of their own with changes of different tables at the same time (footprints, what a worker needs, what had to be made safe). |
| [parallel-scans.md](parallel-scans.md) | Dividing one large statement among the read threads that are idle. |

The three documents of speed build on each other in this order, and all three build on [remote.md](remote.md).

### The program and how it is built

| Document | What it covers |
|---|---|
| [shell.md](shell.md) | The shell: how a statement is read and run, the commands that are not SQL, how an answer is shown, the line editor and its history, Tab, the help, the colour and the settings. |
| [studio.md](studio.md) | Sunset Studio as a page: built into the program and served with a policy that lets it run only its own code, what it may and may not do, how it keeps a session, the shell in the page, and its tests. |
| [build.md](build.md) | The `Makefile` and its modes and checks, the Windows build, the platform layer, the TLS library in the source tree, what is built into the program (the page and the demo database), the build information and installing. |

## Pages for a browser

These open in a browser and share the look of Sunset Studio.

| Page | What it is |
|---|---|
| [help.html](help.html), [help.sv.html](help.sv.html) | The help of the program as a page, in English and in Swedish: the statements, the shell commands and the rules. |
| [security-map.html](security-map.html), [security-map.sv.html](security-map.sv.html) | A one-page picture of what TLS, tokens, clients and contexts do in the three ways of running Sunset (local, a local client and server, a remote client and server), in English and in Swedish. |

## How the documents are written

Each design document describes the design as it was built, not as it was planned:

- an introduction says what the document covers;
- the design follows, in the order in which a reader needs it, with measurements that show the current numbers;
- **Decisions** is a table of the question, what was decided and why;
- **Not included** says what was left out on purpose;
- **Tests** says where the tests are, what they cover, and which deliberate faults they were seen to catch.

A reference to another document names a section (`docs/joins.md, section 3.1`), and the same form is used in comments in the code, so a
change to a document keeps the numbers of the sections that code points at. When a feature changes, the document that describes it is
changed with it.
