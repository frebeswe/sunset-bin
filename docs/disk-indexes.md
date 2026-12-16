# Indexes on disk

This document describes how the indexes of a table can be kept in a file instead of in memory: which indexes are on disk, what the
file holds and how an entry is read where it lies, how a change is made in the file, how a stop in the middle of it is known,
how an index is built and put back in memory, and what an index on disk cannot do. It ends with the decisions, what was left out
and how it is tested. The indexes in memory are described in `docs/planner.md` (section 3), a table whose rows are on disk in
`docs/disk-rows.md`, the files of a database in `docs/storage.md`, and the memory and its limit in `docs/remote.md` (section 5.9).

## 1. Purpose and scope

A table on disk (`docs/disk-rows.md`) has its rows in its file, and what stays in memory is everything that finds a row: the list of
the rows (40 bytes for each), the index of the contexts (24 bytes for each) and **the indexes**, which are fully in memory, as
entries of 24 bytes and 16 for each column of the key, and the texts of the keys. A table of ten million rows with a primary key
and two indexes takes some 1.5 GB of memory for its indexes whether anyone searches them or not. That is the part of a table on disk
that this document moves to the disk.

The setting is the one of the table: **`ALTER TABLE t SET STORAGE DISK` puts the rows and the indexes of the table on disk, `SET
STORAGE MEMORY` puts both in memory**, and `ALTER DATABASE d SET STORAGE DISK | MEMORY` does it for every table and for the tables
that are made later. There is no setting for the indexes alone: a table is on disk or in memory.

```
ALTER TABLE captures SET STORAGE DISK;      -- rows and indexes
ALTER DATABASE archive SET STORAGE DISK;    -- every table of the database
```

An index behaves as any index does: the planner, the keys, the foreign keys, the contexts, the transactions, the backup and the copy
work as they do. What changes is where an entry is, and so what a search of an index that is not in the cache of the system costs
(section 8). The two rules of `docs/planner.md` (section 1) hold: an index only changes speed, never the answer, and the planner has
no statistics: the size of a stretch of an index is still known exactly by two searches.

**What stays in memory** for a database that is all on disk: the catalog and the contexts, the lists, the views and the queue
(what the catalog holds), and for each table the list of its rows, the index of its contexts and, for each index, a list of its
blocks (about 40 bytes for each 512 entries). The list of the rows and the index of the contexts are not moved by this document
(section 10).

## 2. The file

An index on disk is one file, `<index>.idx` as ever (`docs/storage.md`, section 3.4 for the names), of version 4. The older file
(version 3) is a stream of entries that is read into memory; this one is **used where it lies**, and so it is the form of the
memory, not an encoding of it:

```
header   one page of 64 KB, read and written with the stream (fseek, fwrite, fsync), not through the mapping
spans    the rest of the file, mapped read and write in spans (section 4.2); in them:
           slots   a block of entries, room for 512 of them (INDEX_CHUNK_MAX)
           texts   the texts of the keys, each followed by a NUL
           the list of the blocks, written when the index is closed
```

- **The header** says that this is an index (`SIDX`), the version, the number of columns of the key, the size of a `Value` and of an
  `IndexEntry` and the order of the bytes, the stamp of the table file that the index was made from (`IndexStamp`: its size, its rows
  and its dead records: the same stamp as for the file of version 3), the number of entries and of blocks, the flag `row_ordered` (`docs/planner.md`, section 3.5), where the list of the blocks is, the bytes of texts that the file had when it was built and the bytes that have been put since, and **whether the index was closed** (section 5). It takes 104 bytes of the page; a file is never smaller than the page, so the least an index takes is 64 KB.
- **An entry** is as it is in memory: a header of 24 bytes (row id, stamp, the number of values) and a `Value` of 16 bytes for each
  column of the key, in order of context, key and row id. An entry with one `INT` column is 40 bytes, as in memory. The one difference
  is a text: a `Value` of type text in the file holds, where a pointer is in memory, **the place of the text in the file** (its
  offset), and the text, with a NUL after it, is in the file too (section 3).
- **A slot** is the room of one block: 512 entries of the size of the index (about 20 KB for one column, 76 KB for eight). A block
  of the index is in a slot and has from 1 to 512 entries in it; the rest of the slot is not used, and it is not written. A block
  that is built is full; a block that has had entries added to it by chance is about two thirds full, so the file is some 1.4 times
  the entries.
