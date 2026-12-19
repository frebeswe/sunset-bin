# Grouping, aggregates, DISTINCT and IN

This document describes how Sunset groups rows and works out values over them: the aggregates, `GROUP BY` and
`HAVING`, `DISTINCT`, and the list form of `IN`. It describes how a grouping is run, how it is divided among the
read threads with the same answer to the last bit, how grouping meets contexts, views, writes, `EXPLAIN` and Sunset
Studio, and ends with the decisions, what was left out and how it is tested.

## 1. Purpose and scope

Every report needs sums, averages, the smallest and largest values, and counts per customer or per month. Grouping
gives that in the database, instead of reading every row into a program. Three things belong with it:

- `DISTINCT`: the different values of a column (`SELECT DISTINCT state FROM orders`), and `COUNT(DISTINCT x)`;
- `x IN (a, b, c)`: a value that is one of a list, instead of `x = a OR x = b OR x = c`, so that a program with a
  list of keys asks for them in one statement (`WHERE id IN (?, ?, ?)`) and the index is used;
- views that name a grouping.

## 2. The statements

```sql
SELECT COUNT(*), SUM(qty), AVG(price), MIN(created), MAX(created) FROM orders WHERE state = 'Paid';
SELECT customer_id, COUNT(*) AS orders, SUM(qty * price) AS total
  FROM orders
  WHERE created >= '2026-01-01'
  GROUP BY customer_id
  HAVING SUM(qty * price) > 1000
  ORDER BY total DESC
  LIMIT 10;
SELECT state, COUNT(*) FROM orders GROUP BY state;            -- one row for each state, in the order of state
SELECT DISTINCT state FROM orders;                             -- the states that are there
SELECT COUNT(DISTINCT customer_id) FROM orders;                -- how many customers have orders
SELECT * FROM orders WHERE id IN (3, 7, 12);
SELECT * FROM orders WHERE state NOT IN ('Shipped', 'Cancelled');
SELECT row_context, COUNT(*) FROM orders GROUP BY row_context; -- the administrator: rows per context
```

### 2.1 Aggregates

| Function | Gives | Of no rows (or only NULL) |
|---|---|---|
| `COUNT(*)` | the number of rows | 0 |
| `COUNT(x)` | the number of rows where `x` is not NULL | 0 |
| `COUNT(DISTINCT x)` | the number of different values of `x` that are not NULL | 0 |
| `SUM(x)` | the sum; an `INT` stays an `INT` (an error on overflow, as `+` gives), a `REAL` is a `REAL` | NULL |
| `AVG(x)` | the mean, a `REAL` | NULL |
| `SUM(DISTINCT x)`, `AVG(DISTINCT x)` | the same, of each different value once | NULL |
| `STRING_AGG(x, sep)` | the values as text, joined by `sep`, in the order of the rows; `STRING_AGG(DISTINCT x, sep)` each different value once, in the order that it was first met | NULL |
| `MIN(x)`, `MAX(x)` | the smallest and largest value of any type (numbers, text, dates), in the order that `ORDER BY` uses | NULL |

- NULL is left out of every aggregate but `COUNT(*)`, as in SQL.
- `SUM` and `AVG` of text or a date are refused when the statement is bound and the type is known
  (`expr_static_type`), and otherwise when a value of the wrong type is met ("SUM needs numbers, got TEXT").
- An aggregate takes any expression (`SUM(qty * price)`), but not another aggregate (`SUM(MAX(x))` is refused) and not
  a sub-query. `DISTINCT` is for `COUNT`, `SUM`, `AVG` and `STRING_AGG`; for `MIN` and `MAX` it would change nothing, and
  they refuse it.
- `STRING_AGG(x, sep)` takes a value of any type (a number or a date as its text, as `CONCAT` does) and a separator that
  is a text in quotes or a `?`, the same for every row. NULL values are left out, with no separator for them, and a
  group with no value gives NULL.
- `SUM(DISTINCT x)` and `AVG(DISTINCT x)` of an `INT` overflow as `SUM(x)` does, and a `REAL` sum is added in the order
  that the values were first met, so it is the same in any number of threads.
- `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` and `STRING_AGG` are aggregates only when `(` follows: a column called `min` stays a column.

