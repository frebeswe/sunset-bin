# Views

This document describes views in Sunset: what a view is and is not, the statements that make, change, drop and
read views, what a view means when it is read (the context of the reader, views of views, the types of its
columns), the two ways in which a view is run (merged into the statement, or run first into a table in memory),
how the changes to what a view reads are checked, how views are stored, and how they appear in Sunset Studio, Tab
and help. Writing through a view is described in `docs/writable-views.md`. The document ends with the decisions,
what was left out and how it is tested.

## 1. What a view is

A **view** is a name for a `SELECT`. It has no rows of its own: every time it is read, its `SELECT` is run, in the
context of the session that reads it. A table, a lookup list and a view are the three things that can stand after
`FROM`; they are the *relations* of a database and share one set of names.

A view is useful as:

- a name for a question that is asked often (`open_orders`, `customers_in_gothenburg`), for people and programs,
  so that the statement is written once;
- a set of columns with names, computed columns among them (`price * qty AS amount`), in a fixed order;
- a name for a join, a grouping or a `UNION`;
- a way to write the rows of a table that meet a condition (`docs/writable-views.md`).

A view is **not a way to give or keep back rights.** What a session may see is decided by its context
(`docs/contexts.md`), and a view is read in the context of the one who reads it, so it shows exactly what the same
`SELECT` would show that session. There are no grants on views.

## 2. The statements

```sql
CREATE VIEW open_orders AS SELECT id, customer, qty * price AS amount FROM orders WHERE status = 'OPEN';
CREATE VIEW IF NOT EXISTS open_orders AS SELECT ...;
ALTER VIEW open_orders AS SELECT id, customer FROM orders WHERE status = 'OPEN' ORDER BY id;
ALTER VIEW open_orders RENAME TO unshipped;
DROP VIEW [IF EXISTS] unshipped;

SELECT * FROM open_orders WHERE amount > 1000 ORDER BY amount DESC LIMIT 10;
SHOW VIEWS;               -- view, reads from, columns, and whether it is valid
DESCRIBE open_orders;     -- the columns of the view, as for a table
```

- **Who:** `CREATE VIEW`, `ALTER VIEW` and `DROP VIEW` are for the administrator, like the other statements that
  define things (`CREATE TABLE`, `CREATE LIST`). Every session can read a view, and run `SHOW VIEWS` and
  `DESCRIBE` on it.
- **The `SELECT` of a view** is any query of the language that reads from something: a table, a list, another
  view, a join, a grouping, sub-queries, a `SELECT` as a table, `UNION`, `INTERSECT` and `EXCEPT`. It cannot have a
  `?` (a view has no parameters) or `IN CONTEXT` (a view is read in the context of the reader), and a `SELECT`
  without `FROM` is refused. A view can end in `WITH CHECK OPTION` (`docs/writable-views.md`). The text is at most
  8 192 bytes.
- **Columns:** the names of the items. `AS` gives one, and a plain column keeps its name. An expression without a
  name is refused when the view is made (`price * qty` needs `AS`), and so is `COUNT(*)` without `AS`, and two
  columns with the same name, so that every column of a view can be named in the `SELECT` that reads it.
- **`SELECT *` in a view** is `*` when the view is read, not when it is made: a column that is added to the table is
  in the view. A view that names its columns is not changed by that.
- **Reading a view** is a `SELECT` like any other: `WHERE`, `ORDER BY`, `LIMIT`, `OFFSET`, `COUNT(*)`, joins,
  grouping and sub-queries. `IN CONTEXT` is for lists and is refused for a view.
- **Writing through a view:** `INSERT`, `UPDATE` and `DELETE` through a view of one table are run as the same
  statements on the table (`docs/writable-views.md`); a view that cannot be written says why. `LOCK` and `MOVE` name
  a table, and for a view they say "'v' is a view, not a table".
- **Names:** a view cannot have the name of a table or a list, and a table or a list cannot have the name of a view.