- **The list of the blocks** is for each block in order its slot (an offset) and its number of entries, and then the slots that are free (8 bytes each). It is 16 bytes for each block, and it is all that is read when the file is opened (section 5). It is written where the last thing ends, so a file that is opened and changed has its slots and texts put over the old list.
- **The file is the host's.** It is not written to be taken to another machine: the order of the bytes and the size of the values are
  in the header, and a file that does not agree with the program is **not used and is built again**, as a file with another stamp
  is. An index is a cache of the table (`docs/storage.md`, section 5) and is not in a backup.

## 3. Reading an entry

An index on disk is the same `Index` as one in memory (`src/index.h`): the same list of blocks (`IndexChunk`), the same search
(`index_bound`), the same reading by position (`index_at`, with the positions of the blocks in `starts`). A block has, where an index
in memory has a pointer to an array that it owns, a pointer **into a slot of the mapping**. Nothing that reads an index has to know
more than it does now, except one thing:

- **The key of an entry.** `index_key(e)` gives a pointer to the values after the entry, and for an entry in the file the texts in
  them are offsets, not pointers. It becomes `index_key(ix, e, buf)`: for an index in memory it gives the values after the entry,
  as before; for an index on disk it fills `buf` (`INDEX_MAX_COLS` values) with the values of the entry, the text of each pointing
  into the mapping (the same borrowed text that `rowfile_get` gives), and gives `buf`. The places outside `src/index.c` that read a key (`engine.c`, `fk.c`, `table.c`) give a `buf` of their own; inside `src/index.c` the comparisons of an entry with a key do the same. `index_mkey(e)` is the old form, for an entry that is in memory (the entry of a probe, an entry that is about to be put in).
- **The pointer of an entry** (`index_at`) is good until the index changes, as it is now, and the text that its key points at is
  good as long as the mapping, which is until the index is closed.
- **A text is found by its offset** in the list of the spans, which is sorted: a search in a few tens of places at the most (a span is half the file when it is made, at least 256 KB and at most 8 MB). An offset that is in no span (a damaged file) gives an empty text. It writes nothing, so several threads read an index at once (`docs/parallel-readers.md`).

Nothing is copied to be read, and nothing but the pages that a search touches is in memory: a search for one key touches the last
entry of about log2 of the number of blocks blocks (the pages of the top of a search stay in the cache of the system) and the
binary search in one block (some 9 comparisons in 20 KB).

## 4. Changing an index

### 4.1 The blocks

The code that puts an entry in, takes one out, shifts entries to a neighbour, splits a block and joins two (`chunk_put`,
`take_out_entry`, section 3.1 of `docs/planner.md`) is the code of an index in memory: it moves entries inside a block, and between
blocks, with `memmove` and `memcpy`, and it only has to ask for a slot instead of `malloc`, and give a slot back instead of `free`.
A block on disk has its capacity from the start (a slot is 512 entries), so `chunk_reserve` has nothing to do; a block that is taken
out of the list puts its slot on the list of the free slots, which the next block that is made uses first. `index_add_many` and
`index_remove_many` are as they are: one pass for many entries.

### 4.2 The mapping

The file is mapped in **spans**, as the table file is (`docs/disk-rows.md`, section 4.2), but read and write (`plat_map_write` and
`plat_unmap`, next to `plat_map_read`: `mmap` with `MAP_SHARED` on POSIX, a file mapping with `FILE_MAP_WRITE` on Windows). A span
is never moved, so a block keeps its place and a pointer into a slot is good as long as the index is open.

- **Growing.** When a block needs a slot and none is free, or a text needs room, and the last span has none, the file is made longer by a span (half the file, between 256 KB and 8 MB, or what the text needs) and the new span is mapped. The space is reserved at once (`posix_fallocate`; on Windows `SetEndOfFile` allocates), so a page that was promised cannot fail when it is written, and **a full disk is known before the entry is put in**: each entry is put only after the room for a slot and its texts is had. If it cannot be had, **the index goes on in memory** (`index_to_memory`: its entries are read into blocks in memory, the file is let go of), the entry is put there, and a statement is not refused for it. The index is a cache, so the next start or the next `SET STORAGE DISK` makes it a file again, when there is room.
- **Who may change it.** Only a statement that changes data does, and no reader is in the index then (`docs/parallel-readers.md`,
  section 3.5: a change waits at the barrier until the readers have left, or is put aside until they have). The list of the spans
  changes only then, so a reader never sees it change.