### 2.2 GROUP BY and HAVING

- `GROUP BY` takes expressions: columns (`customer_id`), expressions (`TRUNC(created, 'month')`), and the names that
  the select list gives with `AS` (`GROUP BY total`). **A whole number alone is a position**: `GROUP BY 1, 2` is the
  first and second item of the select list, taken at once when the statement is read (so it is the item itself, with no
  difference in how it is run). A position that is outside the list, a `*` and an aggregate are refused. A number
  inside an expression (`GROUP BY 1 + 0`) is still a value.
- **Every item of the select list** is an aggregate, an expression of the `GROUP BY` (the same text, after the `AS`
  names are put in), or made of those: `SELECT customer_id, COUNT(*) * 2 AS twice`. A column that is in neither is
  refused with its name: "the column 'qty' is neither in GROUP BY nor in an aggregate". Some databases pick a value of
  the group instead; that hides mistakes.
- **Without `GROUP BY`**, an aggregate makes all the rows one group: one row, also when no row matches (`COUNT` is 0,
  `SUM` is NULL), and then no other column is allowed.
- **`HAVING`** is a condition on the groups: it may use aggregates and the expressions of the `GROUP BY`, as the select
  list may. Without `GROUP BY` it applies to the one group.
- **NULL is a group**: the rows where the expression is NULL make one group, as in SQL.
- **The order of the groups.** Without `ORDER BY`, the groups come **in the order of the values of the `GROUP BY`**
  (as `ORDER BY` of them, ascending, NULL first as `ORDER BY` puts it): SQL leaves the order open, but a sorted answer is
  what a reader of a report expects, and it is the same every time. With `ORDER BY`, that order, and the values of the
  groups break its ties, so the answer is still the same every time. `ORDER BY` may name aggregates, aliases and the
  `GROUP BY` expressions. `LIMIT` and `OFFSET` count groups. Without `GROUP BY`, a `SELECT` of aggregates (`COUNT(*)` too) gives one row, and `LIMIT`
  is about that row, not about the rows that are counted: `LIMIT 0`, or an `OFFSET` of one or more, leaves nothing of it.
- **`COUNT(*)` by itself**, with no `GROUP BY` and no other item, is not a grouping: it keeps its fast ways (the count of
  what the session sees, or the count from an index).

### 2.3 DISTINCT

- `SELECT DISTINCT items ...` gives each row of values once. It is `GROUP BY` all the items: the rows come in the order
  of their values unless there is an `ORDER BY`, NULL equals NULL, and an `ORDER BY` may only use what is in the select
  list (as SQL says; other values would be ambiguous).
- `SELECT DISTINCT *` is every column. `DISTINCT` with a grouping is a second grouping, of the rows of the groups.

### 2.4 IN (a, b, c)

- `x IN (e1, e2, ...)` is true if `x` equals one of the values, by the rules of `=` (a date and the text of a date
  compare as `=` does: `'2026-01-01'` is that day); `x NOT IN (...)` is its opposite. The values are expressions:
  numbers, texts, `?`, `NOW()`, columns of the row.
- **NULL as in SQL**: `x IN (...)` is NULL, not false, when `x` is NULL, or when no value matches and the list has a
  NULL; so `x NOT IN (1, NULL)` is never true. That is the rule of `x = 1 OR x = NULL`, and what users of other
  databases know.
- **One node, not a chain of `OR`**: a list of 2 000 values would otherwise be an expression 2 000 levels deep, and
  expressions are limited to 500 levels (`EXPR_MAX_DEPTH`). The node `EX_IN` holds the list, of at most 10 000 values.
- **The index:** `id IN (3, 7, 12)` on a column with an index, with values that do not change in the statement, is a
  lookup of each value (the positions put together, without the same row twice), not a scan. `EXPLAIN` says
  `Index lookup on orders using pk_orders (id IN 3 values)`. The planner prefers it to any range of an index, and an
  equality to it. `NOT IN` is a scan.
- `IN (SELECT ...)` is a sub-query (`docs/subqueries.md`). The words `IN LIST` (a column of a table) and `IN CONTEXT`
  (after a list) are other things: in an expression `IN` is followed by `(`.

## 3. How a grouping is run

