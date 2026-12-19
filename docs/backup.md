# Backup of a running server

A backup is a copy of one or more databases as they were at one moment, made while the server runs and the other clients go on
reading and writing. This document describes what such a backup holds, how it is made without stopping anyone, what has to wait
while it runs, the statements, how old backups are removed, how the queue makes backups on a schedule, and how a backup is put
back. It ends with the decisions, what is left out and how it is tested. The files that are copied are described in `docs/storage.md`.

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
BACKUP DATABASE name [AS 'label'] [KEEP n];
BACKUP ALL DATABASES [AS 'label'] [KEEP n];
SHOW BACKUPS;
RESTORE DATABASE name FROM 'label' [AS new];
RESTORE ALL DATABASES FROM 'label';
DROP BACKUP 'label';
```

- Only the administrator may run them, and `BACKUP` and `RESTORE` not inside a transaction. `RESTORE` is the subject of section 7.
- `DROP BACKUP 'label'` removes a finished backup, made with `KEEP` or not (`SHOW BACKUPS` lists them): its directory is renamed to
  `<label>.removing` at once, which is not taken for a backup, and its files are removed beside the other clients. A backup that is
  being made is not found, and a label that is not a backup (a path, a directory without the marker) is refused.
- The label is `a-z`, `0-9`, `_` and `-` (not `-` first), at most 64 characters. Without one it is the name of the database (or
  `all`) and the time in UTC, such as `shop-20261208-020000`. A label that is there already is refused.
- `BACKUP` **answers when the backup is complete and on disk**, with the label, the databases, the number of files, the size in
  MB, the seconds and how many older backups `KEEP` removed. The other clients are served meanwhile. The wait is not limited by
  the lock timeout or by `statement-timeout`.
- A client that goes away does not stop the backup: it is made all the same, and `SHOW BACKUPS` shows it. The shell that is
  connected to a server waits five minutes for an answer, so a backup that takes longer than that ends the wait but not the
  backup.
- `SHOW BACKUPS` lists the label, the databases, the files, the size, the time and the seconds it took (`seconds`; `NULL` for a backup made before this was written down) of each backup in the directory, the newest first. The seconds are written in the marker of the backup.
- The server writes a line in its log when a backup is made or has failed.

**Where** is the setting `backup-dir` (`server.conf` or `--backup-dir`). It has no default, so a client can choose the label of a
backup but not where on the computer it is written; only the administrator can change it (section 4.1). In `server.conf` a path
that is not absolute is in the data directory; given as a flag it is meant from where the program is started, as other files are.

A backup holds all the data, so what Sunset makes for it can be entered only by its owner (mode 0700): the directory `backup-dir`
when Sunset makes it (the directories above it are made as any directory is), each backup and the directory of each database in it.
A `backup-dir` that is there already is left as it is, whatever its mode.

### 4.1 Changing the directory

`SET SERVER 'backup-dir' = '/srv/sunset/backups';` (also `SHOW SERVER SETTINGS` for what it is now) sets the directory from the
prompt of the shell, in Sunset Studio or over the API, for the administrator, and also while the server runs. It is saved in
`server.conf` at once, and the next backup is made there. **The backups that are in the old directory move with it**, so that
`SHOW BACKUPS`, `RESTORE`, `DROP BACKUP` and `KEEP` still find them: the answer says how many ("2 backups moved").

- Only **finished backups** move (a directory with the marker of a backup, under a label). What is being made (`.partial`), what
  is being removed (`.removing`), a directory that is not a backup and any other file stay where they are. The old directory is
  not removed.
- A backup is moved by renaming its directory, which is instant and cannot leave one half moved. So the new directory has to be
  on the **same file system** as the old; if it is not, nothing is moved and the change is refused, with the advice to copy the
  backups there yourself and then change the setting (there is then nothing left to move). Copying several gigabytes inside one
  statement, where a stop or a mistake leaves half of a backup, is not worth it.
- **All or none.** A name that the new directory already has, a new directory inside the old one (or the other way round) or a
  rename that fails is refused with nothing changed (the ones that were moved are moved back). The new directory is made, with
  mode 0700, when there is something to move into it.
- It is refused while a backup is being made, and a directory that was given with `--backup-dir` is not changed online: the flag
  would win again after a restart and look where the backups no longer are. Change the flag, or use `server.conf`.
- A shell that has the data directory to itself (no server runs) moves them in the same way, and the change is for the next
  server that starts there.
- An empty value means no backups from now on; nothing is moved.

A local shell that has the data directory to itself makes the same backup before it answers, since there is nothing to do beside
it.

A backup on the same disk as the data protects against a mistake and not against a broken disk. Copying it elsewhere is left to
the tools of the system. Each backup is as large as the table files, and **one that was made without `KEEP` is never removed**
by Sunset.

### 5.1 `KEEP`

`KEEP n` (1 to 1000) removes older backups when the new one is made, so that `n` are left, the new one among them.

- Only backups that were **made with `KEEP`** of **the same thing** are counted and removed: of one database, or of all of them.
  One made without `KEEP`, or with a name of its own (`AS` cannot be written with `KEEP`), is left alone, and so is one whose
  directory has been renamed by hand: renaming is the way to save one of a series.
- Nothing is removed before the new backup is complete. A backup that fails, or is stopped, removes nothing.
- Two jobs that back up the same thing with `KEEP`, such as one each night and one each week, count the same backups: the smaller
  number wins. A weekly copy that is to be kept longer is made of something else, or copied elsewhere.

The marker file of a backup that was made with `KEEP` says what it is a backup of and its label, and both have to agree with what
is counted. An older backup is first renamed to `<label>.removing`, which is not taken for a backup, and its files are then removed
by a thread of its own. A server that stops in between leaves the directory, and the next `KEEP` removes it. A symbolic link in
the directory of the backups is never followed or removed.

Removing the files of a backup of 2 860 MB took 530 ms (ext4 on LVM, section 1), which is why the engine thread does not do it.
With it done beside the engine, writes that were made while a backup of 419 MB was removed took as long as before (median 4.5 ms,
worst 14 ms; on another computer).

### 5.2 In Sunset Studio

The **Backups** tab of Sunset Studio is these statements with a form for each (`docs/remote.md`, section 9.3): the list is
`SHOW BACKUPS`, **+ Back up** writes a `BACKUP` (a database or all of them, a name or the time, `KEEP n`), **Restore…** on a backup a
`RESTORE` (one of its databases, under its own name or another, or all of them), and **Remove**, which asks twice, a `DROP BACKUP`.
The page checks the names and refuses a name together with `KEEP` before it asks the server; what the server refuses (a name in use,
no `backup-dir`) is shown on the tab. Backups on a schedule are jobs and are on the Job queue tab. A read-only token sees the list only.

## 6. Backups on a schedule

The queue (`docs/queue.md`) can make them:

```sql
INIT QUEUE;
BACKUP ALL DATABASES KEEP 3 BY QUEUE DAILY AT 02:00 NAMED nightly;
```

- The job is in the queue of the database that is in use, whichever databases it backs up. The server needs `queue = on` and
  `backup-dir`.
- `AS` cannot be given: each run is named from its time. Without `KEEP` the backups of the runs pile up.
- The job is `running` until the backup is done, and then `done` or `failed` as other jobs, with its run in `$queue_runs`. It is
  not run in a transaction, changes no rows, and `queue-max-run` does not limit it: the other clients do not wait for it.
- If another backup is being made when it is due, it is put off a minute at a time until it can run.
- A job of `CREATE JOB` cannot hold `BACKUP`: a backup is a job of its own.

A backup of the database that holds the queue holds the job as it was at the moment, which is `running`. A server that opens the
copy takes it to have been interrupted, and a job that recurs goes on with its next run.

## 7. Putting a backup back

```sql
RESTORE DATABASE name FROM 'label' [AS new];
RESTORE ALL DATABASES FROM 'label';
```

`RESTORE` makes a database of the files of one in a backup. It **never writes over a database**: the name that it makes (`new`,
else the name in the backup) has to be free, and the statement is refused if it is not, with the two ways out in the message. To
**replace** a database, drop it and restore it; to **look** before that, restore it `AS` another name, and rename or drop one of
them (`ALTER DATABASE ... RENAME TO`) when it has been looked at.

A restored database is a new database: its catalog says that it was made when it was restored, by the one who ran `RESTORE`, from the backup
(`restored from the backup 2026-12-19`, and `, as the database shop` when it has another name), and not when the original was made
(`docs/storage.md`, section 3.5).

- The label is that of `SHOW BACKUPS`: a backup that is finished and has its marker, not one that is being made
  (`<label>.partial`) and not a path. `ALL DATABASES` puts back every database of the backup under its own name, and not with `AS`.
- **All or none.** Each database is copied whole, and synced, into a directory of its own whose name is not that of a database
  (`.restoring-<name>` in the data directory), and only when all of them are there do they get their names. A stop, a full disk or
  a name in use leaves no database that is half there, and what a stop left is removed the next time.
- The index files are not in a backup, so the indexes are built when the database is first opened: the first `USE` is slower than the later ones
  (a million rows with an index: half a second).
- The answer has the databases, the label, the number of files, the size in MB and the seconds.
- The files are copied by the engine thread, so the other clients wait for as long as the copy takes: a second or two for each
  gigabyte (50 MB took 0.09 s on an ext4 disk behind WSL). A `RESTORE` is rare, and the database that it makes is not used by
  anyone, so there is nothing to be consistent with. It waits for the removal of older backups that `KEEP` has begun, and is refused
  while a backup is being made.
- A database that has a queue brings its jobs with it. A server with `queue = on` runs them, and a run that was missed is run once
  (`docs/queue.md`): restore it under a name, open it first with the queue off, or cancel the jobs if that is not wanted. A job
  cannot hold `RESTORE`.
- The tokens, the certificate and the settings of the server are not in a backup (section 2) and are not touched.

Without the statement a backup is put back by hand: stop the server, move the directory of the database out of the data
directory, copy the directory of the database from the backup into it, and start the server. To only look at a backup, or fetch
rows from it, open a **copy** of it with `sunset -d`: opening a data directory writes in it.

## 8. Decisions

| Question | Decision | Why |
|---|---|---|
| Stop the others, or copy beside them? | Beside them | Three seconds for each three gigabytes, against some tens of milliseconds at worst (section 1) |
| How is the copy kept consistent? | Note the lengths, and undo the later marks in the copy | The files only grow, and one byte of a record is all that changes; no copy of pages, no log |
| A new backup format? | No, a data directory | It can be opened and looked at with the program as it is |
| Index files in the backup? | No | Those of a changed table are not trusted |
| Who chooses where it is written? | The administrator, with `SET SERVER 'backup-dir'`, or the settings of the server | A client of a context must not write wherever the server can; the administrator can already read all the data, and backups are made with mode 0700 and never over a label that is there |
| What happens to the backups when it changes? | They move, by renaming; all or none; the same file system only | They have to be found where they are looked for; a rename is instant and cannot leave half a backup |
| Who may read a backup? | Its owner: the directories are made with mode 0700 | A backup is the whole database, and a data directory is not meant to be read by others |
| When does the statement answer? | When the backup is complete | A script or a job knows that it has a backup, without asking again |
| Which statements wait? | All of a kind, such as every `ALTER TABLE` | Few are run while a backup is made, and a rule that is simple to say is simple to keep right |
| Where is the number to keep written? | In the statement, `KEEP n` | Each job has its own, and a job shows what it removes |
| Which backups may be removed? | Only those made with `KEEP` | A few made by hand before a change must not push out the history of the nights, or be removed by it |
| When are the old ones removed? | After the new one is complete | A run that fails must leave what there is |
| Several backups at a time? | One | They would compete for the same disk |
| Backups on a schedule? | The queue that is there | It has the schedules, the history and the failures already |
| A statement to put a backup back? | `RESTORE`, which makes a database that is not there | Replacing a database that is in use is the dangerous half: it is a `DROP DATABASE` that is written down, and a restore under another name lets the result be looked at first |
| Write over a database that is there? | No: the name has to be free | A mistaken label or name must not cost the rows that are there; the two steps (drop, restore) are each plain |
| Copied beside the others, as a backup is? | No: by the engine thread | A backup has to be consistent with changes that go on; a database that is made is not used by anyone. A second or two for each gigabyte, for something that is run by hand |
| Several databases at once? | `ALL DATABASES`, all or none | The usual wish after a disk is lost is every database, and a few of them back would be hard to tell from all |

## 9. Not included

Replacing a database in one statement (`RESTORE ... REPLACE`); `RESTORE` by queue; a restore that does not stop the others; removing backups by age or by the room that they take (`KEEP n` counts them, and `DROP BACKUP` removes one); incremental backups and going back to any point in time;
compression and encryption; writing to another computer; 

## 10. Tests

`tests/test_backup.c` holds back the copying thread and then inserts, updates, deletes and commits, with one transaction open
over the moment. The backup has to give exactly the rows that were there at the moment. It also covers several databases of which
one is closed, the statements of section 4, a client that goes away, a server that stops in the middle, the labels, who may run
the statements, the jobs of the queue, what `KEEP` removes and leaves, and the modes of the directories that Sunset makes (not on Windows), and `DROP BACKUP` (the one and only, a label that is not a backup, one being made, a transaction, who may), and moving the backups with `backup-dir` (what moves and what stays, a name in use, inside each other, none, back again), and `RESTORE`: under the same and another name, the same rows and indexes, a copy that is independent of the backup and the original, a name in use, a label that is not a backup (a path, a `.partial`, a directory without the marker), all or none, what a stop left, a transaction, a client that is not the administrator, a job. `tests/test_server.c` does the same over HTTP, and changes `backup-dir` with `SET SERVER` (moved, a clash, inside, a flag, `server.conf`): the
others are served, a statement that waits times out or goes on, and the wait for the backup outlasts the longest lock wait. It is
also run with I/O and read threads.

Each of these faults was put in on purpose and was caught: a delete that is not noted, an update that is not noted, a file that
is copied to its end instead of its noted length, a `DROP TABLE` that does not wait, a `KEEP` that does not look at the label or
at what a backup is of, one that keeps one too many, and a backup directory made with the usual mode instead of 0700.

Not tested automatically: a disk that fills up, and a server that is killed in the middle.