- **Written back.** The system writes the pages back when it likes; the program writes nothing itself while the index is open,
  except the header once (section 5).

### 4.3 The texts

A text in a key is in the file after the slots, in the last span, one after the other, each with its NUL (as in a table file of
version 3, `docs/disk-rows.md`, section 3), and an entry holds its offset. There is no pool of texts as in memory (`src/strpool.c`):
the same few texts (a market, an interval) are kept once by this instead:

- **A text is the same as the one of the entry before it or after it in the same column** in most keys that repeat: the entries are
  in the order of the key, so equal texts are together. A new entry looks at the texts of its two neighbours and uses the offset of
  one that is equal; a built index does the same with the entry before it. A text that is new is put at the end.
- **A text that is not used any more** (its entry was taken out or its key was changed) stays where it is: the bytes are counted in the
  header as garbage. When the index is closed and the garbage is more than half of the texts, and more than 16 MB, the index is
  written again without it (section 6).

### 4.4 Row order, stamps, unique indexes

Nothing about these is different: the stamp is in the entry, a unique index is searched for a duplicate by the same two searches
before the row is added (`docs/contexts.md`, section 7), and `row_ordered` is kept in memory and in the header. A file that is
opened has the flag from its header, so opening does not read the entries to find it, as loading an index into memory does now.

## 5. Opening, closing, a stop in the middle

An index file is a cache: if it cannot be trusted it is built again from the rows. What makes it trusted is the header.

- **Opening** reads the header and the list of the blocks and maps the file: **the entries are not read**, so an index of a hundred
  million entries opens in the time that it takes to read the list of its blocks (about 200 000 of them, 16 bytes each), where an index in memory
  is read whole. The file is used when the header says that the index was closed, its stamp is the stamp of the table file, and
  what the list says is what the header says (the slots are inside the file, in the part before the list, each block has from 1 to 512 entries, and the entries add up to the number in the header). The order of the entries is not looked at: that would read a page of each block, which is what opening is to avoid; a file that was closed is trusted to be what it was. Any other file is built again.
- **The first change** after the file is opened writes `open` in the header, and **flushes it, before the entry is put in**
  (`fsync` of the header). So a file that a program was changing when it was stopped says `open`, and it is not trusted: whatever of
  its pages reached the disk is not looked at. A file that is not changed is not written to at all.
- **Closing** (a clean stop of the database: `docs/storage.md`, section 8; `table_save_indexes` for an index that has been changed) flushes the spans (`msync`, `FlushViewOfFile`), writes the list of the blocks and flushes the file (`fsync`), and then writes the header with `closed` and the stamp of the table file and flushes it. A stop between the flush of the spans and the header leaves `open`, and the index is built again at the next start. When the index is let go of after that the file is cut to where the list ends, so the room that was taken for changes that did not come is given back.
- **A stop of the process** (SIGKILL, a crash) leaves `open` if the index was changed, so the next start builds the index again,
  as for an index in memory that was not saved. A stop of the machine is the same, because of the flush before the first change.
- **The table file and the index file** agree by the stamp, as for the file of version 3. A table whose file was changed after the
  index was closed has another stamp, and its indexes are built again.

## 6. Building an index

An index on disk is built where an index in memory is: when a table is opened and its index file cannot be used, by `CREATE INDEX`,
by a key that is added (`ADD PRIMARY KEY`, `ADD FOREIGN KEY`), by a change of the columns that the index uses, and by `SET STORAGE`.

- **The build is made in memory and then written.** `table_rebuild_index` collects and sorts the entries as for an index in memory (`index_append`, `index_sort`: the rows are read through the mapping for a table on disk), and, when the table is on disk, `index_to_disk` writes them to a new file `<index>.idx.tmp` in full blocks, each block with its texts before its slot, then the list of the blocks and the header with `closed`; the file is then put in place of the old one (a rename, as `fs_write_atomic` does it) and opened as at the start, and the index in memory is let go of. An index that cannot be written (no room) stays in memory. **The memory that a
  build takes is as much as the index in memory takes**, for one index at a time, and only while it is built: the indexes of a
  database that was stopped without closing are built one after the other, so the largest of them is what the start needs.
- **A duplicate** in a unique index is found by the sorted entries before anything is written, as now (`index_has_duplicates`), so a
  `CREATE UNIQUE INDEX` that fails leaves no file.
