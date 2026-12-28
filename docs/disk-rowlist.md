# The list of the rows on disk

This document describes how the list of the rows of a table (`Table.rows`, 40 bytes for each row) can be kept in a file instead of in
memory, for a table that is on disk: what the list becomes, what its file holds, how a row is made from an entry of it, what happens to
the rows whose values are only in memory for a while, how a row is found and changed, how the file is opened, closed and kept when the
table is renamed or written again, and what it costs. It ends with the decisions, what was left out and how it is tested. A table on
disk is described in `docs/disk-rows.md`, its indexes in `docs/disk-indexes.md`, the index of its contexts in `docs/disk-contexts.md`
and the files of a database in `docs/storage.md`.

## 1. Purpose and scope

A table on disk has its values in its file (`docs/disk-rows.md`), its indexes in files (`docs/disk-indexes.md`) and the index of its
contexts in a file (`docs/disk-contexts.md`). What is left in memory for every row is **the list of the rows**: an array of `Row`,
sorted by row id, 40 bytes each, which says where the record of a row is, what its context is and, for a row that has been changed
and not yet mapped, where its values are. A table of ten million rows takes 400 MB for it whether anyone reads it or not, and a database
of a hundred million rows cannot be opened on a machine that has the table's file but not 4 GB to spare. This document moves the list to
the disk.

There is no new setting: **the list of the rows is where the table is**, as the indexes and the index of the contexts are. `SET STORAGE
DISK` puts it in a file, `SET STORAGE MEMORY` puts it back, and a table in memory is as it was, with the same array and the same speed.
After this the memory of a table on disk is no longer a number of bytes for each row: it is the lists of the blocks of its files (a few
dozen bytes for each 512 entries), the rows whose values are in memory for a while (section 4), and what a statement holds.

**What a statement sees does not change.** Every statement reads a row as a `Row` and a position as a number from 0 to the number of rows
less one. What changes is that a `Row` of a table on disk is made when it is asked for (section 3), and that the program no longer
reaches into `t->rows[pos]` outside `src/table.c` (section 9).

## 2. What it becomes

The list is **an `Index` of its own kind**, the kind "rows" (`src/index.h`): the same blocks of at most 512 entries in order, the
same list of the blocks with their first positions (`starts`) for reading by position, the same search inside a block, the same file
of slots in mapped spans, the same flag `open` before the first change, and the same stamp of the table file that says whether the
file can be trusted. What makes it a list of the rows and not an index is the entry and the order:

```
entry (32 bytes)   row id      u64    the order of the list: the entries are sorted by it, and it is unique
                   stamp       12     the context of the row (docs/contexts.md)
                   count       u32    zero (it is the count of an entry of an index, which has no use here)
                   at          i64    where the record of the row is in the table file, plus one; bit 62 is LOOSE (section 4)
```

- **The order is the row id alone.** An index orders its entries by stamp, then key, then row id (`docs/planner.md`, section 3.1);
  the list orders by row id, and the stamp is something the entry holds, not something it is searched by. The comparison is the one
  rule that differs, selected by the flag `rows` of the index (`cmp_chunk_entry`), and nothing else in the code of the blocks knows.
- **32 bytes, not 40.** The entry is the 24 bytes of an entry with no key (`IndexEntry`: row id, stamp, a count that is zero)
  and the offset of the record in place of the key (`RowEntry`, `src/index.h`). Eight bytes less than the row that is in memory now, and no pointer in it, so
  the file means the same after a restart.
- **What is not in it.** Not the values and not a pointer to them: the values are in the table file, found from `offset`. Not `packed`,
  `mapped`, `ctx` or `archived`: the first two follow from where the values are (section 3), `ctx` is for a table in memory only
  (`join_row_kind`, `src/engine.c`), and a row that is read from the archive is a row of a table in memory (the table of a run), never of
  a table on disk.
- **Reading by position** is `index_at` as it is. A position is the number of the entry from the start of the list, so every position
  that a statement keeps (`m->pos[i]`, the marks of a delete) means what it meant: until the table is changed, as now.

For a table in memory nothing changes: the array of `Row` stays, with the same 40 bytes and the same direct access.

## 3. A row is made when it is asked for

A statement does not read `t->rows[pos]` any more. It asks the table:

```
const Row    *table_row(t, pos)           the row at a position
const Stamp  *table_row_stamp(t, pos)     its context
uint64_t      table_row_id(t, pos)        its row id
```