The search for the rows is as for any `SELECT`: the `WHERE`, its plan (an index, a divided scan), the context filter.
What comes after it is new:

1. **The groups.** For each row that matches, the `GROUP BY` expressions are worked out, and the row is put in its group:
   a hash of the values (`ValHash`), where `val_order` decides what is equal, so `1` and `1.0` are one group, as they are
   equal in `=`. Each group keeps the state of each aggregate (`AggState`: a count, a sum, the smallest and largest
   value, the set of values seen for `COUNT(DISTINCT ...)`).
2. **The table of the groups.** The groups become a table in memory, with a column for each `GROUP BY` expression and
   one for each aggregate. The rest of the statement is rewritten to read that table (`group_rewrite`): an aggregate or
   a `GROUP BY` expression becomes the column that holds it, `HAVING` becomes the `WHERE`, and `ORDER BY` (or, without
   it, the `GROUP BY` expressions) the order. Then the ordinary `SELECT` runs over it: `ORDER BY`, `LIMIT`, `OFFSET`, the
   select list, `max-rows`, the time limit, the formats (`exec_grouped` in `src/engine.c`).
3. **`DISTINCT`** is the same with the select items as the `GROUP BY` and no aggregates.

**Limits.** The groups are rows: their number counts against `max-rows` (refused as soon as there are more, not at the
end), and their memory against `memory-limit`. The sets of `COUNT(DISTINCT x)` are counted the same way.

**Long reads.** A statement with grouping is classified by what its search reads: every row that the `WHERE` finds (its
`LIMIT` and `ORDER BY` are of the groups, and `COUNT(*)` with `GROUP BY` counts each group, so neither makes it cheaper).
It runs on a read thread when that is a long read.

### 3.1 Divided among the read threads

A grouping that is a long read is divided as a scan is. The matching rows are cut into chunks of 16 384
(`SCAN_CHUNK_ROWS`), each chunk makes its own groups in the thread that takes it, and the owner of the statement merges
them in the order of the chunks (`group_matches`, `agg_merge`): `COUNT` adds up, `COUNT(DISTINCT)` takes the union of
the sets, `MIN` and `MAX` keep the first of equal values, `SUM` and `AVG` add the sums of the chunks, and `STRING_AGG`
joins the texts of the chunks in their order. `SUM`, `AVG` and `STRING_AGG` of `DISTINCT` values keep only the set of the values (in the order that they were first
met, which the merge keeps) and make their value when every chunk is in (`finish_distinct`), so an overflow is reported
with the error of the statement. A scan with no
`WHERE` is divided too, since the list of the rows of a grouping of a whole table is a large part of its time.

**The same answer, to the last bit.** The sum of `REAL` values depends on the order in which it is added, and an `INT`
`SUM` may overflow on the way and not at the end. So `SUM` and `AVG` add up each chunk on its own and then the sums of
the chunks in their order, **also in one thread**: the sum of the chunk in hand is folded in when the next chunk starts.
Whether a statement is divided, and among how many threads, then never changes its answer: the groups come in the same
order with the same values, and the error is the first one in the order of the rows. Adding up by chunks costs nothing
that can be measured in one thread (`sum_add` and `minmax_add` are inline; a call made it a tenth slower).

A grouping is divided when it is a long read on a read thread, has at least two chunks of matches, and its `GROUP BY`
expressions and aggregates have nothing that is made anew each time (`RANDOM()`).

**Many groups.** The merge is in the owner, and with very many groups it has as much to do as the grouping itself. So
the owner groups the first chunk itself and looks at the result: when it made at least an eighth as many groups as rows
(and at least 1 024), the rest is grouped in the owner too, as in one thread. The sums of the chunks are the same either
way, so this changes nothing in the answer.

### 3.2 Measurements

`make bench-scan`, a million rows (`grp` has 10 values, `n` 100), milliseconds, 1 / 2 / 4 / 8 / 16 read threads (the
times vary by about a tenth from run to run):

