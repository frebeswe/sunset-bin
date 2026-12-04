# Values that sunset makes, DEFAULT and ON UPDATE

This document describes the values that Sunset can make by itself (the time, unique ids, random numbers, who and where the client is), the
counters and other rules that fill a column when a row is written (`DEFAULT`), and the rules that keep a column up to date when a row is
changed (`ON UPDATE`). It describes how each kind of value is made and why, what is the same in a whole statement and what is new every
time, how the counters work, and what is checked when a default or a rule is made. It ends with the decisions, what was left out and how
it is tested. The types of the values are described in `docs/types.md`, functions of values in `docs/functions.md`, and who a client is in
`docs/contexts.md` and `docs/remote.md`.

## 1. Purpose and scope

A row needs values that no client should have to invent: the time it was made, an id that nobody else has, a version that tells whether it
changed, who wrote it. Making them in the database means that every client gets them the same way, and that they are right when several
clients write at once. They are used in three places:

- in **any expression** (`UPDATE t SET changed = NOW`, `WHERE created >= TODAY - 7`, `SELECT GUID`);
- as the **`DEFAULT`** of a column, for a row that does not give the column a value;
- as the **`ON UPDATE`** rule of a column, for a row that is changed and does not give the column a value.

A value that is made is never a way to make a row depend on something that is not in the statement: the same statement run twice gives the
same answer except where it asks for a time, a random number or a counter.

## 2. The values

A value is written as a word, `NOW`, or as a call, `NOW()` or `RANDOM_INT(1, 6)`. **A bare word is a column first**: a table that has a column
called `token_label` keeps it, and `TOKEN_LABEL()` with parentheses is the value. The names are case insensitive and are not reserved words (`DATABASE` is one for another reason).

| Value | Gives |
|---|---|
| `NOW` | a `DATE`: this moment, in milliseconds |
| `TODAY`, `YESTERDAY`, `TOMORROW` | a `DATE`: that day at 00:00:00 (UTC) |
| `EPOCH` | a `DATE`: 1970-01-01 |
| `START_OF_WEEK`, `NEXT_WEEK` | a `DATE`: the Monday of this week, and the Monday after it |
| `START_OF_MONTH`, `END_OF_MONTH`, `START_OF_YEAR` | a `DATE`: the first day of the month, the last day of the month, the first day of the year |
| `CURRENT_YEAR`, `CURRENT_QUARTER`, `CURRENT_MONTH`, `CURRENT_DAY` | an `INT`: the year, 1 to 4, 1 to 12, 1 to 31 |
| `UNIX_TIME` | an `INT`: the seconds since 1970 |
| `GUID` (also `UUID_V4`) | a `TEXT` of 36 characters: a random UUID, version 4 |
| `UUID_V7` | a `TEXT` of 36 characters: a UUID that begins with the time, so that they sort in the order they were made |
| `ULID` | a `TEXT` of 26 characters that also sort in time order |
| `SHORT_ID` | a `TEXT` of 10 random characters (base 32) |
| `TOKEN` | a `TEXT` of 32 random hexadecimal digits (128 bits) |
| `RANDOM_TEXT(n)` | a `TEXT` of `n` random letters and digits (1 to 1 000) |
| `SNOWFLAKE` | an `INT`: a 64-bit number that begins with the time and only grows |
| `RANDOM` | a `REAL` from 0 up to but not including 1 |
| `RANDOM_INT`, `RANDOM_INT(max)`, `RANDOM_INT(min, max)` | an `INT`: from 0 to 2 147 483 647, from 0 to `max`, or from `min` to `max` (both included) |
| `ZERO`, `ONE`, `EMPTY`, `BLANK` | `0`, `1`, `''` and `' '` (one space) |
| `IDENTITY` | an `INT`: 1, 2, 3 ... one counter for the table (only as a `DEFAULT`) |
| `SEQUENCE` | an `INT`: 1, 2, 3 ... one counter in each context (only as a `DEFAULT`) |
| `VERSION` | an `INT`: 1 as a `DEFAULT`; as an `ON UPDATE` rule the column plus one (only as the whole default or rule) |
| `COPY(column)` | the value of another column of the same row (only as a `DEFAULT`) |
| `HOSTNAME` | a `TEXT`: the name of the computer that has the database |
| `DATABASE` | a `TEXT`: the database that the statement runs in |
| `CONTEXT` | a `TEXT`: the context of the session, like `acme/sales`; `NULL` in `ALL` |
| `CLIENT_IP` | a `TEXT`: the address that the client connects from (`NULL` in the shell on its own computer, which is no connection) |
| `CLIENT_ID` | a `TEXT`: the name of the client: the registered client of its certificate, or else the name that it gave when it logged in |
| `TOKEN_ID` | a `TEXT`: the id of the token that opened the session (`admin` for the administrator token) |
| `TOKEN_LABEL` | a `TEXT`: the label of that token, or its id if it has none |
| `SESSION_ID` | an `INT`: the number of the session (`NULL` without one) |
| `SERVER_VERSION` | a `TEXT`: the version of sunset |