`table_row` is a macro, as `row_ptr` is (`src/table.h`): it passes the place of a `Row` of the caller's own, a compound literal that
lives as long as the block it is written in, to a function that either gives the address of `t->rows[pos]` (a table in memory:
the pointer it always was) or fills the place and gives it (a table on disk). Two rows of one table, or of two, may be held at the
same time, as a join does, because each call has its own place. What it gives is borrowed as it was: good until the table is
changed, not to be freed or written to. A pointer that is kept longer than its block (put in a structure that outlives it) would work for a table in
memory and fail for one on disk, so no `Row *` is stored: the places that need a row later keep the position.

For an entry that is not loose (section 4) the row is made from the entry and the file:

- `rowid`, `stamp` and `offset` are the entry's;
- `block` is the place in the mapping where the first value of the record is: the span that holds `offset` is found (the last one
  that was used is tried first; there are a few tens at most), and the values start a fixed number of bytes after the start of the
  record, after its length, row id and stamp (`docs/storage.md`, section 4);
- `mapped` is true, `packed` and `archived` false, `ctx` is `ROW_CTX_NONE`.

That is all `row_get` and `row_vals` need (`docs/disk-rows.md`, section 4.1): the three forms of a row are still the three forms, and a
statement reads the values as it does. A scan that only needs the context of each row (`row_seen`, the first thing a scan does)
asks for `table_row_stamp`, which reads the entry and never touches the table file, so a scan of one context in a table of many reads
the list and the rows it keeps, as it reads the index of the contexts now.

Reading is by several threads at once, as it is now (`docs/parallel-readers.md`): nothing is written when a row is made, the
block that the last read was in is remembered with a relaxed atomic as `index_at` does, and the list is changed only when no reader
is in it.

## 4. The rows whose values are in memory

A row of a table on disk has its values in the mapping, except two kinds of row (`docs/disk-rows.md`, section 4.3):

- a row that was inserted or changed and written to the end of the file, and not yet mapped (the file is mapped again when these take
  16 MB, `table_settle`);
- a row that a transaction has changed: its new values are in memory until the transaction ends.

These are the **loose rows**. A loose row has a `Row` of its own in memory (packed, or a row of cells), kept in a small hash by row id
(`t->loose`), and its entry in the list has the flag `LOOSE`. The `Row` there is the truth for its values; the entry keeps the same
row id, stamp and offset as the `Row` has, so that nothing else has to be kept in step.

- **Making a row** looks at the flag. If it is not set, the row is made from the entry (section 3). If it is set, the `Row` of the
  hash is the answer. A table with no loose row has a count of zero and never looks in the hash, so a scan pays for the flag and nothing more.
- **Settling** (`table_settle`) maps the new records and gives up the loose rows: each is taken out of the hash and its flag is
  cleared (a write in the entry, in place). It looks at the loose rows and not, as it does now, at every row of the table after every
  statement. The rule is as it was: not while a transaction is open anywhere in the database, and not while a reader may be running.
- **A transaction** puts the row it changes in the hash (`table_mem_set`), and at the end of the transaction a row that was changed
  has its record, which is the loose `Row`'s offset, written in the entry; a `ROLLBACK` drops the `Row` and clears the flag, and the
  entry is as it was (the stamp and the offset are put back from what the transaction saved: `before_stamp`, `before_offset`).
- **The memory** that the loose rows take is what `row_bytes` and the limit count, as the rows that are in memory are counted
  now (`docs/remote.md`, section 5.9); the list is not counted, it is a file.

## 5. Finding a row, and changing the list

**By row id.** `table_find_rowid` does what it does now with `table_row_id` in place of `t->rows[i].rowid`: when the ids have no
holes the position is the id less the first, and holes are counted from the first and the last id and bound the window of the binary
search. The first and the last entry are read, and so are the entries of the search: a few pages of the list.

**Insert.** A row is almost always added at the end (its id is the greatest): the entry goes in the last block. A row that comes back
(a `ROLLBACK` of a delete, `table_mem_insert`) is added where its id belongs. It is `index_add` of the kind rows; the memory limit is not asked for it, since it is a file, but the room
for a slot is: when the file cannot be made longer, **the list goes on in memory** as an index does (`index_to_memory`, `docs/disk-indexes.md`, section 4.2) and the
statement is not refused.

**Update.** The new record is at the end of the file, and the entry is written in place: the offset, the stamp and the flag (`rowlist_set`).
The row id never changes, so the order does not.

**Delete.** `table_delete_rows` takes the entries out in **one pass** that skips the marked positions (`rowlist_remove_marked`), whether they
are one or many, as the index of the contexts does (`docs/disk-contexts.md`, section 4). The memmove of a stretch of 40-byte rows that
deleting one row of a million costs now is a move inside one block of 32-byte entries.

