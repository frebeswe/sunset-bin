# Writable views

This document describes how rows are written through a view: which views can be written, how `INSERT`, `UPDATE`
and `DELETE` through a view are run, `WITH CHECK OPTION`, how contexts, rights and locks apply, `ROW_CONTEXT`
through a view, and how Sunset Studio edits the rows of a view in its grid. Views themselves are described in
`docs/views.md`. The document ends with the decisions, what was left out and how it is tested.

## 1. Purpose and scope

A view gives a name to a part of a table: the open orders, the columns that a form needs. Without writable views a
user reads the part through the name and has to write it through another one, repeating the view's condition:

```sql
SELECT id, customer FROM open_orders WHERE id = 7;
UPDATE orders SET customer = 'ACME' WHERE id = 7 AND status = 'OPEN';   -- the WHERE of the view again
```

Through a writable view the second statement is `UPDATE open_orders SET customer = 'ACME' WHERE id = 7;`. The
condition `status = 'OPEN'` belongs to the view; it does not have to be repeated and cannot be forgotten, so a
change never reaches an order that the view does not show.

A writable view is **not** a way to give access: the contexts do that, and a view adds no rights. A session that may
write the table may write the view, and one that may not, may not. Nor is it a way to change several tables with one
statement: a writable view is a view of **one table**, and a statement through it is a statement on that table.

## 2. Which views can be written

A view can be written when a row of the view is one row of one table, so that "the row" is unambiguous:

- it reads **a table**, or a **view that can be written** (followed down to the table, at most 8 levels, as for
  reads);
- it has **no `LIMIT` or `OFFSET`** (which rows are "the first ten" changes with every write);
- it has **at least one plain column**, a column of what it reads, with or without `AS` to give it another name;
- it does not group (`GROUP BY`, an aggregate, `DISTINCT`), join, have a set operation or read a `SELECT` in
  `FROM`;
- it does not read a lookup list (`ALTER LIST` changes a list), and it is valid.

`ORDER BY` in the view does not matter for a write. A sub-query in the `WHERE` of the view does not stop it from
being written (`docs/subqueries.md`, section 5).

A **computed column** (`qty * price AS amount`) can be read and used in the `WHERE` of a write, but not written:
`UPDATE v SET amount = 1` is refused ("the column 'amount' of the view 'v' is computed from qty * price: it cannot
be written"). A view with computed columns can still be written in its plain columns. `INSERT INTO v VALUES (...)`
without a list of columns is refused when the view has a computed column, since the values would have no place to
go: the columns are named instead.

`SHOW VIEWS` has a column **writable** (`yes`, `yes, check` or `no`), and a refusal says why: "the view 'recent'
cannot be written: it has a LIMIT or OFFSET: which rows are in it changes with every write".

## 3. What the statements do

The engine does not run a write in the view. It **rewrites** the statement to the table at the bottom, as a read is
merged (`docs/views.md`, section 4), and runs that (`rewrite_through_views` in `src/engine.c`):

| Statement through the view | Is the statement on the table |
|---|---|
| `DELETE FROM v WHERE w` | `DELETE FROM t WHERE (the WHERE of the view) AND w'` |
| `UPDATE v SET c = e WHERE w` | `UPDATE t SET c' = e' WHERE (the WHERE of the view) AND w'` |
| `INSERT INTO v (a, b) VALUES (...)` | `INSERT INTO t (a', b') VALUES (...)`, with the check of section 4 |
| `INSERT INTO v (a, b) SELECT ...` | the same with the `SELECT` |

Here `w'` and `e'` are `w` and `e` with every column of the view replaced by what it is in the table (a plain column
by its column, a computed column by its expression, as `expr_through_view` does for merged reads), and `c'` is the
column of the table that `c` is.

What follows from running the statement on the table needs no rule of its own:

- **The answer** is that of the statement on the table: `UPDATE 3`, `DELETE 2`, `INSERT 1`, and the `cascade:`
  detail of a delete.
- **The columns of the table that the view does not have** get their `DEFAULT` in an `INSERT`, as when an `INSERT`
  names only some columns. A `NOT NULL` column without a default is refused by the table, with the table's message.
- **The checks of the table** (keys, unique indexes, lookup lists, `ON UPDATE` rules, foreign keys, the length of
  `CHAR(n)`) are made as for any statement on the table.
- **A row that the view does not show** is not touched by `UPDATE` and `DELETE`, since the `WHERE` of the view is in
  the statement. An `INSERT` can make one; see section 4.
- **`EXPLAIN`** shows the plan of the statement on the table.
- **A parameter** (`?`) is put in its place before the rewrite, as for any statement.

The rewrite is made once for a statement, and the statement on the table is what costs, with its indexes and its
divided search for the rows to change; a write through a view costs what the same write on the table costs.

## 4. WITH CHECK OPTION

A view whose `WHERE` is `status = 'OPEN'` can be given a row with `status = 'DONE'`, or can have a row changed so that
it has it. The row is then in the table and no longer in the view. SQL has a name for the wish that this does not
happen:

```sql
CREATE VIEW open_orders AS SELECT id, customer, status FROM orders WHERE status = 'OPEN' WITH CHECK OPTION;
```

- **With it**, an `INSERT` or `UPDATE` through the view is refused if a new or changed row is not in the view: "the
  row would not be in the view 'open_orders': it must have status = 'OPEN'", and nothing is changed (a statement is
  all or nothing).
