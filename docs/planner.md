# Indexes and query planning

This document describes how Sunset finds rows without reading a whole table: what an index holds and how it is kept in
memory, how the planner chooses an index for a condition, and the ways in which the rows are then read (a range, a lookup of
several values, a count from the index, a page in the order of an index). It describes how contexts are part of the key, which
other parts of the engine use indexes, and the measurements that shaped the design. It ends with the decisions, what was left out
and how it is tested. Dividing a scan among threads is described in `docs/parallel-scans.md`, the estimate that sends a statement
to a read thread in `docs/parallel-readers.md` (section 3.1), the files of tables and indexes in `docs/storage.md`, and the use of
indexes by joins in `docs/joins.md` (section 3.1).

## 1. Purpose and scope

All the rows of an open database are in memory, so a read costs processor time and not I/O. What an index saves is that time: a
lookup by key must cost a few searches, not a pass over a table of a million rows (23 ms), and a page of ten rows must cost the
page, not the table. The design follows from two rules:

- **An index only changes speed, never the answer.** The planner chooses an index from the conditions that it can use, but the
  whole condition is always tested on the rows that the index gives. A plan that is wrong, or a shortcut that is not taken, costs
  time and never a row. Every shortcut below is tested by comparing its answer with the answer of the same statement made to read the
  rows the ordinary way.
- **The planner has no statistics.** It chooses by the shape of the condition and the size of the stretch of the index that the
  condition names, which is known exactly by two searches. That is enough because the data is all in memory and the stretch is cheap
  to measure.

## 2. Indexes

An index is made by `CREATE [UNIQUE] INDEX name ON table (columns)`, or by the engine:

- a **primary key** has the unique index `pk_<table>`, on the key columns in the order of the key;
- a **foreign key** gets an index on its columns, `fk_<table>_<columns>`, unless the table has an index that starts with them already:
  it is what finds the rows that refer to a row, for a cascade, a restrict check and a join (README, "Foreign keys").

An index has one to eight columns (`INDEX_MAX_COLS`), and its entries are ordered by **context, then key, then row id**:

- **The context comes first.** An entry carries the stamp of its row (`docs/contexts.md`, section 2.2), so the entries of one context
  are together, a search in a context is a search in one stretch, and a unique index is unique within a context (`docs/contexts.md`,
  section 7).
- **The key** is compared column by column with `val_order`, the order that `ORDER BY` uses: numbers by value (`1` equals `1.0`), text
  byte by byte, dates by moment, NULL before everything.
- **The row id** is last, so equal keys are in row order. That is what lets a search for one whole key give its rows in row order.
- **A row is left out of an index when the first column of its key is NULL** (`index_covers`). That is what lets a search that fixes
  the first columns of an index (`a = 1` on an index on `(a, b)`) find every row that it should, also those where a later column is
  NULL, and it is why a range on the first column never has to think about NULL. The columns of a unique index and of a primary key are
  NOT NULL, so every row of such an index has a whole key.

## 3. The index in memory

### 3.1 Blocks

The entries are kept in **blocks of at most 512** (`INDEX_CHUNK_MAX`), in order from one block to the next (`src/index.c`). A search
finds the block by its last entry and then the place in the block with two binary searches. Adding or removing one entry moves the
entries of one block and not half of all of them:

- a full block gives some entries to a neighbour that has room, or is split;
- at the end of the last block (a counter, or a load in key order) a new block is started instead, so that the blocks left behind are
  full;
- a block that gets very small is joined to its neighbour.

A built or loaded index is made of full blocks.

An entry is a header of 24 bytes (row id, stamp and the number of values of the key) with the values of the key right after it, in the
same block, so an entry costs no allocation of its own: 40 bytes with one `INT` column, and 24 + 16 for each further column (a list of
entries is a list of that many bytes each, not an array of a C type). The texts in the keys are kept once in each index (`src/strpool.c`):
the keys of an index repeat the same few texts, a market or an interval, a million times, and a key points at the shared copy. A column
whose first 2 048 texts are mostly new (a name, a number as text) is not shared from then on, because the pool would only cost room. On a
table of a million rows with an index on `(market, tf, ts)` this is 72 bytes an entry, and 168 before.

