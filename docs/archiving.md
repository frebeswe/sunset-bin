# Archiving: old rows on disk, still part of the table

This document looks at moving rows that are no longer used every day out of memory and onto disk, while they stay part of the
table: what the archive is, how it is kept on disk, how it is read and what it may not do, how the keys and the foreign keys keep
holding over it, how rows get there by themselves, and what it costs. What is built so far is the segment file, the statements `ARCHIVE`, `UNARCHIVE` and `PURGE ARCHIVE`, reading with
`INCLUDING ARCHIVE` and `ONLY ARCHIVE` from a table, also in a join, the keys that hold over the archive, and the rule that runs by itself (as
jobs of the queue, per table and per database, with a limit on what one run moves), and the compressing of the blocks and the lists.
The files of a table are described in `docs/storage.md`, the queue that would run the archiving in `docs/queue.md`, the scans that
would read it in `docs/parallel-scans.md`, and the files that it would add to a backup in `docs/backup.md`.

## 1. Purpose and scope

A database is held in memory while it is open: every row of every table and every index (`docs/storage.md`, section 1). That is
the speed of Sunset, and it is the limit. On the server that holds the paper-trading data, `candles` has 3.24 million rows that
take 1 518 MB, and its primary key index 520 MB more, and `v3_raw_captures` has 130 000 rows of about 15 KB, 1 957 MB, of a
database that takes 4.3 GB. Most of those rows are old and are read rarely or never, and all of them are in memory.

An archive is a place on disk for the rows that are old:

- it takes **no memory** for the rows or their indexes, only a small directory of what each file holds;
- it is **still part of the table**: a key that is in the archive is taken, a foreign key can refer to a row in it, and a
  statement can read it when it says so;
- it is **filled by a rule** that is set up once, per table or for a whole database, and run by the server itself;
- it is **read-only**: archived rows are not changed, they are moved back or they are purged.

This is not a way to run a database that is larger than memory in general. A table whose every row is used all the time has
nothing to archive, and a table that is large and always read by key is another problem (section 11).

### 1.1 The archive and rows on disk

There are two ways to take rows out of memory, and they answer two different questions. `ALTER TABLE t SET STORAGE DISK`
(`docs/disk-rows.md`) says **where the rows of a table are kept**: in the file of the table, read where they lie. The archive says
**what becomes of the rows that are old**: they leave the live table, and what a statement sees and may do with them changes. A
table can have either, both or none, and neither needs the other.

| | Rows on disk (`SET STORAGE DISK`) | The archive (`SET ARCHIVE`, `ARCHIVE`) |
|---|---|---|
| The question | Where does the table keep its rows? | What happens to the rows that are old? |
| Which rows | All the rows of the table | The rows that a rule or an `ARCHIVE` picks |
| Does a plain `SELECT` see them | Yes, nothing changes | No: `INCLUDING ARCHIVE` or `ONLY ARCHIVE` has to be written |
| May they be changed | Yes: `UPDATE`, `DELETE`, transactions as always | No: they are moved back (`UNARCHIVE`) or purged (`PURGE ARCHIVE`) |
| What they take on disk | As much as in memory, not compressed | A third to a fifth of that: the segments are compressed |
| What they take in memory | For a table in memory the list of the rows (40 bytes each) and the index of the contexts (24 bytes each); for a table on disk nothing for each row | A directory of the segments, nothing for each row |
| What a read costs | A page that the system has in its cache is a read in memory; one that it has not is a read from the file | A block is found by its zone map and Bloom filter, read and decompressed |
| What the application changes | Nothing | `INCLUDING ARCHIVE` in the statements that have to reach old rows |

When to use which:

- **The table does not fit in memory, and all of it may be read.** Rows on disk. The application is as it was; the cost is that a
  read of a row that is not in the cache of the system is a read from the file.
- **A table has a part that is old and rarely read, and it can be read-only.** The archive. It is smaller on disk, and the live
  table is small, so the statements that do not need the old rows scan less, and a rule keeps it so.
- **Both: a large table that is also old at the back.** The live rows are in the file of the table and the old ones in
  segments. This is the table on disk with an archive that makes it smaller: `ARCHIVE` of a table on disk takes the rows out of
  its file when it is compacted (`docs/disk-rows.md`, section 7).

The two are not the same thing worked twice, but they were easy to take for it, since both free memory. What the archive is for on a
table that is on disk is not memory. It is the compression, the live table that stays small, the rows that cannot be changed by
mistake, and `PURGE`.

## 2. The principle

**The archive is a part of the table, and what makes a table valid holds over the live rows and the archived rows together.**
Only reading is a choice: a statement sees the live rows unless it says `INCLUDING ARCHIVE`.

That one sentence decides most of what follows. A primary key, a unique index and a foreign key mean the same whether a row has
been archived or not, so archiving never makes a statement succeed that would have failed, and never fails one that would have
worked. The price is that a statement that checks a key in a table that has an archive may have to look in the archive (section 6).

## 3. The archive on disk

### 3.1 Segments

An archive is a number of **segment** files, written once and never changed. A segment holds:

```
header:   "SNAR"  u32 version  u32 number of columns  u64 rows  u64 lowest rowid  u64 highest rowid
blocks:   about 64 KB each: rows in the packed form of src/rowpack.c, each with its rowid and its stamp (the context),
          sorted by the order of the archive (the primary key unless the rule says another order); a block is compressed (see below)
          when that makes it an eighth smaller or more
footer:   for each block: its place, the number of rows, and the lowest and highest value of every column (the zone map)
          for each index of the table (the primary key, the unique indexes, the columns of a foreign key, the others):
          a sorted list of (stamp, key, rowid, block, slot), in the form of an index file (docs/storage.md, section 5),
          a sparse list of its first key in every block of that list, and a Bloom filter of its keys
```

- **Compressing.** A block of rows, and each chunk of the list of an index, is compressed with a form of the LZ4 block that the
  program has of its own (`src/lz.c`: repeated pieces become a distance and a length; no library, a few dozen lines each way). It is
  compressed when that makes it an eighth smaller or more, and stored as it is otherwise; the footer has both lengths of every
  block and chunk (when they are the same it is stored as it is), and the check (CRC-32) is of the bytes as stored, so a damaged
  block is found out before it is decompressed. A damaged block that does decompress to a wrong length is refused as well. The
  Bloom filter and the footer are not compressed. The segment has a version (2); a segment of version 1 (no compressed blocks) is
  read as before.