- **Without it** (the default), the row is made or changed, and is gone from the view. This is what the SQL standard
  does, and it is also the way to close an order through the view:
  `UPDATE open_orders SET status = 'DONE' WHERE id = 7`.
- **It is cascaded**, as the standard says and most databases do: the check of a view with the option includes the
  `WHERE` of every view below it, whether they have the option or not.

The check is a condition on the **new row**, made after its values are known and before the change is made: `INSERT`
and `UPDATE` take a condition (`Stmt.check`, made by the rewrite and never written by a user) that every new row must
meet, on the columns of the table. In a transaction, the check is made again at `COMMIT` on the row as all the
changes make it (`docs/transactions.md`, section 4).

The option is the end of the text of the view, so the `view` line of the catalog keeps its form: when the text is read again
(`parse_view_text`), `... WITH CHECK OPTION` sets a flag on the `SELECT`. `WITH` and `OPTION` are not reserved words: a
column may still be called `option` or `with`.

## 5. Contexts, rights and locks

- **The context of a write through a view is the context of the writer**, as the context of a read is that of the
  reader. The rows of other contexts are not seen, so they cannot be matched: the same as a statement on the table.
- **The rules of the table are the rules of the view.** A write needs the right to write, and for a shared table the
  rights for its context, as for the table; the rows of a shared table that belong to a higher context are read only.
  There are no grants on views.
- **Cell locks** (`docs/contexts.md`): the statement on the table takes and waits for the cell locks that it would take
  itself, so a view is not a way past a lock.
- **`LOCK`, `UNLOCK` and `SHOW LOCKS` through a view** are rewritten as the writes are: the `WHERE` of the view is
  added, the columns are named as in the table, and **the answer is given in the names of the view** (`row_id`, the
  columns of the key and the locked columns are called what the view calls them). `SHOW LOCKS v` is the locks of the
  table on the rows that the view shows and the columns that it has. The locks are the table's: a session that locks
  through the view and one that locks through the table see and wait for each other.
- **`MOVE` through a view is refused** ("'v' is a view, not a table"): it moves rows between contexts, which is not
  what a view is for.
- **`DROP` and `RENAME` of what a view reads** are refused as for any view (`docs/views.md`, section 5).

## 6. ROW_CONTEXT through a view

The administrator finds a row by its key and its context, since the same key can be in several contexts. Outside the
`SELECT` of a view, **`ROW_CONTEXT` is the context of the row of the table at the bottom**, in a `SELECT`, in the
`WHERE` of a write and in the `WHERE` of a lock, as `row_context AS ctx` inside the view would be. For a merged view
this is what the merged statement gives. A view that is run first keeps the contexts of its rows
(`docs/subqueries.md`, section 4), so it gives the same, and how a view is run never changes the answer. A client is
refused `ROW_CONTEXT`, through a view as everywhere.

## 7. Sunset Studio

The grid of Sunset Studio edits a table this way: a click on a cell locks it (`LOCK t (col) WHERE key`) and reads the
value that is locked, and `UPDATE t SET col = ? WHERE key` saves it and lets go; **New row** is an `INSERT`, **Delete**
a `DELETE`, and the rows are found by the primary key (and, for the administrator, by `ROW_CONTEXT`). The same grid
edits a view of one table:

- **`DESCRIBE v`** gives, for a plain column of a writable view, what the table says about the column it is (nullable,
  key, default, on update, list, references), and for a computed column its type. For a view only, it has one more
  column, **`writable`** (`yes` or `no` for each column); the `DESCRIBE` of a table is unchanged (`describe_view`,
  `relation_origins` in `src/engine.c`).
