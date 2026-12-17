# Rows on disk

This document describes how a table can keep its rows in its file instead of in memory: what `ALTER TABLE t SET STORAGE DISK`
does, the form of the file that a table on disk has, how a row is read where it lies, how the rows that are added are put in the
same place, what opening, closing and compacting do, how a change of the columns and a change back to memory go, and what a
table on disk cannot do. It ends with the decisions, what was left out and how it is tested. The files of a database are
described in `docs/storage.md`, the memory and its limit in `docs/remote.md` (section 5.9), the archive in `docs/archiving.md`
and the transactions in `docs/transactions.md`.

## 1. Purpose and scope

A database is held in memory while it is open (`docs/storage.md`, section 1). That is what makes a read need no I/O, and it is
also the limit: the rows of every table are in memory whether anyone reads them or not. The tables that fill it are not the ones
with many small rows (those are packed: `src/rowpack.c`) but the ones with large texts, written once and read seldom: a table of
130 000 rows of 15 KB each takes 2 GB of memory and 2 GB on disk.

A **table on disk** has its rows only in its file. The file is mapped into memory, read only, and a row is a place in the
mapping: reading a value is reading the bytes where they lie. The operating system decides what of the file is in memory, so a
row that is not read takes no memory and a row that is read often stays in the cache of the system. What stays in memory is the
list of the rows (40 bytes for each) and the index of the contexts (24 bytes for each): what finds a row, nothing that is in it. The indexes
of the table are on disk too (`docs/disk-indexes.md`).

It is chosen for each table, by a statement, and can be undone:

```
ALTER TABLE captures SET STORAGE DISK;
ALTER TABLE captures SET STORAGE MEMORY;
```

The table behaves as any table does: its keys, indexes, locks, transactions, archive, backups and copies work the same. What
changes is where a row is, and so what a read of a row that is not in the cache of the system costs (section 8).

## 2. The catalog and SHOW MEMORY

A table on disk has the line `storage disk` after its `table` line (`docs/storage.md`, section 3.1). A program from before this
stops at a catalog that has it, as for every new kind of line, and so does not read a file that it cannot.

`SHOW MEMORY` tells the memory of the rows as always (the list of the rows and the rows that are not mapped yet: section 4.3), and
for each table on disk a row of kind `disk`: its name, its rows, and the bytes of its file. That row is not in the total of the
memory; it is what the table takes on disk, and what the system may keep in memory.

## 3. The file

A table file of version 3 is the file of version 2 (`docs/storage.md`, section 4) with one change: **a text is followed by a NUL
byte**, which the length does not count.

```
value:  u8 tag  0 = NULL
                1 = INT   + i64        2 = REAL + f64         4 = DATE + i64
                3 = TEXT  + u32 length + bytes + one NUL byte
```

A value of the program is a text that ends with a NUL, so a text in the file that ends with one can be used where it lies. Without
it every text that is read would have to be copied to a place of its own, and a scan of a table on disk would be a copy of the
table. The cost is one byte for each text.

- **The file follows the table.** A table on disk has a file of version 3 and a table in memory a file of version 2: `SET STORAGE`
  writes the table to a new file of the other form, so a table that is put back in memory is a file that older programs read.
- **Reading accepts all of them.** A file of version 1, 2 or 3 is read into memory whatever the catalog says, and written again
  in the form that the table has (the same rewrite that made a file of version 1 a file of version 2). A catalog that says
  `storage disk` over files of version 2 (a catalog that was copied) makes the table on disk when it is opened, and one over
  a file of version 3 without that line makes it a table in memory.
- **A record is checked where it lies.** When a file is opened for a table on disk every record is looked at once: its length,
  its row id and stamp, and that its values are the values of the table, each text with its NUL (`rowfile_check`). A record that is
  whole but wrong stops the opening, as for any table file (`docs/storage.md`, section 4), so reading a row afterwards cannot go
  past its record.

## 4. Rows

### 4.1 Reading a row