| Statement | 1 | 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|
| `GROUP BY grp`: `COUNT`, `SUM` (10 groups) | 28.2 | 15.7 | 9.6 | 6.9 | 6.8 |
| `GROUP BY n`: `COUNT` (100 groups) | 21.8 | 12.7 | 8.4 | 7.7 | 7.6 |
| `GROUP BY id % 1000` (1 000 groups) | 47.2 | 28.4 | 18.2 | 14.0 | 12.4 |
| `GROUP BY grp`: `AVG`, `MIN`/`MAX` of text | 75.2 | 46.3 | 27.0 | 19.7 | 16.4 |
| `COUNT(DISTINCT n)` | 20.3 | 14.8 | 8.1 | 10.0 | 8.8 |
| `SELECT DISTINCT grp` | 18.7 | 15.1 | 7.1 | 9.3 | 8.1 |
| `SUM(n), AVG(n) WHERE n > 50` | 49.3 | 30.3 | 16.6 | 10.8 | 9.2 |
| `GROUP BY id % 100000` (100 000 groups: not divided) | 93.6 | 80.9 | 83.1 | 90.0 | 84.0 |
| `GROUP BY id` (a group per row: not divided) | 381.6 | 361.4 | 349.2 | 333.6 | 341.5 |
| `id IN (20 values)` (the index) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

In one thread a grouping costs about what a scan of the table costs, so it is no new kind of slow. With few groups it is
2.5 to 3 times faster at 4 threads and 3 to 4.6 times at 16; with very many groups it runs as in one thread, since a
merge of 100 000 groups in the owner cost more than it saved (125 ms at 2 threads against 88 ms in one, before the rule
for many groups).

## 4. Contexts

The rows that are grouped are the rows that the statement sees, so a client's sums are the sums of its context and the
contexts below it, and a shared table adds the rows from above, as for any `SELECT`. `ROW_CONTEXT` can be grouped by
(the administrator: `GROUP BY row_context`); a client is refused it as everywhere.

## 5. Views

- A view may have `GROUP BY`, `HAVING`, aggregates and `DISTINCT`. Every aggregate needs a name with `AS`, as every
  expression does, `COUNT(*)` too (`SELECT customer_id, COUNT(*) AS n FROM orders GROUP BY customer_id`).
- Such a view is **read only** (`SHOW VIEWS` says `no`, and a write says "it groups the rows") and **is run first**: the
  outer `SELECT` reads the table of its groups (`docs/views.md`, section 4).
- `DESCRIBE` gives the types: `COUNT` an `INT`, `SUM` the type of its argument, `AVG` a `REAL`, `MIN` and `MAX` the type
  of their argument.
- A grouping in the outer statement over a view that is merged is carried through the view (its `GROUP BY`, `HAVING` and
  `DISTINCT`), and gives the same as when the view is run first.

## 6. Writes, EXPLAIN, Sunset Studio, Tab and help

