# Sub-queries and set operations

This document describes sub-queries and set operations in Sunset: a sub-query as a value, `IN (SELECT ...)`,
`EXISTS`, a `SELECT` as a table, and `UNION`, `INTERSECT` and `EXCEPT`. It describes how names of the outer statement
are written, where sub-queries can be and their limits, how each kind is run, how a sub-query that uses the outer row
is made into one read (a semi-join, or a grouping for a value), how contexts decide what a sub-query sees, and how
sub-queries meet views, writes, `EXPLAIN`, Sunset Studio and the shell. It ends with the decisions, what was left out and
how it is tested.

## 1. Purpose and scope

A sub-query uses the answer of one `SELECT` in another. "The orders of the customers in group A", "the products that are
dearer than the average", "the customers that have an order this month" and "the rows of two tables as one list" are
each one statement in SQL; without sub-queries a program runs the first, copies the values into the second, or puts two
answers together itself. Some of them can be written as a join (`LEFT JOIN ... WHERE x.id IS NULL` for "has none"), but
not all, and not as plainly.

Sunset has the four forms that other databases have and that their users write:

- a **sub-query as a value**: `(SELECT MAX(price) FROM product)`;
- **`IN (SELECT ...)`** and **`EXISTS (SELECT ...)`**, with `NOT`;
- a **`SELECT` as a table**: `FROM (SELECT ...) AS t`, also in a join;
- **`UNION`**, `UNION ALL`, `INTERSECT` and `EXCEPT`: the rows of two `SELECT`s as one answer.

They are built on what joins, grouping and views already had: a table in memory, the `IN` node and its index lookup, the
hash of values of `DISTINCT`, and the rule of contexts of the joins.

## 2. The statements

### 2.1 A sub-query as a value, IN and EXISTS

```sql
SELECT part_no, name, price FROM product
  WHERE price > (SELECT AVG(price) FROM product);                    -- a value

SELECT id, state FROM orders
  WHERE customer_id IN (SELECT id FROM customer WHERE grp = 'A');    -- IN

SELECT c.id, c.name FROM customer c
  WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);   -- a customer without orders

SELECT o.id, (SELECT COUNT(*) FROM order_line l WHERE l.order_id = o.id) AS lines
  FROM orders o;                                                      -- a value for each row

DELETE FROM cart WHERE customer_id NOT IN (SELECT id FROM customer);
UPDATE product SET price = price * 1.1 WHERE part_no IN (SELECT part_no FROM order_line);
```

- **`(SELECT ...)` as a value** is a `SELECT` of one column that gives at most one row. No row is NULL; two or more rows
  are an error ("the sub-query gives more than one row: it is used as one value"), and so is more than one column. It can
  be used where a value can: in the select list, `WHERE`, `HAVING`, `ON`, `ORDER BY`, the `SET` of an `UPDATE` and the
  `VALUES` of an `INSERT`.
- **`x IN (SELECT ...)`** is true when `x` equals a value of the one column of the sub-query, by the rules of `=`. `NOT IN`
  is its opposite, and **NULL is as in SQL**, as for a list (`docs/grouping.md`, section 2.4): if the sub-query gives a
  NULL and no value matches, `x IN` is NULL, so `x NOT IN (SELECT ...)` is never true when the sub-query has a NULL. That
  is the trap that every SQL database has; the help says so and shows `NOT EXISTS` as the way. The values of a sub-query
  are not limited to 10 000, which is the limit of a list that is written; they count against the memory of the statement.
- **`EXISTS (SELECT ...)`** is true when the sub-query gives at least one row, and is never NULL; its select list does not
  matter (`SELECT 1` is the custom). `NOT EXISTS` is its opposite.

### 2.2 Sub-queries that use the outer row

A sub-query can use the columns of the statement around it: `l.order_id = o.id` above, where `o` is a table of the outer
`SELECT`. It is then worked out for each outer row (section 3.2), or made into one read (sections 3.6 and 3.7).