A row of a table on disk is a `Row` with `mapped` set: its `block` points at its first value in the mapping, and the other
fields (the row id, the stamp and the offset of its record) are as for every row. `row_get` and `row_vals` (`src/table.h`) know
the three forms of a row, and nothing outside `src/table.c` does, so a statement reads a row the same way whatever it is.
`rowfile_get` (`src/rowfile.c`) finds a value by skipping the ones before it (a tag, and for a text its length), so a column late in
a row of many columns costs a step for each column before it; the values are borrowed, a text pointing into the file, good as
long as the mapping.

Several threads may read a row at once, as for any row: nothing about a row is written when it is read.

### 4.2 The mapping

The file is mapped in **spans**, each from a page boundary (a multiple of 64 KB, which both Linux and Windows accept) to the end of
what was written when it was mapped. Opening maps the whole file as one span; a span is never moved or made longer, so a row
keeps its place for as long as its span lives. A new span is made when rows have been added (section 4.3), and all spans are
given up when the table is closed, compacted, or has another file.

The file is written through the stream as always (`fwrite`, `fflush`, `fsync`) and read through the mapping. Both are the same
file in the cache of the system, so what has been written and flushed is what a read sees; a record that is marked dead is dead
in the mapping at once. `plat_map_read` and `plat_unmap` (`src/platform.h`) are `mmap` and `munmap` on POSIX, and a file
mapping and its view on Windows.

### 4.3 The rows that are added

A row that is inserted or changed is written at the end of the file and, until it is mapped, its values are in memory, packed
as any row of a table (`src/rowpack.c`). When those rows take 16 MB the
file is mapped from the first of them to its end as a new span, the rows are pointed into it and their memory is freed
(`table_settle`). A table on disk that is only inserted into therefore holds at most 16 MB of rows, and one span for each 16 MB
that was written.

- **When.** `db_prepare_reads` calls it, after a statement that changed data, so no statement reads a row while its values move
  (the readers of `docs/parallel-readers.md` are not running then).
- **Not in a transaction.** A transaction holds its changes in memory and not in the file until it commits; a row whose values
  in memory are not the values of its record must not be pointed at the record. So while a transaction is open anywhere in the
  database nothing is mapped, and the rows wait; they are mapped by the first statement after the last transaction has ended
  (`docs/transactions.md`).
- **The memory limit** counts the rows that are in memory and not the ones that are mapped (`docs/remote.md`, section 5.9). A new
  row costs the limit what it needs besides its values: its place in the list, its entry in the index of the contexts and its
  entries in the indexes.

### 4.4 Changes

`INSERT`, `UPDATE` and `DELETE` are written to the file as for any table (`docs/storage.md`, section 6.1). A row that is changed
gets a new record at the end and its old record is marked dead, so an old value that a statement still holds (a text of the old
row) stays good: the old record is in the file, marked, until the file is compacted.

## 5. Opening, closing, compacting

- **Opening** maps the file and looks at every record once (section 3), which reads the whole file: as long as it takes to read
  it from the cache of the system or from the disk. Nothing is copied. A last record that is cut off is cut away: the file is
  not cut while it is mapped, so the mapping is made again afterwards and the rows are pointed into it. An index file is
  used as ever; one that does not match is built again from the rows, which reads their keys through the mapping.
- **Closing** compacts the file when a quarter of its records are dead (`docs/storage.md`, section 8), now **a piece at a time**:
  the new file is written to `<file>.tmp` as the rows are read, a megabyte at a time, and not collected in memory first, so a
  table of 2 GB is compacted with 2 GB of the file and no more of memory. It is then put in place of the old file, the mapping is
  made again, and the rows point into the new one. A table in memory is compacted the same way.
- **A file that cannot be mapped** (no more address space, a limit of the process) stops the opening of the database with the name
  of the file. The rows are not held in memory instead.

While the database is open the dead records stay in the file (nothing is compacted when the database is open: `docs/storage.md`,
section 11). For a table that is changed a lot the file grows until the next close; it is only the file, and the system does not
keep in memory what is not read.

## 6. Changing where the rows are

`ALTER TABLE t SET STORAGE DISK | MEMORY` goes the way every change that writes the rows again goes (`docs/storage.md`, section 7):
the table is written to a new file, the catalog is replaced to name it and to say where the rows are, and the old file is deleted. A
stop at any moment leaves the table whole in one form or the other.