**Counters.** `t->nrows`, `t->next_rowid`, `t->file_size` and `t->dead` stay in the table as they are; `t->rows` is NULL for a table on disk,
and `rowcap` is not used.

## 6. The file

The file is a file of an index on disk (`docs/disk-indexes.md`, section 2): a header page and mapped spans of slots, and its header says
`SIDX`, the size of an entry and the number of the entries, and whether it was closed. **The size of the entry tells the kind**: 32 is a
list of the rows, 24 is an index of the contexts or an index with a key of no width, and an index with keys has the columns in its
header. The version of the file stays as it is, so no file is rewritten. A file of the list that is opened as an index (or the other way
round) is refused as a file that is not the right one, and the list is built again. A program from before this does not look for the
file and ignores it; nothing is lost.

The name is made from the table file as the name of the file of the contexts is:

| The table file | The file of the list |
|---|---|
| `orders.tbl` | `orders.rows` |
| `3a7f09c2d41b86e5` (anonymous) | the same name with its first digit moved by three: `6a7f09c2d41b86e5` |

An anonymous name moved by three is again an anonymous name, differs from the table file's and from the file of the contexts (moved by five),
and is known from the table by moving it back. When a file of that name is in the directory and is not a file of the list, the table keeps its list in memory (section 7). `db_file_kind` knows `.rows` as an index (a cache): the backup
does not copy it, `SHOW DATABASES` counts it with the indexes, and a restored or copied database builds it at its first start.

## 7. Opening, closing, building

- **Opening.** The table file is opened and **every record is looked at once**, as it is now (`rowfile_check`: its length, its row
  id and stamp, and that its values are the values of the table). That pass reads the file and holds nothing: it counts the rows and the dead
  records and finds the greatest row id. If the file of the list was closed and has the stamp of the table file (`table_stamp`), it is
  opened and not read, and the pass is all there is. Else the list is built in the same pass (below), in a file, with no array of rows in memory.
- **Building.** The records are read in the order of the file and the entries are appended while the row ids rise; a row id that is
  less than the last (a row that was changed has its newest record last) is added where it belongs, as an index adds an
  entry. A table whose file has been changed all over is mostly in order again after the compaction at close, which writes the rows in
  order of their ids, so this is slow only after a stop in the middle of a long run of changes. A record that is dead is not entered. Two
  live records with one row id (a stop between writing a new record and marking the old one) are resolved as `table_load` resolves them: the later is kept and the earlier
  is marked dead.
- **When it cannot be a file.** A file of the name that is not a file of the list, a directory that cannot be written, a disk without the room for
  the file: the table keeps **the same list in memory**, an `Index` of 32-byte entries that is not in a file, as an index does
  (`index_to_memory`, `docs/disk-indexes.md`, section 4.2). It is the same code and the same entries, so nothing else knows. The table stays on disk
  in every other way, and the catalog line `storage disk` is left as it is, so that the next start tries again. `SHOW MEMORY` counts the list in the memory of the table.
- **Changing.** The first change of an open file writes `open` in the header and flushes it before the entry is put in, as for an index.
  A stop of the process leaves `open`, and the list is built again from the table file at the next start, so the table file is
  the truth, as it is for every index.
- **Closing.** `table_save_indexes` saves the list with the indexes: the list of the blocks is written, the file is flushed, and the header
  is written with `closed` and the stamp of the table file. A list is saved only when no row is loose: the rows whose values are in memory are settled first (`settle` with force), and if one is still
  loose (a transaction is open) the list is not saved and is built again at the next start. A table whose file is compacted at close
  (`docs/disk-rows.md`, section 5) builds a fresh list while it writes the new table file, the entries of the rows that stay with the offsets that the new
  file gives them, and writes it to the file of the list when the new table file is in place.
- **A database that is opened only to be read** (`db_open_tables`, for a copy or a backup of one table) never writes the file of the
  list: if it can be trusted it is read, else the table has its list in memory (the form above), which is built and
  let go of with the table.

## 8. Changing where the rows are

- **`SET STORAGE DISK`** writes the new table file a piece at a time (`docs/disk-rows.md`, section 6) and, as it goes, the list of the new
  file: its entries are appended in the order of the rows, so the list is built in one pass. It is built in memory (32 bytes for each row while
  the statement runs, where the old way held 8 for an offset and 40 for the row) and written to `<new file>.rows` when the new table file is
  in place. The array of rows is freed then.