`NULL`, `TRUE` and `FALSE` are the usual literals, not values that are made.

### 2.1 The same in the whole statement, or new each time

A value is either **constant for the statement** or **new each time** it is worked out (`GenInfo.constant` in `src/gen.c`):

- **Constant:** every time and calendar value (`NOW`, `TODAY`, ..., `UNIX_TIME`, the `CURRENT_...` numbers), `ZERO`, `ONE`, `EMPTY`, `BLANK`, and
  every value that tells where and who (`HOSTNAME` to `SERVER_VERSION`). `NOW` is read once when the statement starts and is **one moment in a
  whole statement**, however many rows it makes, so an `INSERT` of a thousand rows gives them all the same `created`, and `UPDATE t SET a = NOW`
  gives the rows the same time. A constant value is worked out once: `WHERE created >= TODAY - 7` can use an index, as a literal can
  (`docs/planner.md`, section 4.1).
- **New each time:** the ids, `RANDOM_TEXT`, `SNOWFLAKE`, `RANDOM`, `RANDOM_INT`, and the counters. Each row gets its own. A statement that
  has one in a condition or a select list is not divided among the read threads, since the numbers would be drawn in another order
  (`docs/parallel-scans.md`, section 3.3).

The values that tell **who and where** are the same for every statement of a session, and are `NULL` when there is nothing to tell (the shell on
its own has no session, no client address and no token). The statement is given them when it starts (`GenEnv` in `src/gen.h`), and each thread has
its own, so a read on a read thread knows its own session.

### 2.2 How the ids are made

All randomness comes from the operating system (`plat_random_bytes`), read a block at a time into a pool of each thread. A number in a range is
drawn without favouring any value (`random_below` throws away the draws that would favour the low ones), so `RANDOM_INT(1, 6)` is a fair die.

- **`GUID`** is a UUID of version 4: 122 random bits.
- **`UUID_V7`** is 48 bits of time in milliseconds, then a counter and random bits. Ids made in the same millisecond have a rising counter, so
  they sort in the order they were made, and the counter goes on into the next millisecond if 4 096 are made in one. The clock that it reads
  never goes back, also across threads, so an id never gets a time earlier than the one before it.
- **`ULID`** is 48 bits of time and 80 random bits, written as 26 characters of base 32 that sort as the time does; two made in the same
  millisecond are in no particular order.
- **`SNOWFLAKE`** is 41 bits of milliseconds since 2026-01-01, 10 bits that are random for each process and 12 bits that count the ones of the
  same millisecond; the numbers only grow, and fit an `INT`.
- **`SHORT_ID`** is 10 characters of base 32 (50 bits), `TOKEN` is 128 random bits as hexadecimal, and `RANDOM_TEXT(n)` is `n` letters and digits.
- **`RANDOM`** is 53 random bits as a number from 0 up to but not including 1.

A time-ordered id (`UUID_V7`, `ULID`, `SNOWFLAKE`) is a good key for a table that is read in the order it was written, and an id that is random
is better where a client must not be able to guess the next one.

### 2.3 Calendar values

`TODAY` and the others are worked out from the moment of the statement, in UTC (`docs/types.md`, section 6). `START_OF_WEEK` is the Monday;
`END_OF_MONTH` is the last day, at 00:00:00; `CURRENT_QUARTER` is 1 to 4. `NOW` is truncated to whole milliseconds.

## 3. DEFAULT

A column can have a default: what it gets when an `INSERT` leaves the column out. It is an expression of values and constants with no columns
(only `COPY(column)` reaches another column), and it is worked out for each row:

```sql
CREATE TABLE task (
    id      INT PRIMARY KEY DEFAULT IDENTITY,             -- 1, 2, 3 ...
    uid     CHAR(36) DEFAULT UUID_V7,
    title   TEXT NOT NULL,
    status  TEXT DEFAULT 'PLANNED',                       -- a fixed word
    created DATE DEFAULT NOW,
    due     DATE DEFAULT TODAY + INTERVAL '14 days',
    prio    INT DEFAULT RANDOM_INT(1, 3),
    alias   TEXT DEFAULT COPY(title)                      -- the same as another column
);
INSERT INTO task (title) VALUES ('write the help');       -- the other columns get their defaults
INSERT INTO task VALUES (DEFAULT, DEFAULT, 'x', 'DONE', DEFAULT, DEFAULT, DEFAULT, DEFAULT);
UPDATE task SET status = DEFAULT WHERE id = 1;            -- asks for the default again
ALTER TABLE task ALTER COLUMN status SET DEFAULT 'NEW';   -- or DROP DEFAULT
```

