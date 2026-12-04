# Joins

This document describes how Sunset reads several tables in one `SELECT`: the five kinds of join and how they
are written, how names of tables and columns are resolved, how the joined rows are found and kept, how a join
is divided among the read threads, how the contexts of rows decide which rows may be joined, and how joins
meet views, `EXPLAIN`, Sunset Studio and the shell. It ends with the decisions that shaped the design, what
was deliberately left out, and how it is tested.

## 1. Purpose and scope

A join reads along the relations between tables: "the orders with the name of their customer", "the sum of the
order lines per customer group", "the products that no order line refers to". The foreign keys of a database
already say how its tables belong together (`orders.customer_id` refers to `customer.id` and has an index), and
the join is designed so that following a foreign key is the fast, common case. Joins also make grouping useful
across tables (`SUM(order_line.quantity * product.price)` per customer).

A join is a way to **read**. Changing several tables in one statement (`UPDATE ... FROM`, `DELETE ... USING`)
is not part of it (section 8).

## 2. The statements

```sql
SELECT o.id, c.name, o.state
  FROM orders o INNER JOIN customer c ON c.id = o.customer_id
  WHERE o.state = 'Paid';

SELECT c.name, COUNT(o.id) AS orders
  FROM customer c LEFT JOIN orders o ON o.customer_id = c.id
  GROUP BY c.name;                                        -- a customer with no orders has 0

SELECT c.grp, SUM(l.quantity * p.price) AS total
  FROM order_line l
  INNER JOIN orders o   ON o.id = l.order_id
  INNER JOIN customer c ON c.id = o.customer_id
  INNER JOIN product p  ON p.part_no = l.part_no
  GROUP BY c.grp ORDER BY total DESC;

SELECT p.part_no, p.name FROM product p LEFT JOIN order_line l ON l.part_no = p.part_no
  WHERE l.order_id IS NULL;                               -- the products that no line refers to

SELECT a.id, b.id FROM item a INNER JOIN item b ON a.name = b.name AND a.id < b.id;   -- a self-join

SELECT o.id, c.name FROM orders o FULL JOIN customer c ON c.id = o.customer_id;   -- both sides kept
SELECT s.size, c.color FROM sizes s CROSS JOIN colors c;                         -- every pair
```

- **The five kinds**, each always written out in full:
  - `INNER JOIN t [[AS] a] ON condition`: the pairs of rows where the condition is true.
  - `LEFT JOIN ... ON`: every row of the left side, with the rows of the right side that match, or with NULL
    in every column of the right side when none does.
  - `RIGHT JOIN ... ON`: the same with the sides the other way round.
  - `FULL JOIN ... ON`: every row of both sides, matched where the condition is true and with NULL on the
    other side where not.
  - `CROSS JOIN t`: every row of the left side with every row of the right side; it has no `ON`.

  The condition is any condition; `=` is the common one and the one that is fast (section 3). `JOIN` by
  itself, `OUTER`, and a list of tables separated by commas are refused with a message that names the five
  ways ("write INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN or CROSS JOIN").
- **What can be joined:** tables, lookup lists, views (a view is run first, as a view that cannot be merged
  is: `docs/views.md`, section 4) and a `SELECT` as a table (`docs/subqueries.md`, section 2.3). At most
  **8** tables in one `SELECT`.
- **An alias** names a table in the statement (`orders o`, `orders AS o`). A table without one is called by
  its name; a table with one is called by its alias only, as in SQL. A table that is read twice (a self-join)
  needs an alias for at least one of them.
