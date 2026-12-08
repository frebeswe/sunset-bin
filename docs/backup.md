# Backup of a running server

A backup is a copy of one or more databases as they were at one moment, made while the server runs and the other clients go on
reading and writing. This document describes what such a backup holds, how it is made without stopping anyone, what has to wait
while it runs, the statements, how the queue makes backups on a schedule, and how a backup is put back. It ends with the
decisions, what is left out and how it is tested. The files that are copied are described in `docs/storage.md`.

## 1. Purpose

Without it, a backup is a copy of the data directory made while the server is stopped. That stops every client for as long as the
copy takes, and again while the databases are loaded. The measurements behind the design, on a server with a database of
2 860 MB of table files (12 cores, ext4 on LVM):

| What was measured | Result |
|---|---|
| Writing 2 860 MiB and syncing it | 2.6 to 2.7 s |
| Reading the table files, which were in the file cache | 0.3 to 0.5 s |
| A small synced write (as one `INSERT` makes), alone | median 5.4 ms, worst 10 to 11 ms |
| The same beside a write of 3 GB | median 5.5 ms, worst 50 to 58 ms |
| Opening 5 million rows with two indexes: with the index files, without | 2.5 s, 5.2 s (another computer) |

So a copy made *by the engine thread* would stop everyone for about three seconds for each three gigabytes. A copy made *beside*
it leaves the usual write as fast as before, and only the slowest ones take longer.

The same measured on a running server (another computer, a database of 419 MB, two clients that write all the time, with and
without I/O threads):

| | Alone | While the backup was made |
|---|---|---|
| Time to make the backup | | 0.9 s |
| A write or a small transaction, median | 12 to 13 ms | 13 to 14 ms |
| The slowest one | 27 to 29 ms | 58 to 61 ms |

## 2. What a backup is

A directory that is itself a data directory:

```
<backup-dir>/<label>/
├── sunset-backup        # says that this is a backup, and when it was made
└── <database>/
    ├── catalog
    ├── contexts         # if the database has one
    ├── journal          # only if a closed database had one left by a crash
    └── <table>.tbl
```

There is no new format: `sunset -d <backup-dir>/<label>` opens it. Every file of a database directory is in it, except:

- **The index files** (`.idx`). The index file of a table that has changed since it was written is not trusted anyway
  (`docs/storage.md`, section 5), which is the usual case for an open database. The indexes are built when the backup is first
  opened.
- Files that were in the middle of being written (`.tmp`), and files whose names begin with a dot.

Not in it either:

- **The files of the server**: `token`, `tokens`, `clients`, `server.conf`, `tls/`. They hold secrets and belong to the server,
  not to a database.
- **What only lives in memory**: sessions, locks, and the changes of transactions that are not committed.

## 3. How it is made

A table file only grows at its end. The one change that is made to bytes already written is that the first byte of a record,
"live", is set to 0 by a `DELETE` or an `UPDATE` (`docs/storage.md`, section 4). That is enough for a consistent copy without
keeping anyone out:

1. **The moment.** Between two statements the engine notes the length of every table file that is to be copied, and reads the
   other files, which are small and are replaced whole when they change. This is the state that the backup holds, the same moment
   for every database in it.
2. **The copy.** A thread of its own writes each file, a table file up to the length that was noted, into `<label>.partial/`, and
   syncs it.
3. **Meanwhile** the server runs as usual. When the engine marks dead a record that lies below a noted length, it also notes
   where (8 bytes for each).
4. **The end.** In the copy, the noted bytes are set back to "live". The marker file is written, and `<label>.partial` is renamed
   to `<label>`.

Why the result is the state of the moment: what was appended later lies beyond the noted lengths and is not copied. A record that
is marked dead after the moment was live at it, so setting its byte back is right, whether the thread read it before or after the
mark. A transaction writes its records and marks only at `COMMIT`, between the same two points as any statement, so a backup has
all of a transaction or none of it.

Nothing compacts a table file meanwhile: a server closes an open database, which is when that is done, only for the statements of
section 4.

A backup that does not finish (a full disk, a server that is stopped) is removed. A crash can leave a `<label>.partial`
directory. It is never taken for a backup, its label is refused until it is removed, and removing it is safe.

## 4. What waits

While a backup is being made, for the databases that are in it:

- A statement that **may replace or remove one of its files** waits as for a lock, and is told so if the wait is longer than its
  lock timeout: `DROP TABLE`, every `ALTER TABLE`, `DROP QUEUE`, `DROP DATABASE` and every `ALTER DATABASE`.
- A database that was **closed** at the moment stays closed until the backup is done: a statement that would open it waits.
- A **second `BACKUP`** is refused.

Reads and changes of rows never wait, and neither does creating a table or an index.

## 5. The statements

```sql
BACKUP DATABASE name [AS 'label'];
BACKUP ALL DATABASES [AS 'label'];
SHOW BACKUPS;
```