## 3. What a view means

- **It is worked out at every reading.** Nothing is stored but the definition. `NOW`, `RANDOM` and the other values
  that sunset makes are those of the statement that reads.
- **It is read in the context of the reader.** The rows of the tables are those that the session sees, and the lists
  are those of its context. A view does not change which rows exist; it is a window on the same ones.
- **`ROW_CONTEXT`** (for the administrator): in the `SELECT` of a view it is the context of the row that the view
  reads. Read through a view, a plain `row_context` is the context of the row of the table at the bottom when the
  view is merged; when the view is run first (section 4), its rows keep the context that they had: the row of one
  table, the joined row of a join, and none (NULL) for a group (`docs/subqueries.md`, section 4).
- **A view of a view** is allowed, at most 8 deep. A cycle cannot be made: `ALTER VIEW v AS SELECT ... FROM w` is
  refused when `w` reads `v`, directly or through others.
- **A view over a list** is allowed, and is read as the list is: the values of the context of the reader.
- **The columns and their types.** A plain column of a table keeps its type. A computed column gets the type that
  its expression has when that is certain (`expr_static_type` in `src/expr.c`): a literal has its own; a comparison,
  `AND`, `OR`, `NOT` and `IS NULL` give an `INT`; `+ - * / %` of two `INT`s is an `INT`, and with a `REAL` a `REAL`;
  a `DATE` plus or minus days or an `INTERVAL` is a `DATE`, and a `DATE` minus a `DATE` a `REAL` (the days between);
  a value that sunset makes (`TODAY`, `RANDOM`, `GUID`) has the type that it gives; a function has the type of its
  answer (`docs/functions.md`); a column of a `UNION` has a type when every part gives it the same one. Where the type
  is not known (a text that may be a date), the column has none and `DESCRIBE` shows it blank. The types are for
  `DESCRIBE` and Sunset Studio; the rows of a view carry their values as any `SELECT` does.

## 4. How a view is run

A `SELECT` from a view is run in one of two ways.

**Merged.** A view of one table (or of a view that is merged in its turn), without a `LIMIT` or `OFFSET`, is the
same as the outer statement written over what the view reads. The names of the view's columns in the outer `WHERE`,
`ORDER BY` and select list are replaced by the expressions that the view has for them, the `WHERE` of the view is
added to the outer one with `AND`, and the rows come in the order of the outer `ORDER BY`, then that of the view,
then the order of the rows. A view of a view is merged one step at a time, down to the table (`merge_view_select`,
`merge_one_view` in `src/engine.c`). The planner then sees the table: an index is used, a long scan is divided
among the read threads, and a row asked for by its key is found at once. `EXPLAIN` shows the plan of the table.

**Run first.** Otherwise the `SELECT` of the view is run by itself, its answer is made into a table in memory (no
file, no index), and the outer `SELECT` runs over that table with the same code as any `SELECT`. A view is run first
when:

- it has a `LIMIT` or `OFFSET` (its rows are cut before the outer `WHERE` sees them);
- it groups (`GROUP BY`, `HAVING`, an aggregate, `DISTINCT`, `COUNT(*)`), joins, has a set operation or a `SELECT`
  as a table;
- it reads a lookup list;
- it has a value that is new each time it is asked for (`RANDOM`, `GUID`), which must not be copied into a second
  place;
- the outer statement names something that is not a column of the view (the view run first then says what is
  wrong, in the same words);
- the merged statement would be deeper than the language allows.