- **`SET STORAGE MEMORY`** reads the entries into an array of `Row` and points each into the table file that is written (the memory
  limit is looked at first against the file and the 40 bytes for each row); the file of the list is removed.
- **`ADD`, `DROP` and `MOVE COLUMN`, `RENAME FILE`, `SET FILE NAMES`** write the new table file as they do; **the list is written again in the
  same pass** because the offsets change (the records have other lengths), and the row storage as a whole (the array, the list, the loose rows and the name of the list file: `TableAlter`) is swapped with the table
  (`alter_swap`), and the file of the list is moved to the name that follows (`index_file_follow`), as the file of the contexts is. A file of the list that cannot be moved is
  written again under the right name when the database is closed.
- **`DROP TABLE`** deletes it with the files of the table (`drop_table_files`). **`COPY`, `BACKUP` and `RESTORE`** do not copy it.
- **`SHOW MEMORY`** has a row of kind `disk` called `rows of <table>` with the bytes of the file; the memory of the table (`table_memory`) counts the
  loose rows and the lists of the blocks, and the check of the memory limit for a change of storage and the size of a table for a rule of the archive count the file as
  they count the files of the indexes.

## 9. What changes in the program

The array was read at about 190 places (`engine.c` 94, `table.c` 76, `tx.c` 9, `db.c` 5, `fk.c` 3), and outside `src/table.c` every one is a
read. They become calls of `table_row`, `table_row_stamp`, `table_row_id` (section 3); the loops that read `t->rows[i]` for every position
of a scan stay loops over positions. Inside `src/table.c` the places that change the array (insert, update, delete, `table_mem_set`,
`table_mem_remove`, the alter, the compaction, the load) are written for the two forms, and `t->rows` is touched nowhere else. A
table in memory keeps its array and its direct access: the macro is one test of `t->rows` and the address, and a scan of a table in memory
must not get slower (it is measured: section 11).

The form is in `t->rows`: non-NULL is an array (a table in memory), NULL is the list in `t->rowlist` (a table on disk, in a file or, when
it cannot be a file, in memory). Nothing asks "is it on disk" to choose between them, so the one test that `table_row` makes is the only place that
knows there are two. A table whose columns have no rows has neither, and `table_row` is never called for it.

## 10. Decisions

| Question | Decision | Why |
|---|---|---|
| Where the list is kept | a file, validated by the stamp of the table file, built again when it cannot be trusted | what the indexes and the index of the contexts do, written once and tested: the list is one more cache of the table file |
| What the list is | an `Index` of the kind "rows", sorted by row id, entries of 32 bytes | blocks, positions, the file, the flag `open`, the stamp and the mapping are all there; the second copy of the block code that the stamps had cost 300 lines and was taken away |
| What an entry holds | row id, stamp, flags, offset of the record; no pointer | a pointer into the mapping does not mean the same after a restart, and the list would have to be made again every time; the stamp is in the entry so that a scan of one context does not read the table file |
| What a position is | the same: the number of the entry in the order of the list | every statement keeps positions (matches, marks of a delete), and none of them has to change |
| How a `Row` is had | made by `table_row` into a place that the caller gives | a pointer into an array that is not there cannot be given; a place on the stack of the caller is what `row_ptr` already does for a value, and two rows can be held at once |
| What a statement may keep | positions, never a `Row *` beyond its block | the one rule that a table in memory cannot check; the tests run every table on disk (section 11) |
| The rows whose values are in memory | a small hash by row id, flagged in the entry | at most 16 MB of rows, or those of a transaction; a count of zero skips it; the file keeps what is true of the record, the hash what is true of the values |
| Deleting | one pass over the list that skips the marked entries | the rule of the index of the contexts; no move of the whole list, and one case to test |
| The kind of the file | the size of the entry in the header (32 against 24); the version stays | no file is rewritten, and a file of the wrong kind is refused and built again |
| The name | `<table file>.rows`; an anonymous name with its first digit moved by three | nothing in the catalog, nothing to keep in step; different from the table (0) and the contexts (5) |
| When the file cannot be had | the table keeps the same list in memory, and tries again at the next start | the list finds the rows, so a table cannot go without; it is the same `Index`, so no second form is written |
| Opening | every record is still looked at once; the list is built in that pass or opened without being read | the rule that a record is checked where it lies (`docs/disk-rows.md`, section 3) is not given up; what is saved is the building |
| For a table in memory | the array as it is | a table in memory is the fast one; this changes nothing for it |

## 11. Not included

