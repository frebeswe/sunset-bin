# The queue: statements that Sunset runs by itself

This document describes the queue of Sunset: statements that are put in a queue with `BY QUEUE`, to be run once, at a time or
again and again, by the server itself and with the rights of whoever queued them. It describes the statement and the
schedules that can be written, the two tables that hold the queue and what a job is, how the server runs the jobs and what it
does when a run fails, is blocked or is cut off by a crash, who may queue what, the settings, two cases, and what the shell and
Sunset Studio do for the queue. It ends with the decisions, what was left out and how it is tested.

## 1. Purpose and scope

Some work is not done when a person asks for it but at a time, and then again: removing the rows of the outside world that are
older than a hundred days, moving the rows of a table that has grown too large to a table for the old, setting a price at a
quarter past nine. Without a queue that work is a script outside Sunset with a login of its own, run by `cron` on some
machine that has to be there. With the queue the statement is written where the data is:

```sql
UPDATE product SET price = 10 WHERE id = 1 BY QUEUE;
DELETE FROM forecasts WHERE created < NOW - 100 BY QUEUE WEEKLY ON MON AT 04:00;
```

The first is run once, as soon as the server has time. The second is run every Monday at 04:00 UTC, and `NOW - 100` is worked
out again in each run (`docs/types.md`, section 4), so it is always the rows older than a hundred days that go.

The queue is **a part of the server**, not a program beside it: it is run by `sunset serve` (`docs/remote.md`), by the same
engine thread that runs the statements of the sessions, and with the rights that the creator of the job had. It does not exist
in a database until `INIT QUEUE` makes it, and it is run only by a server that has `queue = on` (section 5).

## 2. The statements

### 2.1 `BY QUEUE`

```
statement BY QUEUE [schedule] [NAMED name]
```

`statement` is one `INSERT`, `UPDATE` or `DELETE` (no `SELECT`: nobody is there to read its answer; and no statement of the
schema, which is not something to repeat). The statement is **checked when it is queued**,
as it would be run: a name that does not exist, a column that is not there or a type that does not fit is refused at once and
not at four in the morning. What is checked is what can be seen without running it: that the statement is read, that the table
is there and is not one of the system's, and that the columns it names are the table's. It is **stored as text** and read again by the parser at each run, so a job follows the schema as it
is when it is run (a column that is added later is there; one that is dropped, or a type that no longer fits, makes the run fail,
section 4.4).

The answer to the statement is `QUEUED 7` and the time of the first run. A job that is not put in (a statement that is refused)
does not use a number: the numbers are those of the rows that stay. A job has an **id**, and a **name** if `NAMED` gave one
(`NAMED purge_forecasts`: a name of the kind of a table name, unique in the queue).

`ARCHIVE` and `PURGE ARCHIVE` can be queued as well (`docs/archiving.md`, section 7.2), and are the rule that moves old rows out of
memory by itself: `ARCHIVE orders WHERE created < NOW - 365 BY QUEUE DAILY AT 03:00 NAMED archive_orders`. A job that has one of
them is run outside a transaction, as they are not part of one.

`BACKUP` can be queued as well, to be made on a schedule (`docs/backup.md`, section 6). It differs from the other jobs: the
others do not wait for it, `queue-max-run` does not limit it, and it is not run in a transaction.

A bare `BY QUEUE` is `BY QUEUE ONCE`. `BY QUEUE` is written last in the statement, and both words are needed: `QUEUE` alone
is not accepted.

### 2.2 The schedule