Both ways give the same rows in the same order. One difference is deliberate: an expression that fails for a row
that the outer `WHERE` leaves out (`amount / (id - 7)` where the view's own `WHERE` does not leave row 7 out) can
fail when the view is run first and not when it is merged, since a merged view works out the expression for fewer
rows.

**Long reads.** A statement over a view is classified (short, long read, change) by the cost of the merged
statement, or, for a view that is run first, by a scan of the table at the bottom of it (`view_base_table`), so
that a large view runs on a read thread like the table under it. The catalog of views is only read while a read
runs; `CREATE VIEW` and the other changes of definitions wait for the reads as every change does.

**Limits.** At most 8 levels of views. A view that is run first counts its table in memory against
`memory-limit`, as any answer does; `max-rows` is for the rows of the outer answer.

### 4.1 Measurements

`make bench-scan`, a table of a million rows, 1 / 4 read threads, milliseconds. The view `tv` is
`SELECT id, grp, n, val FROM t`, and `tw` is `SELECT id, val FROM t WHERE n < 10`.

| Statement | Table | View, run first | View, merged |
|---|---|---|---|
| `WHERE id = 500000` | 0.0 | 237.2 / 166.1 | 0.0 / 0.0 |
| `COUNT(*) WHERE n > 50` | 26.9 / 9.2 | 217.7 / 168.9 | 23.9 / 6.6 |
| `id, val WHERE n = 3` (1 %) | 40.6 / 9.5 | 232.2 / 155.4 | 26.6 / 8.5 |
| `ORDER BY val LIMIT 10` | 15.0 / 4.0 | 226.0 / 159.1 | 12.7 / 6.5 |
| `tw`: `COUNT(*)` | | 56.6 / 24.6 | 25.0 / 7.0 |
| `tw`: `WHERE id = 77` | | 69.1 / 26.6 | 0.0 / 0.0 |

A view that is run first makes all of its rows before the outer `WHERE` is looked at, so a row asked for by its key
costs a scan of the table, and everything else 5 to 10 times that. A merged view costs what the same statement over
the table costs. This is why views are merged whenever the answer is the same.

## 5. Changes to what a view reads

A view is a text, and it is only known to be right when it is read. So that a view never breaks without anybody
being told, the statements that change what a view reads are checked against the views:

- `DROP TABLE t`, `DROP LIST l` and `DROP VIEW v` are refused when a view reads it, and the error names the views:
  "the table 't' is read by the views open_orders, late_orders: drop them first".
- `ALTER TABLE t RENAME TO u`, `ALTER LIST l RENAME TO m` and `ALTER VIEW v RENAME TO w` are refused for the same
  reason. The text of a view is not rewritten: a new name for what it reads is a change of its definition, made with
  `ALTER VIEW ... AS`.
- `ALTER TABLE t DROP COLUMN c` and `RENAME COLUMN c` are refused when a view names the column `c` of `t`: the
  definition is bound against the table as it would be, and the change is refused if that fails. `ADD COLUMN`,
  `MOVE COLUMN`, a changed type and `NOT NULL` do not break a view.
- `DROP DATABASE` and `ALTER DATABASE ... RENAME TO` take the views with them.
- A view that is found broken anyway (a database edited by hand, a definition that a newer version of the language
  no longer reads) is read with the error "the view 'v' is not valid: ...". It can be dropped, and `SHOW VIEWS` says
  which views are not valid. An error that is a refusal (a client reads a view that has `ROW_CONTEXT`) is given as it
  is, not as "not valid".

## 6. Storage

The views of a database are in its `catalog`, after the tables and the lists, written the same way after every
change: a temporary file, fsync, rename. The views in memory are copied first, so a failure puts them back. There is
one line for each view, `view NAME TEXT`: the name, a space, and the text of the `SELECT` as it was written (the
words as the user wrote them, the blanks as they are; a backslash, newline, return or tab in it is written as `\\`,
`\n`, `\r` and `\t`). A catalog without such lines has no views. A database of the older layout had them in a file
`views` (a tab after the name); it is read once and moved into the catalog (`docs/storage.md`, section 3.3).

The catalog is read when the database is opened, and the text of a view is parsed when the view is read. A text that
does not parse makes that view not valid, never the database unreadable.

In memory, `ViewCatalog` (`src/views.c`) keeps each view's text and its parsed `SELECT`, which a reading copies
(`stmt_clone`), since a statement is bound anew for each use.

## 7. Sunset Studio, Tab and help

- **The box Views** of Sunset Studio lists the views as chips, next to *Tables* and *Lists*. A chip writes a `SELECT`
  of the view in the SQL editor (`docs/joins.md`, section 6). The answer is paged as a table's is; its cells are
  edited only when the view can be written (`docs/writable-views.md`).
- **+ New view** (the administrator) opens the tab *Definition* with a field for the name and one for the `SELECT`;
  *Check* binds it without making it and shows the columns that it would have, and the tab *DDL info* has
  `CREATE VIEW v AS SELECT ...;`. The cog of a view opens the same tab, to change its `SELECT` (`ALTER VIEW ... AS`),
  its name, or drop it.
- **Tab** offers the views after `FROM` and `JOIN`, the columns of a view after `WHERE`, `ORDER BY` and in the select
  list, `AS` after `CREATE VIEW v`, and the words of a `SELECT` after `AS`.
- **Help**: the statements of section 2, the rules of section 5 and what a view is not, in the shell (`help views`),
  Sunset Studio, both help pages and the README.

## 8. Decisions

| Question | Decision | Why |
|---|---|---|
| How a view is run | merged into the statement whenever that gives the same answer, otherwise run first into a table in memory | running first is correct for everything with little code; merging was added because the measurement (4.1) showed a view costing a scan where the table cost nothing |
| `SELECT *` in a view | `*` at the time of reading | the view follows the table; a view that wants fixed columns names them |
| How a view is changed | `ALTER VIEW v AS SELECT ...` and `ALTER VIEW v RENAME TO w`; no `CREATE OR REPLACE` | as for lists and tables, one statement changes |
| Who defines and changes views | the administrator only | a view is a definition for everybody, as a table is |
| A change to something that a view reads | refused, naming the views | nothing breaks without a word; no cascade that drops views by itself |
| Views of views | allowed, 8 deep, cycles refused | a view is a relation like the others; the limit is a protection |
| Where a view is stored | the `catalog` of the database | a view is structure like a table; one file to copy, and one write when a change touches a view and a table |
| The text of the definition | kept as it was written | the user sees what was written; the parsed form is made from it |
| The types of the columns | the type where it is certain, blank otherwise | a small function over the expression, and no new rules for values |
| Rights | none on views; the contexts decide what is seen | a second system of rights would contradict the contexts |

## 9. Not included

- Materialised views (a stored answer that is refreshed) and indexes on a view.
- Grants on views, and views as a way to give access: the contexts do that.
- Parameters (`CREATE VIEW v (x) AS ...`) and views that take a context (`IN CONTEXT` in a view).
- Rewriting the text of a view when something that it reads is renamed: such a rename is refused instead.
- Merging a view that joins, groups or has a set operation into the statement that reads it.

## 10. Tests

- `test_views` (`tests/test_views.c`) tests the catalog: make, replace, rename, drop, save, load, a text that does not
  parse, and a file written by hand with a torn last line.
- `test_parser` and `test_grammar` cover the statements and every word that Tab offers for them.
- `test_views_sql` (in `tests/test_engine.c`) compares `SELECT ... FROM v ...` with the same statement written over
  the table, for a set of views and outer statements; checks every refusal of section 2 and section 5 (the message
  names the views); a database whose catalog has a view over a table that is not there; and compares the merged and the
  run-first way on 28 statements (`sunset_set_view_merge(s, false)` runs every view first) together with the plans of
  the merged statements.
- `test_views_in_contexts` (in `tests/test_contexts.c`) reads views as the administrator and as clients in several
  contexts, and `ROW_CONTEXT` through views.
- The browser test makes a view in the panel, reads it, changes it, renames it and drops it, and reads a view of a
  list with paging.
- The crash test crashes in the middle of changes to the catalog, which has the views.
- The tests were checked by breaking the merge on purpose in two ways; both were caught.