- **When `SHOW VIEWS` says that a view can be written** and the columns of the table's primary key are among its plain
  columns, the grid edits it as a table: the statements name the view, a row is found by the key (and `row_context`),
  and **New row** and **Delete** are statements on the view. A computed column is not opened for editing.
- **A view that cannot be written, or does not show the key,** is drawn read only, with a note: "This view does not
  show the primary key of orders, so its rows cannot be changed".

## 8. The language, Tab and help

- `INSERT INTO`, `UPDATE`, `DELETE FROM`, `LOCK`, `UNLOCK` and `SHOW LOCKS` accept the name of a view, and Tab offers
  views there. A view that cannot be written is refused by the engine with the reason, not by the grammar.
- `CREATE VIEW` and `ALTER VIEW ... AS` accept `WITH CHECK OPTION` after the `SELECT`.
- Help: a part on writing through views in the shell (`help views`), Sunset Studio, both help pages and the README.

## 9. Decisions

| Question | Decision | Why |
|---|---|---|
| Which views can be written | one table at the bottom, no `LIMIT` or `OFFSET`, at least one plain column, no grouping, join, set operation or list; views over views followed down | "a row of the view is a row of the table" is the one rule that needs no exceptions explained |
| How a write is run | rewritten to a statement on the table, which is run | the table's checks, locks, plans and messages are used as they are |
| `WITH CHECK OPTION` | the standard's: off by default, cascaded, part of the text of the view | what users of other databases know; without it a view can close an order; no new file format |
| Computed columns | read, and usable in a `WHERE`, but not written; no `INSERT` without a list of columns when there are any | a value cannot be put back into `qty * price`; the refusal names the column and the expression |
| Columns that the view does not have | the `DEFAULT` of the table, or the table's refusal | the same as an `INSERT` that names some columns |
| Rights and contexts | exactly those of the table; no grants on views | the contexts are the access control, and a second place would have to be kept the same |
| `LOCK`, `UNLOCK` and `SHOW LOCKS` through a view | allowed, rewritten to the table, the answer in the names of the view | the editor of Sunset Studio is built on locks; without them a view would be edited with no protection against a second editor |
| `MOVE` through a view | refused | it moves rows between contexts, which is not what a view is for |
| `ROW_CONTEXT` through a view | the context of the row of the table at the bottom | the administrator needs it to find a row, and the answer must not depend on how a view is run |
| What `DESCRIBE v` says | the table's facts for plain columns, and a `writable` column for views only | the grid needs them, and the `DESCRIBE` of a table stays as it is |
| A view without the key of its table | shown in Sunset Studio, not edited, with a note | a row cannot be found without the key |
| A refusal | says which rule ("it has a LIMIT or OFFSET", "it joins tables", a computed column, a list, not valid) | a user must be able to tell a limit of the language from a mistake |

## 10. Not included

- Writing through a view that joins or groups, which would need a rule for which table a column belongs to.
- `INSTEAD OF` rules and triggers that let a view that cannot be written take writes.
- `WITH LOCAL CHECK OPTION` (only the view's own `WHERE`). If it is added, it is `LOCAL` after `WITH`, and the cascade
  of section 4 stops at that view.

## 11. Tests

- `test_views_write` (in `tests/test_engine.c`) makes the same changes on a table and through views on two copies of a
  database and checks that the tables and the answers are the same; checks every refusal and its message, a view of a
  view, the check option (cascaded, all or nothing), and `DESCRIBE` of views (a view over a view, a renamed column, a
  computed one).
- `test_views_in_contexts` and `test_shared_tables` (in `tests/test_contexts.c`) check the writer's context, a session
  that may not write, a shared table, `ROW_CONTEXT` through a view and a lock through a view in a context.
- `test_cell_locks` and `test_cell_locks_through_views` check that a locked cell is waited for through a view, that a
  session that locks through the view and one that locks through the table wait for each other, the names of a renamed
  column in the answer, and that `MOVE` is refused.
- The parser, grammar and Tab tests cover `WITH CHECK OPTION` and views after `INSERT INTO`, `UPDATE` and `DELETE FROM`.
- The browser test changes a cell, adds and deletes a row through a view, shows a view without the key and a computed
  column, and has the administrator edit a view of a table with the same key in two contexts, and a client do the same.
- The tests were checked by breaking the code on purpose; each of these was caught: the `WHERE` of the view left out of
  a `DELETE`, and the check of `WITH CHECK OPTION` left out.