| Written | Runs |
|---|---|
| (nothing), `ONCE` | once, as soon as possible |
| `AT '2026-12-24T09:00:00Z'` | once, at that moment (a date as in `docs/types.md`, section 3, with a zone or an offset) |
| `EVERY 15 MINUTES`, `EVERY HOUR`, `EVERY 6 HOURS` | at a regular distance, counted from the start (`FROM`) |
| `EVERY DAY AT 13:00`, `EVERYDAY AT 13:00`, `DAILY AT 13:00` | every day |
| `EVERY 3 DAYS AT 13:00` | every third day, counted from the day of `FROM` |
| `MON, TUE, FRI AT 04:00`, `EVERY MON, TUE, FRI AT 04:00` | on those days of every week |
| `WEEKLY ON MON AT 04:00` | every week on that day |
| `BIWEEKLY ON MON AT 04:00`, `BI-WEEKLY ...`, `EVERY 2 WEEKS ON MON AT 04:00` | every second week, counted from the week of `FROM` |
| `MONTHLY ON 1 AT 03:00`, `MONTHLY ON LAST AT 03:00`, `EVERY 3 MONTHS ON 15 AT 03:00` | on that day of every month, or every third |

Rules of the writing:

- Words can be written in any case. The days are `MON TUE WED THU FRI SAT SUN` (or `MONDAY` and so on), separated by a comma
  with or without a space. A semicolon ends a statement and so is not a separator.
- **`AT hh:mm`** (or `hh:mm:ss`) is the time of day in **UTC**; it can be followed by a fixed offset, `AT 04:00+01:00`, which
  is the clock of a place that is always an hour ahead (a place with summer time has two offsets, and a schedule has one).
  It is not written when the schedule is `EVERY n MINUTES` or `HOURS`. When it is left out the time is `00:00`.
- **`ON`** gives the day: of the week or of the month. When it is left out, it is the day on which the job was queued (a
  `WEEKLY AT 04:00` on a Friday is every Friday). A day of the month that a month does not have (the 31st, in April) is the
  last day of that month, as in `docs/types.md`, section 4.
- **`FROM '2027-01-01'`** after the rest says when the schedule starts: no run before it, and it is the point that
  `EVERY 2 WEEKS` and `EVERY 6 HOURS` count from. Left out, it is the moment of queueing.
- The first run of a schedule is the first moment that fits it after the queueing: `EVERY DAY AT 13:00` queued at 12:00 runs
  at 13:00 the same day, queued at 14:00 it runs the next day. A schedule of minutes or hours (`EVERY 15 MINUTES`) has no time of
  day: its first run is at `FROM` itself, the next a distance after it, and so on.

The schedule is stored in a **canonical** form, with everything written out (`BIWEEKLY` as `EVERY 2 WEEKS ON MON AT 04:00:00
FROM '2026-12-07'`, and so on), so that what `SHOW QUEUE` says can be read back as it is, and the same text is the same job.

### 2.3 `CREATE JOB`

A job of several statements is written as one:

```
CREATE JOB name [schedule] AS ( statement [; statement ...] )
```

```sql
CREATE JOB archive_orders WEEKLY ON SUN AT 03:00 AS (
    INSERT INTO orders_archive SELECT * FROM orders WHERE created < NOW - 365;
    DELETE FROM orders WHERE created < NOW - 365
);
```

The name is required, the schedule is written as for `BY QUEUE` (section 2.2; left out it is `ONCE`; `NAMED` is not written), and
the statements are `INSERT`, `UPDATE` and `DELETE`, without parameters. A `;` inside the parentheses is between two statements of
the job and does not end the `CREATE JOB`, in the shell and in a file of statements too. Every statement is checked when the job
is made, as in section 2.1, and the error says which one is wrong ("statement 2 of the job: ..."). The answer is `QUEUED 7`, as
for `BY QUEUE`.

The statements run in the order written, as one job: **`NOW` and `TODAY` are the same in all of them** (the time in `last_run`,
also for `DEFAULT NOW` and `ON UPDATE NOW`), so that the rows that the `INSERT` copies are the rows that the `DELETE` removes, and
no statement of a session runs between two of them (section 4.2). If the database has transactions (`docs/transactions.md`) the
job is one transaction: all of it or none. If not, a statement that fails ends the run, and what the statements before it did is
done.