- **Why sorted lists for every index.** A primary key that is checked at each `INSERT`, a foreign key that is looked up when a
  parent is deleted, and a unique index all need to find "is there a row with this key" without reading the segment (section 6).
  An index of a segment is the same sorted entries that an index file has, so the code that reads and searches an index file
  is the code that reads these.
- **What is in memory** for a segment: its name, its row count, the lowest and highest rowid, the zone map of its blocks and the
  first key of each block of each index list. A few kilobytes for a segment of millions of rows. The lists, the Bloom filters and
  the blocks are read when they are needed and are kept by the file cache of the operating system, not by Sunset.
- **A table keeps its order.** The rows keep their rowids and stamps, which are never reused, so an archived row has the same
  identity as before.
- **Names of the files.** Like every file of a database (`docs/storage.md`, section 3.4): named after the table, or 16 random
  characters when the database has anonymous file names. `db_file_kind` learns a segment by its first four bytes.

### 3.2 The directory of the archives

The directory is in the catalog (text or binary, written the same way: a new file and one rename), as lines of the table after its
foreign keys: `segment FILE [moving|restoring] [del FILE]` for each segment, and `rowidfloor N`, **the highest rowid** that the
archive has ever held (section 6.5). A program from before archives stops at a line that it does not know instead of reading a
table wrong (`docs/storage.md`, section 3.1). The rule of a table (section 7) will be a line of the catalog in the same way.

- **`moving` and `restoring`** are the states of a segment while rows are on their way (section 7.3); a segment that is complete has
  neither.
- **`del FILE`** names the file of deleted row ids of the segment (section 3.4), which is made when the first row leaves it.
- A segment whose rows have all left it (moved back or purged) is taken out of the catalog and its files are removed. A segment
  file that no catalog names (a stop between writing it and naming it) is removed when the database is opened, and so is a file of
  row ids that no catalog names, if its name is one that the archive gives (the file name of the table, ".a" and a number, or an
  anonymous name). A file with any other name is left alone.
- The rows and the bytes of a segment are not in the catalog: they are in the segment itself, which is opened with the database.

### 3.3 Segments get merged

A rule that runs every night makes one small segment a night. A table with a thousand segments has a thousand Bloom filters to
look in. So **a merge** writes a few small segments, or a segment with many purged rows, as one new segment, and the old ones are
deleted after the directory is replaced (the same order as `ADD COLUMN`, `docs/storage.md`, section 7). The segments are never
changed, so a merge is the only way that the bytes of the archive are written again.

```sql
MERGE ARCHIVE orders;
```

- **By hand** (the administrator): the smallest segments of the table are read, one after another, as long as together they are
  not more than 256 MiB (the rows are held in memory while the new segment is written, and `memory-limit` does not see them), and
  are written as one segment, sorted again, with the rows that were purged or moved back left out. The answer is `MERGE n`, the
  number of segments that are not there any more. A single segment is written again only when a quarter of its rows or more are
  gone. A segment that a move is in the middle of is left alone. `MERGE ARCHIVE` is refused in a transaction, and waits while a
  backup runs.
- **By itself:** at the end of a run of a rule (section 7.2), when the table has more segments than the setting `archive-segments`
  (24 unless changed; 0 for never; a flag, a line of `server.conf` and `SET SERVER` change it). It is part of the run, not a job of
  its own, so that it needs no more than the rule, and a merge that cannot be done is tried again at the next run.
- **The order of writing:** the new segment is written and synced under a new name; then one catalog is written that names the new
  segment and not the old ones, which is the moment that the merge is done (a read sees the rows in the one or the other, never in
  both: the engine runs the statement alone); then the old files and their files of deleted row ids are removed. A stop in
  between leaves the old segment files, that no catalog names, and they are removed when the database is opened, with a file of
  deleted row ids that no catalog names.

### 3.4 Deleted rows

A segment cannot be changed, so a row that is purged (section 5.3), or moved back, is written in a small file of deleted rowids
beside the segment (8 bytes for each, added to and synced), which is read when the segment is opened. A scan and a lookup skip those
rows. A merge leaves them out. The file is named in the catalog before the first id is written, so a stop never leaves one that
nothing names.

## 4. Reading

### 4.1 `INCLUDING ARCHIVE` and `ONLY ARCHIVE`

```sql
SELECT * FROM orders WHERE id = 42;                          -- the live rows only, as now
SELECT * FROM orders INCLUDING ARCHIVE WHERE id = 42;        -- the live rows and the archived rows
SELECT * FROM orders ONLY ARCHIVE WHERE created < '2024-02-01';
SELECT o.id, c.name FROM orders INCLUDING ARCHIVE o INNER JOIN customer c ON c.id = o.customer_id;
```

- **The modifier belongs to a table in `FROM`,** after its name and before its alias, so a join can read the archive of one table
  and not of the other, and a subquery or a `WITH` says what it wants. A table that has no archive accepts it and gives the same
  rows.
- **A plain `SELECT` never reads the archive.** That was decided: a statement written without the words costs what it always
  cost, and a `SELECT *` does not start to read tens of gigabytes the day a rule is set up.
- **A view** is the text of a `SELECT` and says what it says; a view that is to include the archive has the words in its text.
  A writable view does not change archived rows (section 5).
- **`ROW_ARCHIVED`** says which rows are which: a column that no table has to have (a column of that name is that column), `'yes'`
  for a row of the archive and `'no'` for a live one, in the items, in `WHERE`, `ORDER BY` and `GROUP BY`. In a join
  `o.row_archived` is the one of the table of `o`, and `row_archived` alone is `'yes'` when any of the joined rows is archived
  (it cannot be in an `ON` without the name of its table). Like `ROW_CONTEXT` it is NULL for a row that is of no table (a group, a
  value of a list). `SELECT *` does not include it.

```sql
SELECT *, row_archived FROM orders INCLUDING ARCHIVE WHERE customer_id = 7;
SELECT row_archived, COUNT(*) FROM orders INCLUDING ARCHIVE GROUP BY row_archived;
```

### 4.2 How the archive is read

The archive is a source of rows that the statement reads beside the live rows, with the same planner and the same operators:

- **Blocks that cannot match are not read.** The condition of the statement is tested against the zone map of each block (the
  lowest and highest of every column), so `created < '2024-02-01'` reads the blocks of that time, and a condition on a key reads
  one block of one segment through the sparse list and the Bloom filter. A DATE that is compared with the text of a date is cut
  as the period that the text says (`created >= '2024-02'` is every moment from the first of February), a little wider than the
  comparison where the period is not exact, which only keeps a block that may have no row. A condition on a column that does not
  follow the order of the archive can read every block.