- `UPDATE ... WHERE id IN (...)` and `DELETE ... WHERE x IN (...)` use the same `IN` and its index lookup.
  `INSERT INTO t SELECT ... GROUP BY ...` works, since it is a `SELECT`. Aggregates are refused in a `WHERE` ("use
  HAVING"), in `SET`, in `VALUES`, in a `DEFAULT` and in an `ON UPDATE` rule.
- **`EXPLAIN`** adds the grouping to the plan of the search: `Full scan on orders, then grouped by 1 expression with 1
  aggregate`, or `..., then distinct`.
- **Sunset Studio** shows the answer of a grouping, but does not lock or edit its cells: a group is not a row of a table.
- **Tab** offers `GROUP BY`, `HAVING`, `DISTINCT`, the aggregates where an expression can come, and `IN` and `NOT IN`
  after an operand.
- **Help**: a part in the section on `SELECT`, in the shell (`help rows`), Sunset Studio, both help pages and the README.

## 7. Decisions

| Question | Decision | Why |
|---|---|---|
| Which aggregates | `COUNT(*)`, `COUNT(x)`, `COUNT(DISTINCT x)`, `SUM`, `AVG`, `MIN`, `MAX` | what nearly every report uses |
| A column that is neither grouped nor aggregated | refused, with its name | a value picked from a group hides mistakes |
| The order of the groups without `ORDER BY` | the order of the `GROUP BY` values, also for `DISTINCT`; with `ORDER BY`, the values of the groups break its ties | the same answer every time, and what a reader expects |
| NULL | left out of aggregates (not of `COUNT(*)`); one group; `IN` gives NULL as SQL does | what SQL and its users know |
| `SUM` of `INT` | an `INT`, an error on overflow | as `+`; no silent change to `REAL` |
| What `GROUP BY` takes | expressions, `AS` names, and a whole number alone as the position of a select item | reports are written with `GROUP BY 1, 2`; a number inside an expression is still a value |
| `DISTINCT` of `SUM`, `AVG`, `STRING_AGG` | the set of values is kept and the value made at the end | the order of the values is the one met first, so the answer is the same in any number of threads |
| The separator of `STRING_AGG` | a text or `?`, not an expression | it is the same for every row, and a value that is read once can be checked when the statement is read |
| How a grouping is run | groups in a hash, then a table of the groups in memory, and the ordinary `SELECT` over it | the order, `LIMIT`, formats and limits are the ones that already exist |
| `IN` with a list | one node, at most 10 000 values, the index used for values that do not change | a long list must not be a deep tree, and a list of keys is the common case |
| Views that group | allowed, read only, run first | a row of it is not a row of a table |
| The read threads | the grouping divided by chunks and merged in order; the sums of `SUM` and `AVG` by chunks in one thread too; many groups grouped in the owner | the answer must not depend on the number of threads; the measurement showed that the search alone was divided, and that a merge of very many groups costs more than it saves |

## 8. Not included

- `ROLLUP`, `CUBE`, `GROUPING SETS`, and window functions (`OVER`).
- An order inside `STRING_AGG` (`WITHIN GROUP (ORDER BY ...)`: the texts come in the order of the rows), and the other
  aggregates (`MEDIAN`, `ARRAY_AGG`, `FIRST`, `LAST`).
- Merging the groups of the chunks in several threads (a share of the groups each, by their hash). It would help a
  grouping with very many groups, which is rare in a report.

## 9. Tests

- `test_in_lists` (in `tests/test_engine.c`) checks that `IN` gives the rows of the chain of `OR`s on 14 statements, NULL
  in the list, a date and its text, `?`, the plans, `UPDATE` and `DELETE`, 10 000 and 10 001 values, and a view.
- `test_grouping` checks the aggregates against values worked out by hand (no rows, NULL, an `INT` overflow, text and
  dates in `MIN` and `MAX`); `GROUP BY` and `HAVING` (NULL as a group, the order, `ORDER BY` of an aggregate and of an
  alias, `LIMIT` of groups, `max-rows`, the refusals); `DISTINCT` against `GROUP BY` all the items; a view that groups,
  summed again, against the totals of the table.
- `test_grouping` checks also `GROUP BY` positions against the same statement with the names, `SUM(DISTINCT)`,
  `AVG(DISTINCT)`, `STRING_AGG` (with and without `DISTINCT`, NULL, no rows, a `?` as the separator); `test_parser`
  the refusals (a position outside the list, a `*`, an aggregate, a missing separator, `MIN(DISTINCT)`).
- `test_views_in_contexts` (in `tests/test_contexts.c`) checks `IN` and grouping in each context and for a client.
- `test_scan` runs 21 grouping statements (NULL, text, `COUNT(DISTINCT)`, `HAVING`, `ROW_CONTEXT`, no rows, errors in a
  key and in an aggregate, an overflow, three contexts) and one of 3 000 groups in chunks of 3 to 100 000 rows on 1 to 8
  threads against the engine thread, and five sums of `REAL` against one thread with chunks of the same size, to the last
  bit; also under ThreadSanitizer.
- The browser test checks that Sunset Studio does not edit a grouped answer.
- The tests were checked by breaking the code on purpose; each of these was caught: an aggregate that does not leave out
  NULL; groups not put in order; `IN` that is false instead of NULL for a NULL in the list; an index lookup of `IN` that
  gives a row twice; the sums of one thread without chunks; the sets of `COUNT(DISTINCT)` added as counts; a chunk that
  loses a row; the last error and not the first; `MIN` or `MAX` that take the later chunk; the chunks merged backwards;
  the owner's way for many groups losing a row; the first chunk not folded in before the merge; the chunks of the helpers
  not after the first. A group key that tells `1` from `1.0` could not be tried: no expression gives an `INT` in one row
  and a `REAL` in another.