- **Opening without reading the table file.** A list that is trusted could make the pass over the records unnecessary, but the pass is
  the rule that a record is whole where it lies (`docs/disk-rows.md`, section 3), and a table of 2 GB opens in the time it takes to read the file
  as it does now.
- **A list that is searched and kept apart from the table in memory for a table in memory** (a table in memory could have the
  array too). The list is the form of a table on disk only.
- **A statement that reads the list in blocks it can skip** by context (the index of the contexts is for that).
- **Compaction of the table file while the database is open** (`docs/storage.md`, section 11): the list is as long as the live rows
  and the file as long as the records until the next close.
- **A setting for the list alone.**

## 12. Tests

- `tests/test_rowlist.c`: the list against a plain sorted array of `(row id, stamp, offset)`, as `tests/test_stampix.c` does for the
  index of the contexts: adds at the end and in the middle, writes in place, takes away one at a time and many at once, finds by row id and by position
  (with and without holes), the file saved, opened, changed again and read from several threads; a file left `open`, one with another stamp, one of version 4, one
  of the kind "index", one cut off: each is built again.
- Every test that runs a table runs it on disk too: `tests/test_diskrows.c` has a table that is changed in a hundred ways on disk and in memory and asks the same
  statements of both, after each change and after a restart. A run of **every test with every table on disk**
  (`SUNSET_TEST_STORAGE=disk`, which makes `CREATE TABLE` put the table on disk) is what shows that no `Row *` is kept beyond its block, and that no place that read
  `t->rows[i]` was left behind; it is part of `make test` (`make test-disk`), not a thing that is run by hand. The few checks that depend on where a table is
  (the version byte of a file, the number of files of a table, the bytes of memory) are guarded by `test_storage_disk()` or run with the setting removed
  (`test_storage_set`, `tests/test.h`).
- Rows that are loose: inserted and changed rows read before and after `table_settle`; a transaction that changes, deletes and
  rolls back, and one that commits; a statement that reads the same table twice (a self-join) and two tables of one database at once;
  reads from several threads while a change waits at the barrier.
- `RENAME FILE`, `SET FILE NAMES ANONYMOUS` and back, `SET STORAGE MEMORY` and `DISK` again, `ADD`/`DROP`/`MOVE COLUMN`, the compaction at close, `COPY`, `BACKUP`
  and `RESTORE` of a table on disk: the same answers, the file of the list where it should be and not in the backup; a name in the way and a file that
  has been deleted.
- `make crash-test` with the tables on disk (`SUNSET_CRASH_DISK=1`): the server is killed with SIGKILL in the middle of the writes and the list is
  built again from the table file at the next start, with the same rows as the table file has.

## 13. Measured

A table of a million rows (an integer key, an integer and a short text), release build, the program before this against the program after:

| | Before | After |
|---|---|---|
| Table in memory, ten scans | 0.73 s | 0.73 s |
| Table on disk, memory of the table (`SHOW MEMORY`) | 42 022 032 bytes | 157 952 bytes |
| Table on disk, memory of the database | 40.15 MB | 0.23 MB |
| Table on disk, start and `SELECT 1` | 0.06 s | 0.02 s |
| Table on disk, ten scans | 0.50 s | 0.50 s |
| Table on disk, `SET STORAGE DISK` | 0.68 s | 0.74 s |

The file of the list is 32 bytes for each row (30.6 MB here), next to the table file (57 MB), the file of the contexts (24 MB) and the file of
the key (38 MB). The cost of making a row from an entry is not seen in a scan: the scan of a table on disk takes what it took. A table in memory is
not slower.

With ten million rows (the same table, the program before this against the program after, one run of each):

| | Before | After |
|---|---|---|
| Table in memory, ten scans | 8.4 s | 8.1 s |
| Table in memory, open the database | 4.0 s | 3.6 s |
| Table on disk, memory of the table (`SHOW MEMORY`) | 641 MB | 1.7 MB |
| Table on disk, memory of the database | 642 MB | 2.5 MB |
| Table on disk, open the database | 0.61 s | 0.12 s |
| Table on disk, ten scans | 5.8 s | 6.0 s |
| Table on disk, `SET STORAGE DISK` | 7.9 s | 9.0 s |

The file of the list is 320 MB (32 bytes for each row), next to the table file (609 MB), the key (400 MB) and the contexts (240 MB). A table
on disk is scanned faster than the same table in memory, as before, and the list in a file costs the scan about 4 per cent. What the
process holds (`resident`, 968 MB before and 586 MB after) is mostly pages of the mapped files that the opening pass has touched; the system takes them
back when it needs the room, and `SHOW MEMORY` counts none of them as the memory of a table.