- **An index that has much garbage** (section 4.3) is written again from its own entries when it is saved: when the texts that have been put since the file was built are more than 16 MB and more than the file had, the entries are read in order and written to a new file (`store_rewrite`), which needs no memory beyond a block. Blocks that are half empty are not looked at.
- **`DROP INDEX`, `RENAME FILE`, `SET FILE NAMES`, `RENAME INDEX`, `RENAME TABLE`** act on the file as they do on a file of version 3. A file that is mapped cannot be deleted or renamed on Windows, so an index is freed before its file is deleted, and let go of for a rename (`index_disk_suspend`) and taken up again from the new name (`index_disk_resume`).

## 7. Changing where an index is

- **To disk** (`SET STORAGE DISK`): each index of the table is written from its own entries (`index_to_disk`; the rows are not read), and the memory that it held is freed when its file is in place. It is done after the rows have been written to their new file (`docs/disk-rows.md`, section 6), so a stop between the two leaves a table whose rows are on disk and whose indexes are in memory, or files that are not trusted: they follow the table at the next start.
- **To memory** (`SET STORAGE MEMORY`): each index is read, in order, into the blocks of an index in memory (the form that
  `index_load` makes now, with the texts shared again), and the file is deleted. The memory limit is looked at first against what
  they will take: the slots and texts in use of each index, which is a little less than what they take in memory.
- **Without a change of the table**, an index file of version 3 under a table on disk, or of version 4 under a table in memory, is not
  used: the index is built in the form that the table has. The catalog has no new line: the indexes follow the line `storage disk` of
  their table. A program from before this stops at that line, as before.

## 8. What an index on disk costs, and what it cannot do

- **A search that touches pages that are not in the cache of the system waits for the disk**, as a row does (`docs/disk-rows.md`,
  section 8): the top of a search is the same pages every time and stays in the cache; the leaf is a page or a few. An index that is
  searched all the time is read at the speed of memory; a scan of a range reads the slots one after the other.
- **The statement classes are not changed.** A statement is sent to a read thread by the number of rows that it expects to look at
  (`docs/parallel-readers.md`, section 3.1), not by where they are.
- **An error of the disk is a crash**, as for the rows (`docs/disk-rows.md`, section 8), except a full disk when the file grows, after which the index goes on in memory (section 4.2). The file must not be cut or written to by another program while it is open.
- **A change is a write into a mapped file.** A statement that changes many rows touches the pages of the blocks that it changes, and
  the system writes them back later: the cost is the page cache and the disk, and no longer the memory limit. An index on disk is
  slower to change than one in memory by what the pages cost when they are not in the cache.
- **The memory limit counts nothing for an index on disk** except its list of blocks and the room that the texts of a change take for a moment: `index_entry_cost` is 0 for it, and a row's
  entries cost the limit nothing. `SHOW MEMORY` has a row of kind `disk` for each index on disk, as for each table: its name and the
  bytes of its file, not in the total.
- **A file of version 4 cannot be read by a program from before this**; it is built again and written as version 3 (the older program
  does not use the version-4 file, and an index is only a cache).
- **The build is in memory** (section 6): the start after a stop without closing needs as much memory as the largest index does, once.

## 9. Decisions

| Question | Decision | Why |
|---|---|---|
| Which indexes are on disk | all of the indexes of a table that is on disk; one setting, `SET STORAGE`, for rows and indexes | "everything on disk" is one choice; an index that is on disk under rows that are in memory gains little and a table has no second setting to remember |
| The form on disk | the blocks of the memory, in slots of a mapped file, changed in place | the whole of the search, the position, the shifting and the splitting of blocks stays as it is and is already tested; only where a block lives changes |
| A merge of an immutable file with a small index in memory (a base and a tail) | not used | reading by position (`index_at`) and the counts that the planner makes by two searches would need the position in a merge of two orders and the entries that are taken out of the base; every reader would pay for the tail |
| A cache of pages of our own (`pread`) | not used | it needs a cache with its own eviction, locking for the readers and a copy of every page that is read; the mapping gives the system's cache for nothing, as for the rows |
| A text in a key | its offset in the same file, with a NUL after it; equal to a neighbour's text when it can be | an entry of a fixed size is found by its position at once; the texts that repeat are together because the entries are in key order, so no pool or table of the texts is needed in memory |
| The size of an entry | the size that it has in memory, the same fixed size | the blocks, the positions and the code that moves entries do not change; the file is about as large as the index in memory |
| Reading a key | `index_key(ix, e, buf)`, which fills a buffer for an index on disk | a pointer in the file is not a pointer of the process; there are four callers outside `src/index.c` |
| How a stop is known | `open` in the header, flushed before the first change; the stamp of the table file at close | the file is a cache: what cannot be trusted is built again, and no change of an index is ever journaled |
| How the file grows | a span at a time, with the room reserved at once; when there is no room the index goes on in memory | a span never moves, so no pointer into a slot changes; a full disk is known before an entry is put in and refuses nothing, since the index is a cache |
| What is read at opening | the header and the list of the blocks | an index of a hundred million entries opens at once; `row_ordered` is in the header for that |
| How an index is built | in memory, sorted, then written in full blocks | one code for the order of the entries; the memory is the build's, for one index at a time |
| The file of another program or machine | not used; built again | the file is the host's, as a cache of the process |
| Where the setting is written | nowhere new: the index follows the `storage disk` line of its table | one line means one thing; a catalog and a file that disagree are made right by building again |

