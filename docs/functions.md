# Functions

This document describes the functions that work on the values of a row: functions of text, numbers and dates,
the choices `COALESCE`, `NULLIF`, `GREATEST`, `LEAST` and `CASE`, the conversion `CAST`, and the operator `||`.
It gives the rules that all of them follow, how a date at midnight is written, how the functions are built, and
ends with the decisions, what was left out and how it is tested.

## 1. Purpose and scope

Sunset has values that it makes by itself (`NOW`, `TODAY`, `GUID`, `RANDOM_INT(1, 6)`: README, "Values that
sunset makes"). The functions here work on a value that a row has: the day of a date, the first letter of a text,
a price with two decimals. With them, the answer that is wanted can be written in one statement, also together
with joins, grouping and sub-queries (`GROUP BY TRUNC(created)`, `SUBSTR(state, 1, 1)`,
`ROUND(SUM(quantity * price), 2)`).

The functions are the ones that other SQL databases have under the same names, so that what a user already
knows works. The set is kept to the functions that are used often, and each is small.

## 2. The functions

Every function is written with parentheses (`UPPER(name)`); a name without them is a column, as for the values
that sunset makes. The names are case insensitive. A function can be used wherever an expression can: the select
list, `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`, `ON`, `SET`, `VALUES`, inside an aggregate (`SUM(ROUND(x, 2))`),
and in a view.

### 2.1 Text

Positions and lengths are in **characters**, not bytes (`LENGTH('Åsa')` is 3), counted from 1.

| Function | Gives | Example |
|---|---|---|
| `LENGTH(s)` | the number of characters | `LENGTH('Paid')` is 4 |
| `UPPER(s)`, `LOWER(s)` | the text in capitals, in small letters (also å, ä, ö and the other letters of the Latin, Greek and Cyrillic alphabets that have one) | `UPPER('Paid')` is `'PAID'` |
| `TRIM(s)`, `LTRIM(s)`, `RTRIM(s)` | the text without the blanks at both ends, at the start, at the end | `TRIM('  a ')` is `'a'` |
| `SUBSTR(s, start)`, `SUBSTR(s, start, n)` (also `SUBSTRING`) | the part from character `start` (to the end, or `n` characters); a negative `start` counts from the end | `SUBSTR('Paid', 1, 1)` is `'P'`, `SUBSTR('Paid', -2)` is `'id'` |
| `REPLACE(s, from, to)` | the text with every `from` replaced by `to` | `REPLACE('a-b-c', '-', '/')` is `'a/b/c'` |
| `INSTR(s, part)` | the position of the first `part` in `s`, 0 when it is not there | `INSTR('Shipped', 'p')` is 4 |
| `LPAD(s, n)`, `LPAD(s, n, fill)`, `RPAD(...)` | the text made `n` characters long, filled at the start (end) with spaces or `fill`, or cut | `LPAD('7', 3, '0')` is `'007'` |
| `CONCAT(a, b, ...)` | the texts after each other (up to 32); a `NULL` is left out | `CONCAT(first, ' ', last)` |
| `a \|\| b` | the same as an operator; `NULL` with a `NULL`, as in SQL | `name \|\| ' (' \|\| state \|\| ')'` |

A number or a date given to a text function is its text (`LENGTH(123)` is 3, `SUBSTR(created, 1, 4)` is the year
as text).

### 2.2 Numbers

| Function | Gives | Example |
|---|---|---|
| `ROUND(x)`, `ROUND(x, n)` | `x` rounded to `n` decimals (0 if none; a negative `n` rounds to tens, hundreds), halves away from zero | `ROUND(123.432344, 2)` is 123.43, `ROUND(2.5)` is 3, `ROUND(1234, -2)` is 1200 |
| `TRUNC(x)`, `TRUNC(x, n)` | `x` cut to `n` decimals, towards zero | `TRUNC(-1.99)` is -1 |
| `FLOOR(x)`, `CEIL(x)` (also `CEILING`) | the whole number below or above | `CEIL(1.2)` is 2 |
| `ABS(x)`, `SIGN(x)` | the value without its sign; -1, 0 or 1 | |
| `POWER(x, y)`, `SQRT(x)` | `x` to the power of `y`; the square root | `SQRT(-1)` is an error |

The type follows the value: `ROUND` of an `INT` is an `INT`, of a `REAL` a `REAL` (`ROUND(x, 0)` of a `REAL` is a
`REAL` with no decimals; `CAST(ROUND(x) AS INT)` makes it an `INT`). `FLOOR` and `CEIL` of a `REAL` give an `INT`,
and an error when it does not fit. `POWER` and `SQRT` give a `REAL`.

### 2.3 Dates

| Function | Gives | Example |
|---|---|---|
| `TRUNC(d)` | the day of `d`, at 00:00:00 | `TRUNC(created)` is 2026-11-24 for 2026-11-24T21:27:27.521Z |
| `TRUNC(d, unit)` | the start of the `'year'`, `'quarter'`, `'month'`, `'week'` (Monday), `'day'`, `'hour'` or `'minute'` | `TRUNC(created, 'month')` is 2026-11-01 |
| `YEAR(d)`, `QUARTER(d)`, `MONTH(d)`, `DAY(d)` | an `INT`: the year, 1 to 4, 1 to 12, 1 to 31 | `GROUP BY YEAR(created), MONTH(created)` |
| `WEEK(d)`, `WEEKDAY(d)` | the ISO week (1 to 53), the day of the week (1 Monday to 7 Sunday) | |
| `HOUR(d)`, `MINUTE(d)` | an `INT`: 0 to 23, 0 to 59 | |
| `EPOCH_MS(d)` | an `INT`: the milliseconds from 1970-01-01T00:00:00Z to `d` (rounded down before 1970) | `EPOCH_MS('2025-06-14')` is 1749859200000; for a table that keeps its times as numbers: `ARCHIVE candles WHERE timestamp < EPOCH_MS(NOW - 548)` |

All of them work in UTC, as every date of sunset is. The text of a date can be given (`YEAR('2026-11-24')`).

In a `WHERE`, `created = '2026-11-24'` already finds every row of that day (the text of a day stands for the whole
day) and uses an index on `created`; `TRUNC(created) = '2026-11-24'` finds the same rows but reads every row, as
any function of a column does. `TRUNC` is meant for the select list and `GROUP BY`.

### 2.4 Formatting: TO_CHAR

`TO_CHAR(x, pattern)` is the text of a date or a number in a pattern; it is a `TEXT`, and `NULL` when `x` is. Which
pattern is read follows the type of `x`: a `DATE` (or a text that is a date) takes a date pattern, an `INT` or a
`REAL` a number pattern.

**Dates.** The parts are found in any case; a name takes the case of its pattern (`MON` is `NOV`, `Mon` is `Nov`, `mon`
is `nov`; the same for `MONTH`, `DY` and `DAY`). Names are English and are not padded. What is not a letter is kept as
it is, and text is written in double quotes: `'YYYY"T"HH24'`. Any other letter is an error.

| Part | Gives |
|---|---|
| `YYYY`, `YY` | the year, 4 digits or the last 2 |
| `Q` | the quarter, 1 to 4 |
| `MM`, `MON`, `MONTH` | the month: 01 to 12, `Nov`, `November` |
| `IW` | the ISO week, 01 to 53 (as `WEEK`) |
| `DDD`, `DD`, `D` | the day of the year (001 to 366), of the month (01 to 31), of the week (1 Monday to 7 Sunday, as `WEEKDAY`) |
| `DY`, `DAY` | the day of the week: `Tue`, `Tuesday` |
| `HH24`, `HH12` (or `HH`), `MI`, `SS` | the hour 00 to 23, 01 to 12, the minute, the second, each in 2 digits |
| `MS`, `US` | the milliseconds (3 digits), the microseconds (6 digits) of the second |
| `AM`, `PM` (or `am`, `pm`) | `AM` or `PM` (`am`, `pm`) for the hour |

`TO_CHAR(created, 'YYYY-MM-DD HH24:MI')` is `2026-11-24 21:27`; `TO_CHAR(created, 'Dy DD Mon YY')` is `Tue 24 Nov 26`.

**Numbers.** `9` is a digit that is a blank in front of the number, `0` a digit that is shown as `0` in front, `,` a
thousands separator (shown only after a digit), `.` the decimal point. The number is rounded to the decimals of the
pattern. The answer is as wide as the pattern with a place in front for the sign, so numbers in a column line up: a
negative number has its `-` right before the first digit. `FM` at the start takes away the blanks, the place of the
sign and the `0` at the end of 9-decimals; `S` after it always gives a sign. A number with more digits than the
pattern has gives `#` as many as the pattern.

`TO_CHAR(1234567.891, '9,999,999.99')` is `" 1,234,567.89"`, `TO_CHAR(-1234.5, '99,999.00')` is `" -1,234.50"`,
`TO_CHAR(42, '0000')` is `" 0042"`, `TO_CHAR(1234, 'FM9,999')` is `"1,234"`, `TO_CHAR(12345, '999')` is `"###"`.
An `INT` is formatted from its digits, so no large `INT` loses any.

### 2.5 NULL and choices

| Function | Gives | Example |
|---|---|---|
| `COALESCE(a, b, ...)` | the first value that is not `NULL` | `COALESCE(email, 'none')` |
| `NULLIF(a, b)` | `NULL` when `a = b`, else `a` | `total / NULLIF(count, 0)` |
| `GREATEST(a, b, ...)`, `LEAST(a, b, ...)` | the largest, the smallest (`NULL` if one is `NULL`) | `GREATEST(price, 10)` |
| `CASE WHEN c THEN v [WHEN ...] [ELSE e] END` | the value of the first condition that is true (`NULL`, or `e`, when none is) | `CASE WHEN qty = 0 THEN 'out' WHEN qty < 5 THEN 'low' ELSE 'ok' END` |
| `CASE x WHEN v1 THEN r1 [WHEN ...] [ELSE e] END` | the same, comparing `x` with each `v` | `CASE state WHEN 'Paid' THEN 1 ELSE 0 END` |

`COALESCE`, `GREATEST` and `LEAST` take up to 32 values.

### 2.6 Types

| Function | Gives |
|---|---|
| `CAST(x AS INT)`, `CAST(x AS REAL)`, `CAST(x AS TEXT)`, `CAST(x AS DATE)` | the value in that type: `CAST('42' AS INT)` is 42, `CAST(2.7 AS INT)` is 2 (cut, as `TRUNC` does), `CAST(created AS TEXT)` its text, `CAST('2026-11-24' AS DATE)` that day; a value that cannot be converted is an error that names it |

## 3. The rules for all of them

- **NULL in, NULL out**: a `NULL` argument gives `NULL`, except where section 2 says otherwise (`COALESCE`,
  `NULLIF`, `CONCAT`, `CASE`).
- **A wrong type is an error that names the function** ("ROUND takes a number, not a TEXT"), never a silent
  `NULL`. A wrong number of arguments is an error when the statement is parsed ("SUBSTR takes 2 or 3 arguments,
  not 1").
- **A value that is the same in the whole statement is worked out once** (`ROUND(TODAY - 7, 0)`, `UPPER('a')`), as
  for `NOW`. So `WHERE created >= TRUNC(NOW, 'month')` uses an index on `created`.
- **`DESCRIBE` of a view** gives the type of a column made by a function when it is certain (`LENGTH` an `INT`,
  `UPPER` a `TEXT`, `ROUND(price, 2)` the type of `price`).

## 4. How a day is written

A `DATE` is one moment, and was written with its time: `2026-11-24T00:00:00Z`. `TRUNC(created)` gives a day, and
the user who asks for it wants to see `2026-11-24`. So **a date at exactly 00:00:00 (UTC) is written as the day
only**, `2026-11-24`, everywhere a date is written: the formats of the shell, JSON over the API, the cells of
Sunset Studio and `CAST(d AS TEXT)`. A date with a time keeps it.

The value itself is unchanged: it is stored and compared as before, and the text `2026-11-24` read back is that
day at 00:00:00, so a value can go out and in again unchanged. Every date that was written as a day
(`DEFAULT TODAY`, `'2026-01-01'` in an `INSERT`) also looks like a day, as it was written. A program that reads
dates must accept a date without `T00:00:00Z`; ISO 8601 has both forms.

One consequence is handled in Sunset Studio: the text of a day in a `WHERE` stands for the whole day, so a key that
is a date and is read back as `2026-01-01` would find every row of that day. Sunset Studio therefore compares a key
that is a date with `CAST(? AS DATE)`, which is one moment.

## 5. How it is built

- **A function of values is a node of its own** in an expression (`EX_FUNC` in `src/ast.h`), kept apart from the
  values that sunset makes (`src/gen.c`). Its arguments are in a list, up to 32. The functions, with their
  names, their numbers of arguments and the type of their answer, are a table in `src/func.c`, which also works
  them out.
- **`||`, `CASE` and `CAST` are syntax**, not functions: `||` is an operator (`OP_CONCAT`), `CASE ... END` a node
  with its conditions and values in its list (`EX_CASE`), and `CAST(x AS type)` a node with the type
  (`EX_CAST`).
- **Text in characters** uses the helpers of UTF-8 that `LIKE` already had. `UPPER` and `LOWER` of letters beyond
  ASCII (å, é, ß, ...) use a small table of the Latin, Greek and Cyrillic letters, and no locale, so the answer is
  the same on every computer.
- **Tab** offers the functions where an operand can come, as it offers `NOW`.
- **Sunset Studio** needs nothing of its own: a column made by a function is not a column of a table, so it is not
  edited, as no expression is.
- **Help**: a table of the functions in the shell (`help functions`), in Sunset Studio, in both help pages and in
  the README.

## 6. Decisions

| Question | Decision | Why |
|---|---|---|
| Which functions | those of section 2: text, numbers, dates, `COALESCE` and the other choices, under the names that other databases use | the ones that are used most, each small |
| `CASE`, `\|\|` and `CAST` | included, as syntax | `CASE` is what most reports need; `\|\|` and `CAST` are what users write |
| How a date at 00:00:00 is written | as the day only (`2026-11-24`), everywhere | `TRUNC(created)` shows what is asked for, and the value is the same |
| Positions and lengths of text | in characters, from 1, negative from the end | `å` is one letter to the user |
| A wrong type or number of arguments | an error that names the function | as in the rest of sunset: no silent `NULL` |
| Formatting | one function, `TO_CHAR`, with the patterns that Oracle and PostgreSQL share for the common parts | reports are written with it, and the pattern is known from elsewhere |
| Where the functions live | a node of their own and a table in `src/func.c`, not among the values that sunset makes | a function of values takes any number of arguments and depends on the row; a value that sunset makes does neither |

## 7. Not included

- The rest of the patterns of `TO_CHAR` in other databases (`FM` in dates, `PR`, `RN`, `L`, `th`, names in other
  languages, padded names), and `TO_DATE` and `TO_NUMBER` (read a text with a pattern; `CAST` reads the standard
  forms).
- Regular expressions, `SPLIT`, functions of JSON, and functions that the user defines.
- Time zones: every date is UTC.

## 8. Tests

- `test_functions` (in `tests/test_engine.c`) covers every function: characters of several bytes, negative
  positions, `NULL`, every error; halves, a negative `n`, `INT` and `REAL`; each unit of `TRUNC`, ISO weeks across
  the new year, leap days; `COALESCE`, `NULLIF`, `GREATEST`, `LEAST`, `CASE` and `CAST`, also in `GROUP BY` and
  `ORDER BY`; and the types of a view's columns in `DESCRIBE`.
- `test_functions` checks `TO_CHAR` of dates (every part, the case of names, text in quotes, an ISO week at the new
  year) and of numbers (grouping, zeros, signs, `FM`, a number that does not fit, an `INT` of 19 digits) and its errors.
- `test_date` and `test_gen` cover the day written without its time, and every test that shows dates follows it.
- `test_grammar` and `test_complete` cover `CASE` and the functions in Tab; the fuzz test parses them.