- Only the administrator may run them, and `BACKUP` not inside a transaction.
- The label is `a-z`, `0-9`, `_` and `-` (not `-` first), at most 64 characters. Without one it is the name of the database (or
  `all`) and the time in UTC, such as `shop-20261208-020000`. A label that is there already is refused.
- `BACKUP` **answers when the backup is complete and on disk**, with the label, the databases, the number of files, the size in
  MB and the seconds. The other clients are served meanwhile. The wait is not limited by the lock timeout or by
  `statement-timeout`.
- A client that goes away does not stop the backup: it is made all the same, and `SHOW BACKUPS` shows it. The shell that is
  connected to a server waits five minutes for an answer, so a backup that takes longer than that ends the wait but not the
  backup.
- `SHOW BACKUPS` lists the label, the databases, the files, the size and the time of each backup in the directory.
- The server writes a line in its log when a backup is made or has failed.

**Where** is the setting `backup-dir` (`server.conf` or `--backup-dir`). It is read at start only and has no default, so a client
can choose the label of a backup but not where on the computer it is written. In `server.conf` a path that is not absolute is in
the data directory; given as a flag it is meant from where the program is started, as other files are.

A local shell that has the data directory to itself makes the same backup before it answers, since there is nothing to do beside
it.

A backup on the same disk as the data protects against a mistake and not against a broken disk. Copying it elsewhere is left to
the tools of the system. **Nothing removes old backups**, and each one is as large as the table files.

## 6. Backups on a schedule

The queue (`docs/queue.md`) can make them:

```sql
INIT QUEUE;
BACKUP ALL DATABASES BY QUEUE DAILY AT 02:00 NAMED nightly;
```

- The job is in the queue of the database that is in use, whichever databases it backs up. The server needs `queue = on` and
  `backup-dir`.
- `AS` cannot be given: each run is named from its time.
- The job is `running` until the backup is done, and then `done` or `failed` as other jobs, with its run in `$queue_runs`. It is
  not run in a transaction, changes no rows, and `queue-max-run` does not limit it: the other clients do not wait for it.
- If another backup is being made when it is due, it is put off a minute at a time until it can run.
- A job of `CREATE JOB` cannot hold `BACKUP`: a backup is a job of its own.

A backup of the database that holds the queue holds the job as it was at the moment, which is `running`. A server that opens the
copy takes it to have been interrupted, and a job that recurs goes on with its next run.

## 7. Putting a backup back

1. Stop the server.
2. Move the directory of the database out of the data directory.
3. Copy the directory of the database from the backup into the data directory.
4. Start the server. The indexes are built as the database is opened, so the first opening takes longer than usual.

To only look at a backup, or fetch rows from it, open a **copy** of it with `sunset -d`: opening a data directory writes in it.

A database that has a queue brings its jobs with it. A server with `queue = on` runs them, and a run that was missed is run once
(`docs/queue.md`). Open it first with the queue off if that is not wanted.

## 8. Decisions

| Question | Decision | Why |
|---|---|---|
| Stop the others, or copy beside them? | Beside them | Three seconds for each three gigabytes, against some tens of milliseconds at worst (section 1) |
| How is the copy kept consistent? | Note the lengths, and undo the later marks in the copy | The files only grow, and one byte of a record is all that changes; no copy of pages, no log |
| A new backup format? | No, a data directory | It can be opened and looked at with the program as it is |
| Index files in the backup? | No | Those of a changed table are not trusted |
| Who chooses where it is written? | The settings of the server, at start | A client over the network must not write wherever the server can |
| When does the statement answer? | When the backup is complete | A script or a job knows that it has a backup, without asking again |
| Which statements wait? | All of a kind, such as every `ALTER TABLE` | Few are run while a backup is made, and a rule that is simple to say is simple to keep right |
| Several backups at a time? | One | They would compete for the same disk |
| Backups on a schedule? | The queue that is there | It has the schedules, the history and the failures already |
| A statement to put a backup back? | Not included | Replacing a live database is the more dangerous half, and copying a directory does it |

## 9. Not included

`RESTORE`; removing old backups; incremental backups and going back to any point in time; compression and encryption; writing to
another computer; a button in Sunset Studio.

## 10. Tests

`tests/test_backup.c` holds back the copying thread and then inserts, updates, deletes and commits, with one transaction open
over the moment. The backup has to give exactly the rows that were there at the moment. It also covers several databases of which
one is closed, the statements of section 4, a client that goes away, a server that stops in the middle, the labels, who may run
the statements, and the jobs of the queue. `tests/test_server.c` does the same over HTTP: the others are served, a statement that
waits times out or goes on, and the wait for the backup outlasts the longest lock wait. It is also run with I/O and read threads.

Each of these faults was put in on purpose and was caught: a delete that is not noted, an update that is not noted, a file that
is copied to its end instead of its noted length, and a `DROP TABLE` that does not wait.

Not tested automatically: a disk that fills up, and a server that is killed in the middle.