- **To disk:** the new file is written a piece at a time and mapped; the rows in memory are let go of at once. It needs
  no more memory than it frees.
- **To memory:** the rows are packed in memory and the new file is written; the memory limit is looked at first against
  the size of the file, since every row will be in memory.
- **A whole database:** `ALTER DATABASE d SET STORAGE DISK | MEMORY` does it for every table, one at a time (each is safe by
  itself, as for `SET FILE NAMES`), and the tables that are made later are made so: the catalog has a line `defaultstorage disk`
  before its tables. It is refused while a transaction is open in the database, and for MEMORY the memory limit is looked at first
  against the files of the tables that are on disk. It says how many tables were written again. A table can be put back by
  itself with `ALTER TABLE` whatever the database says.
- **Nothing to do** if the table is as it is asked to be.
- `ADD COLUMN`, `DROP COLUMN`, `MOVE COLUMN`, `RENAME FILE` and `SET FILE NAMES` for a table on disk write the new file in the same
  form, a piece at a time, and map it: the table stays on disk, and no second copy of the rows is made in memory.

## 7. Archive, backup, copy, transactions

- **The archive** packs the rows that it moves, as it does for any row (the rows of a table on disk are read through the mapping and
  packed for the segment, and the packed rows are let go of when the segment is written). `ARCHIVE` of a table on disk is a way to
  make its file smaller, since the rows are taken out of it when it is compacted. The two are not the same: rows on disk is where
  the rows of a table are kept, and the archive is what becomes of the old ones (`docs/archiving.md`, section 1.1, says when to use
  which). A rule of the archive measures a table on disk by its rows and indexes in their files, so the minimum size of the
  database does not leave it alone for being little in memory.
- **A backup** copies the files as it always did (`docs/backup.md`): the file is the same kind of file, only of version 3, and a
  restored database has the same tables on disk (the catalog says so). The marks of a record that is marked dead while the file is
  copied are noted as ever.
- **COPY** of a table or a database copies the file and the catalog line, so the copy is a table on disk too.
- **A transaction** changes the rows in memory and writes them to the file at `COMMIT` (`docs/transactions.md`). A row of a table
  on disk that a transaction changes is a row in memory until the transaction has ended and the statement after it has mapped the
  rows (section 4.3); a `ROLLBACK` puts the old values back, which are the values of its record.

## 8. What a table on disk costs, and what it cannot do

- **A read of a row that is not in the cache of the system waits for the disk.** In memory a read costs nothing; here it is a page
  fault, a few tenths of a millisecond on a disk that is not slow and more on one that is. The server decides how long a statement
  is from the number of rows that it expects to look at, not from where they are, so a statement that reads many cold rows
  runs longer than it was expected to. A table that is read all the time stays in the cache of the system and is read at the speed
  of memory. A table that is scanned whole reads the file once.
- **An error of the disk is a crash.** A page that cannot be read (a disk that fails) is not an error that a statement can be
  given: the program is stopped by the system. A file must not be made shorter, or be written to by another program, while it is
  open: one process owns a data directory (`docs/storage.md`, section 2).
- **A file of version 3 cannot be read by a program from before this.** `SET STORAGE MEMORY` makes it a file that can.
- **A table that has its file replaced** (`COMPACT` at close, a change of the columns) is unmapped first on Windows, which cannot
  replace a file that is mapped; the rows are pointed into the new file afterwards.
- **The cache of the system is not counted** by `memory-limit` or by the rows of `SHOW MEMORY`: it is the system's, and it gives it
  up when something else needs it. `resident` of the process does include the pages of the file that have been read (opening reads
  all of them once), as do other programs on the same machine, and the limit of memory that a service may have; they are given back
  when the memory is needed and do not make the process the one that is killed.

## 9. Decisions