`BY QUEUE` is the form for one statement, and `CREATE JOB` the form for several; the `BY QUEUE` job is a job of one statement
and is the same in the tables, where `statements` holds the statements with `;` between them. Putting a job in is a change of rows:
in a database where every change is a transaction, the job is in the queue after `COMMIT`.

### 2.4 The commands of the queue

| Command | Does |
|---|---|
| `INIT QUEUE` | creates the tables of the queue in the current database (section 3). Needs the administrator. |
| `DROP QUEUE` | removes the tables and so every job. Refused while a job runs. Needs the administrator. |
| `SHOW QUEUE [FORMAT ...]` | the jobs that the session can see, as a result: id, name, state, schedule, next run, last run, the seconds the last run took (`last_seconds`), runs, failures, last error. |
| `SHOW QUEUE HISTORY [n]` | the last runs, the newest first (default 50, at most 100 000): id, job, started, finished, seconds (`finished` less `started`), state, changed, error. |
| `CANCEL QUEUE job` | removes a job, and its rows in `$queue_runs`. |
| `RUN QUEUE job` | runs the job as soon as the server has time, besides its schedule. |
| `PAUSE QUEUE job`, `RESUME QUEUE job` | keeps a job from running, and lets it run again. |

`job` is the number of a job or its name. The last four are for **a session that sees the job and may write** in its context;
a job that the administrator queued is changed by the administrator only, also when a client of the context sees it. A job that
the session does not see is not there for it ("there is no job 7 in the queue"). They **act at once**: they are not part of a
transaction and are refused while one is open (`COMMIT` or `ROLLBACK` first), also in a database where every change is one. A
job that is running is not changed; the command is refused until the run has ended.

- **`RUN QUEUE`** is for a job that waits, and for a one-time job that is done, has failed or was cut off, which is how it is
  tried again. It leaves the schedule as it was: a daily job still runs at its time, and a job of `AT` that is run before its
  moment is run then too. A paused job is not run: `RESUME QUEUE` first.
- **`PAUSE QUEUE`** is for a job that is waiting. It has no next run.
- **`RESUME QUEUE`** gives the job the next time of its schedule that is to come, not those that it missed. A job that runs
  once and has not done so runs now, if it was `ONCE` or the moment of its `AT` has passed.
- **`CANCEL QUEUE`** takes the history of the job with it, because its number can be given to a new job (section 5).

## 3. The tables

`INIT QUEUE` makes two tables whose names begin with `$`, a character that no table of a user can begin with (`CREATE TABLE
$x` is refused, "names that begin with $ are the system's"). They are tables as any other: in the data directory (`$queue.tbl` and `$queue_runs.tbl`: a command of the operating system that names such a file, in bash or PowerShell, has the name
in single quotes, `'$queue.tbl'`, or `$queue` is read as a variable; in statements the tables are named `$queue` and `$queue_runs`
as they are),
read with `SELECT`, listed by `SHOW TABLES`, in the backup, and kept by the journal. They are **not changed with `INSERT`,
`UPDATE` or `DELETE`** by anyone: the queue changes them. Nor are they locked with `LOCK`, also not through a view: the runner
has to be able to write there. They do not exist before `INIT QUEUE`, and a database that has never
had a queue has no trace of one.

**`$queue`**, a row for each job:

| Column | Holds |
|---|---|
| `id` | the number of the job (`IDENTITY`) |
| `name` | the name, or null |
| `statements` | the text of the statements |
| `schedule` | the canonical schedule |
| `state` | `waiting`, `running`, `paused`, `done`, `failed` or `interrupted` (section 4.1) |
| `next_run` | when it runs next; null when it does not |
| `last_run` | when the last run began |
| `last_rows` | the rows that the last run changed (null before a run) |
| `last_error` | the text of the error of the last run, or null |
| `runs`, `failures` | how many runs, and how many of them failed |
| `context`, `runs_as` | whose rights it runs with (section 4.3) |
| `created`, `created_by` | when, and by whom |