### 3.2 Positions

A **position** is the number of an entry from the start of the whole index, and `index_at` gives the entry at a position. A range is
two positions, found by `index_bound` (the first entry at or after a key in a context, or after it), and everything that reads a range
steps from one to the other. The start of each block is kept in a list that is made when a statement that may change data is done
(`index_prepare`), so that reading changes nothing in the index and several threads can read it at once
(`docs/parallel-readers.md`, section 3.5). A read of an index that has not been prepared is right but slow, so a missed preparation
costs time and not an answer.

### 3.3 Many entries at once

A statement that adds, changes or removes many rows puts its entries in one after the other in a single pass (`index_add_many`,
`index_remove_many`) instead of one search for each: 500 000 rows of four columns with two indexes load in about 4 seconds, and 5 000
rows deleted from 500 000 take 0.4 s. A single row added to a table of 500 000 rows with two indexes costs about 0.15 ms of processor
time for the whole `INSERT`; with the index as one sorted array it was 0.85 ms, which is why the index is in blocks.

### 3.4 Finding a row by its id

The rows of a table are one array in row id order, and an entry points at a row id, not at a place. `table_find_rowid` finds the place:
ids are never reused, so a row is at most as far from the start of the array as its id is from the first id, and no further back than
the holes that deletes have left before it. With no deletes the row is found at once; otherwise by a binary search in that stretch.
Reading the 10 000 rows of one group of a table of a million rows by an index takes 3.7 ms for that reason.

One cost remains proportional to the size of the table: **deleting a row moves the rows after it**, with one `memmove`. A `DELETE` of
one row from the middle of a million rows takes 0.5 ms (0.03 ms for 100 000), nearly all of it the move of 40 bytes for each row after
it. Deleting from the end is free, and deleting many rows costs one move for each stretch between them. Leaving holes in the array would
mean that every loop over the rows had to skip them, which was not thought worth it.

### 3.5 The row-ordered flag

An index keeps a flag, `row_ordered`, that says that in each context its entries are in the order of the row ids. It is true for a
counter that is only added to (`id` of a table to which rows are added at the end), and then the first rows of a range are the first
entries of it, which `LIMIT` can use (section 5.5). An entry that is put anywhere but last in its context, or with a row id that is not
the highest there, ends it until the index is built again, which happens when the database is opened. Taking rows out does not end it.

### 3.6 The index of the stamps

Every table also has an index of the stamps of its rows, `(stamp, row id)` in blocks like the others, held in memory only
(`src/stampix.c`, `docs/contexts.md`, section 7). It is what lets a statement with no key read only the rows of the contexts that it
sees (section 5.9), and what makes the number of rows of a context known without a pass.

## 4. Choosing an index

### 4.1 What the planner can use

The planner looks at the parts of the `WHERE` that are joined by `AND` and finds those of the forms:

- `column op constant` or `constant op column`, with `op` one of `=`, `<`, `<=`, `>`, `>=`;
- `column IN (constants)`, and `column IN (SELECT ...)` when the sub-query does not use the outer row and its values are known before
  the rows are read (`docs/subqueries.md`, section 3.1).

A **constant** is a literal, an expression of constants that is worked out once (`n = 2 + 3`, `created >= TRUNC(NOW, 'month')`), a
parameter that has been bound, or a value that sunset makes that is the same in the whole statement. NULL is not a usable constant (it
equals nothing). The constant must be of a type that the column can be compared with in the index: a text for a text column, and a number
or a date for the others; a text for a number is left to the scan, which says what is wrong. A **date column compared with the text of a
day or a month** is a period, and becomes two bounds (`d = '2026-01-01'` is `d >= the start of the day AND d < the start of the next`).