- **A row that the condition leaves out is not kept.** A block is read, each row is tested with the condition of the statement
  (the part that is of that table, in a join), and only the rows that meet it are copied into the table in memory that the rest
  of the statement runs over. So a `SELECT` that finds a few rows in an archive of a hundred million holds a few.
- **A statement that groups is fed a chunk at a time.** A `SELECT` of one table that has an aggregate, `GROUP BY`, `HAVING`,
  `DISTINCT`, or only `COUNT(*)`, and `INCLUDING` or `ONLY ARCHIVE`, puts the live rows that meet the condition and then the archived
  rows that meet it in a table of 16 384 rows (`SCAN_CHUNK_ROWS`), groups that, merges its groups into the groups so far (the
  merge of the read threads, `docs/grouping.md`, section 3.1) and drops the table. What is held is a chunk and the groups, so
  `COUNT(*)`, `SUM` and `GROUP BY` over an archive that is bigger than the memory work. The answer, the order of the groups and
  the sums of REAL numbers are those of the same statement over all the rows in memory, as the chunks are the same. The groups
  are held as before (`max-rows` and `memory-limit` apply to them).
- **`COUNT(*)` with no condition is read from the footers.** When every aggregate is `COUNT(*)`, there is no `WHERE` and no `GROUP BY`,
  and the statement sees every row whatever its context (no context is set, or the table is in memory), a segment that has lost no
  row adds the number of rows in its footer to the count, and no block is read. A segment that has lost a row (`PURGE`, `UNARCHIVE`)
  is read, since the footer does not say which rows of a block are gone.
