# The index of the contexts on disk

This document describes how the index of the contexts of a table (`src/stampix.h`, `docs/contexts.md` section 7) can be kept in a file
instead of in memory: what it becomes, what its file is called and holds, when it is read and written, how it follows the table
when the table is renamed, copied or dropped, and what it costs. It ends with the decisions, what was left out and how it is
tested. The indexes on disk are described in `docs/disk-indexes.md`, a table whose rows are on disk in `docs/disk-rows.md` and the
files of a database in `docs/storage.md`.

## 1. Purpose and scope

The index of the contexts is the list of `(stamp, row id)` that lets a statement with no key to search for read the rows of its own
context and not the whole table. It is 24 bytes for each row, and it is the one thing besides the list of the rows (40 bytes for
each) that a table on disk still keeps in memory for every row. A table of ten million rows takes 240 MB for it, whether anyone
reads it or not. This document moves it to the disk, for a table that is on disk.

There is no new setting: **the index of the contexts is where the table is**. `ALTER TABLE t SET STORAGE DISK` puts it in a file with
the rows and the indexes, `SET STORAGE MEMORY` puts it back, and a table in memory has it in memory as before. A statement reads it as
before: `stampix_range` and `stampix_at` give the same answers, and what changes is what a search costs when the file is not in the
cache of the system.

**What stays in memory** for a table on disk after this document: the list of its rows (40 bytes for each; `docs/disk-rows.md`
section 10), and for each of its indexes and for the index of the contexts a list of the blocks (about 40 bytes for each 512
entries).

## 2. What it becomes

The index of the contexts has the same blocks as an index (`INDEX_CHUNK_MAX` and `STAMPIX_CHUNK_MAX` are both 512), the same order
(stamp, then row id), the same entry of 24 bytes (a stamp of 12 bytes, a row id and a count of key values that is 0), and the same
operations (add, take away, add many at once, bound by stamp, read by position). It is an `Index` **with no columns**. The
second copy of the block code (`src/stampix.c`) is gone: `stampix.h` stays as the names that the engine and the table use, a
few lines each over `index_bound`, `index_at`, `index_add` and the others, and the table has a pointer to an `Index` where it had a
`StampIndex`.

A key of no columns needs three small rules in `src/index.c`: a row is always covered (the rule "the first key column is not NULL"
has no first column), a key never has a NULL in it, and two keys never differ. Nothing else in the code of an index looks at a
column of the row when it has none: the entry is filled from the stamp and the row id.

For a table in memory the index is in memory as it is now, with the same 24 bytes for each row and the same speed.

## 3. The file

The file is one of an index on disk of version 4 (`docs/disk-indexes.md`, section 2) with no columns in its header, and it has the
same magic, so that anything that knows an index file knows this one. Its name is made from the name of the file of the table:

| The table file | The file of the contexts |
|---|---|
| `orders.tbl` (a name) | `orders.ctx` |
| `3a7f09c2d41b86e5` (an anonymous name, `docs/storage.md` section 3.4) | the same name with its first digit moved by five (0 and 5, 1 and 6, and so on): `8a7f09c2d41b86e5` |

An anonymous name moved so is again a name that `file_name_is_anonymous` accepts, and moving it twice gives the name back, so the
table and its file of the contexts are known from each other. The file is not in the catalog: nothing is written there for it, and
nothing in the catalog changes. When a file of that name is in the directory and is not an index file, the table keeps its index of
the contexts in memory: it is a cache and nothing is lost.

`db_file_kind` knows `.ctx` as an index (a cache): the backup does not copy it, `SHOW DATABASES` counts it with the indexes, and a
restored or copied database builds it again at its first start.

## 4. Opening, changing, closing

- **Opening.** After the table is read and its indexes are opened or built (`db_open`), a table on disk opens the file of its
  contexts if it was closed and has the stamp of the table file (`IndexStamp`: the same stamp as an index has). Nothing of it is
  read. Else the index is built from the list of the rows, in memory, sorted, and then written in full blocks (as an index on disk
  is built, `docs/disk-indexes.md` section 6).
- **Changing.** Every change of the stamp of a row, every added row and every row taken away change the index in the file in place,
  with the same code as for an index on disk, and the same flag `open` that is flushed before the first change, so that a stop
  leaves a file that is not trusted.
- **Closing.** A table whose index of the contexts has changed saves it with its indexes (`table_save_indexes`): the list of the
  blocks is written, the file flushed, and the header written with `closed` and the stamp of the table file.