- **At `INSERT`.** A column that is named gets what is given, `NULL` too (`VALUES (NULL)` is not the default). `DEFAULT` as a value
  (`VALUES (DEFAULT, ...)`, `SET column = DEFAULT`) asks for it. A column without a default gets `NULL`. The columns with `COPY` are filled last,
  so that the column they copy has its value.
- **Not at `UPDATE`.** A column that should be kept up to date by `UPDATE` has an `ON UPDATE` rule (section 4), or is written in the statement
  (`UPDATE t SET ..., updated = NOW`).
- **It is checked when it is made.** The default is worked out once and must make a value that the column can have, by the rules of
  `docs/types.md` (section 5): `DEFAULT 'abc'` on an `INT` column, `DEFAULT NOW` on an `INT`, or `DEFAULT 'abc'` on a `CHAR(2)` is an error (the
  text of a date is read as a date for a `DATE` column). It is kept in the catalog as text on the line of the column (`docs/storage.md`,
  section 3.1), and `DESCRIBE` shows it. A default cannot have a `?`, a column (but `COPY`), or a line break.
- **`IDENTITY` and `SEQUENCE`** make numbers (section 3.1). **`COPY(column)`** gives the value that another column of the row has got, the given
  one or its own default; the copied column cannot copy another, and cannot be renamed or dropped while it is copied. **`VERSION`** is 1.
- **`ALTER TABLE ... ADD COLUMN c type DEFAULT value`** gives the rows that are there the default too (a counter starts at 1 in them), so the column
  can be `NOT NULL` at once. `SET DEFAULT` and `DROP DEFAULT` change only what later inserts do.

### 3.1 The counters

`IDENTITY` is one counter for the table, and a table has at most one such column; `SEQUENCE` is one counter in each context, so each company has
its customer 1 (`docs/contexts.md`, section 7). Both need an `INT` column and can only be the whole default.

- **The counter is kept in memory.** The first number after a table has been opened is one more than the highest number that the column has (in
  the rows of the context, for a `SEQUENCE`), and the counter goes on from there. Nothing is written for it, so there is no file to keep right.
- **A number is not given again while the program runs**: not after its row is deleted, and not after a statement or a transaction that took it
  was refused or rolled back. After a restart, the first number is again one above the highest that is there, so the number of the last row that
  was deleted may be given again.
- **A number that is written by hand moves the counter on past it**, so a client that gives its own ids does not make the counter collide. A
  number that is changed by `UPDATE` is not noticed until the table is opened again; a clash is an error from the unique key.
- **The numbers can run out** at the largest `INT`, and the statement says so.
- A change of the columns (`ADD COLUMN`, `DROP COLUMN`, `MOVE COLUMN`) makes the counters start again from the numbers in the rows.

## 4. ON UPDATE

A column can have a rule for `UPDATE`, as it can have a default for `INSERT`: what it gets when an `UPDATE` changes the row and does not set the
column itself.

```sql
CREATE TABLE task (
    id         INT PRIMARY KEY DEFAULT IDENTITY,
    title      TEXT NOT NULL,
    version    INT NOT NULL DEFAULT VERSION ON UPDATE VERSION,   -- 1, then 2, 3 ... at each change
    updated    DATE DEFAULT NOW ON UPDATE NOW,
    updated_by TEXT DEFAULT TOKEN_LABEL ON UPDATE TOKEN_LABEL,
    edits      INT DEFAULT 0 ON UPDATE edits + 1                 -- an expression of the row
);
ALTER TABLE task ALTER COLUMN updated SET ON UPDATE NOW;         -- or DROP ON UPDATE

UPDATE task SET title = 'new' WHERE id = 1 AND version = 3;      -- 0 rows if someone got there first
```

- **The rule is an expression** of the values (`NOW`, `TOKEN_LABEL`, `CLIENT_ID`, `GUID` ...) and of the columns of the row, which have the values
  that they had *before* the `UPDATE`, as in a `SET` (`edits + 1` is the old number plus one). `IDENTITY`, `SEQUENCE`, `COPY` and `DEFAULT`
  cannot be in it.
- **`VERSION`** as the whole rule is the column plus one (`NULL` becomes 1). It is the value that tells whether a row has changed since it was
  read: `UPDATE ... WHERE id = ? AND version = ?` changes the row only if nobody else did, with no lock. It is the word and never a column: a table
  that has a column called `version` writes `ON UPDATE version + 1` for it.
