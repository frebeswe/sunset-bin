# Types, NULL and dates

This document describes the values that Sunset holds and works with: the five types and how each is stored, `CHAR(n)`, `NULL` and the
three-valued logic around it, how values are compared and ordered, arithmetic, what is converted and what is refused, and dates: what a
`DATE` is, how one is written, how a date written with less than all of it stands for a period, how dates are calculated with, and how
they are shown. It ends with the decisions, what was left out and how it is tested. Functions of values are described in
`docs/functions.md`, the values that sunset makes in `docs/values.md`, and how comparisons use indexes in `docs/planner.md`.

## 1. Purpose and scope

A database that is used by many programs must mean the same thing to all of them by a number, a text and a moment. The design has three
aims:

- **Few types, each exact.** A column is `INT`, `REAL`, `TEXT`, `CHAR(n)` or `DATE`. Names from other databases (`VARCHAR`, `BIGINT`,
  `TIMESTAMP`) are refused with a message that says which type to use, so that nothing is silently something else.
- **No silent conversions.** A value goes into a column if it is of its type, or of a type that loses nothing (an `INT` into a `REAL`
  column, the text of a date into a `DATE` column). Everything else is an error that names the column and the types.
- **A moment is one value, in UTC.** A date is never a local time, so the same statement gives the same answer wherever the client is. A
  date that is written with less than all of it stands for a period, so that "the first of January" finds everything that happened that
  day.

## 2. The types

| Type | Is | Stored as |
|---|---|---|
| `INT` | a 64-bit signed integer | 8 bytes |
| `REAL` | a 64-bit floating point number | the 8 bytes of the number |
| `TEXT` | a UTF-8 string of any length | a length (4 bytes, so up to 4 GiB) and the bytes, with no terminating NUL |
| `CHAR(n)` | a UTF-8 string of at most `n` characters, `n` from 1 to 255 | as `TEXT` |
| `DATE` | a moment in time, in UTC | microseconds since 1970-01-01T00:00:00Z, 8 bytes |

`NULL` is not a type of a column: it is a value that any column that is not `NOT NULL` can hold (section 4). A value in memory is a tag and
one of an integer, a real or a pointer to a string (`Value` in `src/value.h`); the tags are the numbers of the file format
(`docs/storage.md`, section 4), so a new type is always added last.

These are the only types. A column type from another database is an error that says what to use (`unknown column type 'VARCHAR': use TEXT
(any length), or CHAR(n) for at most n characters`): `INTEGER`, `BIGINT`, `SMALLINT` and `TINYINT` give `INT`; `FLOAT`, `DOUBLE`, `DECIMAL`
and `NUMERIC` give `REAL`; `STRING`, `VARCHAR` and `CLOB` give `TEXT` or `CHAR(n)`; `TIMESTAMP`, `DATETIME` and `TIME` give `DATE`.

**There is no boolean type.** Truth is `INT`, `0` or `1`, and `TRUE` and `FALSE` are spellings of `1` and `0`. A condition of any other type
is an error.

**Numbers in a statement.** `42` is an `INT` and `4.5`, `1e3` and `2.5e-1` are `REAL`; a number written with a point or an exponent is a
`REAL`, also when it is whole. A negative number is written with `-`. An integer that does not fit in 64 bits, or a real that overflows, is
refused when the statement is read ("integer out of range").

**Text.** Strings are written in single quotes, with a quote inside written twice (`'it''s'`). Text is UTF-8, counted in characters, and
compared byte by byte, so there is no collation: `'a'` and `'A'` are different, and sorting is by the bytes of the characters. `LIKE` works
on text only: `%` matches any sequence of characters, `_` exactly one whole UTF-8 character, and it is case sensitive, with no `ESCAPE`.

### 2.1 CHAR(n)

`CHAR(n)` is a **limit, not a width.** A value is kept as it is written (it is never padded with blanks), and a value of more than `n`
characters is refused by `INSERT`, `UPDATE` and `INSERT ... SELECT`, with nothing changed: `column 'code' is CHAR(5): the value has 6
characters, at most 5 are allowed`. The length counts characters, not bytes (`å` is one). Otherwise a `CHAR(n)` is a `TEXT`: values are
compared and sorted as text, `LIKE` works, and it can be a primary key or be indexed. It is made for the columns of a key, where a bounded
length is wanted. The length of an existing column cannot be changed: a new column is made and filled with `INSERT ... SELECT`. `DESCRIBE`
shows `CHAR(n)`, and the catalog `char(n)` (`docs/storage.md`, section 3.1).

## 3. Comparing and ordering