| Question | Decision | Why |
|---|---|---|
| Which tables are on disk | the ones that a person says, by `SET STORAGE DISK`, a table at a time | the tables that fill the memory are known to the one who has them; a table that is read all the time should not be on disk; nothing is guessed |
| How a row is read | the file is mapped and a row points into it | a value is read where it lies, with no copy and no cache of our own; the system decides what is in memory; every statement reads a row as it does now |
| The form of a text in the file | a NUL after it (version 3) | a text of the program is a string of C: a text in the file can be one, so reading a row copies nothing |
| Where the file of version 3 is used | only for a table on disk; a table in memory has version 2 | a table can be put back in memory as a file that older programs read; nothing changes for a database that has no table on disk |
| How a file of the other form is read | any version is read, and the table is written again in the form it has | a catalog that was copied, or an older file, needs no special care |
| How a record is checked | every record, once, when the file is opened | a row is read later with no check of its own, so it must be known to be whole; this is the rule that a file is corrupt when a record is whole and wrong |
| How the mapping grows | by a new span for the rows that were added; a span never moves | a row points into a span for as long as it lives, so nothing that points at a row has to be changed when the file grows |
| What the rows that were added are | in memory, packed, until they are 16 MB or the statement leaves them | a mapping for each statement would be too many; 16 MB of rows is little next to the table |
| When they are mapped | after a statement that changed data, never while a transaction is open | no reader is running then; a transaction holds values that the file does not have |
| How the file is compacted | written a piece at a time, from the rows | a table of 2 GB cannot be in memory to be written |
| How `SET STORAGE` changes the table | a new file, then the catalog, then the old file is deleted | the way every change that writes the rows again goes: a stop leaves one form or the other |
| What the memory limit counts | the rows that are in memory, not the file | the file is the system's cache, which it gives up when it needs it |
| What a read of a cold row costs | a wait for the disk, not counted by the length of a statement | the statement classes are by rows, and the tables on disk are the ones that are read little |

## 10. Not included

- **Choosing the tables by the program** (a table that is not read for a while goes to disk by itself, or the tables that do not fit
  under `memory-limit`). The choice is a person's.
- **`CREATE TABLE ... STORAGE DISK`.** A table is made so by the setting of its database, or put on disk after.
- **A file that is bigger than the address space** of the process, and a mapping that is made in pieces to cover one.
- **Reading a row without a mapping** (`pread`), for a system that cannot map the file.
- **Compaction while the database is open**, as for every table (`docs/storage.md`, section 11): a table on disk that is changed
  a lot has a file with dead records until it is closed.
- **The list of the rows and the index of the contexts on disk.** The indexes are on disk with the table (`docs/disk-indexes.md`), but the
  list of the rows and the index of the contexts, which find a row, are in memory as ever.
- **Telling the system what will be read** (`madvise`), for a scan or for a row that is read soon.

## 11. Tests

- `tests/test_diskrows.c`: the values of every type (NULL, an empty text, texts with other than ASCII letters, large numbers) of a
  table on disk, as it is after the change and after a restart; the version of the file in each form and the line in the
  catalog; changes (insert, update, delete, a unique key, an index) and a restart; `SET STORAGE MEMORY` and back; many
  updates and deletes and the compaction at close (the file is smaller, the rows are the same); 40 MB of texts added, and that the
  rows that take memory stay under 16 MB while they are added and after a restart are the list only; `BEGIN`, `ROLLBACK` and `COMMIT`
  of changes to a table on disk; `ADD COLUMN`, `MOVE COLUMN`, `DROP COLUMN`, `RENAME FILE` and `SET FILE NAMES`; `COPY TABLE`, `BACKUP`
  and `RESTORE`; a catalog and a file that disagree (both ways); `ARCHIVE` and `UNARCHIVE` of a table on disk; a last record that is
  cut off, and a text without its NUL. It runs on Windows too, where the file cannot be replaced or cut while it is mapped.
- `make crash-test` has a run in which the tables that it checks (the ones with the answered inserts and counters, and the
  accounts of the transactions) are on disk, and the server is killed with SIGKILL in the middle of the writes.
- `tests/test_rowfile.c`: what a row of the file is, directly: `rowfile_check` and `rowfile_get` of every type, a text that
  has no NUL, a length that is too long, a value that is cut off.