## 10. Not included

- **The list of the rows and the index of the contexts.** They stay in memory: 40 and 24 bytes for each row. The index of the contexts
  (`src/stampix.c`) has the same blocks as an index and can use the same file and the same code, with no key; the list of the rows is a
  different thing, the place where every `Row` is, and it is read by every statement. Moving them is what remains for a table to have
  only the catalog in memory.
- **A build that needs no more memory than a block** (sorted pieces written to files and merged). The build is in memory (section 6).
- **Changing an index while it is built** (`CREATE INDEX` that lets the table be written meanwhile).
- **Compaction of an index while the database is open**, as for every file (`docs/storage.md`, section 11): the garbage of the texts is cleared when the index is saved if it is much; the blocks that are not full are not.
- **A setting for the indexes alone**, or for one index.
- **Compression of the keys** (a prefix shared by the keys of a block).
- **Telling the system what will be read** (`madvise`), for a range that is read in order.

## 11. Tests

- `tests/test_diskindex.c`, on an index in the file itself, against an index in memory that gets the same changes: texts of every kind in
  the keys (the few that repeat, one of its own, long, not ASCII, empty, and one of 9 MB, which is more than a span), one at a time and
  in batches, a counter, and many taken out at once, with the entries, the bounds and `row_ordered` compared after them; the
  empty index; a file that is saved, opened, changed and opened again; `index_to_memory` and `index_to_disk`; `index_disk_suspend` with
  a rename and `index_disk_resume`; 400 000 entries, which make the file grow over spans; texts that were put and taken out, which make
  `index_save` write the file again (and smaller); and files that are not used: a wrong magic, version, number of columns, size of a
  value, order of the bytes, a file that is `open`, cut off, with a list that is too long or a count that is wrong, a file of the older
  version and an index of the stream form read as a file of an index on disk. It runs on Windows too.
- `tests/test_diskrows.c` (`test_indexes`): a table with a primary key, two indexes and a table that refers to it, with the same statements
  (a key, a range, `IN`, two orders, a count from an index, a join, a group, a cascade) in memory, on disk, after changes, after a restart
  and back in memory, with the same answers; the version of each index file in each form; `SHOW MEMORY` with the rows of kind
  `disk` for the indexes; `ALTER DATABASE ... SET STORAGE DISK`; and index files that were left `open`, which are built again.
- `make crash-test` has the run in which the tables that it checks are on disk (`SUNSET_CRASH_DISK=1`), which now puts their indexes on
  disk too, and the server is killed with SIGKILL in the middle of the writes.

## 12. Measured

A table of a million rows (an `INT` key, two short texts, two numbers and a text of about eight characters), with the primary key, an index on
`(market, tf, ts)` and one on a number, a release build:

| | in memory | on disk |
|---|---|---|
| the rows and the indexes in memory (`SHOW MEMORY`) | 324 MB | 87 MB (the list of the rows and the index of the contexts) |
| each index in memory | 38, 69 and 38 MB | 0.075 MB |
| the files of the three indexes | 38, 69 and 38 MB | 38, 69 and 38 MB |
| `SET STORAGE DISK` (rows and three indexes) | | 1.2 s |
| start, and 600 lookups, ranges and counts | 0.68 s | 0.17 s |
| 200 000 rows added, 2 000 one by one, 20 000 updated, 50 000 deleted | 10.3 s | 9.8 s |

The files are about as large as the indexes were in memory, the reads are as fast as they were once the pages are in the cache of the
system, and the changes cost no more than in memory.