These are **not** used: `OR`, `<>`, `NOT`, `LIKE`, a column inside an expression (`n + 1 = 5`, `UPPER(name) = 'A'`), and a comparison with
another column. A condition like that is tested row by row, by a scan. A statement is changed to use an index by writing the condition
in one of the forms (`n = 4` for `n + 1 = 5`).

### 4.2 Scoring

For each index of the table, the comparisons are matched to its columns from the start: `=` on the first column, then `=` on the next
one, and so on for as long as there are equalities (in any order in the `WHERE`), and then a range on the next column. An index on
`(region, item)` is used for `region = 'north'`, for `region = 'north' AND item = 2` and for `region = 'north' AND item >= 2 AND item < 5`,
but not for `item = 2` alone: it is the columns at the start of the index that count. Several bounds on the same column are merged into
one range. The score of an index is

```
4 for each column fixed by "=", +2 for a range, +1 for a unique index, and +100 when every column of a unique index is fixed
```

and the index with the highest score wins, so the index that fixes the most columns wins, a unique index that is searched on all its
columns (one row at most) is preferred to everything, and equality is preferred over a range. An `IN` on the first column of an index
scores as 4: better than any range (at most 3), and not better than an equality (4 or more, and the equality is kept when the scores are
equal). It is only looked for when nothing better was found.

### 4.3 Many contexts

An index is searched once for each context that the statement sees (`seen_stamps`: the context and the contexts below it for an
ordinary table; the context and those above it for a shared table). Up to 64 contexts (`PROBE_LIMIT`) the index is always used. Above
that the planner compares the cost of the searches (about 32 rows each, `PROBE_COST`) with the number of rows that the statement sees,
which the index of the stamps knows, and when the searches cost more it plans a scan instead. A session in a leaf context skips the
look through the catalog altogether. The measurements are in `docs/contexts.md`, section 7.

### 4.4 EXPLAIN

`EXPLAIN` shows the choice, not always what is used (section 5):

```
Full scan on products
Index scan on products using pk_products (id = 2)
Index scan on items using ix_n (n >= 100 AND n < 200)
Index lookup on orders using pk_orders (id IN 3 values)
Index scan on items using ix_n (n >= 100) (ORDER BY from index ix_id)
```

A statement in a context adds `(context filter)`, and never says which context or how many rows other contexts have.

## 5. Reading the rows

Once an index is chosen, the engine finds the rows in one of these ways, all of which give the same rows in the same order. The
function that decides is `find_matches_count` in `src/engine.c`.

### 5.1 The stretch of each context

For each context that the statement sees, the plan names a stretch `[from, to)` of the index (`plan_span`, two `index_bound` calls). Its
width is the number of rows that the index says meet the part of the condition that it uses, and it is known without reading a row.

### 5.2 A wide range is scanned

If the stretch holds more than a quarter of the table, the rows are read in order: that is quicker than finding each row by its id.
`EXPLAIN` still shows the index.

### 5.3 A few rows from a wide range

With `LIMIT` and no `ORDER BY`, when the index would be used and the stretch is not one whole key, the rows are first read in order for a
while, in the hope of finding the few that are asked for soon. The budget is a few times the number of rows that it should take (four times
`LIMIT` times the table divided by the width, plus 2 000); if the rows are not found within it, the index is used after all. It is only
tried when the budget is less than six times the width of the stretch and less than the table.

### 5.4 One whole key and LIMIT

When every column of the index is fixed to one value, in one context, the entries are in row id order, so the rows come in the order that
`SELECT` gives, and the search stops at the last row that is asked for.

### 5.5 A range in row order, with LIMIT

When the index is `row_ordered` (section 3.5), the rows of a range come in row id order, and a `LIMIT` without `ORDER BY` takes the first
entries of the range, one by one, and stops. `WHERE id > x LIMIT 10` on a table of a million rows reads ten entries and not every row
before `x`: 7 µs where it was 10.9 ms. A part of the condition that the index does not cover (`id > x AND name = 'a'`) is tested on each
row on the way, and if that takes more than 2 000 entries and 64 more for each row asked for, the rows are read in order the ordinary way.
It is used when the statement sees one context.