- **Only when the row changes.** The rules run for a row when the `UPDATE` gives at least one of its columns a value that is not the one it had.
  `UPDATE t SET price = 9` when the price is 9 already changes nothing, and the version stays. To touch a row anyway, the column is set:
  `SET updated = NOW`.
- **A column that the statement sets is left as it is**: `SET version = 100` gives 100.
- **Locks and keys.** The columns that the rules write count as written by the statement: a lock that another session holds on such a cell makes
  the statement wait, and a unique index on one is checked. In a transaction the rules are worked out again at `COMMIT` from the committed row,
  so two transactions that change different cells of a row do not wait for each other and `version` counts both (`docs/transactions.md`,
  section 4).
- **The rule is checked when it is made.** It is tried on a row of sample values of the types of the columns, so a rule that cannot work
  (`ON UPDATE 'x'` on an `INT`, text plus a number) or whose result does not fit the column is refused. A column that a rule uses cannot be
  renamed or dropped (drop the rule first). The rules are in the catalog on a line of their own, `onupdate` (`docs/storage.md`, section 3.1).
- **`MOVE` and `INSERT` do not run the rules.**

## 5. Decisions

| Question | Decision | Why |
|---|---|---|
| Where values are made | in the database, in any expression, as a `DEFAULT` and as an `ON UPDATE` rule | every client gets the same value, and it is right when clients write at once |
| A word or a call | both, and a bare word is a column first | a table that has a column called `token_label` keeps it, and the parentheses always mean the value |
| `NOW` | one moment, in milliseconds, for the whole statement | the rows of one statement agree, and a condition on it can use an index |
| What is worked out once | the time and calendar values, the fixed ones, and who and where | they cannot differ between two rows of a statement |
| Ids | several kinds: random (`GUID`, `TOKEN`, `SHORT_ID`) and in time order (`UUID_V7`, `ULID`, `SNOWFLAKE`) | a key that sorts in the order of writing, and a key that cannot be guessed, are different needs |
| Randomness | the operating system's, with no bias in a range | the numbers must be right, not only random-looking |
| Who and where | `NULL` when there is nothing to tell | the shell by itself has no client, and a made-up value would be a lie |
| Counters | in memory, starting above the highest number in the rows; `IDENTITY` for the table, `SEQUENCE` for each context | no file to keep right; each context has its own 1, 2, 3 |
| A number that was taken | not given again while the program runs | a refused or rolled-back statement must not make two rows with one number |
| `DEFAULT` | an expression of values with no columns, except `COPY`, checked when it is made and kept as text | a default that cannot work is found when it is written, not at the first insert |
| `ON UPDATE` | an expression of the row as it was; only when the row changes; not for a column that the statement sets | a rule that fires on every touch would hide real changes, and the statement must be able to override |
| `VERSION` | the column plus one, with `NULL` as 0 | the check `WHERE version = ?` is the lost-update test with no lock |

## 6. Not included

- Sequences that are objects of their own (a counter shared by several tables, a counter that can be set or reset by a statement).
- Counters that are kept on disk, so that a number is never given again after a restart.
- A default that is a sub-query or a function of another row; a default that uses another column, other than `COPY`.
- Triggers, and `ON UPDATE` rules for `INSERT` or `MOVE`.
- A version of a row that counts across a `MOVE`, and the time of a row that is kept by the database without a column.

## 7. Tests

- `tests/test_gen.c` tests the values alone: the calendar values against known days, including the borders of weeks and months and leap
  years (`test_calendar`); each kind of id for its length, its alphabet and its version and variant bits, that 20 000 `UUID_V7` in a row
  sort in the order they were made and 20 000 `SNOWFLAKE` only grow, and the limits of `RANDOM_TEXT` (`test_ids`); that `RANDOM` and
  `RANDOM_INT` keep to their ranges, fall on every value, and refuse limits the wrong way round (`test_random`); and the values that
  depend on the surroundings (`test_surroundings`).
- `tests/test_engine.c` covers `DEFAULT` and `ON UPDATE` in statements: `test_defaults` (every kind of default for each type, `DEFAULT` as a value,
  the order of `COPY`, the counters across deletes, hand-written numbers and a restart, a default that does not fit, one with a column or a
  `?`), `test_alter_defaults` (`ADD COLUMN` with a default on rows that exist, `SET DEFAULT`, `DROP DEFAULT`, a counter on rows in several
  contexts) and `test_on_update` (each rule, `VERSION`, a rule that uses the old row, a column that the statement sets, a row that does not
  change, a rule that is refused, and a column that a rule uses that is renamed or dropped).
- `test_defaults` also checks `SEQUENCE` in each context and `IDENTITY` as one counter of the table; `tests/test_transactions.c` has a table
  with a `VERSION` column that two transactions change.
