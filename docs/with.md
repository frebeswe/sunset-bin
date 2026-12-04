# WITH: names for queries

This document describes `WITH` in Sunset: a name given to a query at the head of a statement, which the statement then uses
like a table, and `WITH RECURSIVE`, a name for a query that reads its own last rows. It describes the statement and where a
name is known, how the parser puts the query in the place of the name and what that means for the limits, for contexts, for
views and for speed, how a recursion is written and run, and what the form leaves out. It ends with the decisions, what was
left out and how it is tested.

## 1. Purpose and scope

A query that is long, or that a statement needs twice, is easier to read when it has a name. Without one it is written
where it is used, as `FROM (SELECT ...) AS t` (`docs/subqueries.md`, section 2.3), and written again for each use. `WITH`
is that name: the query is written once, first, and the rest of the statement reads like a statement about tables.

```sql
WITH per_customer AS (
        SELECT customer_id, SUM(total) AS spent FROM orders GROUP BY customer_id),
     big AS (
        SELECT customer_id FROM per_customer WHERE spent > 1000)
SELECT c.name
  FROM customer c INNER JOIN big ON big.customer_id = c.id
  ORDER BY c.name;
```

A name of `WITH` is nothing but a name. It adds no kind of table, no storage and no new rule for contexts: what the
statement means is what it means with each name replaced by `(SELECT ...) AS name`, and that is how it is run (section 3).
A recursion (section 4) is the one name that is more: it is a query that is run again and again.

## 2. The statement

### 2.1 The list and the query after it

```
WITH [RECURSIVE] name [(column, ...)] AS (query) [, name [(column, ...)] AS (query)] ...  query
```

- Each **query** is a `SELECT`, a set operation or a query in parentheses (`docs/subqueries.md`, section 2.4), and may have
  its own `WITH`. The query after the list is the one that the list is for, with its `ORDER BY`, `LIMIT` and `FORMAT`; a
  `UNION` after the list is part of it, so the names are known in every part.
- A **name** is written as a table name, and is not a reserved word. It is given once in a list: `WITH t AS (...), t AS
  (...)` is refused ("the name 't' is given twice in WITH").
- A **list of columns** after the name gives the columns of the first `SELECT` of the query their names: `WITH t (a, b) AS
  (SELECT x, y FROM u)` is `WITH t AS (SELECT x AS a, y AS b FROM u)`. It is the alias of the column in its place, so it
  replaces an `AS` that is there, and the rest of that `SELECT` (its `WHERE`, its `ORDER BY`) still reads the columns by
  their own names. It needs the columns written one by one (not `*`) and as many names as columns; of a set operation it
  is the first part that gets the names, as it is the first part whose names the answer has.
- **`RECURSIVE`** after `WITH` makes it possible for a name to read itself: a name whose query reads its own name is a
  recursion (section 4). A name of the list that does not read itself is a name as any other.
- **Where a list can be:** at the head of a statement that gives rows, after `EXPLAIN`, before the `SELECT` of
  `INSERT ... SELECT`, in the body of a view (`CREATE VIEW v AS WITH ...`, and `ALTER VIEW`), and in parentheses wherever a
  query can be: a sub-query as a value, `IN (WITH ...)`, `EXISTS (WITH ...)`, a `SELECT` as a table (`FROM (WITH ...) AS q`)
  and the query of another name. A list is not written before `UPDATE`, `DELETE` or `INSERT ... VALUES`, nor after `UNION`:
  each is refused with "expected SELECT". A name is also never the table that a write changes; a write names a table.

### 2.2 Where a name is known

- A name is a table **after it**: in `FROM` and `JOIN` of the query after the list, of the queries of the names that come
  after it in the list, and of the sub-queries in them. It can be used more than once, also in a join with itself (`FROM t x
  INNER JOIN t y ON ...`).
- A name is **not known in its own query**. `WITH t AS (SELECT * FROM t WHERE n > 6) SELECT ... FROM t` reads the table `t`
  in the query of the name and the name after it. That is how a table is given another meaning for one statement. With
  `RECURSIVE` it is the other way: a name is known in its own query, as the rows of its last run (section 4).
- A name **hides a table or a view** of the same name, in the places where it is known.
- A name has the alias that it is given, or its own name: `FROM t x` names its columns `x.id`; `FROM t` names them `t.id`.
  As for every table with an alias, `t.id` is then not a column of the statement (`docs/subqueries.md`, section 2.2).