### 5.6 IN

`id IN (3, 7, 12)` on the first column of an index looks up each value (`find_in_values`): the values are sorted and without repeats, each
is searched in each context, the positions are put in row order, a row that two values give (`1` and `1.0` are one key) is taken once, and
the whole condition is tested. `NOT IN` is a scan.

### 5.7 COUNT(*) from the index

When the whole condition is `column <op> constant` parts that one index covers, every entry of the range is a row that meets the condition,
so `COUNT(*)` is the number of entries in the range, found with two searches and no row read (`plan_is_exact`, `plan_count`): 3 µs on a
table of a million rows, where it was 23 ms. It is used when the constants have the type of the column, and not:

- for a `REAL` column (the order of a NaN is not the order of the index);
- for a range on a column that is not the first of its index when the column may be NULL (those rows are in the index, first in their
  group, and a range with no lower bound would take them);
- for a date compared with the text of a date (one part, two bounds).

Any other part of the condition (`AND name = 'a'`, `OR`) reads the rows. The same test lets a range that is exactly the condition skip the
second test of each row.

### 5.7.1 MIN and MAX from the index

`SELECT MIN(c)` and `SELECT MAX(c)` (the one item, no `GROUP BY`, `HAVING`, `DISTINCT`, `ORDER BY`, `LIMIT`, join, set operation or
`INCLUDING ARCHIVE`) of a column that is `NOT NULL` and `INT` or `DATE` read the first or the last entry of the range instead of every
row, when either the statement has no `WHERE` and an index on that column alone, or the condition is exactly (`plan_is_exact`) equalities
on the columns of an index before the column, which is the last one of the index: `MAX(timestamp) WHERE market = 'BTC-EUR' AND interval =
'1m'` over an index on (market, interval, timestamp). The entries of each context that is seen are searched, and the best of them is the
answer; no row matches gives `NULL`. A nullable column is left out (its NULL rows are in the index, and the aggregate skips them), as are
`TEXT` and `REAL` (the order of the index is not always the order of the values).

### 5.8 A page in the order of an index

`ORDER BY` one column that is NOT NULL and has an index of its own, with a `LIMIT`, reads the index in order and stops after `OFFSET + LIMIT`
rows (`order_index`, `rows_by_index`), so the cost is the page and not the table. The column must be NOT NULL because a row with NULL in it is
not in the index, and the index must be on that column alone, so that rows with equal keys are in row id order in it, as the sort leaves them.
A range on the same column in the `WHERE` (`WHERE id > 1000 ORDER BY id LIMIT 10`, the next page) is read from where it starts. It is used when
the statement sees one context, and descending order walks the blocks of equal keys backwards, keeping the order of equal keys.

The index of the condition gives the order too when it has several columns, the `ORDER BY` column is the last of them and the condition fixes
every column before it with `=`: `WHERE status = 'INGESTED' AND schema_name = 'frame' ORDER BY seq DESC LIMIT 1` with an index on
`(status, schema_name, seq)` reads one entry. In the stretch of the condition the entries are in the order of `seq`, and equal keys (the whole
key is equal then) are in row id order. A range on `seq` is read from where it starts, and the rest of the condition (`AND purpose != 'x'`) is
tested on the rows that the walk finds. With a column of the index left free (`WHERE status = 'INGESTED' ORDER BY seq` on that index) the entries
are not in the order of `seq`, and the rows are sorted. On a table of 150 000 rows the first statement went from 61 ms to under 1 ms.

If a condition that few rows meet makes the walk look at many more entries than the page needs (more than 50 times the rows wanted, and at
least 2 000), it gives up and the rows are found the ordinary way. With no condition and an `OFFSET`, the first `OFFSET` entries are stepped
over without reading their rows, so `ORDER BY id LIMIT 10 OFFSET 500000` costs the page: 5 µs on a table of a million rows, 3.7 ms without the
step. `LIMIT 10 OFFSET 500000` with no `ORDER BY` does the same. `EXPLAIN` adds `(ORDER BY from index NAME)` when this is possible.