- **When many rows are taken away.** When more than an eighth of the rows go at once the index is built from the rows, in
  memory, and written in the file again. There is no rule for blocks that are less than a quarter full: an index takes two small
  neighbouring blocks together when it takes an entry away, which the second copy of the code did not.
- **A database that is opened only to be read** (`db_open_tables`, for a copy or a backup of one table) does not write the file: if
  it cannot be trusted the index is built in memory.

## 5. Where it is

- **`SET STORAGE`** (`indexes_follow_storage`): the index of the contexts goes to its file or back to memory with the indexes of the
  table. If it cannot be written (a full disk) it stays in memory.
- **A table file with another name** (`RENAME FILE`, `SET FILE NAMES ANONYMOUS`, `NAMED`, and every change that writes the table to a
  new file: a column that is added, dropped or moved, and `SET STORAGE`): the table and its change swap places in `alter_swap`
  (`src/table.c`), and the file of the contexts is moved there to the name that follows, as an index file is moved when its name
  changes (`index_file_follow`). A file that cannot be moved stays where it is and is written again under the right name when the
  database is closed. The new table file has another stamp, so the index is marked as changed and is saved with it.
- **`DROP TABLE`**: the file is deleted with the files of the table (`drop_table_files`).
- **`COPY TABLE`, `COPY DATABASE`, `RESTORE`**: the file is not copied. The new table builds its own.
- **`SHOW MEMORY`**: a row of kind `disk` called `contexts of <table>`, with the bytes of the file, as for an index. The memory of the
  table (`table_memory`) counts nothing for it. The check of the memory limit for a change of storage and the size that a table has
  for a rule of the archive count the file as they count the files of the indexes.

## 6. Decisions

| Question | Decision | Why |
|---|---|---|
| What the index of the contexts becomes | an `Index` with no columns | the code that moves an index to a file, reads it there and trusts or builds it again is written once and tested; a second copy of it for 24-byte entries would be 300 lines to write and keep |
| Where the setting is | none: it is where the table is | one rule for the rows, the indexes and this index; `docs/disk-indexes.md` section 9 |
| The name of the file | `<table file>.ctx`; an anonymous name with its first digit moved by five | nothing is written in the catalog, and nothing has to be moved or kept in step with it |
| An index file that is in the way | the index stays in memory | it is a cache; refusing a table for it would be the wrong way round |
| A backup, a copy | the file is not copied | it is a cache, as every index file is: it is built when it is first needed |
| How a stop is known | the same: `open` before the first change; the stamp of the table file at close | no new rule to explain or to get wrong |
| For a table in memory | in memory, 24 bytes as now | a table in memory is the fast one; this changes nothing for it |

## 7. Not included

- **The list of the rows** (40 bytes for each row). It is the next step and a larger one: `docs/disk-rows.md` section 10.
- **A statement that reads the contexts of a table in blocks it can skip** (the file is read one block at a time already, as for any
  index).
- **A setting for this index alone.**

## 8. Tests

- `tests/test_stampix.c` runs on the index with no columns, against the same changes made to a plain sorted array of `(stamp, row id)`:
  one at a time, many at once, taken away one by one and many at a time, bounds of a stamp that is there and one that is not, and
  reading by position.
- The same changes run on the index in a file: saved, opened and changed again, a file that was left `open`, one with another stamp,
  one with columns (not used), one that is cut off (built again).
- `tests/test_diskrows.c`: a table with rows in three contexts on disk and in memory, read with the same statements (a session in a
  leaf context, one in a higher context, `SELECT` with no key, `UPDATE` and `DELETE` with no key, `COUNT(*)`), after changes, after a
  restart, after `RENAME FILE`, after `SET FILE NAMES ANONYMOUS`, `SET STORAGE MEMORY` and `DISK` again, with a name in the way, and
  with the file deleted: the same answers every time.
- `tests/test_readers.c` and `tests/test_scan.c` read the index from several threads.
- The crash test (`SUNSET_CRASH_DISK=1`) leaves the file `open` and checks that it is built again.

## 9. Measured

A table of 1 000 000 rows (an `INT` key, an `INT` and a short text), put on disk with `ALTER TABLE c SET STORAGE DISK` (release build):

| | before | after |
|---|---|---|
| the memory of the table (`SHOW MEMORY`, kind `table`) | 64 MB (the list of the rows, 40 MB, and the index of the contexts, 24 MB) | 40 MB (the list of the rows) |
| the file of the contexts | none | `c.1.ctx`, 24 MB, in the `disk` row `contexts of c` |
| a start, with one statement that reads the table with no key | the index is built from the rows | 0.11 s: the file is opened and not read |