- A **parameter** `?` in the query of a name is bound by the value given for it, in every place where the name is used.
- A name that **is not used** is read for its syntax and then dropped: it is not run, so an unknown table in it is not
  found.

### 2.3 What is refused

| Written | Answer |
|---|---|
| a recursion that is not as in section 4.2 | the message of that section |
| a list of columns with `*` in the `SELECT` | "a list of columns after the name 't' in WITH needs a SELECT whose columns are written one by one, not with *: name them with AS in the SELECT" |
| a list with another number of names | "the list after the name 't' in WITH has 2 names, and its SELECT gives 1 columns" |
| a name given twice in one list | "the name 't' is given twice in WITH" |
| `WITH ... INSERT`, `... UPDATE`, `... DELETE` | "syntax error: expected SELECT near 'INSERT'" |
| `SELECT ... UNION WITH ...` | "syntax error: expected SELECT near 'WITH'" |

The columns of a name are named as the columns of a `SELECT` as a table are: by an `AS`, or by the column that they are
(`docs/subqueries.md`, section 2.3).

## 3. How it is run

### 3.1 The name is replaced by its query

The parser reads each query of the list, with the names before it already put in, and keeps it. Where a name is used as a
table, the parser puts **a copy of its query** in the tree, as a `SELECT` as a table with the alias of the use. The tree of

```sql
WITH s AS (SELECT grp, COUNT(*) AS c FROM t GROUP BY grp) SELECT c FROM s WHERE c > 1
```

is the tree of

```sql
SELECT c FROM (SELECT grp, COUNT(*) AS c FROM t GROUP BY grp) AS s WHERE c > 1
```

and nothing after the parser knows that there was a `WITH`: the binding, the planner, the read threads, `EXPLAIN`, the
contexts and the memory limit are those of a `SELECT` as a table. The query is run first and made into a table in memory
(`docs/subqueries.md`, section 3.3), once for each place where the name is used.

A `?` in the query keeps its place in the statement and takes the same value in every copy.

### 3.2 The limits count each use

A statement has at most 32 `SELECT`s and at most 8 levels of sub-queries (`docs/subqueries.md`, section 2.5). Both are limits
on the work of a statement that anyone with a token can send, so both are counted on the tree that is run, not on the text:

- the `SELECT`s of a query count **each time its name is used**, not where the name is given. A name that is not used counts
  nothing. Names that use each other multiply, so a chain in which each name uses the one before it twice would be 2^n
  `SELECT`s: the count is made **before** a copy is made, so the chain stops at the limit, and the message names the name
  ("a statement can have at most 32 SELECTs (the query of 'n5' counts each time it is used)");
- the levels of sub-queries in the query of a name are added to the levels where it is used: a name with 8 levels, used
  inside a sub-query, is 9 ("sub-queries are nested more than 8 deep (the query of 't' is used here)").

### 3.3 Contexts, views and the read threads

- **Contexts.** A name is a `SELECT` as a table, so it is read in the context of the session and keeps the context of its
  rows; used in a sub-query, it is joined by the rows that a join would join, as if its query were written there
  (`docs/subqueries.md`, section 4).
- **Views.** A view keeps the text that it was made with, `WITH` and all, and the text is parsed when the view is used. Like
  a view with a `SELECT` as a table it is run first and is read only (`docs/views.md`, section 4): `SHOW VIEWS` says `no`
  for writable, and `UPDATE` through it is refused with "it reads a SELECT in FROM". What the view reads is what its
  queries read: `SHOW VIEWS` gives `t` for a view whose name reads `t`, and `DROP TABLE t` is refused while the view exists
  (`docs/views.md`, section 5).
- **Read threads.** The classification of a long read and the division of the scan among the read threads are those of the
  `SELECT` as a table that the tree has.
- **`EXPLAIN`** shows each use as it shows a `SELECT` as a table: "Full scan on s", and under it the plan of its query
  ("the SELECT as the table: ...").

### 3.4 Each use is run

A name that is used twice is run twice. That is the same as the statement written with the query in both places, and it is
what a query written twice would cost. It also means that **a name is not a stored result**: a query that gives a different
value each time it is run, such as one with `RANDOM_INT`, gives a different value in each use.

```sql
WITH r AS (SELECT RANDOM_INT(1, 1000000000) AS v)
SELECT a.v = b.v AS same FROM r a CROSS JOIN r b;      -- 0: the two uses are two runs
```

### 3.5 Measurements

