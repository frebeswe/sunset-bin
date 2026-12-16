# Tables, keys and ALTER TABLE

This document describes the table as the thing that holds rows: what a table is, how it is made and dropped, how its primary key, its
unique indexes and its other indexes are declared and what they promise, and the changes that `ALTER TABLE` can make, one at a time, with
what each costs, what makes it wait and what makes it refuse. It ends with the decisions, what was left out and how it is tested. How
the files of a table are written and what a crash can leave is in `docs/storage.md`, how an index finds rows in `docs/planner.md`, and the
rules of lists, foreign keys and shared tables in `docs/lists-and-foreign-keys.md` and `docs/contexts.md`; the statements are listed in the
README ([DDL](https://github.com/frebeswe/sunset/blob/main/README.md#ddl)).

## 1. Purpose and scope

A table is the part of a database that a program works with most, and its structure changes over the years: a column is added, a name
is wrong, a key was forgotten. The design has four aims:

- **A table says what it is.** The types, the keys, the defaults, the lists and the foreign keys of a table are its structure, and a
  statement that breaks them is refused, so that a program does not have to check.
- **The structure can be changed while the database is in use.** Every change to a table is one statement, and the database is either
  as it was or as it became, also if the program stops in the middle (`docs/storage.md`, section 7).
- **A change that could lose data is refused, and says how to do it safely.** A column is not made `NOT NULL` over rows that hold
  `NULL`, a key is not made over rows that repeat it, and the message says what to do first.
- **A change is cheap when it can be.** A change that touches only the catalog is instant; a change that moves the values of every row
  writes the table again, and the document says which is which.

## 2. What a table is

A table has a **name**, **columns** and **rows**. In the catalog (`docs/storage.md`, section 3.1) it is a `table` line with a `col` line
for each column and the lines of its keys; in memory it is a `Table` (`src/table.h`):

- A **column** has a name, a type (`INT`, `REAL`, `TEXT`, `CHAR(n)` or `DATE`, `docs/types.md`), whether it may be `NULL`, whether it is
  part of the primary key, and, as text, its `DEFAULT`, its `ON UPDATE` rule and its lookup list. A column is found by its **position**,
  and the position is the order of `SELECT *`, `DESCRIBE` and an `INSERT` without a list of columns.
- A **row** has a **row id**, which is never reused and never changes (it is what an index entry and a cell lock point at), its values,
  and its **context** (the stamp, `docs/contexts.md`, section 2.2). The rows are kept in memory sorted by row id, and in the file in the order
  in which they were written.
- A table has its **indexes** (the one of the primary key, and the others), its **foreign keys** (as the child), the **counters** of its
  `IDENTITY` and `SEQUENCE` columns (`docs/values.md`, section 3.1), and whether it is **shared**.
- A table has **one file**, `<table>.tbl`, a heap file that is only added to (`docs/storage.md`, section 4). The name of the file is the name of the table
  when it is made, and stays when the table is renamed. It can be given another name (`RENAME FILE`, section 5.1), and a database can make
  the names of its files up, 16 random characters each and no ending (`docs/storage.md`, section 3.4).

**Names.** A table, a lookup list and a view can all stand after `FROM`, so they share their names in a database: a name that one of them has
cannot be given to another (`docs/views.md`, section 1). An index, a database and a context have names of their own. A name is lower case,
at most 64 characters, `a-z 0-9 _` and not reserved (`docs/sql-front-end.md`, section 2).

## 3. Making and dropping a table

`CREATE TABLE [IF NOT EXISTS] name (columns and keys)` checks everything before it writes anything, and does so in this order:

1. The `DEFAULT` of each column is checked against the other columns and the type of its column, and written as text, and so is each
   `ON UPDATE` rule (`docs/values.md`, sections 3 and 4).
2. The list of a column is checked: it exists, it has the type of the column, a `TEXT` or `DATE` column has none, and a shared table uses
   only shared lists (`docs/lists-and-foreign-keys.md`, section 2.2).
3. The primary key is made, the foreign keys are resolved (the other table and its key exist, the columns have the same types, a shared
   table does not refer to an ordinary one, and a key to a shared table does not cascade), and the index of each foreign key is made
   (`docs/lists-and-foreign-keys.md`, sections 3.1 and 3.5).
4. The table file is written, then the catalog, which is the commit point. A crash in between leaves a file that nothing refers to.

`CREATE SHARED TABLE` makes a table of base data that is read from the contexts below where a row is written (`docs/contexts.md`, section 8).
`IF NOT EXISTS` makes a name that is in use a message and not an error.

`DROP TABLE [IF EXISTS]` is refused while a view reads the table or another table has a foreign key to it, and **waits** until no other session
holds a lock in it (`docs/remote.md`, section 4.3), since the table is about to be freed; the locks of the session itself end. The catalog is
written without the table first, and then the files are removed, so a crash in between leaves files that nothing refers to.

## 4. Keys and indexes

**The primary key** is at most one for a table, on one column or as a constraint on up to eight columns (`INDEX_MAX_COLS`). It is a unique
index named `pk_<table>`, its columns are `NOT NULL`, and the order of the columns is the order in which they were written. The index cannot be
dropped with `DROP INDEX`; `ALTER TABLE ... DROP PRIMARY KEY` does it.

**A unique index** (`CREATE UNIQUE INDEX`) promises that the combination of its columns is not repeated, within a context (`docs/contexts.md`,
section 7). Its columns are made `NOT NULL`, and the statement is refused if a row already has `NULL` in one of them, or repeats the key; the message
names the column and the number of rows. The columns stay `NOT NULL` if the index is dropped, since the table does not remember what they were before.
A database that was made before this rule, and has a unique index on columns that may be `NULL`, opens and works as it did, with a `NULL` in a key never
counting as a repeat.

**An ordinary index** (`CREATE INDEX`) is on one to eight columns, each at most once, sorted by the first column, then the second, and so on. A row
is left out of it when the **first** column of its key is `NULL`, so a search that fixes the first columns still finds the rows that have `NULL` in a
later one.

An index name is unique in the whole database. An index is built from the rows that are in memory when it is made; it is checked against the memory
limit once it is built, and **taken away again if it does not fit**, with a message that says how much it would need (`docs/remote.md`, section 5.9).
`DROP INDEX` waits for the locks that other sessions hold in the table. `ALTER INDEX ... RENAME TO` changes the name in the catalog (the index file follows when the database is closed, unless the index has a file name of its own), and
is refused for the index of a primary key, whose name follows the table. `ALTER INDEX ... RENAME FILE TO 'name'` gives the file of the index
another name than the index's (`docs/storage.md`, section 3.4); it works for the index of a primary key too, as only the file changes.

## 5. ALTER TABLE

One statement changes one thing. Each change is made in memory first and the catalog is written last, so a change that cannot be written is
undone, and the catalog is the commit point (`docs/storage.md`, section 7).

### 5.1 The changes, and what each costs

| Change | What it does | Cost | Waits for locks |
|---|---|---|---|
| `ADD COLUMN` (last) | the column is added, `NULL` in the rows that exist, or the `DEFAULT` of the column | the table is written again | no |
| `ADD COLUMN ... FIRST \| AFTER c` | the same, at that place | the table is written again | yes |
| `DROP COLUMN` | the column and its values are removed | the table is written again | yes |
| `MOVE COLUMN c FIRST \| AFTER d` | the order of the columns changes | the table is written again | yes |
| `RENAME FILE TO 'name'` | the file of the table gets that name; nothing else changes | the table is written again | no |
| `RENAME COLUMN`, `RENAME TO` | the name changes; the keys, indexes, defaults, lists and foreign keys follow | instant | no |
| `ADD PRIMARY KEY (...)`, `DROP PRIMARY KEY` | the key and its index are made or taken away | instant (the index is built in memory) | no |
| `ALTER COLUMN c SET NOT NULL`, `DROP NOT NULL` | whether the column may be `NULL` | instant | no |
| `SET DEFAULT`, `DROP DEFAULT`, `SET ON UPDATE`, `DROP ON UPDATE` | the rule of the column; the rows are not touched | instant | no |
| `SET LIST`, `DROP LIST` | the lookup list of the column; the rows are not touched | instant | no |
| `ADD FOREIGN KEY`, `DROP FOREIGN KEY` | a foreign key and its index | instant (`ADD` reads the rows to check them) | no |
| `SET SHARED`, `SET NOT SHARED` | the kind of the table | instant (the rules are looked at first) | no |
| `SET STORAGE DISK`, `SET STORAGE MEMORY` | where the rows and the indexes are held: read from their files, or in memory (`docs/disk-rows.md`, `docs/disk-indexes.md`) | the table is written again, and so is each index | no |

A change that moves cells (a column added in the middle, dropped or moved) changes the **numbers** of the columns after it, and a cell lock names a
cell by its number, so it waits like `DROP TABLE` until no other session holds a lock in the table, and the locks of the session that runs it end.
The changes that do not move a cell leave every lock where it is.

A change that writes the table again writes a **new table file** (`<table>.1.tbl`, or the next name that is free) and syncs it, replaces the catalog to
point at it, and deletes the old file. In memory the new rows and file are swapped in first and swapped back if the catalog cannot be written
(`TableAlter` in `src/table.c`), so a failure leaves the table as it was, and a crash leaves either the old file or the new one in use. It takes
time in proportion to the size of the table. The indexes name their columns by number, so they are renumbered at the swap and saved again when
the database is closed. `ADD COLUMN` also looks at the memory limit first, since every row gets one more value.

### 5.2 What each change refuses

- **`ADD COLUMN`** refuses a name that the table has. A column with `NOT NULL` is allowed when the table has no rows or when the column has a
  `DEFAULT`, which the rows that exist get (a counter starts at 1 in them, and in each context for `SEQUENCE`); otherwise the message says to add it
  without `NOT NULL`, fill it in and then use `SET NOT NULL`. A primary key cannot be added with a column. A list or a foreign key on the new column is
  checked as for a new table, and a default that a list does not hold is only counted (`docs/lists-and-foreign-keys.md`, section 2.2).
- **`DROP COLUMN`** refuses the primary key column, the only column of the table, a column that has an index (drop the index first), a column that is in
  a foreign key or that a foreign key refers to, a column that the `COPY(...)` of a `DEFAULT` or an `ON UPDATE` rule of another column uses, and a column that
  a view reads (`docs/views.md`, section 5).
- **`RENAME COLUMN`** is refused for a column that the `COPY(...)` of a `DEFAULT` or an `ON UPDATE` rule uses and for a column that a view reads, and
  **`RENAME TO`** for a table that a view reads; both are refused for a name that is in use. The primary key index follows a renamed table
  (`pk_<table>`), and so do the foreign keys of other tables that refer to it.
- **`RENAME FILE`** is refused for a name that is not a name for a file (lowercase letters, digits, `_` and `.`), one that the table has already, one
  that another table's file has, and one that a file of the directory has (`docs/storage.md`, section 3.4). The rows are written to the new file before
  the catalog is, so the table is whole whichever way a stop falls.
- **`ADD PRIMARY KEY`** is refused for a table that has one (drop it first), if two rows have the same key or a row has `NULL` in a column of it (the
  message names the column and the number of rows), and for a column that is listed twice. The columns become `NOT NULL`.
- **`DROP PRIMARY KEY`** is refused while a foreign key refers to it. The columns stay `NOT NULL`.
- **`SET NOT NULL`** is refused while a row has `NULL` in the column (the message gives the number of rows). **`DROP NOT NULL`** is refused for a column of the
  primary key or of a unique index. A column that is as asked already is left as it is.
- **`SET SHARED`** and **`SET NOT SHARED`** are refused when a rule of shared tables would break (section 6).
- **A change to a table that has a view reading what it changes**, and any change while a transaction is open (`docs/transactions.md`, section 3), are refused.

## 6. Shared tables

A table is shared or ordinary from the day it is made, and the administrator can change it (`ALTER TABLE ... SET [NOT] SHARED`) when no rule is broken
(`docs/contexts.md`, section 8). To make a table **shared** it must not use an ordinary list, must not refer to an ordinary table, must not be the
target of a foreign key that cascades, and no key may be in two contexts of one system (a key of a shared table is unique within a system, so a
key that is in two of them would make one row ambiguous); to make it **ordinary** no shared table may refer to it, and every row that refers to
it must have its parent in its own context and not in one above it. The message names the table or the key.

## 7. Decisions

| Question | Decision | Why |
|---|---|---|
| One change or several | one for each `ALTER TABLE` | each statement is one commit, and the message of a refusal is about one thing |
| What decides a change | the catalog is written last | a crash leaves the old database or the new one, never a half |
| Moving the columns | the table is written again, in a new file | the rows keep their numbers of columns in the file, so a new order needs new records |
| Cell locks | a change that moves cells waits and ends the locks of its own session | a lock names a cell by the number of its column |
| `NOT NULL` over rows | allowed with a `DEFAULT` that fills the rows; otherwise refused, and the message says how | a column is never `NOT NULL` over `NULL` |
| A key over rows | refused while the rows repeat it or hold `NULL` | the promise of a key must be true at once |
| The columns of a key | `NOT NULL`, and they stay so | a key with a `NULL` does not name a row |
| A regular index and `NULL` | a row is left out when the first column is `NULL` | a search that fixes the first columns still finds the others, and the index is smaller |
| The order of the columns of a key | the order written | what a person writes is what they get |
| The index of a primary key | `pk_<table>`, not dropped by `DROP INDEX` | the key and its index are one thing |
| Index names | unique in the database | `DROP INDEX name` and `ALTER INDEX name` need no table |
| An index that does not fit | built, checked, taken away | its size is not known before it is built |
| Names of tables, lists and views | one set | each can stand after `FROM` |
| Renames | followed by every key, index, default, list, foreign key and view that names it | a name is changed in one place |
| Changing a type | not possible | see Not included |

## 8. Not included

- **Changing the type of a column**, its length, or the constraints that the type carries. A column is added with the new type, filled in with
  `UPDATE` and the old one is dropped; `CAST` is there for that (`docs/functions.md`).
- **Several changes in one `ALTER TABLE`**, and a change that is part of a transaction (`docs/transactions.md`, section 3).
- **A `CHECK` constraint** on a column or a table, apart from lists and foreign keys.
- **A table that is changed without a pause for the sessions that hold locks in it.** A change that moves cells waits.
- **An index on an expression**, a partial index, and an index of more than eight columns.
- **`TRUNCATE`**; `DELETE FROM t` is the way, and the file is compacted when the database is closed.

## 9. Tests

1. **ALTER TABLE.** `tests/test_engine.c`: `test_alter_table` (add, drop and rename of columns and tables, the refusals and their messages, a restart),
   `test_move_column`, `test_alter_primary_key`, `test_alter_not_null`, `test_alter_defaults`, and `test_alter_table_and_locks` (what waits and what does not, and
   that the locks of the session end), with `test_alter_shared` in `tests/test_contexts.c` for the rules of section 6.
   `test_rename_file` and `test_file_names` in `tests/test_filenames.c` check `RENAME FILE` for a table and an index and what it refuses.
2. **Keys and indexes.** `test_indexes`, `test_composite_keys`, `test_unique_index_not_null`, `test_index_range_rows`, `test_bulk_index` and
   `test_rename_index_and_database` in `tests/test_engine.c`; `test_shared_unique_index` in `tests/test_contexts.c`; and `tests/test_index.c` for
   the index itself (`docs/planner.md`, section 10).
3. **Tables.** `test_char_columns`, `test_date_columns` and `test_empty_tables` (tables with no rows), and
   `test_old_table_file` in `tests/test_contexts.c` (a table file from before contexts).
4. **Crash.** `make crash-test` kills the server while it makes tables, puts rows in them and drops some of them (`tests/crash/crash_test.py`),
   and checks what was answered afterwards.
5. **The parser and the clients.** `test_alter_table` and `test_ddl` in `tests/test_parser.c`, the fuzz test with `ALTER TABLE` and `CREATE TABLE` among
   its statements, and the browser test, which has the designer of a new table in Sunset Studio.
