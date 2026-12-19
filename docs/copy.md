# COPY: a table or a database made of another

This document describes `COPY` in Sunset: a statement that makes a new table of a table, a new database of a database, or a view or a
lookup list of another, with the same shape and the same data. It describes what a copy holds, the name that it gets, what a copy never does, how the files are
copied and what that costs, what becomes of the jobs of a queue, and what the statement leaves out. It ends with the decisions,
what was left out and how it is tested.

## 1. Purpose

A change is tried more safely on a copy: a new column that is filled by a script, an index that may be slow, a job that
rewrites many rows, a report that is written against real rows. Without `COPY` the copy is made by hand: `CREATE TABLE` with the
columns written again, `INSERT ... SELECT` for the rows (which does not take the archive, and gives the rows new row ids), and the
keys and indexes one by one. A database is copied with `BACKUP` and `RESTORE`, which needs a directory for backups, two
statements and a label.

```sql
COPY TABLE orders;                        -- orders_1
COPY TABLE orders AS orders_test;
COPY TABLE orders AS orders_shape WITHOUT DATA;
COPY TABLE orders TO shop_test;          -- orders, in the database shop_test
COPY DATABASE shop;                       -- shop_1
COPY DATABASE shop AS shop_test;
COPY DATABASE shop AS shop_shape WITHOUT DATA;
COPY VIEW recent AS recent_test;
COPY LIST colours;                        -- colours_1
```

The statements are for the administrator, and none is run inside a transaction.

## 2. The name

`AS` gives the name of the copy. Without it the name is the name of the original with `_1` after it, or `_2`, and so on: the
first that is free. A name is free when no table, list or view has it (for a table, a view or a list: tables, lists and views share their names) or when
no database has it (for a database). A name that is taken is refused, and never written over (section 4).

A name that begins with `$` is the system's and is not given to a copy, and a table of the queue (`$queue`) is not copied: the
queue of a database is made by `INIT QUEUE`, and a database that is copied has its queue with it (section 5).

## 3. What a copy holds

### 3.1 A table

- The columns with their types, lengths, `NOT NULL`, `DEFAULT` and `ON UPDATE`, and the list of lookup values of a column.
- The primary key and every index, `UNIQUE` or not. An index is named after the original: when the name ends with the name of
  the table (`pk_orders`) the name of the copy takes its place (`pk_orders_test`), else the name of the copy is put after it
  (`orders_note` is `orders_note_orders_test`); a name that is used is numbered as a name of a table is.
- The foreign keys. The copy is a child of the same parents as the original is, and it is checked as one. A table that refers to
  itself refers to its copy (a row of `orders_test` has a parent in `orders_test`, and not in `orders`). Nothing that refers to
  the original is changed: a copy has no children.
- `SHARED`, and the rule of the archive of the table (`ALTER TABLE ... SET ARCHIVE OFF`).
- The rows, with the same row ids, the same contexts and the same values, and **the archive**: its segments and the files that
  say which rows have left them. A copy of a table with an archive reads the same with `INCLUDING ARCHIVE`, and holds the same
  rows as the original does. `WITHOUT DATA` leaves out the rows and the archive: the copy is empty, with the shape.

The rule that archives a table by itself is a job in the queue of the database (`docs/archiving.md`), and a job is not a part of
a table: a copy of a table does not get the rule of the original (`ALTER TABLE ... SET ARCHIVE` gives it one).

### 3.2 To another database

`COPY TABLE name TO database [AS new]` makes the copy in another database, which has to be there (it is opened for the statement, and
counts against `memory-limit`). The table keeps its name if the name is free there, else it gets `_1`, `_2`, ...; its indexes keep
their names if those are free. The copy is made as in the same database, with these differences, which follow from the other database
being a world of its own:

- **A foreign key to another table is left out**, since that table is the other database's own business, and its rows are not
  there; a table that refers to itself keeps the key, to its copy. The indexes that were made for the keys are copied.
- **The list of a column** is kept when the other database has a list of that name, else the column has no list there.
- **Contexts**: the rows of a context hold the number of the context in their database, which means nothing in another. A table is
  copied with its rows only when neither database has contexts; else it is refused, and `WITHOUT DATA` makes the shape.
- The answer has the columns `database` (where the copy is) and `left_out` (how many keys and lists were left out), as for a copy in
  the same database (where it is 0).

A copy has files of its own, so the original can be dropped, and a `PURGE ARCHIVE` or `UNARCHIVE` of one does not reach the other.

What follows from the foreign keys is worth knowing: the parents of a copy are the parents of the original, so a `DELETE` of a
parent row that `CASCADE`s takes the rows of the copy that refer to it, as it takes those of the original. A copy that is kept for
a while beside its original is dropped, or its foreign keys are (`ALTER TABLE ... DROP FOREIGN KEY`), when that is not wanted.

### 3.3 A database

