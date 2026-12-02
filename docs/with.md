# WITH: names for queries

This document describes `WITH` in Sunset: a name given to a query at the head of a statement, which the statement then uses
like a table. It describes the statement and where a name is known, how the parser puts the query in the place of the name
and what that means for the limits, for contexts, for views and for speed, and what the form leaves out. It ends with the
decisions, what was left out and how it is tested.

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

## 2. The statement

### 2.1 The list and the query after it

```
WITH name AS (query) [, name AS (query)] ...  query
```

- Each **query** is a `SELECT`, a set operation or a query in parentheses (`docs/subqueries.md`, section 2.4), and may have
  its own `WITH`. The query after the list is the one that the list is for, with its `ORDER BY`, `LIMIT` and `FORMAT`; a
  `UNION` after the list is part of it, so the names are known in every part.
- A **name** is written as a table name, and is not a reserved word. It is given once in a list: `WITH t AS (...), t AS
  (...)` is refused ("the name 't' is given twice in WITH").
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
  in the query of the name and the name after it. That is how a table is given another meaning for one statement, and it
  is also the reason for the next rule: there is no `WITH RECURSIVE`, which would be a name that is known in its own query
  (section 5).
- A name **hides a table or a view** of the same name, in the places where it is known.
- A name has the alias that it is given, or its own name: `FROM t x` names its columns `x.id`; `FROM t` names them `t.id`.
  As for every table with an alias, `t.id` is then not a column of the statement (`docs/subqueries.md`, section 2.2).
- A **parameter** `?` in the query of a name is bound by the value given for it, in every place where the name is used.
- A name that **is not used** is read for its syntax and then dropped: it is not run, so an unknown table in it is not
  found.

### 2.3 What is refused

| Written | Answer |
|---|---|
| `WITH RECURSIVE ...` | "WITH RECURSIVE is not supported: a name of WITH can be used after it, and in the names that come after it, not in its own query" |
| `WITH t (a, b) AS (...)` | "a list of columns after the name 't' in WITH is not supported: name the columns in its SELECT with AS" |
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

## 4. Decisions

| Question | Decision | Why |
|---|---|---|
| What a name is | a name for a query, put in the tree as a `SELECT` as a table where it is used | everything after the parser stays as it is: planner, contexts, views, read threads and the limits are already right for a `SELECT` as a table |
| Where the work is done | in the parser, once per use, with a copy of the query | no new kind of table, and no change in the engine that could differ from what a user would write by hand |
| Names that use each other | a name is known after it and in the names that come after it, not in its own query | the order of the list is the order of meaning; a name that hides the table that it reads is useful and needs no rule |
| Recursion | not supported; `WITH RECURSIVE` says so | a recursive query is a loop that needs a limit and its own memory rules; the form without it is the one that is needed first |
| A column list after the name | not supported; the columns are named with `AS` in the query | the names of the columns of a query are decided in several places, and a list that renames them after the parse would change what `ORDER BY` of the query means when a name is also the name of a column |
| Where a list can be | before a query: a statement, after `EXPLAIN`, in `INSERT ... SELECT`, in a view, in parentheses; not before a write and not after `UNION` | what SQL allows for queries, and what a name can mean: a table to read |
| Names that are not used | read for the syntax, not run | there is nothing to run; the names of tables are checked when the query runs |
| Limits | the `SELECT`s and the levels of sub-queries of a name count each time it is used, counted before the copy is made | the work of a statement is the tree that is run, and a chain of names that use each other twice must stop before it is made |
| Running a name more than once | each use is a run | measured: a second use costs a second run, which for a grouping of a million rows is about 20 ms; a result that is kept and shared is a second kind of table, and a name with `RANDOM_INT` would then be one value in every use |
| Names in `EXPLAIN` | the table that the name stands for, and the plan of its query | the plan is that of what is run |
| Views | the text is kept as written; the view is run first and is read only | a view with a `SELECT` as a table is read only; the same view written with `WITH` is not different |

## 5. Not included

- `WITH RECURSIVE`: a name that is known in its own query. It is refused with a message that says so.
- A column list after the name (`WITH t (a, b) AS ...`).
- `WITH` before `UPDATE`, `DELETE` and `INSERT ... VALUES`, and a name as the table that a write changes.
- Running a name once and sharing the rows between its uses. The two uses of a name are two runs (section 3.4).
- A name offered by Tab as a table: the names of `WITH` are written by the user, as the names of aliases are. Tab offers
  `WITH`, the keywords of the list (`AS`, then `SELECT` or `WITH` inside the parentheses, and the query after the list), and
  the tables and columns of the queries.
- `MATERIALIZED` and `NOT MATERIALIZED`.

## 6. Tests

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
- `test_grammar` tries every word offered after `WITH`, after the list and inside it against the parser (and checks that
  `WITH` is not offered after `UNION`, after the list, after a condition or after `WITH RECURSIVE`); the whole statements of
  the test are looked at word by word.
- `bench_scan` has the four statements of section 3.5.