- **A `LIMIT` with no order stops the reading.** A `SELECT` of one table with a `LIMIT` (and an `OFFSET`), and no `ORDER BY`,
  `DISTINCT` or grouping, takes any rows, so the archive is read only until the live rows and the archived ones that meet the
  condition number the offset and the limit (first the live rows, then the segments in their order). `SELECT * ... ONLY ARCHIVE
  LIMIT 10` over a million rows takes 134 us. With no `LIMIT`, or one above `max-rows`, the archive is read until there is one row
  more than `max-rows` allows (after the offset): the answer is then refused as it is for the live rows ("use LIMIT to ask for
  fewer"), and the archive was not copied into memory to find that out. With an `ORDER BY` every row has to be seen.
- **An `ORDER BY` keeps the best rows.** A `SELECT` of one table with an `ORDER BY` (of columns, or of expressions of them: values,
  columns, calculations, functions, `CASE` and `CAST`, but no sub-query, aggregate or generator), no `DISTINCT` or grouping, and a
  `LIMIT` or an answer that `max-rows` bounds (with no `LIMIT`, or one above `max-rows`, the answer is refused when it has one row
  more than `max-rows` allows after the offset, so that is what is kept) holds only the best offset-plus-limit rows of what it has
  read, at most a million of them: when the table in memory has twice that and 4 096 more, it is cut down to the best of them, in the order in
  which they were read, so the sort of the statement (stable) leaves what it would have left had it had every row. Once there are
  that many, a row that is not before the worst of them is not copied. When the `ORDER BY` starts with a column that is `NOT NULL` and the
  statement has no `WHERE`, the zone maps also say which blocks can hold the best rows: the blocks are taken best first (by their
  lowest value for `DESC`, their highest for ascending) until their rows number the offset and the limit, and that block's bound is
  a value that a row after it cannot be among the first rows for. A block with only such rows is not read (a segment that has lost
  a row is left out of the count, as its blocks hold rows that are not there). `ORDER BY id DESC LIMIT 10` and `ORDER BY id LIMIT
  10` over a million rows take 0.5 ms and 0.6 ms (250 ms and 520 ms when the column is nullable or there is a `WHERE`: every block
  is read). A column whose values do not follow the order of the rows has blocks that all overlap, and then every block is read, unless
  the live rows are enough to leave them out: with `INCLUDING ARCHIVE` and a column that is `NOT NULL`, the worst of the offset-plus-limit
  best live rows that meet the condition is a value that no archive row after it can be among the first for, so a block that holds only
  such rows is not read, with or without a `WHERE`. `SELECT seq FROM t INCLUDING ARCHIVE ORDER BY seq DESC LIMIT 1` over a table whose
  archive is in the order of its primary key (a hash, so that every block has old and new `seq`) read the whole archive, 220 ms for 130 MB,
  and reads none of it when the live rows are the newest.
  The zone maps are of columns, so an `ORDER BY` of an expression keeps the best rows but reads every block. The live rows of such a
  statement (`INCLUDING ARCHIVE`) are not all copied first: with a `LIMIT` and an `ORDER BY` of one plain column the live part is
  read through the order of an index when there is one (`ORDER BY seq DESC LIMIT 1` reads one entry), and otherwise the best offset-plus-limit rows of it are kept as they are found, and a
  `LIMIT` with no `ORDER BY` stops at the rows it needs. Only the rows that can be in the answer are copied, which for a table of 150 000
  rows of 15 KB was 2.3 GB for each such statement.
- **A scan that is not grouped keeps its rows:** a statement that selects the rows themselves and that the two bullets above do not cover (a `DISTINCT`, an
  `ORDER BY` with a sub-query in it, or a `LIMIT` and offset of more than a million) holds the rows that meet its condition, and a statement that keeps many of them is refused by `memory-limit`.
- **What has to be held is limited as now:** `max-rows`, `max-answer`, `statement-timeout` and `memory-limit` apply to what a
  statement collects: the rows that are kept count for `memory-limit` (checked as they are copied, so a statement that would go
  over stops early), and a statement that runs too long is stopped.
- **In a join** a table that has the modifier is read as a view is (docs/joins.md): into a table in memory, of its live rows (unless
  `ONLY`) and the archived rows of the blocks that the part of the `WHERE` that is of that table does not exclude; the other
  tables of the join are read as they are. The table in memory has no index, so the `ON` of that table is joined by a hash. A
  part of the `WHERE` of a table that is on the outer side of a join is not of the table (it is tested after the join), and then
  every block of its archive is read. A subquery or a `WITH` that has the modifier is read in the same way as a `SELECT` of its own.
- **The first table of a join is read a chunk at a time.** When the modifier is on the first table of the join and no join of the
  statement is a `RIGHT` or a `FULL JOIN` (each needs every row of the first table to say which rows of its own table were found),
  the live rows that the part of the `WHERE` of that table finds and then the archived rows that meet it are put in a table in
  memory of 16 384 rows (131 072 when the read threads may divide the join) at a time. Each chunk is joined to the other tables,
  which are made ready once (their index, or the hash of their rows) and only read, and the table is dropped. The joined rows of a
  chunk are put in their groups when the statement groups, so that what is held is a chunk, its joined rows and the groups
  (`SELECT c.name, SUM(o.amount) FROM orders INCLUDING ARCHIVE o INNER JOIN customers c ON ... GROUP BY c.name` over an archive
  that is bigger than the memory). With a `LIMIT` and no `ORDER BY`, `DISTINCT` or `WHERE` on the joined rows the reading ends when
  the joined rows number the offset and the limit. Any other statement keeps all its joined rows, as every join does, but the
  archive itself is not held beside them. The answer, and the order of the rows, are those of the same statement over the table in memory;
  the sums of REAL numbers can differ in the last digits, as the chunks of the joined rows are not the same. A table with the
  modifier that is not the first (it is joined by a hash of its rows in memory), or a join with a `RIGHT` or a `FULL JOIN`, is
  read into memory as before. `EXPLAIN` says "a chunk at a time" for the first table.
- **The answer is the same** whatever is archived: a row that is archived and read by `INCLUDING ARCHIVE` is the row that it was,
  with the context that it had, seen by the same contexts (section 6.4).
- **`EXPLAIN` says** how many segments and blocks were not read because of the zone maps and the Bloom filters.

### 4.3 Read threads

A long read that groups (section 4.2, "A statement that groups is fed a chunk at a time") is divided among the read threads
(`docs/parallel-readers.md`) when the server has them (`read-threads`). The archive of the table is cut into units of blocks, each
of about 16 384 rows (`SCAN_CHUNK_ROWS`; a unit never spans two segments, and the blocks that the zone maps leave out are not in
one). A thread that takes a unit reads its blocks, leaves out the rows that the condition and the contexts do not allow, and puts
the rest in groups of its own; the groups of the units are merged into the groups of the live rows in the order of the units, 32
units at a time, so that what is held is the groups of one wave and not of the whole archive. The blocks are read with a read at a
position of the file (`plat_pread`), which any number of threads can do on one file, and the reads do not take a lock.

The answer is the one of one thread, with these exceptions that are not divided and are read as before: a statement with a `SUM` or an
`AVG` of REAL numbers (the sum of REALs is made chunk by chunk, and the chunks of the rows that meet the condition are not the units),
one with a condition, a `GROUP BY` expression or an aggregate that a thread cannot work out as another would (`RANDOM()`, a
sub-query that has not been answered), a statement that is not a long read, and an archive of fewer than two units. What
decides that a statement is a long read is the number of rows that it looks at: the live rows, and for a scan (no index to find the rows
by) the rows of the archive too, so a `GROUP BY` over an archive of a hundred million rows is read on a reader thread and not
on the thread of the engine, which the other clients wait for. A lookup by key in the archive is short.

The first table of a join that is read a chunk at a time (section 4.2) is read by the read threads too, in the units above: a wave
of as many units as a chunk of 131 072 rows takes is read at the same time, the rows that meet the condition are put in the chunk in the
order of the units, and the chunk is joined to the other tables by the read threads, as a join in memory is (`docs/joins.md`). The reading
and the joining are one after the other, each on all the threads. A chunk is joined when it has its rows or more (a wave is not cut), so the
chunks are not those of one thread: the answer is the same, and the sums of REAL numbers can differ in the last digits, as they can
between a join over the archive and the same join over the rows in memory. With a `LIMIT` that ends the reading, a row after the last one that is
needed, in the wave that gives it, is read, and an error in it is an error of the statement, which one thread would not have read.

**A scan that gives its rows** (a `SELECT` of one table with `INCLUDING` or `ONLY ARCHIVE` that does not group, and a table of a join or a
sub-query that is read into memory) is divided in the same units. A thread that takes a unit reads its blocks and puts the rows that meet
the condition and the contexts in a table of its own; the tables of a wave of 32 units are put in the table of the statement in the order of the units,
after the live rows, which is the order of the rows that one thread reads. The answer, and the order of its rows, are those of one thread:

- a `LIMIT` with no order stops at the rows it needs: the table is cut at them after each wave, and a unit after the one that gave the
  last row is not looked at, so an error in it is not an error of the statement, as with one thread (at most one wave is read for nothing);
- an `ORDER BY` that keeps the best rows (section 4.2) lets each unit keep its best, and the table of the statement is cut down to the best
  after each wave. A row that a unit leaves out has at least `offset + limit` rows before it in its own unit, so it is not among the best
  of all, and the worst of the best of a wave is where the units of the next wave begin to leave rows out;
- the rows that a thread keeps count for `memory-limit` in that thread, and the sum is looked at after each wave, so a statement that
  would go over stops early, with the rows of a wave held at most;
- an error is the first in the order of the units. A condition or an `ORDER BY` that a thread cannot work out as another would
  (`RANDOM()`, a sub-query that has not been answered), a statement that is not a long read, and an archive of fewer than two units are read by
  one thread as before.

`make bench-archive` measures it (2 000 000 rows, half of them archived; `GROUP BY pair` with `COUNT`, `SUM` of an INT and `MAX`, on a
machine with 16 cores): 669 ms on one thread, 185 ms with 2 read threads, 134 ms with 4 and 94 ms with 8. A scan that gives its rows (a condition
on the pair and on `id % 997`, which no zone map helps, 1 000 000 rows in the archive): 261 ms on one thread, 96 ms with 2, 66 ms with 4 and 45 ms
with 8; `ORDER BY close DESC LIMIT 20`: 244 ms, 100 ms, 73 ms and 52 ms. A join whose first table is the archive (5 pairs joined by a hash,
1 000 000 rows in the archive): with a grouping 297 ms on one thread, and 155, 122 and 99 ms with 2, 4 and 8 read threads (it was 284 ms with 2 and 280 ms
with 8 when the archive was read by one thread); giving its rows 235 ms, and 96, 67 and 49 ms (it was 241 and 237 ms).

### 4.4 What a read costs

Reading a row of the archive by its key is one read of a block (about 64 KB) from the file, usually from the cache of the
operating system, and the decompressing of that block. It is much slower than a lookup in memory (a few microseconds) and is not
measured; a scan of the archive reads at the speed of the file system. This is why a statement has to ask for it.

## 5. Writing

### 5.1 Archived rows are read-only

`UPDATE` and `DELETE` do not see archived rows at all: they change the live rows that match, as they always did, and a statement
that would match only archived rows changes none (`DELETE 0`). To change one, `UNARCHIVE` it, or `PURGE` it. A writable view
(`docs/writable-views.md`) is the same. What does reach the archive is the key checks: a new row, or a changed key, that would be
the key of an archived row is refused (section 6.1).

Why: a segment that is never changed is what makes the archive simple. It is copied by a backup as it is, it can be encrypted
once, it can be compressed, a crash cannot leave it half written, and a read thread can read it without a lock.

### 5.2 `UNARCHIVE`

```sql
UNARCHIVE orders WHERE id = 7;
```

moves the rows that match, from the archive into memory, with their rowids and stamps. It is a statement that changes data: it is
checked as an `INSERT` of those rows (the memory limit above all), and the rows are written to the table file before they are
written off in the archive (section 7.3). A row that is moved back **stays live**: the rule does not take it again (section 7.2), and only an `ARCHIVE` statement written by a person does.

### 5.3 `PURGE`

```sql
PURGE ARCHIVE orders WHERE created < NOW - 3650;
```

removes archived rows for good: the way that old data goes at the end of its life (a time that the law or the company has set).
It is the only way that a row leaves the archive other than `UNARCHIVE`, and it follows section 6 for the keys that point at the
rows. It may be run by whoever may delete from the table, as `ARCHIVE` is (section 7.1), and not only by an administrator: it is a
delete, and the rights of a delete are the rights of this. A purged row is written in the file of deleted rowids of its segment (section 3.4).

### 5.4 `INSERT`

A new row is a live row. Before it is written, the keys of the table are checked in the live rows and in the archive (section 6.1).

## 6. What keeps holding over the archive

### 6.1 The primary key and unique indexes

`INSERT` and `UPDATE` check that a key is free in the live rows, and in the archive when the table has one: the Bloom filter of
each segment says at once that a key is certainly not there, which is the answer for nearly every new row, and only when it says
that the key may be there is one block of the key list read. Before the filter is asked, the lowest and the highest value of each
column of the key in the whole segment (worked out from the zone maps when the segment is opened) say whether the key can be there
at all: a key that is above the highest id of a segment does not read the segment. A key is hashed once for all the segments. The
cost of a table with an archive is that check at each insert; a table that has no archive pays nothing. Keys that grow with time
(ids, dates) are ruled out by the first test and cost almost nothing; keys that spread over the whole range (a GUID) pass it and pay the
filter of each segment.

### 6.2 A foreign key from a live row to an archived row

An archived parent is a parent. A new child row, or an `UPDATE` that sets the key, finds its parent in the live rows or through the
index of the archive. A live row may refer to an archived row.

### 6.3 A foreign key to a row that has archived children

Deleting a parent, or changing its key, has to know whether the archive of the child table has rows that refer to it. The child
table's archive has an index on the columns of every foreign key of the table, which the segments keep (section 3.1), so this is
the same lookup as for live children, in the live rows and then in the archive:

- **A parent that has archived children cannot be deleted or given another key,** whether the key says `CASCADE` or `RESTRICT`: a
  foreign key does not cascade into an archive, because archived rows are read-only and may themselves be the parents of other
  rows. The error names the archive of the child, and the way out is `PURGE ARCHIVE` of those rows (or `UNARCHIVE`, and then the
  cascade is the one of live rows). A parent that is moved to another context is refused in the same way.
- **An archived row that live rows refer to cannot be purged,** and neither can one that other archived rows refer to: `PURGE
  ARCHIVE` is a delete and is refused where a delete would be, with no cascade (a table that refers to itself needs its rows
  purged child before parent, in separate statements).
- **Archiving a parent or a child is no problem:** the live rows still find an archived parent (section 6.2), and nothing is
  checked when a row moves to the archive, since it is still in the table.

So a table that is the target of a foreign key, and a table that has foreign keys, can be archived like any other: there is no
table that cannot.

### 6.4 Contexts

Every archived row keeps its stamp, and the lists of keys of a segment are sorted by context first, as an index is
(`docs/storage.md`, section 5), so a reader sees only the rows of its contexts, and a key is checked inside the context that the
statement is in, as for live rows. A shared table (`docs/contexts.md`) archives with its shared rows. A lookup list that a column
uses is a table of its own and is archived with its own rule.

### 6.5 Counters and row ids

A row id is never reused, and `next_rowid` is found when a table is opened as the highest id in the table file (`docs/storage.md`,
section 4). If the highest rows were archived, the highest id in the file is lower than one that was used. So the directory
of the archives holds the highest rowid that the archive has held and the open takes the higher of the two. The same is true of the
numbers of a column made by `DEFAULT IDENTITY` or `SEQUENCE`: the first number after a start is the highest the column
has (`src/table.h`, `Counter`), and the highest value of such a column in the archive is known from the zone maps and is kept in
the directory.

## 7. How rows get there

### 7.1 `ARCHIVE`

```sql
ARCHIVE orders WHERE created < '2025-01-01';
```

moves the rows that match, once, from the context of the statement and below it, as a `DELETE` would find them; a token that may
change rows may do it, and a token that is read-only may not. It writes the segment, and removes the rows from memory and from the
table file (section 7.3). The segment has the sorted key lists of every index that the table has at that moment; an index made
later has no list in the old segments, and a search on it reads their blocks (the zone maps leave out what they can).

A table that has an archive cannot have a column added, dropped or moved, a foreign key added or a unique index made, as that
would make the old segments wrong: `UNARCHIVE` the rows first (a segment with no row left is gone). A plain index can be made.

### 7.2 A rule, per table and per database

```sql
ALTER TABLE orders SET ARCHIVE WHERE created < NOW - 365 EVERY DAY AT 03:00;
ALTER TABLE orders SET ARCHIVE OFF;
ALTER DATABASE shop SET ARCHIVE AFTER 365 DAYS;               -- by the column created
ALTER DATABASE shop SET ARCHIVE AFTER 365 DAYS BY booked;    -- by another column
ALTER DATABASE shop SET ARCHIVE OFF;
```

A rule is a job of the queue (`docs/queue.md`), so it needs a queue in the database (`INIT QUEUE`) and a server with `queue = on`,
and it is run with the rights and in the context of the administrator who set it. `ARCHIVE orders WHERE ... BY QUEUE schedule NAMED
name` is the same thing written by hand (and `PURGE ARCHIVE ... BY QUEUE` is the end of life of the rows). The statements above are
for the administrator, and each keeps the job in step with the rule:

- **Per table:** the condition is worked out again at each run (`NOW` is the time of the run), and the schedule is written as
  the queue writes it (`docs/queue.md`, section 2.2); without one it is `DAILY AT 03:00`. The job is called `archive_<table>`,
  is shown by `SHOW QUEUE`, and is replaced when the rule is set again and cancelled by `SET ARCHIVE OFF`. The condition is
  checked against the table when the rule is set.
- **Per database:** a rule for every table that has the column (a date) and no rule of its own. A table without the column is
  not archived by it; it is archived by giving the table a rule of its own. It is one job, `archive_database`,
  of the statement `ARCHIVE DATABASE AFTER n DAYS [BY column]` (the column is `created` unless one is named), which looks at the tables when it runs: a table that is made later and
  has the column is in it, and a table that has a rule of its own (a job `archive_<table>`) is left to it. It is a default and not
  a copy. The rule is set for the database in use.
- **`SET ARCHIVE OFF` for a table** also leaves the table out of the rule of the database: the table has a line `noarchive` in
  the catalog until it has a rule of its own again.
- **A table that is small is left alone.** A rule, one of a table or that of the database, moves nothing from a table whose rows
  and indexes are smaller than the minimum size of the database: 50 MB unless it is set, and
  `ALTER DATABASE shop SET ARCHIVE MIN SIZE 200 MB` sets it (0 for no minimum; the administrator; `SHOW INFO` tells it). A small
  table costs little, and a segment of it costs a file, a directory and a Bloom filter to look in, so the archive is not
  worth it until the table is large. The size is that of the rows and indexes **wherever they are kept**: a table on disk
  (section 1.1) is as big as it would be in memory, so a table of 2 GB that is read from its file is not left alone for having
  nearly nothing in memory. The size is looked at each time a rule runs, so a table that grows past it is taken from then
  on. `ARCHIVE DATABASE AFTER n DAYS`, written by hand or run by the queue, keeps to the minimum too; an `ARCHIVE table WHERE ...`
  that a person writes ignores it, as it does `archive-batch`. The minimum is a line `archivemin N` of the catalog, written only
  when it has been set.
- **A row that was moved back** by `UNARCHIVE` stays live: the rule leaves it, however old it is. The table has a file of the row
  ids that were moved back (named by a `keep` line of the catalog, 8 bytes for each, added to and synced), and a statement that is
  run by the queue skips those rows. The note is written before the rows are moved back (section 7.3), so a stop leaves at worst a
  note for a row that is still archived, which does no harm. A row that is archived by an `ARCHIVE` statement that a person writes
  is taken whether it has a note or not. When the database is opened the notes of rows that are not live any more (deleted, or
  archived again) are forgotten. A note per row is what a table that has a million rows moved back pays; ranges of row ids would
  be the answer if that is ever seen.
- **One run is limited** by the setting `archive-batch` (a number of rows, 1 000 000 unless changed, 0 for no limit; a flag, a line of
  `server.conf`, and `SET SERVER` change it): a rule that has not run for a year moves the first rows that have become old, and the
  next run takes the rest. A run is a statement of the engine thread that the other clients wait for, and this is what keeps it short.
  The limit is for each table (`ARCHIVE DATABASE` takes up to that many from each) and is for a run of the queue only: an `ARCHIVE`
  that a person writes moves all that its `WHERE` finds.
- **The run is a statement of the engine thread** like a `BACKUP`, and a transaction of a session that has a lock on one of the
  rows makes the run wait and try again, as for any job.

### 7.3 Order of writing, and a crash

1. The rows to move are found, and the segment is written to a new file and synced.
2. The catalog is written with the segment in it and the state `moving`, in one atomic replace. **This is the moment that makes the
   rows archived.**
3. The rows are deleted from the live table and the table file is synced.
4. The catalog is written again with the state of the segment complete.

A stop before step 2 leaves rows that are all live and a segment file that no catalog names, which the next open removes. A stop
after step 2 and before the end of step 3 leaves rows that are in both: the open finds a segment that says `moving`, takes the live
rows that it holds out of the table, and writes the catalog again, so the end of a move is always reached by going forward.
`UNARCHIVE` is the same turned around: the segment is marked `restoring` first, the rows are written to the table file and synced,
then their ids are written in the file of deleted row ids of the segment, and last the state is complete again. A stop before the
ids are written leaves the rows in both places and the open, finding `restoring`, writes the ids: the live row wins.

`ARCHIVE`, `UNARCHIVE` and `PURGE ARCHIVE` are refused inside a transaction, and `UNARCHIVE` and `PURGE ARCHIVE` wait while the
database is being backed up (a segment that has no row left is removed). A `PURGE ARCHIVE` is one write of ids for each segment
that it takes rows from, which is the moment that each row is gone.

## 8. Around it

- **Backup.** A segment is a file that is never changed, so a backup copies it as it is, and a restore puts it back. The
  directory of the archives is copied with the catalog. A backup of a table with an archive is the table and the archive; a
  database that has a large archive is backed up faster than its size says, as a segment that was copied before and has the same
  size and the same name need not be copied again (not done by `BACKUP` now, and not part of this).
- **Encryption** (`docs/encryption.md`). A segment is written once, so each block is sealed with its own nonce at the time it is
  written, and no nonce can be used twice. The compressing happens before sealing.
- **Memory.** `SHOW MEMORY` counts the directory of an archive (the zone maps, the first key of each chunk of a key list, and the
  row ids taken out) as a part of its table, and nothing else of it; `memory-limit` counts the same. `SHOW STORAGE` counts the
  bytes of the segments in its own columns (`archive_mb`, `archive_blk`), apart from the tables. `memory-limit` does not see an
  archived row, and `INCLUDING ARCHIVE` counts what a statement collects.
- **`SHOW ARCHIVE [table]`** gives each segment: rows, rows purged, blocks, bytes on disk, the lowest and highest rowid, its
  state and `raw_bytes`, what its blocks of rows would take if none were compressed. `SHOW TABLE t -i` says how many rows the archive of a table holds, in how many segments and how many bytes, where the table keeps its rows (`storage`: `memory` or `disk`, section 1.1) and what the archive does with it (`archive_rule`: its own rule, that of the database, `off` or `none`, and "left alone: smaller than the minimum size" for a rule that skips the table), and the rule
  is the job `archive_<table>` (or `archive_database`) of `SHOW QUEUES`.
- **Transactions.** A transaction reads the live rows as it does now, and the archive as committed (it is never changed by
  another session while it is read, apart from a merge, which does not change what a reader sees). `ARCHIVE`, `UNARCHIVE`
  and `PURGE` are refused inside a transaction.
- **Locks.** An archived row cannot be locked or edited, so a session that has a lock on a row blocks that row from being
  archived, which is why a run leaves it (section 7.2).

## 9. What it costs

Nothing here is measured on the real data. What has been measured, on a table that is made for it (`make bench-archive`,
`bench/bench_archive.c`: a key, a pair, a time, five prices and a text; two million rows, the older million archived in eight runs;
one thread, no server, one machine with 16 cores and a file cache that holds it all):

| What | Time |
| --- | --- |
| `ARCHIVE` of a million rows (in eight runs) | 1.9 s, about 520 000 rows a second |
| a key in the archive (`INCLUDING ARCHIVE WHERE id = x`) | 135 us (4 us for a live row) |
| a key that is in no segment (`ONLY ARCHIVE`, the Bloom filters) | 14 us |
| `INSERT` of a row, keys checked over eight segments | 11 us |
| `COUNT(*) ONLY ARCHIVE` of a million rows | 21 us (540 ms before the count was read from the footers) |
| `SUM`, and `GROUP BY` of a pair, over the million | 860 ms and 960 ms |
| a condition on a column that the zone maps cut (a week of dates) | 1.5 ms |
| a condition that no zone map helps (a text), where one in five matches | 330 ms |
| `MERGE ARCHIVE` of eight segments, a million rows | 1.5 s |
| the archive on disk, a million rows | 66.6 MiB, 70 bytes a row, 2.1 times smaller than the rows |
| memory, two million rows | 477 MiB; 279 MiB with the older million archived |

What the numbers say: a lookup in the archive is thirty times that of a live row and still well under a millisecond; the cost of a
scan is the copying of the rows that pass the condition into the batch (a condition that finds nothing takes 49 ms over the million,
one that finds a fifth takes 330 ms), not the reading and the decompressing of the blocks. A `COUNT(*)` with no condition is read from
the footers (21 us); with a condition every row that is tested is read. A scan is divided among the read threads (section 4.3), whether it groups or gives its rows.

- **How well rows compress with the form that is built.** The blocks of a table of 6 000 rows of five columns that repeat (a pair,
  a date, a price, a text of 50 values) are 6 times smaller (65 KB to 10 KB); the whole file, with its lists for the primary key and
  its Bloom filter, is 2.7 times smaller than the rows. The lists are most of what is left: an entry of a list is about 36 bytes,
  and keys that go up one by one compress less than rows do. Real rows have to be measured.
- **How well rows compress with other forms.** A table of 130 MB (a million rows of seven columns, texts that repeat) made 15.8 MB with `gzip -1` and
  7.5 MB with `zstd -3`, 8 to 17 times smaller. That is the best case, since the rows repeat; real rows, and above all text such
  as `v3_raw_captures`, will give less, and it has to be measured on them before a size is promised. The program has no library for
  it, which is why the form built is the simple and fast one; a form that packs tighter (an entropy coder after the matches) is a
  change of the block form only, and has not been tried.
- **What memory it takes back.** Every row that is archived frees the packed row and its index entries. For the large table above
  that is 468 bytes a row in memory against about 110 on disk (before compressing).

**Many segments, and a cold file cache.** The same bench makes a table of 800 000 rows and archives it in slices of 2 000 rows, one
segment each and no merge, and times the same statements at 1, 8, 24, 48, 96 and 192 segments; it then drops the file cache of the
system for the files of the database (`posix_fadvise`) and times a lookup and a scan cold, and again warm:

| Segments | key in the archive | key in none | `INSERT` | `COUNT(*) WHERE` a week of dates |
| --- | --- | --- | --- | --- |
| 1 | 104 us | 1.9 us | 14 us | 1.0 ms |
| 8 | 100 us | 2.2 us | 13 us | 1.0 ms |
| 24 | 105 us | 3.0 us | 13 us | 1.6 ms |
| 48 | 110 us | 3.2 us | 14 us | 1.4 ms |
| 96 | 110 us | 4.6 us | 11 us | 1.6 ms |
| 192 | 125 us | 7.2 us | 11 us | 1.5 ms |

- **A lookup and a scan do not depend on the number of segments.** A key that is in the archive is found by its list, and the Bloom
  filters of the others cost under a microsecond each, so it stays at 100 us. A scan that no zone map helps costs 0.27 us for each
  archived row whether the rows are in 192 segments or in one: 102 ms for 384 000 rows before the merge and 106 ms after it. A merge
  does not make a scan faster.
- **An `INSERT` does not depend on it when the keys grow.** The new id is above the highest id of every segment, so the check of
  the keys stops at the first test and the time stays at 11 to 14 us from 1 to 192 segments. It did depend on it before that test was
  made: about 0.9 us for each segment, 26 us at 24 segments and 174 us at 192. Callgrind had put 94 % of an `INSERT` at 192 segments
  in `table_archive_has_key` and 80 % in the Bloom filter of the segments, which it read for every segment: a block of 64 bytes
  through the buffer of the file, its CRC, seven mixes of the key, and the key encoded and hashed again for each, though it is the
  same for all. A key that lies inside the range of every segment (a GUID) still reads the filter of each, 0.4 to 0.9 us a segment less
  the encoding and hashing that are now done once; that is where a merge pays for itself.
- **A merge writes the bytes again:** 192 segments of 384 000 rows took 0.44 s, about 1.2 us a row; a nightly rule merges only the
  smallest segments, up to 256 MiB for a pass.
- **A run of `ARCHIVE` has a cost of its own that follows the live table** and not the rows it moves: a run of 2 000 rows over a table of
  800 000 took 18 to 28 ms (the table in memory is made up again), a run of 125 000 rows took 175 ms. A rule that moves a few thousand
  rows a night over a big table costs a few tens of milliseconds, and one run of the default 1 000 000 rows takes 1.4 to 1.8 s, in which
  the engine runs nothing else.
- **A cold lookup is 16 times a warm one:** 1.9 ms against 0.12 ms for a key in the archive (one block of about 64 KB is read for it),
  and a scan of the 66.6 MiB archive of two million rows 0.83 s cold against 0.42 s warm. This was made on a virtual disk (WSL), where
  the host may keep a copy that the system cannot drop, so the real cold figures of a physical disk can be higher.

What is not measured: a scan of a hundred million archived rows, a disk that is slower than this one, and any of it on the real tables.

## 10. Decisions

| Question | Decision | Why |
|---|---|---|
| Does a plain `SELECT` read the archive? | No: `INCLUDING ARCHIVE` has to be written | A statement costs what it always cost, and nothing changes the day that a rule is set up. |
| May archived rows be changed? | No: they are read-only; they are moved back (`UNARCHIVE`) or purged (`PURGE`) | Segments that are never changed are the simplicity of everything else (section 5.1). |
| Can a table that a foreign key points at, or that has foreign keys, be archived? | Yes: every table can | A table that cannot be archived is a table that cannot be made smaller; the keys are checked over the live rows and the archive together (section 6). |
| Is it made for some tables (the large ones of one server)? | No: for any table, with a rule that is set up for it | The same mechanism has to fit a table of a hundred rows and one of a hundred million. |
| Is the archive the same as rows on disk? | No: rows on disk is where a table keeps its rows, the archive is what becomes of old ones; a table can have both (section 1.1) | One is about memory and the other about the life of a row: what a statement sees, what may be changed, how small it is on disk. |
| What is the minimum size of a table measured in? | The rows and indexes, in memory and in their files | A table on disk is not small because it is not in memory; the minimum is about the cost of a segment, which is the same for it. |
| What does `UNARCHIVE` do to the rule? | A row that is moved back stays live; the rule does not take it again | A person who fetched a row wants it there; only a statement written by a person archives it again (section 7.2). |
| What is the word for removing archived rows, and who may? | `PURGE ARCHIVE table WHERE ...`, by whoever may delete from the table | It is a delete of rows that the table still owns, with the rights of a delete (section 5.3). |
| What is checked when a row is added or a parent deleted? | The live rows and the archive | The principle of section 2. |
| Does a foreign key cascade into an archive? | No: a parent with archived children cannot be deleted or changed | Archived rows are read-only, and an archived child may be a parent too; `PURGE ARCHIVE` first (section 6.3). |
| May a table that has an archive change its columns? | No, until the archive is empty | The segments hold rows of the old shape (section 7.1). |
| Where are the indexes of the archive? | In the segments, as sorted lists, with Bloom filters | A key is found without reading the rows, and the memory stays at a directory. |
| How does it run by itself? | As a job of the queue, made when the rule is set | It uses what runs work at a time, who it runs as and how a failed run is shown. |

## 11. Not included

- **Rows on disk for a table that is used all the time.** A table that is large and read by key, with no part of it that is old,
  needs its rows read from the file when they are used. That is another mechanism, which changes how every row is read, and it is
  not what this is: `ALTER TABLE t SET STORAGE DISK` (`docs/disk-rows.md`), and section 1.1 says when to use which.
- **Indexes in memory over the archive.** The archive has its sorted lists on disk. A search in the archive on a column that is
  not a key and does not follow the order of the archive reads every block that the zone map does not exclude.
- **Changing archived rows,** and a transaction that archives or purges (section 8).
- **A rule that starts when memory runs out.** `memory-limit` refuses a statement now, and could instead archive the oldest rows of
  the tables that have a rule. It is a change in how the server behaves under load and is left until the rule itself has been used.
- **Exporting the archive as ordinary files** (CSV) for storage outside Sunset, and **summaries that stay live** while the details
  are archived: a job can already make those with `INSERT ... SELECT ... GROUP BY`.
- **Reading an archive of another database,** and an archive on another disk: a path for the segments of a table is a setting
  that a later version can add without changing anything above.
- **Archiving without a queue.** A rule needs `queue = on`; `ARCHIVE` by hand does not.

## 12. Open questions

1. **A rule per database** (section 7.2) is by a column name. Is that how a database of many tables should be set up, or should it be
   a list of tables?
2. **The size of what a run moves, and the right time for a merge.** Both are settings (`archive-batch`, `archive-segments`) with defaults
   (1 000 000 rows, 24 segments). Section 9 has what they cost on a table made for it: a run of 1 000 000 rows holds the engine for
   1.4 to 1.8 s, and 24 segments cost an `INSERT` nothing for growing keys (about 26 us as before for keys all over the range), so the defaults are not a problem there. They have not been measured on a table of real
   size, with real rows, or on a physical disk.
3. **Windows.** The reads of the archive are reads at a position of a file; the platform layer would need them for both systems.

## 13. How it would be tested

- A segment written and read back: every type, a text longer than a block, a null, the stamps of rows of several contexts,
  with and without compression.
- The zone maps and the Bloom filters: a condition that excludes every block reads none (counted), and a key that is in the archive
  is always found (no false negatives, checked on a large set).
- The same answers: the rows of `INCLUDING ARCHIVE` after `ARCHIVE` are those of the table before it, in the same order, for a
  scan, a key, a join, a `GROUP BY`, a sort with `LIMIT` and a subquery, and the live part alone is what a plain `SELECT` gives.
- The principle of section 2, mutation-checked: a primary key, a unique index and a foreign key (restrict and cascade, a live
  parent with archived children, an archived parent with live children) refuse and allow exactly as before the rows were
  archived.
- Row ids and counters: archive the highest rows, close and open, and a new row gets a new id and a new number.
- Contexts: rows of several contexts, archived and read by a token that sees some of them.
- Crash: stops at every step of section 7.3 (the hook of the journal tests), for `ARCHIVE`, `UNARCHIVE`, `PURGE` and a merge, and
  opened again with every row in one place only.
- The rule: a job that runs, that is cut off by a crash, that moves a limited number of rows, and a table left out of the rule of a
  database; a row that was moved back that the rule leaves, and that an `ARCHIVE` statement takes; a note that is left by a stop in
  the middle of `UNARCHIVE` and is removed at the next open.
- `BACKUP` of a running server that archives, and `RESTORE`.
- `memory-limit` and the limits of an answer on a statement that reads the archive.
- The measurements of section 9 on the table of a million rows, and on a copy of the data of the real tables, before any size or
  time is written in the README.