**`$queue_runs`**, a row for each run: `id`, `job_id`, `started`, `finished`, `state` (`done`, `failed`, `interrupted`), `changed` (the rows that the run changed),
`error`. The history is what `SHOW QUEUE HISTORY` reads. It goes with its job (`CANCEL QUEUE`) or before it (section 5).

The rows of both carry the context of the job (`docs/contexts.md`), so a session sees the jobs of its own context and of those
that it may see as with any rows, and the administrator in `ALL` sees all. The row of a job is written by the queue as the
administrator, in `ALL`, and stamped with the context of the job; the row of a run is stamped the same, and with the context
gone (renamed or dropped) it is written without a context, which only the administrator sees, so that the bookkeeping of a job
does not stop because of what a context became. A viewer (a read-only token) sees the rows and can neither queue nor change a
job.

## 4. How a job is run

### 4.1 States

- **waiting**: it has a next run, which is a time. A recurring job is in this state between its runs, also after a run that
  failed (its `last_error` says so) and until it is cancelled.
- **running**: the runner has taken it. It is written before the first statement is run (section 4.5).
- **paused**: `PAUSE QUEUE`. No next run, until `RESUME QUEUE`.
- **done**: a one-time job that has been run. It stays for `queue-keep` and is then removed (section 5).
- **failed**: a one-time job whose run failed. It stays for `queue-keep-failed`.
- **interrupted**: a one-time job that was running when the server stopped. It stays for `queue-keep-failed`.

### 4.2 The runner

A server with `queue = on` looks at the queue once a second, in the loop that already keeps the other timers
(`docs/remote.md`, section 5). A job is **due** when its `next_run` has come. The runner takes **one job at a time**, in the order
of `next_run`, and runs it **from its first statement to its last in one turn of the engine**: no statement of a session runs in
between, and between two jobs the engine goes back to the requests of the sessions. Each statement has the time limit of
`queue-max-run` (default 30 seconds), and not the `statement-timeout` of the statements of the sessions; one that is stopped has
changed nothing and its run has failed. The others wait while the job runs, for its statements together. The server does not read
their requests meanwhile, so **no session expires and no transaction is rolled back for being idle while a job runs**, and that
time does not count for `session-timeout` or `transaction-timeout` afterwards, as for any statement that keeps the engine busy
(`docs/remote.md`, section 3). A client may still have a time limit of its own for an answer.

A database that has a queue is **not loaded for the queue**. For one that is not open the runner reads only its catalog and the
two tables of the queue, which says when its first waiting job is due, whether a job was cut off by a stop (section 4.5) and
whether anything is old enough to be removed; it opens the database when something is to be done and **closes it again when it is
done** and nothing uses it (no transaction open, no lock held). A database that a request opened is left open: the runner
closes only what it opened itself. What it read is looked at again when the databases are looked through (every 30 seconds). A
database that has a queue and is used by nobody takes no memory of its tables, also at the start of the server; one that cannot
be read this way (a catalog of version 1, a database that a backup is copying) is opened as a whole.

A server says in its log how each run ended and how long it took, for example
`queue job 2 'nightly' in ops: done after 4.412 s`. `SHOW QUEUE HISTORY` has the same seconds. The seconds of a job of a database
that the runner had to open count the opening too.

When a run ends the next run of a recurring job is worked out from the time the run **was due**, not the time it ended, so a
run that was late does not move the rest (`EVERY DAY AT 13:00` run at 13:20 is next due at 13:00 the next day). A run that
takes longer than the distance between the runs makes the one that was due meanwhile wait: **a job is never run twice at the
same time**, and a run that is missed is not repeated: the next run is the first one in the future.

### 4.3 Whose rights

A job runs with **the rights that its creator had when it was queued**, kept in the job:

- a session of the **administrator**, in `ALL` (`docs/contexts.md`): the job is run as the administrator, and may change the
  rows of any context, as the session could;