Every file of the database that is not a cache: the tables and their archives, the catalog (the tables, indexes, foreign keys,
lists, views and the level of transactions), the contexts, and the tables of the queue. The index files are not copied: they are
built when the copy is first opened, as they are after a `RESTORE`. A copy has the names of files that the original has (they are
in a directory of their own), and no backup, since a backup is not a part of a database. With `WITHOUT DATA` it has the shape: the
tables with their columns, defaults, keys and indexes, the foreign keys, the lists with their values, the views, the contexts, the
level of transactions and the minimum size of the archive, and no row, no archive and no job.

### 3.4 A view and a list

A view is its definition: the copy has the same `SELECT`, reads the same tables and is a view of its own, so changing one with
`ALTER VIEW` leaves the other. A list has its values and its settings (the type, the order, whether it is shared, whether it allows
the blank), and the values that belong to contexts; the columns that use the original go on using it, and the copy is used by
none. Both are only a write of the catalog, and a failure leaves the catalog as it was.

## 4. A copy is never written over anything

`COPY` makes what is not there. A name that a table, a list, a view or a database has is refused, with a message that says so; to
replace what is there it is dropped first, and then copied. There is no option that writes over. A statement that is run by mistake
or twice (a script that is run again) cannot cost the rows of a table that was changed since, and the two steps, each plain, are
the same as for `RESTORE` (`docs/backup.md`, section 7).

A copy that fails leaves nothing: the files that were made are removed, and the catalog is as it was.

## 5. A database and its queue

A queue is a set of jobs that do something at a time: they book rows, send what they find, make a backup. A copy of a database
that went on doing the same would do it twice. So **the jobs of a copy are paused**: every job that was waiting or running is in
the state `paused`, with no next run, and a run that was in the middle when the files were copied is written as `interrupted`.
The copy starts nothing by itself. `RESUME QUEUE job` (`docs/queue.md`, section 2.4) starts a job again at the next time of its
schedule, and `RUN QUEUE job` runs it now. The history of the runs is copied as it is; the jobs that were done stay done.

The queue of the original is not touched.

## 6. How it is copied

### 6.1 A table

The table file is copied byte for byte, then each segment of the archive and its file of deleted row ids, and the file of the rows
that `UNARCHIVE` moved back, each under a new name (the name of the copy with `.a1`, `.a2`, ..., or a name of 16 random characters
in a database with anonymous file names). The copy is then loaded as a table is when the database is opened, its indexes are
built from its rows, and the catalog is written. The files are synced, so a stop leaves a copy that is whole or none. The table is
synced first, so that what group commit has not yet written is in the file that is copied. A table whose rows are being moved to
or from the archive is not copied until that is done.

The memory that the copy takes counts against `memory-limit` (`docs/remote.md`) before anything is copied: the rows and the
indexes. The archive is not in memory.

### 6.2 A database

The files are copied as a backup is (`docs/backup.md`): everything that is written is synced, and at one moment the engine notes
the length of each table file and segment and reads the small files (the catalog, the contexts). The copying then goes on in a
thread of its own, into a directory that is not a database (`.copying-name`), while the others read and write. A record that is
marked dead after the moment is noted, and set live again in the copy, so that the copy is the database as it was at the moment.
When all the files are there the directory gets the name of the database, the jobs of the copy are paused, and the statement is
answered. A stop leaves nothing that is taken for a database.

In a server the session that copies waits, as for `BACKUP`: it is asked again, and the time is not a lock timeout. The others go on.
Only what would replace a table file of the database (`DROP TABLE`, `ALTER TABLE`, `DROP DATABASE`, `ALTER DATABASE`,
`DROP QUEUE`) waits for it, and so does a `CREATE DATABASE` or an `ALTER DATABASE ... RENAME TO` of the name that the copy is
making. A copy and a backup are made one at a time: another that starts meanwhile waits. Where there is no server (the shell) the
statement copies the files itself, at once.

`WITHOUT DATA` makes the shape only (section 3.3): the engine writes the catalog without the archive and the file of the contexts into a
directory of its own, and the copy is opened once so that its tables get their (empty) files. It reads no row, so it costs the
catalog and the tables, not the size of the data, and it needs neither the flush nor a wait for a backup. The tables of the queue
are tables: the copy has them empty, and so no jobs.

A database in which a transaction is open is not copied (the rows of the transaction are in memory only, and what is in the files
is not the state that anyone sees), and neither is one that a backup is being made of: that is waited for, and the statement is
run again.

The jobs are paused (section 5) by opening the copy, which counts against `memory-limit`; a copy that does not fit is refused, and
the files are removed. A copy that was not open before the statement is closed again.

## 7. In Sunset Studio

The administrator has a form in four places (`docs/studio.md`): in the structure of a table, **Copy table** with a name for the
copy (empty: the name that the statement makes up, shown in the field), the database it goes to (**Copy to**, shown when there is another
database) and **Without data**; and under the **Database info** tab of a
database, **Copy database** with a name. Each sends the statement, shows what the server answers (or why it refuses) and reads the
list of tables, or of databases, again. The editor of a view has **Copy** beside Rename (the new name field is the name of the copy, empty: made up), and
the editor of a list has **Copy**. None of these is shown to a client of a context, and the two of a database are not shown
to a token that is bound to one database.

## 8. Decisions