`make bench-scan` (a million rows of `t`, `grp` from 0 to 9; milliseconds, one read thread and four, the smallest of five
runs; the figures vary by about a third from run to run on the machine that they were made on):

| Statement | 1 thread | 4 threads |
|---|---|---|
| `WITH s AS (SELECT grp, COUNT(*) ... GROUP BY grp) SELECT COUNT(*) FROM s WHERE c > 0` | 22 | 8 |
| the same written as `FROM (SELECT ...) AS s` | 23 | 8 |
| `s` used twice, in a join of `s` with itself | 49 | 19 |
| `s` used by a second name, and that name by the `SELECT` | 68 | 16 |

- A name costs what the `SELECT` as a table costs: the first two rows are one query, written two ways.
- A second use costs a second run, so two uses cost about twice one. For a grouping of a million rows that is another 20 to
  25 ms on one thread; for a query that is cheap, nothing that is seen.

## 4. Recursion

### 4.1 What it is

```sql
WITH RECURSIVE tree (id, name, depth) AS (
        SELECT id, name, 0 FROM e WHERE boss IS NULL                       -- the first rows
        UNION ALL
        SELECT e.id, e.name, tree.depth + 1                                -- run again
          FROM tree INNER JOIN e ON e.boss = tree.id)
SELECT name, depth FROM tree ORDER BY depth, name;
```

The part before `UNION` gives the first rows. The part after it is run again and again, and each time `tree` is **the rows that the
last run gave** (the first time: the first rows). The rows that each run gives are added to the answer, and the recursion ends
when a run gives no new row. The answer is all the rows together, and the query after the list reads them as it reads any
name. With `UNION` a row that the answer has already is left out, so a graph with a cycle ends (`UNION ALL` keeps every row,
and needs a condition in the part that is run again, like `WHERE n < 5`). The same form walks a tree downwards or upwards,
follows the edges of a graph and makes a series of numbers or days.