- a session in a **context** with a grant that allows writing: the job is run in that context, with the grant of the context to
  that table. The job belongs to the **context**, not to the token that queued it: the token can be changed or taken away and
  the job goes on;
- a session with a **read-only token** (a viewer) cannot queue a job: "a viewer token can only read".

At each run the rights are looked at again. If the context has gone, or the grant no longer allows writing to a table of the
statement, the run fails with the error that the session would have got ("the context does not allow ..."), and is a failed
run as any other.

### 4.4 A run that fails

The error of a statement ends the run: `last_error` has its text, `failures` goes up, and a row in `$queue_runs` says `failed`.
The rows that a run changed (`last_rows`, `changed`) are those of all its statements, and none when they were rolled back.
A recurring job has its next run as before; a one-time job is `failed` and is kept for `queue-keep-failed`. The queue
**does not run a failed job again** by itself: a statement that fails once on a missing column will fail again, and doing it
every second would fill the log. `RUN QUEUE n` is how a person tries again.

A statement that must wait for a lock held by a session (`docs/remote.md`, section 4) does not fail: the run is **deferred by a
minute**, and tried up to five times. It is a failed run (`blocked`) when it is still blocked then. A run is deferred only if
nothing of it has been done: its first statement, or any statement of it when the database has transactions, which roll back
what the statements before did. In a database without transactions, a later statement that is blocked fails the run.

### 4.5 A crash, and a server that was off

The job is written as **running** before the first statement is run, and as done when the last has ended; a job that cannot be
written as running is not run. A server that finds a
job `running` when it opens (it was stopped, or it crashed, in the run) **does not run it again**: the run is `interrupted`.
A one-time job stays `interrupted` for `queue-keep-failed`; a recurring job goes on with its next run. With transactions what the
run had done was rolled back, so nothing of it is done; without them some of it may be, and the run says so by its state, which
is why a run is not repeated: the queue cannot know which statements ended.

A server that was off, or `queue = off`, when a job was due runs it **once** when it is on again, and the next run is the first
that is in the future: a daily job is not run thirty times after a month off.

## 5. The settings

In `server.conf` and `SET SERVER` (`docs/remote.md`, section 5.10), as the others:

| Setting | Default | Is |
|---|---|---|
| `queue` | `off` | `on` lets the server run the queue of its databases. A flag, `--queue` and `--no-queue`, is first, as for the others. It is read when the server starts (`restart`, as the other yes-or-no settings). |
| `queue-keep` | `7` (days) | how long a one-time job that was done, and the rows of `$queue_runs` of runs that were done, are kept; `0` for ever |
| `queue-keep-failed` | `30` (days) | the same for the jobs and the runs that failed or were interrupted |
| `queue-max-run` | `30` (seconds) | the longest time of one statement of a job; `0` for no limit |

The three numbers change at once with `SET SERVER`, and have flags of the same names.

`queue = on` is for the server and `INIT QUEUE` for a database, and either can come first, so a server with the queue on and no
database with a queue is not an error. A server with `queue = on` says when it starts which databases have one
(`sunset: the queue is run for: orders, shop`), or that none has yet.

With `queue = off`, and in the shell, a job can still be queued, and `BY QUEUE` and `RUN QUEUE` add to their answer that nothing
runs the queue there; the jobs wait until a server with `queue = on` opens the database. The removal of what is old is done by the runner, once
a minute, and so only by a server with `queue = on`. The runs go first, by the time they ended; a one-time job goes when it is
as old and **no run of it is left**. So a job that was cut off long ago is kept from when it was found to be, and no history
outlives its job: the number of a job that is gone can be given to a new one (a counter starts above the highest number
that is there, `docs/values.md`). A queue that `INIT QUEUE` makes is known to the runner at once (it also looks through the
databases for queues every 30 seconds, for one that came in another way), and a job that was queued is run within a second of
its time.

## 6. Two cases

**Rows of the outside world that are old** (the first reason for the queue): a table `forecasts` that is filled from outside, of
which only the last hundred days are of any use.