### 5.9 Scans by context

A statement that has no key to search for, in a session that is in a context, reads the rows of the contexts that it sees through the index
of the stamps (`scan_by_context`): it collects their row ids, sorts them into row order, and looks the rows up. It is not used when the
administrator is in `ALL` (everything is seen), or when the contexts hold half of the table or more (reading the table is as quick).

### 5.10 What is scanned

Everything else is a scan of the table in row order, testing the condition on each row that the statement sees. A scan that is long is a
long read, and is divided among the read threads (`docs/parallel-scans.md`); a scan with `LIMIT` and no `ORDER BY` stops at the rows that it
needs. A statement with `ORDER BY` and a `LIMIT` that cannot use an index keeps only the best rows in a heap while it scans.

## 6. Where else indexes are used

- **Unique and primary keys** are checked in the index when a row is written, within the context of the row (a shared table, within a
  system).
- **Foreign keys** are checked and cascaded through the index on the referring columns, and the parent is found through the index of its key
  (`docs/contexts.md`, section 8.2).
- **Joins** look up the rows of a table through an index on the columns of an equality of the `ON`, or by a hash when the table is small
  (`docs/joins.md`, section 3.1).
- **A view that is merged** into the statement that reads it is planned as the table under it, so the index of the table is used
  (`docs/views.md`, section 4).
- **Sub-queries** that give their values before the rows are read let `IN (SELECT ...)` and `= (SELECT ...)` use an index like a literal
  list or value, and a sub-query for each row can be a lookup (`docs/subqueries.md`, section 3.2).

## 7. Measurements

A table of a million rows, one thread, milliseconds unless the unit is written (`make bench-scale`, `make bench-scan`, and the numbers
above):

| Statement | Cost |
|---|---|
| a lookup by primary key | 2.5 µs |
| `COUNT(*) WHERE id > 500000` (counted from the index) | 3 µs |
| `WHERE id > x LIMIT 10` (a row-ordered range) | 7 µs |
| `ORDER BY id LIMIT 10 OFFSET 500000` | 5 µs |
| the 10 000 rows of one group of the index `t_grp` | 3.7 |
| a range of 5 % of the table, `id <= 50000` | 1.9 |
| a range of 20 %, `id <= 200000` | 9.6 |
| two groups of ten, `grp < 2` (20 %, two runs of the index) | 27.3 |
| a range of 30 % (a scan: the index is not used) | 33.9 |
| a scan with a plain condition | 23 to 30 |
| `DELETE` of one row from the middle | 0.5 |
| an `INSERT` of one row into a table with two indexes | 0.15 (processor; the sync is the rest) |

The lookups of the rows are not what a range of 20 % costs (2 to 3 ms of the 27 for `grp < 2`); sorting the positions of the entries (8 to
25 ms) and testing every row a second time would be. The entries of a group of equal keys are in row order, so the positions of a range are a
few runs that are each in order, and they are merged, not sorted (`sort_positions`); and a range that is exactly the condition is not tested
again. That is why a range of 20 % through the index costs less than a scan of the table (9.6 ms for `id <= 200000`), and why its lookups are not
divided among threads (`docs/parallel-scans.md`, section 5.6).

## 8. Decisions