The columns of the answer are those of the first part, as for `UNION`: their names, and their types, which are the types of
the first values that are not `NULL`. A value of the part that is run again must be of that type: an `INT` in a `REAL`
column becomes a `REAL`, and any other type is refused ("the part of 't' after UNION gives TEXT in the column 'n', and the part
before it gives INT: make them the same (CAST in the first part)").

### 4.2 What the parts can be

A recursion is checked when it is parsed, and the checks are what keep the result well defined: the part that is run again is
run for the **new** rows only, which is the right answer only when each row of the answer comes from one row of the last run.

- The query of the name is a first part, `UNION` or `UNION ALL`, and a part that is run again. The first part can be a set
  operation (`a UNION b UNION ALL step`: the last part is the one that is run again) and cannot read the name.
- The part that is run again is **one `SELECT`** (not a set operation) that reads the name **once**, in `FROM` or in a `JOIN`, not
  in a sub-query, and not on the side of an outer join that can be `NULL` (`LEFT JOIN t` and `t RIGHT JOIN u`).
- It has no `DISTINCT`, `GROUP BY`, `HAVING`, aggregate, `ORDER BY`, `LIMIT` or `OFFSET`: they would be about the rows of one run,
  not of the whole. They are written in the query after the list, which reads all the rows. (An `ORDER BY` or `LIMIT` after the
  part that is run again is read as one of the whole recursion, and is refused for the same reason.)
- `WITH RECURSIVE` has one meaning for the whole list; a name of it that does not read itself is an ordinary name, and a name
  after a recursion uses it like any other (each use runs the recursion, as in section 3.4).

### 4.3 How it is run

The parser reads the query of the name, with the name known as the rows of its recursion, and makes the query into a set operation
that is marked as a recursion: its first part, the part that is run again, and in that part, in the place of the name, a
`SELECT *` that reads the rows of the last run (a `SELECT` as a table with the alias of the use, like every other name). A use of
the name after the list is a copy of the whole recursion, as a name is a copy of its query (section 3.1), and it is a `SELECT`
as a table: the planner, the contexts, the views and the read threads see nothing new.

The engine runs a recursion in `exec_recursive`:

1. The first part is run. Its rows are the answer so far, and the rows of the name for the first run.
2. While the last run gave a row: the part that is run again is run, with the name reading the rows of the last run; the rows it gives
   that the answer does not have (for `UNION`; all of them for `UNION ALL`) are added to the answer and are the rows of the
   name for the next run.
3. The answer is a table in memory, as for a `UNION`, and the rows of the query after the list are read from it.

A row keeps its context through the runs, as in a `UNION` (`docs/subqueries.md`, section 4): the rows of a table that the part reads
are joined to the rows of the name by the rule of a join, and the answer has the contexts of its rows.

### 4.4 Limits

- At most **10 000 runs** of the part that is run again. The message says which name it is and what to do ("the recursion of 'r' did
  not end within 10000 runs: UNION ALL needs a condition that stops it (or use UNION, which leaves out the rows that it has
  had)"). It is a fixed limit, not a setting.
- At most **1 000 000 rows** in the answer of a recursion, also fixed ("the recursion of 't' gave more than 1000000 rows: a condition that
  stops it is missing (or is not met)"). It is there for what has no other limit: the shell has no `memory-limit` and no time limit, and a
  recursion that doubles its rows in each run would take all the memory of the computer in 20 runs.
- The rows of the answer count against `memory-limit`, and the time against the time limit of the statement, both checked after each run: on
  a server a recursion that doubles its rows stops with the error of the memory limit, if that is lower than the limit of rows.
- The `SELECT` that reads the rows counts as one `SELECT`, and each use of the name counts the recursion again (section 3.2).
  `max-rows` is for the rows of the answer of the statement, not of the recursion.

### 4.5 Views, `EXPLAIN` and the shapes

A view keeps the text and is run first and read only, as a view with a name of `WITH` is (section 3.3); `CREATE VIEW` checks the
recursion by working out the columns of the first part and checking the part that is run again with those. `EXPLAIN` shows the plan of
the first part, a line `RECURSIVE UNION` (or `RECURSIVE UNION ALL`) and the plan of the part that is run again, where the name is
read as a scan of the rows of the last run.

### 4.6 Measurements

`make bench-scan` (a million rows of `t`; milliseconds, one read thread, the smallest of five runs;
`SUNSET_BENCH_ONLY=RECURSIVE` runs these two):

| Statement | Time |
|---|---|
| a counter of 10 000 numbers: `... SELECT n + 1 FROM c WHERE n < 10000`, then `SUM(n)` | 10.8 |
| a chain of 20 runs by the key of `t`: `FROM w INNER JOIN t ON t.id = w.id * 2` | 0.1 |
| the same chain with `FROM t INNER JOIN w ON ...` | 1584 |

- A run costs what the `SELECT` of the part costs, and about a microsecond more: the 10 000 runs of the counter take 10.8 ms.
- **Write the name first in `FROM`.** A join reads the table that is first in `FROM` and looks in the index of the table that is
  second, and a run gives few rows (the rows that are new), so the name belongs first: then the rows of the last run are
  looked up in the table by its index. With the table first, each run reads the whole table to find the few rows: the same chain
  takes 1584 ms for its 20 runs. This is how a join of a big table with a small one is planned (`docs/joins.md`), not something
  that a recursion adds.

## 5. Decisions

| Question | Decision | Why |
|---|---|---|
| What a name is | a name for a query, put in the tree as a `SELECT` as a table where it is used | everything after the parser stays as it is: planner, contexts, views, read threads and the limits are already right for a `SELECT` as a table |
| Where the work is done | in the parser, once per use, with a copy of the query | no new kind of table, and no change in the engine that could differ from what a user would write by hand |
| Names that use each other | a name is known after it and in the names that come after it, not in its own query | the order of the list is the order of meaning; a name that hides the table that it reads is useful and needs no rule |
| Recursion | `WITH RECURSIVE`: a first part, `UNION` or `UNION ALL`, and a part that is run again for the rows that the last run gave | the form that SQL has, and the one that walks trees and graphs and makes series; run by a loop of its own in the engine, with everything else as for a `SELECT` as a table |
| What the part that is run again can be | one `SELECT` that reads the name once in `FROM` or `JOIN`, not on the `NULL` side of an outer join, without `DISTINCT`, `GROUP BY`, aggregates, `ORDER BY`, `LIMIT` | run for the new rows only, so each row of the answer must come from one row of the last run; the rest is for the query after the list, which reads all the rows |
| The limits of a recursion | 10 000 runs and 1 000 000 rows, fixed; the rows also against `memory-limit` and the time against the time limit | a recursion that does not end must stop with a message, and the shell has no memory limit or time limit to do it; no new setting |
| A column list after the name | the names are the aliases of the columns of the first `SELECT`, which must write its columns one by one | the form that other systems write (`WITH RECURSIVE t (n) AS ...`); the aliases are made when it is parsed, so nothing after the parser changes, and the `ORDER BY` of that `SELECT` still reads the columns by their own names |
| A name of `RECURSIVE` that does not read itself | an ordinary name | as SQL has it: `RECURSIVE` is for the list |
| Where a list can be | before a query: a statement, after `EXPLAIN`, in `INSERT ... SELECT`, in a view, in parentheses; not before a write and not after `UNION` | what SQL allows for queries, and what a name can mean: a table to read |
| Names that are not used | read for the syntax, not run | there is nothing to run; the names of tables are checked when the query runs |
| Limits | the `SELECT`s and the levels of sub-queries of a name count each time it is used, counted before the copy is made | the work of a statement is the tree that is run, and a chain of names that use each other twice must stop before it is made |
| Running a name more than once | each use is a run | measured: a second use costs a second run, which for a grouping of a million rows is about 20 ms; a result that is kept and shared is a second kind of table, and a name with `RANDOM_INT` would then be one value in every use |
| Names in `EXPLAIN` | the table that the name stands for, and the plan of its query | the plan is that of what is run |
| Views | the text is kept as written; the view is run first and is read only | a view with a `SELECT` as a table is read only; the same view written with `WITH` is not different |
| Running a recursion more than once | each use runs the recursion | the same as for a name (section 3.4) |

## 6. Not included

- A recursion that reads the name more than once, in a sub-query or on the `NULL` side of an outer join, mutual recursion (two
  names that read each other) and a recursion with `DISTINCT`, an aggregate or `LIMIT` in the part that is run again: each
  is refused with a message that says why (section 4.2).
- `SEARCH` and `CYCLE` clauses, and a setting for the number of runs or of rows.
- A column list for a query whose first part is `*`, or for names of a query whose columns are not written one by one.
- `WITH` before `UPDATE`, `DELETE` and `INSERT ... VALUES`, and a name as the table that a write changes.
- Running a name once and sharing the rows between its uses. The two uses of a name are two runs (section 3.4).
- A name offered by Tab as a table: the names of `WITH` are written by the user, as the names of aliases are. Tab offers
  `WITH`, the keywords of the list (`AS`, then `SELECT` or `WITH` inside the parentheses, and the query after the list), and
  the tables and columns of the queries.
- `MATERIALIZED` and `NOT MATERIALIZED`.

## 7. Tests

- `test_with` in `tests/test_parser.c`: the tree of a name (a `SELECT` as a table with the alias of the use, or its own name,
  and a copy for each use); names that use the names before them and not their own; `WITH` in a sub-query, in `IN`, in
  `EXISTS`, in `FROM (...)`, after `EXPLAIN`, in `INSERT ... SELECT`, in a view with `WITH CHECK OPTION`, and over a set
  operation; the parameter; each refusal of section 2.3; and the limits of section 3.2: the 32 `SELECT`s counted for each use,
  a chain of 40 names that use the one before them twice, and the levels of sub-queries.
- `test_with` in `tests/test_engine.c` compares each statement with the same statement written with `(SELECT ...) AS t` in
  the place of the name: a name used once, in a join with itself, by a name that comes after it, in `IN`, in `NOT EXISTS` that uses the
  outer row, as a value for each row, with a set operation and `ORDER BY` and `LIMIT` for the whole, a name that is also a
  table, the alias rule, a `WITH` in a `SELECT` as a table, in `INSERT ... SELECT` and in a view, a parameter used twice,
  `EXPLAIN`, and the errors of a name's query.
- `test_recursive` in `tests/test_engine.c`: a counter; a tree walked down and a list of bosses walked up; `UNION` on a graph with a
  cycle (it ends) and `UNION ALL` on the same graph (the limit of runs, with its message); text that grows; an `INT` in a `REAL`
  column and the refusal of another type; a different number of columns; a recursion used twice and by a name after it; a recursion
  in a sub-query of a recursion; a list of columns for a name that is not recursive; a view with a recursion (read only, and
  its table cannot be dropped); `EXPLAIN`; and a recursion that doubles its rows against `memory-limit`.
- `test_with` in `tests/test_parser.c` also has the tree of a recursion (the marked set operation, the rows that are read), the lists
  of columns, and each refusal of section 4.2.
- `test_grammar` tries every word offered after `WITH`, after the list and inside it against the parser (and checks that
  `WITH` is not offered after `UNION`, after the list, after a condition or after `WITH RECURSIVE`); the whole statements of
  the test are looked at word by word.
- `bench_scan` has the four statements of section 3.5 and the two of section 4.6.