- **A column of the outer statement is written with its table or alias** (`o.id`, `orders.id`). A plain name is a column
  of the tables of the sub-query only, and an error if none of them has it ("column 'id' does not exist in table
  'order_line' (a column of the outer statement is written with its table, like o.id)"). SQL looks for a plain name
  outside when the inner tables do not have it, so that `WHERE id IN (SELECT id FROM order_line)` is true for every row
  when `order_line` has no `id`: it compares the outer `id` with itself. That is a silent wrong answer, and Sunset refuses
  it, as it refuses an ambiguous name in a join.
- **A table with an alias is named by its alias**, as in SQL and in a join: in a sub-query that reads `orders o` or joins
  `customer z`, `orders.id` and `customer.id` are columns of the statement around it. When no statement around it has a
  table of that name, the error says why: "there is no table 'orders' in the statement (for orders.id): in the sub-query
  it has the alias 'o', and a table with an alias is named by its alias (o.id)". A statement by itself (with no statement
  around it) also takes the name of its one table as well as its alias (`SELECT customer.id FROM customer c`).
- An alias of the sub-query hides the same alias outside (`orders o` inside and outside: `o` is the inner one), as in SQL.
  A sub-query in a sub-query can use the tables of every statement around it.
- In an `UPDATE` or `DELETE` the outer row is the row of the table that is changed:
  `UPDATE customer c SET orders = (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.id)`. An `UPDATE` and a `DELETE`
  can give their table an alias for this (`UPDATE customer c`, `DELETE FROM customer c`).

### 2.3 A SELECT as a table

```sql
SELECT t.grp, t.total FROM
  (SELECT c.grp, SUM(l.quantity) AS total
     FROM order_line l INNER JOIN orders o ON o.id = l.order_id
     INNER JOIN customer c ON c.id = o.customer_id
     GROUP BY c.grp) AS t
  WHERE t.total > 100;

SELECT c.name, s.orders FROM customer c
  LEFT JOIN (SELECT customer_id, COUNT(*) AS orders FROM orders GROUP BY customer_id) s
    ON s.customer_id = c.id;
```