| Question | Decision | Why |
|---|---|---|
| What an index changes | speed only; the whole condition is always tested on what the index gives | a wrong plan cannot give a wrong row |
| How an index is chosen | by the shape of the condition, with a score; no statistics, no cost model | the data is all in memory, and the width of the stretch is known exactly by two searches |
| The order of an entry | context, key, row id | one search for a leaf context, a unique key within a context, and rows in row order for one key |
| Rows with NULL in the first column | not in the index | a search that fixes the first columns finds every row, and NULL never has to be ordered with real keys |
| Several columns | the columns at the start count; equality, then one range | the order of the entries makes anything else a scan of a stretch |
| How the entries are held | blocks of at most 512, a list of where each starts | adding one entry moves one block; an insert went from 0.85 to 0.15 ms |
| A wide range | read in order when it holds more than a quarter of the table | finding each row by its id costs more than reading all of them |
| `LIMIT` | uses the order of the entries when they are in row order, tries a short scan first when the range is wide, and gives up after a budget | the cost is then the rows given, and a rare condition cannot make it cost more than the plain way |
| `COUNT(*)` | counted from the positions when the index is exactly the condition | no row is read; the cases where the range could take a row that the condition rejects are left out |
| `MIN` and `MAX` of a column | the first or last entry of the range, for a `NOT NULL` `INT` or `DATE` column and a condition that is exactly the index | 170 ms for the newest timestamp of a market became a lookup; any other shape is read as before |
| `ORDER BY` with `LIMIT` | walks an index on that column alone when the column is NOT NULL and the statement sees one context | the cost is the page, and the order of equal keys is the one the sort gives |
| What a row id means | never reused, so a row is found by a short search from where its id puts it | an entry needs no place, and a delete does not renumber anything |
| Deleting a row | moves the rows after it | holes would make every loop skip them |
| Many contexts | a scan instead of a search in each, above 64 contexts when that is cheaper | one search for each context costs more than reading a few rows |

## 9. Not included

- Statistics, a cost model that compares plans, and a choice among indexes by the data (the choice is by shape).
- `OR` and `<>` by a union of ranges, `LIKE 'prefix%'` as a range, and a condition on an expression (`UPPER(name) = 'A'`) by an index on the
  expression.
- Using more than one index for one table in a statement, and the intersection of two.
- An index that holds the columns that a statement needs, so that no row is read, other than for `COUNT(*)`.
- A hash index, a descending index, and a partial index.
- Skipping the first column of an index (`item = 2` on an index on `(region, item)`).
- Leaving holes for deleted rows, which would make a delete cheaper and every scan dearer.
- A second order of the key index that puts the key before the context (`docs/contexts.md`, section 7).

## 10. Tests

- `tests/test_index.c` tests the index alone: random changes against a model, a bulk build, a save and a load (`test_bulk_and_file`),
  duplicates, and `row_ordered` (a counter keeps it over many blocks and contexts; an entry that is first or in the middle of its context, or
  with a row id below the one before, ends it; deletes do not bring it back, and building the index again finds it). `tests/test_stampix.c`
  does the same for the index of the stamps.
- `test_indexes` and `test_composite_keys` (in `tests/test_engine.c`) check the choice of index and the plans of `EXPLAIN`; `test_in_lists` checks
  `IN` against the chain of `OR`s; `test_bulk_index` checks that many rows added by one statement keep the indexes right, against a search that
  cannot use an index; `test_unique_index_not_null` checks the rule for NULL.
- `test_index_range_rows` compares 14 conditions (bounds on the first column and on two, a column that is not a bound, many groups, NULLs in the
  second column of an index), each with no `LIMIT`, `LIMIT 5`, `LIMIT 5 OFFSET 7` and a large `LIMIT`, with the same statement on a copy of the
  table with no index, before and after deletes and after keys have changed. `test_count_from_index` compares every counted condition with the
  same condition with `AND 1 = 1` added, which makes the rows be read. `test_select_limits` compares `LIMIT` and `OFFSET`, with and without
  `ORDER BY`, on one key and on several, up and down, with many equal keys, with the whole result cut to that stretch.
- `test_contexts` repeats the planner's work in contexts (the stretch of each context, many contexts, scans by context, a shared table) and a random
  workload against a model.
- The tests were checked by breaking the code on purpose: a lookup of `IN` that gives a row twice, NULL in the list taken as false, no merging of
  the runs of a range, and every range taken as exact were each caught.