- **A column** is `alias.column`, or a plain `column` when exactly one of the tables has it. A plain name that
  two tables have is refused, and the message names them ("the column 'id' is in orders and in customer: write
  o.id or c.id").
- **`SELECT *`** is every column of every table, in the order of the tables; **`o.*`** the columns of one. A
  column of the answer is called by its name, or `alias.name` when two columns would otherwise have the same
  name (`o.id` and `c.id`), so that a view of a join can name every column.
- **`WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, `DISTINCT`, `IN` and the aggregates** work over the
  joined rows as they do over the rows of one table.
- **`ROW_CONTEXT`** (for the administrator): `o.row_context` is the context of the row of `o`, and a plain
  `row_context` is the **context of the joined row**: the deepest of the contexts of its rows. Because the rows
  of a joined row fit together (section 4), the ordinary rows have one context and the shared rows are in it
  or above it, so the deepest is the context of the ordinary rows, or of the deepest shared row when there is
  no ordinary one. A lookup list has no context and is left out; a joined row of lists only has NULL. A plain
  `row_context` is refused in an `ON`, where the joined row is not made yet; `o.row_context` is the way there.

## 3. How a join is run

A join makes a **table in memory** of the joined rows, with only the columns that the statement uses (named
`o.id`, `c.name`, ...). The rest of the statement is rewritten to read that table, and runs as an ordinary
`SELECT` over it: what is left of the `WHERE`, the grouping, the order, `LIMIT`, the formats and the limits.
This is the same arrangement that grouping uses (`docs/grouping.md`, section 3), so everything that works on
one table works on a join without code of its own.

The joined rows are found in these steps:

1. **The tables are joined in the order that they are written**, left to right (`((a JOIN b) JOIN c)`). The
   order is the plan: there is no planner that reorders tables, and `EXPLAIN` shows the order.
2. **The `WHERE` is split at `AND`.** A part that names only one table is used when that table is read: with
   its index when it has one (the plan of a single-table `SELECT`), and to leave out rows early. A part on a
   side that can be NULL (the right side of a `LEFT JOIN`, the left side of a `RIGHT JOIN`, both sides of a
   `FULL JOIN`, and every table before a `RIGHT` or `FULL JOIN`) is **not** moved: it has to see the NULL of a
   row that found no match, so it is tested on the joined rows.
3. **Each table finds its rows** for each joined row so far, in one of the ways of section 3.1.
4. **The rows of each table** are the rows that the statement sees in it: the context filter of each table is
   applied when it is read, as for a single table, so a client cannot reach a row of another context through a
   join. On top of that, two rows are joined only when their contexts fit (section 4).
5. **The joined rows** are kept as one row number for each table, not as copies, and only the columns that the
   statement uses are copied into the table in memory, at the end.

**Limits.** The joined rows count against `memory-limit`, as the groups of a grouping do, and the statement
runs under the time limit, so a join that makes too many rows stops with an error and not with a computer out
of memory. `max-rows` is for the rows of the answer, as always: a join of a million rows that is grouped into
ten is ten rows.

### 3.1 Finding the rows of a table

The `ON` of a table decides how its rows are found for a joined row, in this order:

- **By an index lookup**, when the `ON` has `t.col = expression of the tables before` and `t.col` is the first
  column of an index of `t` (a primary key, the index of a foreign key, any index). This is the case of a
  foreign key, and it costs one lookup for each joined row.
- **By a hash**, when the `ON` has equalities but no index fits them: the rows of `t` (after its part of the
  `WHERE`) are put in a hash by their side of the equalities once, and each joined row looks up its own values.
- **By every pair**, when the `ON` has no equality (`ON a.x < b.y`). It is allowed; the time limit and the
  memory limit are what keep it in check.
- **A small table is found by a hash even when it has an index.** A lookup in an index costs four searches (two
  for the context, two for the key), a look in a hash one. When a table has no more rows than there are joined
  rows to find them for (a table of 10 rows joined to a million), its rows are put in a hash instead. Both ways
  find the same rows in the same order: the hash and the index compare values as `val_order` does (`1` equals
  `1.0`). `EXPLAIN` shows the way that it expects from the rows of the first table; the statement decides by
  the joined rows that it actually has.

An equality is used by the index and the hash only when its two sides are of the same kind (numbers with
numbers, text with text, days with days); other comparisons are left to the test of the `ON`. The whole `ON` is
tested on each pair that is found, except when the `ON` is exactly the one equality that the index or the hash
found: then every row that is found meets it, and it is not tested again.

A `RIGHT` or `FULL JOIN` remembers which rows of its table were matched, and adds the others, with NULL on the
left, after the rest. A `CROSS JOIN` is every pair.

### 3.1.1 The first table decides what is read

The first table of a join is read by the plan of a single-table `SELECT`: with an index when its part of the `WHERE` has an equality or a
range on an indexed column, else **all of it**. The other tables are found for each joined row, so a table that is written later is never the
one that cuts the rows down. `... FROM order_line l INNER JOIN orders o ON o.id = l.order_id WHERE o.id = 7` reads every row of
`order_line`, and finds `orders` by its key for each; the same statement with `orders` first reads one row of `orders` and finds the
rows of `order_line` by the index of the foreign key. `EXPLAIN` shows it: a "Full scan" on the first table is the line to look for.
**Write the table that the `WHERE` makes small first.** This is the consequence of "the order is the plan" (section 3, step 1), and
section 3.4 says what it costs.

### 3.2 The table of joined rows

The values of the joined rows are made in one allocation for a stretch of rows, which the table owns and frees
at once, and not one allocation for each row. A table in memory (of joined rows, of groups, of a view that is
run first, of a lookup list) has no index of contexts: it is always read whole, so the index would never be
used.

### 3.3 Long reads and the read threads

A `SELECT` with a join is classified by the cost of the read of its first table plus the reads of the others
(an index lookup is cheap, a hash reads its table once), and runs on a read thread when that is a long read.

A join that is a long read is **divided among the read threads** as a scan is: the rows of the first table are
taken in chunks of 16 384, and the thread that takes a chunk joins it to every table and makes the values of
its joined rows. What a table needs for the join is made once, before the chunks, and is only read by the
threads: the rows of the table that its part of the `WHERE` lets through, the hash, and the contexts for the
index lookups. The owner of the statement puts the chunks together in their order, which is the order of the
join in one thread, so the answer is the same. An error is the one that the join in one thread would give: the
error of the earliest table, and within it of the earliest chunk, so every chunk runs to its first error.

Two kinds of join are not divided: a `RIGHT` or `FULL JOIN` (it must know which rows of its table any joined
row found, over all the chunks), and a join whose `ON` has a value that is new each time it is worked out
(`RANDOM()`).

### 3.4 Measurements

`make bench-scan`: a table `t` of a million rows and a table `gr` of 10, milliseconds, 1 / 2 / 4 / 8 / 16 read
threads (the times vary by a tenth or more from run to run on the machine that measured them):

| Statement | 1 | 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|
| `t` with `gr` by its key, `WHERE t.n = 3` (1 %) | 36.1 | 19.8 | 14.2 | 10.7 | 11.0 |
| `t` with `gr` by `code` (a hash), `WHERE t.n = 3` | 50.2 | 18.6 | 12.6 | 10.5 | 11.0 |
| `t` with itself by key, `WHERE a.n = 3` (1 %) | 58.4 | 34.0 | 23.7 | 20.4 | 21.0 |
| `gr` with `t` by the index `t_grp`, `grp = 3` (100 000 rows) | 21.1 | 20.6 | 20.4 | 20.8 | 19.8 |
| `COUNT(*)` of `t` with `gr` by its key (a million rows) | 105.0 | 45.6 | 31.6 | 25.2 | 25.6 |
| `COUNT(*)` of `t` with `gr` by `code` (a million rows) | 98.3 | 43.0 | 31.0 | 24.7 | 25.3 |
| `GROUP BY gr.label` of that join | 125.3 | 94.0 | 62.5 | 56.0 | 54.3 |

The same joins written in the two orders (`make bench-scan`, `SUNSET_BENCH_ONLY=JOINORDER`; a million rows in `t`, 1 / 2 / 4 / 8 / 16 threads):

| Statement | 1 | 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|
| `t` with `gr`, `WHERE gr.code = 3` (100 000 rows) | 45.5 | 20.5 | 14.6 | 9.2 | 10.2 |
| `gr` with `t`, the same | 22.7 | 22.1 | 22.0 | 21.4 | 22.2 |
| `t` with `SELECT 5 AS id`, by the key | 44.8 | 17.3 | 10.8 | 8.2 | 8.6 |
| `SELECT 5 AS id` with `t`, the same | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| `t a` with `t b`, `WHERE b.id = 5` | 36.6 | 17.8 | 12.2 | 8.1 | 8.4 |
| `t b` with `t a`, the same | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

- A big table first costs one read of it (about 40 ms for a million rows, and it grows with the table), whatever the `WHERE` leaves. Written
  second, a table that a key cuts down to one row makes the join free. The gain is a thousand-fold when the table that is written later
  is cut down to a few rows.
- When the later table leaves many rows (100 000 of a million) the two orders are within a factor of two, and with many read threads the
  big table first is better: it is divided among the threads, and the join that starts from a small table is one chunk.

A join that the `WHERE` makes small costs about the scan of the large table, and that scan is divided. A join of
every row of a large table costs about 0.03 microseconds a joined row at 4 to 8 threads. `gr` with `t` (a
hundred thousand rows from one row of the first table) is one chunk, and is not divided.

The design of 3.1 and 3.2 comes from a profile (callgrind) of a join of 200 000 rows of `t` to the 10 of `gr`,
in instructions for each joined row, as the join was first built:

| Part | by index | by hash |
|---|---|---|
| the lookup in the index (four searches: two for the context, two for the key) | ~1 400 | - |
| an index of contexts for the table of joined rows, which nothing read | ~535 | ~535 |
| an allocation for each joined row, and freeing it | ~350 | ~350 |
| the join itself (the contexts, the hash, the list of joined rows) | ~400 | ~400 |
| in all | ~3 500 | ~2 000 |

The hash for a small table, the table without an index of contexts and the joined rows in one block remove the
first three lines; together they made a join of every row of a large table 2 to 3 times faster in one thread,
before the division among the threads.

## 4. Contexts and shared tables

A key is unique only within a context: `acme/sales/north` and `acme/sales/south` can each have an order 1 and a
customer 1. A session in `acme/sales` sees both, and a join of orders and customers by `c.id = o.customer_id`
would otherwise put order 1 of north together with customer 1 of north, of south and of sales, which is not
what the rows mean. So **two rows are joined only when their contexts fit**, by the rule that a foreign key
uses to find its parent (`docs/contexts.md`, section 8.2):

- two rows of **ordinary** tables: exactly the same context;
- a row of a **shared** table and a row of an ordinary one: the shared row is in the context of the other row
  or above it (the base data that the row sees);
- two rows of shared tables: one is in the context of the other or above it.

A joined row is thus the rows of one context with the shared rows above it, whatever the context of the session.
Each table is still read in the context of the session (a row that the session does not see is not there), and a
shared table gives its rows from above as it does for one table. A lookup list has no contexts and fits every
row. A view that is run first and a `SELECT` as a table keep the contexts of their rows and are joined by them
(`docs/subqueries.md`, section 4); a row that has no context (a group, a value that is worked out) fits every
row.

The rule is the engine's because a client could not write it: `ROW_CONTEXT` is only for the administrator.

## 5. Views

- A view may join. Every column of it needs a name of its own (`o.id AS order_id` where two have the same name,
  as for any view).
- A view with a join is **read only** ("the view 'v' cannot be written: it joins tables") and **is run first**;
  it is not merged into the statement that reads it.
- `DESCRIBE` of a view with a join gives the types of its columns.
- A view can be a table of a join (`FROM orders o INNER JOIN open_customers c ON ...`).

## 6. EXPLAIN, Sunset Studio, Tab and help

- **`EXPLAIN`** gives one line for each table, in the order of the join, with the alias after the table (the demo,
  in `acme/sales`):
  ```
  Full scan on orders o (context filter)
  then inner join customer c by hash (id = o.customer_id) (context filter)
  then left join order_line l by index pk_order_line (order_id = o.id) (context filter)
  ```
  Here `customer` has no more rows than `orders`, so a hash of it is cheaper than its index (section 3.1). A
  table after the first that got a part of the `WHERE` says `(and its part of the WHERE)`, and `then grouped`
  follows when the rows are grouped.
- **Sunset Studio** shows the answer of a join, but does not lock or edit its cells: a joined row is not one row
  of a table (as for a grouping).
- **A SELECT by clicking in Sunset Studio.** A click on the chip of a table, list or view writes
  `SELECT * FROM t a` in the SQL editor, with an alias, and runs nothing. The aliases are the first letters of the
  parts of the name (`order_line` is `ol`), with a number when one is taken. The box **Join on click** above the
  chips decides what the next click does:
  - Not ticked (the default when the page opens): every click starts a new `SELECT` of the one clicked.
  - Ticked: a click on another chip, while the editor has a `SELECT ... FROM`, adds `LEFT JOIN u b ON ...` on the
    keys between it and the first table of the statement that it has a key to (a foreign key either way, from
    `DESCRIBE`, all its columns; or a column with the list), before a `WHERE`, `GROUP BY` or `ORDER BY`. With no
    key, the `ON` is left empty with the caret after it. The chips of what the `SELECT` in the editor reads have
    an orange frame, also for what is typed by hand, and the frame goes when the name is erased. A click on a
    framed chip changes nothing and says so.

  With the editor empty (the button **Clear**, next to **Run**, empties it) a click starts a new `SELECT`.
- **Tab** in the shell offers `INNER`, `LEFT`, `RIGHT`, `FULL`, `CROSS`, `JOIN` and `ON` where they can come, the
  tables after `JOIN`, and after `o.` the columns of the table that `o` names.
- **Help**: a part on joins in the section on `SELECT`, in the shell (`help join`), in Sunset Studio, in both help
  pages and in the README.

## 7. Decisions

| Question | Decision | Why |
|---|---|---|
| Which joins, and how they are written | `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL JOIN` (each with `ON`) and `CROSS JOIN`, written so and only so | one way to write each, and the kind of join is always said |
| Names of columns | `alias.column`, or a plain name when exactly one table has it; an ambiguous name is refused and names the tables | the common SQL rule, with no silent choice |
| Names of a table with an alias | the alias only | the SQL rule; it is also what lets a sub-query tell its own tables from those around it |
| Names in the answer | the name of the column, or `alias.name` when two would be the same | a view of a join can name every column, and a reader sees which is which |
| The order of the tables | as written, with no reordering; the first table is read by its own part of the `WHERE`, and the rule "write the table that the `WHERE` makes small first" is in this document, the help and the README | a plan that the user can read and change; a planner that reorders needs statistics. Measured (section 3.4): a big table first costs one read of it, about 40 ms for a million rows, and is within a factor of two when the later table leaves many rows |
| How rows are found | an index lookup, else a hash of the equalities, else every pair; a small table by a hash even when it has an index; a part of the `WHERE` of one table moved to its read, never to a side that can be NULL | the foreign key is one lookup a row, the other cases still work, and moving a part of the `WHERE` must not change the answer |
| How the statement is run | the joined rows as row numbers, then a table in memory of the columns used, and the ordinary `SELECT` over it | the grouping, order, limits and formats are the ones that already exist |
| Limits | the joined rows count against `memory-limit`, the statement against the time limit; at most 8 tables; no new setting | a large join stops with an error, not with the computer out of memory |
| Contexts | each table read in the context of the session, and two rows joined only when their contexts fit as a foreign key's | a key is unique only within a context, and a client could not write the rule itself |
| Views | a view may join; it is read only and run first | a row of it is not one row of a table |
| The read threads | a long join divided by chunks of its first table; not a `RIGHT` or `FULL JOIN` | the same answer and error as in one thread |

## 8. Not included

- `JOIN` by itself, `OUTER`, a list of tables with commas (`FROM a, b`, which makes a product of a million rows
  easily by mistake), `USING (col)` and `NATURAL JOIN`.
- `UPDATE ... FROM`, `DELETE ... USING`, and a write through a view with a join.
- A planner that chooses the order of the tables, and statistics for it. The cost of the order that is written is measured in section
  3.4: one read of the first table. An automatic swap of two tables, or a greedy order for every `INNER JOIN`, would remove it for
  the statements that write the big table first; it would also change the order of the rows of an answer that has no `ORDER BY`, and
  put the division among the read threads at the table that is read first.
- Merging a view with a join into the statement that reads it.
- A `RIGHT` or `FULL JOIN` divided among the read threads: the rows of its table that no joined row found would
  have to be put together from every chunk.

## 9. Tests

- `test_parser` (in `tests/test_parser.c`) parses every kind of join and every refusal: `JOIN` alone, `OUTER`,
  commas, `CROSS JOIN ... ON`, nine tables. The grammar, Tab and fuzz tests cover the words.
- `test_joins` (in `tests/test_engine.c`) compares joins of every kind, by index, by hash, by every pair, with the
  rest of the `ON` and with a moved `WHERE`, with the pairs worked out by its own loops; it also covers a `WHERE`
  on a side that can be NULL, names, `alias.*`, self-joins, three tables, grouping over a join, views of joins and
  views in joins. Every join is run both with the hash for a small table and with the index
  (`sunset_set_join_hash_small`), and `EXPLAIN` of both is checked.
- `test_contexts` checks, in every context of its catalog, that a join by index and by hash gives what every pair
  gives, the rule of section 4 (a row of another context is not joined, a shared row from above is), and
  `ROW_CONTEXT` of a joined row.
- `test_scan` runs joins in chunks of 3 to 100 000 rows on 1 to 8 threads against the join in one thread (a shared
  table by a hash, a table by its key, a join on a column that is in three contexts, `LEFT`, `RIGHT`, three tables,
  `ROW_CONTEXT`, a grouping, `RANDOM()`, an error in each of two tables, a client and a small context), also under
  ThreadSanitizer.
- The browser test builds a `SELECT` by clicking, with and without **Join on click**.
- The tests were checked by breaking the code on purpose; each of these was caught: a part of the `WHERE` of the
  right side of a `LEFT JOIN` moved to its read; a hash join that does not test the rest of the `ON`; an index
  lookup without the context filter; rows joined whatever their contexts; an index lookup that reads one context
  only; a hash that loses a row; the first failing chunk taken in place of the first table; the chunks put together
  backwards; a chunk that loses a row; a `RIGHT JOIN` divided.