```sql
INIT QUEUE;
DELETE FROM forecasts WHERE created < NOW - 100 BY QUEUE WEEKLY ON MON AT 04:00 NAMED purge_forecasts;
```

**A table that has grown too large**: the old rows go to a table of their own, each Sunday night, in one job so that both
statements see the same `NOW` (section 2.3).

## 7. Help, completion and Sunset Studio

`help queue` in the shell, and the help of Sunset Studio, list the statements of the queue and how a schedule is written. Tab
completes them as it does the rest of the language (`docs/shell.md`), also the statements inside the parentheses of `CREATE JOB`.

Sunset Studio has a tab **Job queue**, beside **Statement**, **Locks** and **Database info**:

- **The list** is the jobs that the context sees: number, name, state, schedule, next run, last run, the seconds that it took, runs and failures, and for
  the administrator the context. Times are UTC. The tab is read again every five seconds while it is shown, since jobs run by themselves, and
  after a statement of the page that changes the queue.
- **A job that is opened** (its number) shows its statements, its last error and its last ten runs.
- **Run, Pause or Resume, and Cancel** are the commands of section 2.4, shown to who may give them; a job that is running has
  none. Cancel takes a second click, because the history goes with the job.
- **+ New job** opens a box on the tab with a `CREATE JOB` with the chosen table, to be changed and made with **Create job** (or
  Ctrl+Enter). Only a `CREATE JOB` is taken there, since the answer of another statement has no place on the tab. A syntax error
  is said under the box. The text stays while the other tabs are looked at, until the database is changed or **Cancel**.
- **Create the queue** (`INIT QUEUE`) is shown to the administrator for a database without a queue. `DROP QUEUE` has no button.
- **A warning** says when the server does not run the queue. Only the administrator gets it, who can ask for the settings of the
  server. The page asks again with each new session, as after a restart of the server, and each time the tab is chosen.

The tables `$queue` and `$queue_runs` are not among the tables of the page, where nothing could be done with them; they are read
with `SELECT` as before.

## Decisions

| Question | Decision | Why |
|---|---|---|
| Where is the queue? | In tables of the database, `$queue` and `$queue_runs`. | The jobs are data that is read, backed up, kept by the journal and seen under the rules of contexts without a new kind of store. |
| How are they made? | `INIT QUEUE`, removed by `DROP QUEUE`; names with `$` first, which a user cannot give. | A database that never queued has nothing of it. The prefix keeps the names of the system apart from those of a user. |
| Who runs it? | The server, when `queue = on` (default `off`). | A shell that runs a statement on its own and then ends cannot keep a promise for next Monday. Off by default, because a queue that runs by itself is a thing the owner has to have chosen. |
| What is stored? | The text of the statements, checked when queued, read at each run. | A job follows the schema, and the queue needs no second form of a statement. |
| Which time? | UTC, with an offset in the schedule if wanted. | Sunset never has to guess a time zone (`docs/types.md`). A place with summer time has two offsets and a job cannot follow both. |
| Which rights? | Those of the creator when it was queued, for the context, not the token. | The job does only what its creator could, and a changed token does not stop it. |
| A job of several statements? | `CREATE JOB`, with `NOW` the same in all of them. | Moving rows is an `INSERT` and a `DELETE` that have to agree about which rows. |
| A run that fails, or is cut off? | Not run again by the queue. | A failure is repeated and a crash leaves it unknown what ended; a person decides (`RUN QUEUE`). |
| Who may cancel, run, pause and resume? | Who sees the job and may write; a job of the administrator, the administrator only. | A client can do with a job what it could with the statement. A job of the administrator has rights that the client may not have. |
| Are they part of a transaction? | No, they act at once. | A job that was held by an open transaction could not be written by the runner. |
| What does `CANCEL QUEUE` remove? | The job and its runs. | A number can be given to a new job after a restart, and the runs of one job must not be read as those of another. |
| `RUN QUEUE` of a paused job? | Refused. | A pause says that the job is not to run; `RESUME` and then `RUN` says that it is. |
| A run that was missed? | Run once, then the next in the future. | A job that was off for a month is not run thirty times. |
| How long is it kept? | Done 7 days, failed and interrupted 30, in days, `0` for ever. | What went well is read soon or never; what failed may wait for a person. Whole numbers in one unit, as the other settings. |
| Do others get in between the statements of a job? | No: a job is run in one turn of the engine. | A row that becomes old, or done, after an `INSERT` has copied the rows would be removed by the `DELETE` without having been copied. A transaction does not stop that: it sees what others have committed. |
| Is a database kept open for its queue? | No: the queue of one that is not open is read without loading its other tables, and the database is opened for a job and closed after it, if the runner opened it. | `memory-limit` counts every open database, and a database that nobody uses, kept open for the sake of a job a month away, could stop another from opening. |
| How long may a job run? | `queue-max-run`, 30 seconds for each statement; its own setting. | The others wait while it runs, so the default is that of `statement-timeout`. A server with a heavy job at night raises it without raising the limit of the statements of the clients. |
| A run that is blocked by a lock? | Deferred a minute, five times, then failed. | A person who holds a cell for a minute should not make the job fail, and one who holds it for an hour should be told. |
| `BIWEEKLY`? | Every second week, from the week of `FROM` (or of the queueing). | The two weeks have to be counted from somewhere, and that is the one place that can be said in words. |
| How is a job made in Sunset Studio? | A `CREATE JOB` in the SQL editor, not a form. | A job is statements, which are written in the editor, and the schedules are words that the help lists. A form would be a second way to write both. |
| `DROP QUEUE` in Sunset Studio? | Typed, not a button. | It removes every job and its history, and is seldom wanted. |