Two values can be compared when neither is `NULL` and both are numbers (an `INT` and a `REAL` may be mixed), both are text, or both are dates.
Comparing text with a number is an error ("cannot compare INT with TEXT"), and so is any other mixture; the one exception is the text of a
date (section 5.3). `INT` with `INT` and date with date are compared as 64-bit integers; a number mixed with a `REAL` is compared as `REAL`s.

**One order for sorting and indexes** (`val_order`): `NULL` first, then values that can be compared, by value, then, for values that cannot,
by type. `ORDER BY`, the keys of an index (`docs/planner.md`, section 2) and the groups of `GROUP BY` all use it, so `1` and `1.0` are one key
and one group, and `NULL` is a group of its own.

## 4. NULL

`NULL` means "no value", and follows the rules of SQL:

- **Arithmetic and comparisons** with `NULL` give `NULL`, so `x = NULL` is never true; `x IS NULL` and `x IS NOT NULL` are the tests.
- **Three-valued logic.** `AND`, `OR` and `NOT` treat `NULL` as "not known": `NULL AND 0` is `0`, `NULL OR 1` is `1`, and `NULL AND 1`,
  `NULL OR 0` and `NOT NULL` are `NULL`. `AND` and `OR` stop at the side that decides the answer.
- **`WHERE`, `HAVING`, `ON` and `CASE WHEN`** let a row through only where the condition is true; `NULL` counts as false.
- **`IN`**: `x IN (...)` is `NULL`, not false, when `x` is `NULL`, or when no value matches and the list has a `NULL`; so `x NOT IN (1, NULL)` is
  never true (`docs/grouping.md`, section 2.4).
- **Aggregates** leave `NULL` out, except `COUNT(*)` (`docs/grouping.md`, section 2.1); `DISTINCT` and `GROUP BY` treat all `NULL`s as equal.
- **Functions** give `NULL` for a `NULL` argument, except `COALESCE`, `NULLIF`, `CONCAT` and `CASE` (`docs/functions.md`, section 3).
- **Keys.** A primary key and a unique index cannot hold `NULL` (the columns are `NOT NULL`), and a row is left out of an index when the first
  column of its key is `NULL` (`docs/planner.md`, section 2).

## 5. Arithmetic and conversions

**Arithmetic.** `INT op INT` gives an `INT` (`7 / 2` is `3`; `%` is the remainder); a `REAL` on either side gives a `REAL`. `%` needs integers.
Division by zero and integer overflow (also the one division that overflows, the smallest `INT` by `-1`) are errors: they are never wrapped around or turned into infinity.
Arithmetic on a text is an error ("arithmetic requires numbers"). `||` joins texts (`docs/functions.md`).

**Putting a value in a column** (`INSERT`, `UPDATE`, and the values of a `DEFAULT`) converts only what loses nothing:

- an `INT` in a `REAL` column becomes a `REAL`;
- the text of a date in a `DATE` column becomes a `DATE` (section 6.2);
- a value of the column's own type is kept, and a `CHAR(n)` is checked for its length;
- `NULL` goes in a column that is not `NOT NULL`;
- anything else is an error that says both types: `column 'qty' is INT but the value is REAL`. A decimal in an `INT` column, text in an `INT`
  column and a number in a `TEXT` column are all refused.

**`CAST(x AS INT | REAL | TEXT | DATE)`** is the one way to ask for a conversion, and the functions that take a text take the text of a number
or a date too (`docs/functions.md`). A value that cannot be converted is an error that names it.

**A `REAL` that is not finite.** Arithmetic on `REAL`s can overflow to infinity. A result is still a value, but the formats cannot write it as
a number: JSON writes `null`, and the other formats write `inf` or `nan`.

## 6. Dates

### 6.1 What a DATE is

A `DATE` is **one moment, in UTC**, with a date and a time of day. It is stored as microseconds since 1970-01-01T00:00:00Z, and the years that
exist are 0001 to 9999 in the proleptic Gregorian calendar, with no leap seconds (`src/date.c`). There is no time zone and no date without a
time of day: a client that wants only the date shows the first ten characters, and one that wants a local time converts it, so sunset never
has to guess a zone. Dates compare and sort by moment, can be a primary key or be indexed, and can be calculated with (section 6.4). A date
does not turn into a number or a `TEXT` by itself; `CAST` does it.

### 6.2 Writing a date

A date is written as ISO 8601, in a string:

| Written | Is |
|---|---|
| `'2026-01-01T23:20:01Z'` | one moment, exact (the seconds are there) |
| `'2026-01-01T23:20:01.5Z'` | with up to six decimals of the second |
| `'2026-01-02T00:20:01+01:00'` | a time with an offset from UTC, converted: the same moment as the line above it |
| `'2026-01-01T23:20Z'` | a minute (the seconds are left out) |
| `'2026-01-01'` | a day, UTC |
| `'2026-01'` | a month |
| `'2026'` | a year |