- `(SELECT ...) [AS] t` is a table where a table can be: after `FROM` and after a `JOIN`. **It must have an alias** ("a
  SELECT in FROM needs a name: (SELECT ...) AS t"), and every column of it a name of its own, as for a view
  (`COUNT(*) AS orders`).
- It is what a view is without a name: it can be everything that a view can be, and it is read only.
- It cannot use the other tables of the `FROM` (there is no `LATERAL`): it is run before them.

### 2.4 UNION, INTERSECT and EXCEPT

```sql
SELECT name, 'customer' AS kind FROM customer
UNION ALL
SELECT name, 'supplier' FROM supplier
ORDER BY name;

SELECT part_no FROM order_line EXCEPT SELECT part_no FROM product;   -- lines with an unknown product
```

- **`a UNION b`** is the rows of both, each distinct row once; **`UNION ALL`** keeps every row (and is cheaper: nothing is
  compared). **`a INTERSECT b`** is the distinct rows that are in both, and **`a EXCEPT b`** those of `a` that are not in
  `b`. Two rows are the same when each value is `=`, and two NULLs are the same, as for `DISTINCT`.
- The `SELECT`s must have **the same number of columns**. The names of the answer are those of the first. The types need
  not be the same: a column with a `TEXT` in one part and an `INT` in another has both, as a column of an expression can.
- **`INTERSECT` binds harder** than `UNION` and `EXCEPT`, which are read left to right, as in SQL. Parentheses say it
  otherwise: `(a UNION b) EXCEPT c`.
- **`ORDER BY`, `LIMIT` and `OFFSET` after the last `SELECT` are for the whole answer**, and name its columns (the names of
  the first `SELECT`). A part that needs its own is written in parentheses:
  `(SELECT ... ORDER BY price DESC LIMIT 3) UNION ALL (SELECT ...)`. Without parentheses, an `ORDER BY` before a `UNION` is
  refused, and the message says so.
- A set operation can be used where a `SELECT` can: as a statement, in `INSERT ... SELECT`, in a view, as a table
  (`FROM (... UNION ...) AS t`), in `IN (...)` and as a value.

### 2.5 Where they can be, and the limits

- Sub-queries can be in a `SELECT` (the select list, `WHERE`, `HAVING`, `ON`, `ORDER BY`), in the `WHERE` and `SET` of an
  `UPDATE`, the `WHERE` of a `DELETE`, `LOCK`, `UNLOCK` and `MOVE`, the `VALUES` of an `INSERT`, and in a view.
- They cannot be in `GROUP BY`, in the argument of an aggregate (`SUM((SELECT ...))`), in a `DEFAULT`, an `ON UPDATE`
  rule, `LIMIT` or `OFFSET`, or in the values of a list. Each is refused with a message that says where it was.
- At most **8 levels** of sub-queries in one another, and at most **32 `SELECT`s** in one statement (the parts of a set
  operation, the sub-queries and the tables made of a `SELECT`; a view counts as one, and has its own limit of 8 levels).
  A statement can come from anyone with a token, so its work is bounded before it starts.
- The rows that sub-queries make in memory (the values of an `IN`, a table of a `SELECT`, the parts of a `UNION`, the
  answers kept for each row, a semi-join) count against `memory-limit`, and the statement runs under its time limit.
  `max-rows` is for the rows of the answer only, as for a join.

### 2.6 Writes

- The sub-queries of an `INSERT`, `UPDATE` or `DELETE` see the tables as they were before the statement: the rows to
  change and their new values are worked out before the first one is changed, also when a sub-query reads the table that
  is written (`DELETE FROM t WHERE id IN (SELECT ... FROM t ...)`).
- `INSERT INTO t SELECT ... UNION ALL SELECT ...` writes the rows of the whole answer.
- The `WITH CHECK OPTION` of a view tests the new row with the `WHERE` of the view, sub-queries and all.

## 3. How it is run

### 3.1 A sub-query that does not use the outer row

It is **run once, before the statement reads its rows**, and its answer takes its place: a value becomes that value, an
`EXISTS` true or false, an `IN` a set of values (a hash, as `DISTINCT` has). So the rest of the statement is the
statement that a program would have written with the values in it, and it gets the same plan: `id IN (SELECT ...)` on a
column with an index is a lookup of each value (as `IN (3, 7, 12)` is, when there are fewer values than the rows of a
scan; otherwise a scan that looks in the hash), `price > (SELECT AVG(price) ...)` a range of an index, and a `WHERE` that
is false (`EXISTS` of nothing) reads no rows. A sub-query that is not needed is still run: SQL does not promise
otherwise, and an error in it is not hidden by the rows that there happened to be.

When the session sees several contexts, such a sub-query is run once for each context that the outer rows come from
(section 4), as it is needed.

### 3.2 A sub-query that uses the outer row

It is worked out **for each outer row**: the columns of the outer row that it uses become values in it, and it is run with
them. Three things keep that cheap:

1. **A cache**: the answer is kept for the context and the values that it was run with, so an outer row with the same
   values (`o.customer_id` of many orders) does not run it again. At most 100 000 answers, and a million values of `IN` in
   them, are kept for one sub-query; when there are more they are let go and worked out again when needed.
2. **The plan of the inner statement sees the outer values as values**: `l.order_id = o.id` is a lookup in an index of
   `order_line` when it has one (the foreign key's index), so a sub-query for each order is one lookup, not a scan.
3. **`EXISTS` stops at the first row**, and a value sub-query at the second (which is an error).

Without an index, a run for each row is a scan for each value. Sections 3.6 and 3.7 make such a sub-query into one read
when that reads less.

### 3.3 A SELECT as a table

It is run first and made into a table in memory, as a view that is not merged is (`docs/views.md`, section 4), and the
statement reads that table as it reads any table.

### 3.4 Set operations

Each `SELECT` is run as it would be alone, its rows are put in one table in memory in the order of the parts, and
`UNION`, `INTERSECT` and `EXCEPT` keep the rows by a hash of the whole row (the hash of `DISTINCT`). The `ORDER BY`,
`LIMIT` and `OFFSET` of the whole run over that table as an ordinary `SELECT` does. Without an `ORDER BY`, the rows come
in the order of the parts and, within a part, in the order that it gives them; with `UNION` (not `ALL`), the first of two
equal rows is kept.

### 3.5 Long reads and the read threads

A `SELECT` with sub-queries is classified by the cost of all of its reads together: the outer table, and the tables of each
sub-query, where a sub-query for each row counts the outer rows times the cost of one run, or the cost of one read when it
is made into a semi-join or a grouping. It runs on a read thread when that is a long read.

A sub-query that does not use the outer row is run before the outer read (when the session sees one context), so the outer
read can still be divided among the read threads. A statement whose sub-query's answers are not all known before the rows
are read (a sub-query that uses the outer row, or a session that sees several contexts) keeps the scan of its statement in
one thread: each thread would need its own cache, and the threads must only read the answers.

### 3.6 One read into a hash: the semi-join

An `EXISTS` or `IN` whose sub-query uses the outer row only in equalities of its `WHERE`

```sql
SELECT c.id FROM customer c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
SELECT x.id FROM item x WHERE x.code IN (SELECT k.code FROM stock k WHERE k.item_id = x.id AND k.n > 0);
```

is run **once without those equalities**, with their inner sides as its columns (and for `IN` its value), and its rows are
put in a hash by the inner sides: for each key, that there is a row (`EXISTS`), or the values of `IN` and whether one was
NULL. The answer for an outer row is what the hash has for its values, and "none" (no row, an empty `IN`) when it has
nothing. It is the same answer, since the answer for a row is the rows of the sub-query that meet the equalities, and the
hash finds exactly those. This is what a hash join does, and it is called a semi-join (`semi_shape`, `semi_for`,
`semi_build`, `semi_answer` in `src/engine.c`).

- **Which sub-queries:** an equality is `inner = outer` either way round, where the inner side has no value of the outer row
  and the outer side has nothing but values of the outer row (`o.n = c.id + 100`); two or more equalities are a key of two
  or more values. A sub-query with the outer row anywhere else (in the select list, an `ON`, an `OR`, a `<`), or with
  `GROUP BY`, an aggregate, `HAVING`, `LIMIT`, `OFFSET` or a set operation, is run for each row. The `DISTINCT` and
  `ORDER BY` of the sub-query do not change which rows there are, and are left out of the one read.
- **When:** a run for a row costs what the planner expects it to look at (`one`), and the run without the equalities what
  the planner expects for that (`all`). The semi-join is made when the runs for each row so far, and the one that is about
  to be done, would have looked at `all` rows. That is at once when no index finds the rows of a run (it reads the whole
  table, as the semi-join does), and after `(all - 1) / one` values when an index does. So the semi-join never costs much
  more than running each row would have, and many values never cost a scan each. The answers kept for each value (3.2)
  stay valid.
- **Contexts:** the one read is made in the context of the row, as a run for a row is (section 4): one hash for each context
  that the rows come from, each made by the same rule. For a client in one context there is one.
- **Kinds:** the hash compares as an index and a hash join do (`=` of two values of one kind; a `REAL` and an `INT` as
  numbers). An outer value of another kind than its inner side (the text of a day, which `=` reads as that day; a text and
  a number, which `=` refuses) is left to the run for the row, which gives what `=` gives, the error too. NULL on either
  side finds nothing, as with `=`.
- **Errors:** the run without the equalities works out the rest of the `WHERE` also for rows that no outer row asks for (`10
  / o.k` where `o.k` is 0 in another row). If it fails, the semi-join is not used and each row is run, so an error is
  always the one that the run for each row would give.

### 3.7 A value for each row

A value sub-query whose outer row is only in equalities of its `WHERE`, as for the semi-join, is made into one read the
same way and by the same rule of when:

```sql
SELECT o.id, (SELECT COUNT(*) FROM order_line l WHERE l.order_id = o.id) AS lines FROM orders o;
SELECT l.part_no, (SELECT p.name FROM product p WHERE p.part_no = l.part_no) AS name FROM order_line l;
```

- **With an aggregate** (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, or an expression of them such as `SUM(x) / COUNT(*)`), it is
  run once **grouped by the inner sides**, and the answer for a row is the value of its group. A key that has no rows gets
  what the aggregate gives for none: the sub-query is run once more without the `GROUP BY` and with a `WHERE` that nothing
  meets, which gives the one row of the aggregates of no rows (`COUNT(*)` gives 0, `SUM` NULL, `COUNT(*) + 5` gives 5;
  `semi_empty_value`).
- **Without an aggregate**, its rows are put in a hash by the inner sides, with their value. A key with no row gives NULL.
  Two rows for a key give the error that a run for the row gives ("the sub-query gives more than one row"), when a row
  asks for that key and not before, so a key with two rows that no outer row has is no error. `DISTINCT` makes equal rows
  one, as it does for a row.
- **Not made into one read:** a value sub-query with its own `GROUP BY` or `HAVING`, with `LIMIT` or `OFFSET` (the last
  order of a customer, `ORDER BY ... LIMIT 1`, is a value of its own rows), or with `DISTINCT` and an aggregate. These are
  run for each row. The kinds, the errors and the contexts are as in section 3.6.

### 3.8 Measurements

`make bench-scan`: a table `t` of a million rows (`n` from 0 to 99, `grp` from 0 to 9 with an index) and `gr` of 10 rows;
milliseconds with 1 / 4 read threads. "Each row" is the sub-query run for each row (`SUNSET_BENCH_SEMI=-1`), and "one
read" is the default, where sections 3.6 and 3.7 apply.

| Statement | each row | one read |
|---|---|---|
| `id IN (SELECT ...)`, 10 values, the primary key | | 0.0 / 0.0 |
| `COUNT(*) WHERE grp IN (SELECT grp FROM gr WHERE code < 5)` (half of `t`) | | 48.2 / 64.0 |
| the same as `INNER JOIN gr ... WHERE gr.code < 5` | | 202.7 / 158.7 |
| `COUNT(*) WHERE n > (SELECT AVG(n) FROM t)` (two scans) | | 99.9 / 40.2 |
| `COUNT(*)` of `UNION ALL` of two 10 % parts | | 117.4 / 56.4 |
| `COUNT(*)` of `UNION` of all `n` and all `grp` (2 million rows into a hash) | | 62.8 / 50.5 |
| `EXISTS` for each row, 10 values of the outer row, `n = 3` (an index on `gr`) | 33.7 / 34.2 | 34.7 / 34.2 |
| `EXISTS` for each row by the key, `n = 3` (10 000 lookups) | 55.2 / 56.0 | 56.9 / 56.6 |
| `NOT EXISTS` for each of 10 rows, no index | 139.5 / 144.7 | 25.6 / 18.9 |
| `NOT EXISTS` for each of 100 rows, no index | 2 881.8 / 2 811.4 | 25.6 / 19.6 |
| the same as `LEFT JOIN ... WHERE t.id IS NULL` | | 16.7 / 19.9 |
| `IN` for each of 10 rows, no index | 296.8 / 90.1 | 42.8 / 28.8 |
| `EXISTS` for each of a million rows, 10 values | 82.0 / 82.4 | 52.6 / 56.9 |
| `COUNT(*)` for each of 10 rows, no index | 458.2 / 89.9 | 30.6 / 12.8 |
| `SUM` for each of 100 rows, no index | 3 089.9 / 960.5 | 37.2 / 13.1 |
| the same as `LEFT JOIN ... GROUP BY` | | 314.1 / 314.5 |
| `COUNT(*)` for each of 10 rows by the index `t_grp` | 0.0 / 0.0 | 0.0 / 0.0 |
| a lookup for each of a million rows, 10 values | 129.2 / 135.7 | 96.0 / 99.3 |

- A sub-query that does not use the outer row costs what it reads once, and its values make the plan of the outer
  statement: the `IN` is 4 times faster than the join that says the same, since it is lookups in an index and no table of
  joined rows.
- A sub-query that uses the outer row costs one read of its table without an index, whatever the number of values (100
  values: over 100 times faster than a scan for each, and as fast as the `LEFT JOIN` that says the same). A grouped value
  is divided among the read threads with its grouping (13 ms at 4 threads), 8 times faster than the
  `LEFT JOIN ... GROUP BY`.
- With an index (the rows of 10 000 lookups and of `t_grp`) it stays the lookups that it was. A lookup in the hash is also
  cheaper than the answer kept for a value (the rows of a million outer rows).

## 4. Contexts

A sub-query reads its tables in the context of the session, as every read does: a client never sees a row of another
context through it. The question is the one that joins had (`docs/joins.md`, section 4): a session in `acme/sales` sees the
customers and orders of `north` and of `south`, which can each have a customer 1, and

```sql
SELECT id FROM orders WHERE customer_id IN (SELECT id FROM customer WHERE grp = 'A');
```

would otherwise take an order of `north` with `customer_id` 1 when customer 1 of **south** is in group A. A join of the
same tables does not do that: two rows are joined only when their contexts fit, as a foreign key finds its parent. So **a
sub-query sees, for an outer row, the rows that a join would join with it**:

- for a row of an **ordinary** table in context C, the sub-query is run as if the session were in C: the rows of ordinary
  tables of exactly C, the rows of shared tables that C sees (C and above), and the lists of C;
- for any other outer row (a row of a shared table or of a list, a group of a `GROUP BY`), and when there is no outer row, it
  is run in the context of the session.

The rows of a joined row are in one context (the deepest of them, as for its `ROW_CONTEXT`), and that is the one used. For
a client in a context with no contexts below it (the common case), every row is in its context, the sub-query is run once,
and nothing differs from SQL. For a session above several contexts, it is run once for each context that the outer rows
come from (there are few contexts and many rows, and the answers are kept). This is the rule of the join in other words, so
`IN (SELECT ...)` and the join that a user would otherwise write give the same rows.

**Tables made in memory keep the contexts of their rows.** A table made of a `SELECT` (section 2.3) and the parts of a set
operation are each read in the context of the session. A row of such a table keeps the context of the row that it came
from when it has one (a row of one table, a joined row), and is joined by it as the row of the table would be; a row that
has none (a group, a value that is worked out) fits every row, as a list does. A view that is run first is treated the same
way, so its `ROW_CONTEXT` and its joins follow its rows.

## 5. Views

- A view can have sub-queries and set operations, and can read a `SELECT` as a table.
- A view whose `WHERE` has a sub-query is merged (`docs/views.md`, section 4) and can be written: the sub-query is an
  expression that gives the same answer each time it is worked out in a statement, so copying it into the outer statement
  does not change what it means.
- A view with a set operation, or that reads a `SELECT` as a table, is **read only** ("the view 'v' cannot be written: it is
  a UNION (a row of it is not a row of one table)") and **is run first**.
- `DESCRIBE` of a view with a set operation gives a column a type when every part gives it the same one, and none
  otherwise. A column that is a value sub-query has the type of the column of the sub-query.

## 6. EXPLAIN, Sunset Studio, Tab and help

- **`EXPLAIN`** gives the plan of the outer statement, and after it a line for each sub-query: what it is, how it runs, and
  its own plan, with the values of the outer row written by their names. The sub-queries that do not use the outer row are
  run by `EXPLAIN`, since the plan depends on their values.
  ```
  Index lookup on customer using pk_customer (id IN 1 value)
  sub-query 1 (EXISTS), run for each row (kept for each value of id): Index scan on orders using fk_orders_customer_id (customer_id = id)
  sub-query 2 (IN), run once: Full scan on orders
  ```
  A semi-join or a grouped value says so, with the plan of the one read, or with the number of values after which it is
  made:
  ```
  sub-query 1 (EXISTS), a semi-join (run once into a hash by o.state, looked up with name): Full scan on orders
  sub-query 1 (a value), grouped (run once grouped by l.quantity, looked up with version): Full scan on order_line, then grouped by 1 expression with 1 aggregate
  sub-query 1 (a value), a hash (run once into a hash by c.name, looked up with state): Full scan on customer
  sub-query 1 (EXISTS), run for each row (kept for each value of id; a semi-join after 28 values): Index scan on orders using fk_orders_customer_id (customer_id = id)
  ```
  A sub-query that does not use the outer row says `run once for each context of the rows` when section 4 makes it so. A
  set operation gives the plan of each part with the operation between them (`UNION ALL`), and a `SELECT` as a table gives
  its own plan after the scan of the table that it makes (`the SELECT as the table: ...`).
- **Sunset Studio**: the answer of a `SELECT` of one table with sub-queries in its `WHERE` is still the rows of that table,
  and its cells are edited and locked as for any table (a column that is a sub-query is not a column of the table, as an
  expression is not). The answer of a set operation or of a `SELECT` as a table is not the rows of a table, and is not
  edited, as for a grouping or a join.
- **Tab** offers `SELECT` after `(` where a value or a table can be, `EXISTS`, `UNION`, `ALL`, `INTERSECT` and `EXCEPT`, and
  the columns of the outer tables after their alias in a sub-query.
- **Help**: a part on sub-queries and set operations in the section on `SELECT` (`help subqueries` in the shell), with the
  `NOT IN` and NULL trap and `NOT EXISTS`, the rule of section 4 for contexts, and the one read of sections 3.6 and 3.7;
  in Sunset Studio, both help pages and the README.

## 7. Decisions

| Question | Decision | Why |
|---|---|---|
| Which forms | a value `(SELECT ...)`, `IN` and `NOT IN (SELECT ...)`, `EXISTS` and `NOT EXISTS`, `(SELECT ...) AS t` after `FROM` and `JOIN` | the forms that users write; the others say the same thing in another way or are a larger step |
| Set operations | `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`; `INTERSECT` binds harder; `ORDER BY` and `LIMIT` at the end are for the whole, a part with its own is in parentheses | the four are one hash of rows; the precedence and the place of `ORDER BY` are those of SQL |
| Sub-queries that use the outer row | run for each row with a cache and the outer values in the inner plan; made into one read (a semi-join, a grouping, a hash) when that reads less | `EXISTS` with the outer row is half of what sub-queries are used for, and without an index a run for each row is a scan for each value |
| Names of outer columns | written with the table or alias (`o.id`); a plain name is only of the sub-query; a table with an alias is named by its alias | SQL's lookup outside gives a silent wrong answer when the inner table lacks the column; the alias rule is SQL's |
| `NOT IN` and NULL | as in SQL and as for a list: a NULL in the sub-query makes `NOT IN` never true; the help points to `NOT EXISTS` | the same rule as `IN (1, NULL)`, which users of other databases know |
| Contexts | for a row of an ordinary table in context C, the sub-query sees what a join would join with it; otherwise the session's context; tables made in memory keep the contexts of their rows | the same rows as the join, and a client in one context sees no difference |
| Limits | 8 levels, 32 `SELECT`s a statement, memory and time as for a join; no new setting | a statement from anyone has bounded work |
| Views and Sunset Studio | a sub-query in a view's `WHERE` is merged and can be written; a set operation or a `SELECT` as a table is read only and run first; Sunset Studio edits the rows of one table with a sub-query in its `WHERE` | the view stays what it was where it can, and an answer that is not rows of a table is not edited |
| Writes | sub-queries in `UPDATE`, `DELETE`, `INSERT`, `LOCK`, `MOVE`; they see the tables as before the statement | the SQL rule, and what an `UPDATE` already did |
| Which sub-queries are made into one read | `EXISTS`, `IN` and values whose outer row is only in equalities of the `WHERE`, without their own `GROUP BY`, `HAVING`, `LIMIT`, `OFFSET` or set operation, and for `EXISTS` and `IN` without an aggregate | these give the same answer whether the equalities are tested for each row or looked up in a hash or a group |
| When a sub-query is made into one read | when the runs for each row so far and the next would have looked at as many rows as the one read | it never costs much more than the runs for each row, and the lookups of an index stay lookups when there are few values |
| What the one read does not decide | an outer value of another kind than its inner side, and a one read that fails: the sub-query is run for the row | the answer, and the error, are those of SQL; the hash is only a faster way to the same |

## 8. Not included

- `ANY`, `ALL` and `SOME` (`x > ALL (SELECT ...)`: `> (SELECT MAX(...))` and `EXISTS` say the same), a row of values
  `(a, b) IN (SELECT ...)`, `INTERSECT ALL` and `EXCEPT ALL`.
- `WITH` itself, a name for a query, and `WITH RECURSIVE` are in `docs/with.md`.
- `LATERAL` (a `SELECT` as a table that uses the tables before it).
- Merging a `SELECT` as a table into the outer statement, as a view is merged.
- A value sub-query with `LIMIT` (`ORDER BY d DESC LIMIT 1`: the last of each key), `GROUP BY` or `HAVING` made into one
  read.
- Dividing among the read threads a statement whose sub-query uses the outer row: an outer value that is left to the run
  for the row would change the answers that the threads read.
- Sub-queries in `GROUP BY`, in an aggregate, in a `DEFAULT` or in an `ON UPDATE` rule.

## 9. Tests

- `test_parser` covers every form, the parameters numbered through the whole statement, every refusal of section 2.5 and the
  limits; `test_grammar` tries every word offered for sub-queries and set operations against the parser; the fuzz test
  parses them.
- `test_subqueries` (in `tests/test_engine.c`) compares each sub-query with the statement written with its values, or with
  a join: values, `IN` with the index, `EXISTS`, NULL, the errors (two rows, two columns), `max-rows`; a `SELECT` as a table
  by itself and in a join; each set operation, precedence, parentheses, the order and limit of the whole, a `?` in a part,
  the refusals; sub-queries that use the outer row (the same answers as joins, a sub-query in a sub-query, `HAVING`, `ON`,
  `ORDER BY`, the cache, the strict names and the alias rule); writes that read the table that they write; views with a
  sub-query merged and writable, views with a `UNION` or a `SELECT` in `FROM` read only, `SHOW VIEWS`, `DESCRIBE`, the
  changes that are refused, cycles; and `EXPLAIN`.
- `test_semi_join` (in `tests/test_engine.c`) runs each statement with the one read never, always from the first row, and
  when it pays (`sunset_set_semi_join`), and compares the answers and errors: NULL, `NOT IN`, two equalities, expressions
  on both sides, a `REAL` and an `INT`, a day as text, values that cannot be compared, an error in the rest of the `WHERE`,
  a join and a sub-query in the sub-query, writes, every aggregate, `COUNT(DISTINCT)`, expressions of aggregates, a key
  with no rows, values in `WHERE` and `ORDER BY`, lookups, two rows for a key (the error, and none when no row asks for
  it), `DISTINCT`, and the switch after so many values with an index; and it checks what `EXPLAIN` says.
- `test_subqueries_in_contexts` (in `tests/test_contexts.c`) checks in every context, with the one read never, always and
  when it pays, that `IN`, `EXISTS`, `NOT EXISTS` and a value give what the join gives, a shared table, a view run first
  and a `SELECT` as a table in a join, and `ROW_CONTEXT` through views that are run first.
- The demo database has the views `unsold_products` (a sub-query) and `names` (a `UNION`).
- The tests were checked by breaking the code on purpose; each of these was caught: a cache that keys on the context only;
  a `NOT IN` that is false, not NULL, with a NULL in the sub-query; the context rule left out; the rows of a table in memory
  without their contexts; the kinds of the values not compared in a semi-join; one hash for every context; a value that is
  not in the hash given the answer of another; NULL kept as a key and looked up; the value of no rows taken as NULL; two
  rows for a key taken as one; the old rule that a table name also names an aliased table.