## Not included

- **Summer time and time zones.** A schedule is in UTC or in one fixed offset.
- **Several times in a day in one schedule** (`AT 04:00, 16:00`): two jobs.
- **A run again after a failure** (retry with a delay, a number of times): a statement that fails does so again.
- **Jobs that depend on jobs**, and a job that starts another.
- **`SELECT` in a job**, and statements of the schema.
- **A job that lets others in between its statements.** A job of much work is better made smaller, with a `WHERE` that takes a
  part at a time, and run more often.
- **A queue shared by databases:** each database has its own tables and its jobs run in it.
- **Changing a job.** A job is cancelled and made again, and its history goes with the old one.
- **A form for a job or a schedule in Sunset Studio** (the decision above).

## Tests

`tests/test_schedule.c` tests the schedules without a clock: what is written and what it is stored as, and the next time of each
kind for a time that is given: the ends of months (the 31st in April, the 29th of February), the leap years, a week that
begins in the old year, an offset that moves the day, the first run on the day itself or the next, and the texts that are
refused, each with its place. `tests/test_queue.c` tests the engine and the runner with a time that the test gives: the
names of the system, the states of a job, the rights it runs with, locks, transactions, a job that was cut off, the removal of
what is old, the time limit, the commands of a job and who may give them, and jobs of several statements: their order, their one
`NOW`, a statement that fails or is blocked, with and without transactions. A database with a queue that is not used stays closed until a job is due, is closed after it, and one that a request opened stays open. `tests/test_parser.c` tests `CREATE JOB` and where a
statement ends. `tests/test_server.c` tests that a server runs the queue when it has `queue` on, and not
otherwise. `tests/test_complete.c` tests Tab in the statements of the queue, and `make browser-test` the tab of Sunset Studio:
making a queue and a job, running, pausing, resuming and cancelling it, what a client and a read-only token may do, and the
warning of a server that does not run the queue, also when the server is started again while the page is open. `tests/crash/queue_crash_test.py` (part of `make crash-test`) kills the server
in the middle of a job, with and without transactions, and checks that the run is `interrupted`, that it is not run again, and
what of it is done (section 4.5).