A time of day without its zone (`'2026-01-01T23:20:01'`) is refused, since it does not say which moment is meant. So are `2026-02-30`,
`24:00:00`, a leap second (`23:59:60`), more than six decimals, a space in place of the `T`, and years outside 0001 to 9999. The error says what
is wrong: `column 'at': '2026-02-30T00:00:00Z' is not a date (there is no such day in that month): write it like 2026-01-01T23:20:01Z`.

The text of a date has the type `TEXT` until it meets a `DATE`: in a `DATE` column, and next to a `DATE` in a comparison.

### 6.3 What is left out is the whole period

A date written with less than all of it stands for a **period**, from its first moment to just before the next period of the same size
(`date_parse_range` gives `[lo, hi)`, and whether it is exact):

- **Stored** (`INSERT`, `UPDATE`, `INSERT ... SELECT`, a `DEFAULT`): the first moment. `'2026-01-01'` is stored as `2026-01-01T00:00:00Z`,
  `'2026-07'` as `2026-07-01T00:00:00Z`, and `'2026'` as `2026-01-01T00:00:00Z`.
- **Searched for** (a comparison with a `DATE` in a `WHERE`, `ON`, `CASE`, ...): all of the period, so a row that has any moment of the day is
  found by the day. `created_at = '2026-01-01'` finds every row of that day, from `00:00:00` to `23:59:59.999999`, and `created_at = '2026-01'`
  every row of the month.

| In a condition | Finds the rows that are |
|---|---|
| `at = '2026-01-01'` | in that day |
| `at <> '2026-01-01'` | not in that day |
| `at < '2026-01-01'` | before the day begins |
| `at <= '2026-01-01'` | before the day ends: up to and including the day |
| `at > '2026-01-01'` | after the day has ended |
| `at >= '2026-01-01'` | from the beginning of the day |

The same holds for a month, a year and a minute, and the text can stand on the left (`'2026-01-01' < at`). With the seconds there is one
moment, and the comparison is exact: `at = '2026-01-01T12:30:00Z'` does not find a row at `12:30:00.5`. `DELETE FROM t WHERE at = '2026-01-01'`
deletes the whole day.

**Only a text that is written in the statement is a period**: a literal, or a `?` that has been given its value. Two columns are compared
exactly; so are a `TEXT` column and a `DATE` column (the text is read as the first moment of what it says, and an error if it is not a date),
and a `DATE` value that comes as a parameter. A day is a day in UTC: for a day somewhere else, the two limits are written with the offset
(`at >= '2026-01-01T00:00+01:00' AND at < '2026-01-02T00:00+01:00'`).

**A date at exactly 00:00:00 is shown as the day only** (`2026-01-01`), in every format and over the API, so `TRUNC(created)` shows what was
asked for; read back, it is the same moment, since the text of a day is stored as its first moment. A date with a time keeps it. One
consequence: a program that reads such a date and searches for it again (`WHERE at = ?` with `'2026-01-01'`) finds the whole day. To find
that one moment, `WHERE at = CAST(? AS DATE)` is used, and Sunset Studio does so for a key that is a date (`docs/functions.md`, section 4).

**Indexes.** An index on the column is used for a period: it is two bounds, found by binary search (`created_at = '2026-01-01'` is
`created_at >= '2026-01-01' AND created_at < '2026-01-02'`; `EXPLAIN` shows them), and a text of a date is never a pattern, as with
`LIKE '2026-01-01%'`. Only `<>` has to read the table (`docs/planner.md`, section 4.1).

### 6.4 Calculating with dates

The numbers are **days**:

| Expression | Is |
|---|---|
| `at + 10`, `10 + at` | the date ten days later (an `INT` or a `REAL`: `at + 0.5` is twelve hours later) |
| `at - 10` | ten days earlier |
| `later - at` | the number of days between two dates, as a `REAL` (`3.5`) |
| `at + INTERVAL '1 month 3 days'` | an interval added to a date |
| `at - INTERVAL '2 hours'` | an interval taken from a date |

An **interval** is a list of numbers with units: `'10 days'`, `'2 hours 30 minutes'`, `'1 year 2 months'`, `'-3 days'`, `'1.5 days'`. The units
are `year`, `month`, `week`, `day`, `hour`, `minute`, `second`, `millisecond` and `microsecond`, singular or plural. A year and a month must be
whole numbers, and a year is 12 months. **Months are calendar months, which are not all as long**, so an interval is kept as a number of months
and a number of microseconds (`interval_parse`), and is added in two steps (`date_add`): the months first, to the same day of the other month, or
to the last day of it when there is no such day (31 January plus `INTERVAL '1 month'` is 28 February, or 29 in a leap year), and then the rest
exactly.