| Question | Decision | Why |
|---|---|---|
| Write over a table or database that is there? | Never: the name has to be free | A script that is run twice, or a name that is mistyped, must not cost rows; to replace, drop first |
| Is there `REPLACE` or `IF NOT EXISTS`? | No | The first is the danger that the rule removes; the second would hide that the copy is not the one that was meant |
| One statement for every kind of object? | One for each: `COPY TABLE`, `COPY DATABASE`, `COPY VIEW`, `COPY LIST` | The kinds differ in what they hold and what they cost; the statement says which |
| What name does a copy get without `AS`? | The name and `_1`, `_2`, ... the first that is free | The wish was a name from the original with a sequence; a name that is free is never refused |
| Is the archive of a table copied? | Yes | A copy has the same data as the original; one that had only the live rows would read differently with `INCLUDING ARCHIVE` |
| Can the data be left out? | `WITHOUT DATA`, for a table and for a database | A table or a database of the same shape is often wanted empty (a place to try a migration, or to start again); it is cheap to say. A database without data has its lists and views, which are definitions, and no jobs, which are rows |
| What does a copy say of where it comes from? | That it was made when the copy was made, by the one who asked, from the original (`copy of shop`); `SHOW DATABASES` has it | A copy is a new database whose files happen to be the files of another; saying the time of the original would be wrong (`docs/storage.md`, section 3.5) |
| What of the indexes? | Copied, with names made from the original | An index name is unique in a database, and `pk_orders` for two tables is not possible |
| A table to another database? | `COPY TABLE ... TO database`; the keys to other tables and unknown lists are left out, and it is refused with rows where there are contexts | A key to a table of another database cannot be kept, and rows without a context that fits would be seen by nobody; the answer says how much was left out, and the shape is always possible |
| What of the foreign keys? | The copy is a child of the same parents; a self-reference is to the copy; nothing refers to the copy | The rows are checked as before; a table must not be a child of its original; no existing table gets a key that it did not have |
| What of the jobs of a queue? | They are paused | A copy that does what the original does is wrong more often than right, and the jobs are one statement to start (`RESUME QUEUE`) |
| Copied beside the others, as a backup is? | Yes, by the machinery of a backup: a note of lengths at one moment, a thread of its own, and the dead marks set right | A database of some gigabytes takes seconds to copy, and the others are not to stand still for it; what a backup does for one moment is what a copy needs |
| In a transaction? | Not allowed | What the transaction has written is not in the files that are copied |
| Who may copy? | The administrator | It makes tables and databases, and it reads the whole of one |

## 9. Not included

`COPY` of a context or a queue by itself (a queue goes with its database; the jobs of one database in another are `CREATE JOB`); `COPY ... BY QUEUE` (a copy on a schedule is a backup); copying a table to another server; copying only the rows that a condition picks (`INSERT ...
SELECT` does that, without the archive); renaming the files
of a copy; `COPY DATABASE ... WITHOUT DATA` beside the others (it reads a catalog and makes empty files, which the engine does at once).

## 10. Tests

- `tests/test_copy.c`: the names (`_1`, `_2`, a number that is free again after a drop, `AS`), `WITHOUT DATA`, each refusal of a
  name that is taken by a table, a list or a view, a name of the system and a table that is not there; the shape of a copy (the
  default, the primary key, the index and its name, a foreign key to another table, a table that refers to itself); that the
  copy and the original go on apart, and that a parent takes its children in the copy as well; the copy kept when the database
  is opened again; the archive (the same rows `INCLUDING ARCHIVE` and `ONLY ARCHIVE`, the keys that hold over it, `PURGE ARCHIVE`
  and `UNARCHIVE` of one that do not reach the other, the original dropped, a copy that is opened again); a copy of a database
  (rows, archive, keys, the queue paused, the original's queue unchanged, `RESUME QUEUE` in the copy, the copy opened again, a
  name that is taken, a database that is not there); and a transaction that is open, and what is committed that is in the copy.
- `tests/test_copy.c` also copies a table to another database (the name that it keeps or gets, the rows and the archive, the keys of its
  own, no key to a table that is not there, a list that is kept or left out, a database that is not there, and a refusal where there are
  contexts with `WITHOUT DATA` as the way) and opens it again.
- `tests/test_copy.c` also copies the shape of a database (the lists, views and keys that are there, no row, no archive and no job, a name
  that is taken, the original unchanged, an archive of its own started in the copy, and the copy opened again).
- `tests/test_copy.c` also copies a view (the copy reads, and is changed alone) and a list (the values, a value added to one only),
  with each refusal of a name that a table, list or view has, and keeps them when the database is opened again.
- `tests/test_server.c` copies a database in a server while the thread that copies is held: the others read and write meanwhile (a row
  that is changed, one that is deleted and one that is added are as they were at the moment in the copy), a second copy and a
  `CREATE DATABASE` of the name of the copy wait, `DROP TABLE` in the original waits, and the jobs of the copy are paused.
- `test_copy` in `tests/test_parser.c` has the trees of the statements and each message of a refusal, and that `COPY` is not
  a statement for `BY QUEUE` or for a job.
- `test_grammar` tries every word that is offered after `COPY` against the parser.