An `INTERVAL` is not a value that a column can have or a result can show: it only goes with a date, added to it or taken from it
(`INTERVAL '1 day' - at` is an error, and so is an `INTERVAL` by itself as a value). It can also be added to the text of a date:
`'2026-01-31' + INTERVAL '1 day'`. A result that is not a date that exists is an error ("the date is out of range: the years are 0001 to 9999"),
and `NULL` plus anything is `NULL`. `interval` is not a reserved word: it is a column when no text follows it. Other calculations on a date
(`at + at`, `*`, `/`) are errors that say what a date can be added to.

### 6.5 Showing a date

A date is shown as `2026-01-01T23:20:01Z` (`date_format`). The seconds are always there; a fraction of a second is shown with three decimals
(`.500Z`), or six when there are microseconds, and not at all for whole seconds; and a date at exactly 00:00:00 is the day only
(section 6.3). The output formats (`json`, `csv`, `yaml`, `xml`, the table) and the server API all write a date as this one string, so every
client gets the same text.

## 7. Decisions

| Question | Decision | Why |
|---|---|---|
| Which types | `INT`, `REAL`, `TEXT`, `CHAR(n)`, `DATE`, and no others | each is exact and has one meaning; other databases' names are refused with a hint |
| Booleans | `INT`, `0` or `1`, with `TRUE` and `FALSE` as spellings | one less type, and the result of a comparison is already an `INT` |
| `CHAR(n)` | a limit on characters, not a width: no padding | padding gives comparisons that surprise, and a limit is what a key wants |
| Text order | byte by byte, case sensitive, no collation | the same on every computer, and an index can be searched by it |
| What goes into a column | only what loses nothing: `INT` into `REAL`, the text of a date into `DATE` | no silent change of a value; the rest is an error that names the types |
| Comparing different types | an error, except a date with the text of a date | a comparison that cannot be right must not give an answer |
| Arithmetic | `INT` stays `INT`, overflow and division by zero are errors | a wrong number is worse than a stopped statement |
| `NULL` | as in SQL: unknown, three-valued logic, a condition of `NULL` is false | what users of other databases know |
| What a date is | one moment in UTC, with a time of day | the same answer everywhere; no zone to guess |
| A date written with less than all of it | stored as its first moment, searched for as its whole period | `'2026-01-01'` stores what it says, and finds everything of that day |
| Which texts are periods | only a text that is written in the statement | two columns, or a date from a parameter, mean exactly what they hold |
| A date at midnight | shown as the day only | a day looks like a day, and the value is the same |
| Dates in arithmetic | numbers are days; intervals are months and microseconds, months first | a month is not a fixed length, and days are what people count |
| Time zones | none: the offset is converted when a date is written, and never kept | a stored moment never depends on where it was written |

## 8. Not included

- Other types: `DECIMAL` and fixed-point numbers, `BOOLEAN`, `BLOB` and `JSON`, a date without a time of day, a time of day alone, and a
  duration as a column type.
- Time zones and daylight saving time, a "local" date, and leap seconds.
- Collation: case-insensitive or language-aware order and comparison of text, and `ILIKE`.
- `LIKE` with `ESCAPE`, regular expressions, and `LIKE` on a number or a date.
- Changing the type or the length of an existing column (a new column is made and filled).
- Automatic conversion between a number and a text, or a date and a number.

## 9. Tests

- `tests/test_date.c` covers the date alone: writing (`test_parse`), the periods of a day, a month, a year and a minute (`test_periods`),
  every refusal (`test_refused`: no zone, `24:00:00`, a leap second, a day that does not exist, too many decimals, a space for the `T`),
  showing (`test_format`), the round trip of text to moment and back (`test_round_trip`) and intervals with months of different lengths
  (`test_intervals`).
- `tests/test_engine.c` covers the types in statements: `test_expressions` (operators, precedence, three-valued logic, comparisons that are
  refused, overflow, division by zero), `test_char_columns` (the limit in characters, `INSERT ... SELECT`, `UPDATE`, a key, `DESCRIBE`),
  `test_date_columns` (what goes into a `DATE` column and what does not, every format), `test_date_periods` (each comparison against a day, a
  month, a year and a minute, the text on either side, an index range and its `EXPLAIN`, `DELETE` of a day, and the texts that are not periods)
  and `test_date_arithmetic` (days, `INTERVAL`, the difference of two dates, the ends of the range of years, `NULL`).
- `tests/test_json.c` and `tests/test_format.c` check that every format writes values and dates the same way.
