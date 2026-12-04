# Lookup lists and foreign keys

This document describes the two ways in which Sunset makes a column hold only what it should: a **lookup list**, a named list of
values that a column points to (a status, a payment term, a VAT rate), and a **foreign key**, which makes the columns of a table hold
the key of a row of another table (an order that belongs to a customer that is there). It covers what each is, what is kept and
where, when a value is checked and what is refused, how a `DELETE` follows a foreign key, and the decisions, what was left out and how
it is tested. How both behave in contexts is in `docs/contexts.md` (sections 8.1 and 8.2) and is only summarised here; the files are
described in `docs/storage.md` (section 3), and how an index finds the rows in `docs/planner.md`.

## 1. Purpose and scope

A column of type `INT` or `CHAR(n)` can hold almost anything, and a program that writes it can misspell a status or invent a customer.
The two features move that check into the database, so that it holds for every program, and for a person at the shell:

- **A lookup list** is for values that someone chooses between and that are not rows of their own: `PLANNED`, `OPEN`, `CLOSED`;
  `10 DAYS`, `20 DAYS`; the VAT rates 6, 12 and 25. It has a type, an order and a few settings, and nothing else.
- **A foreign key** is for values that are the key of something that has more to say about itself: a customer has a name, an address
  and orders. The parent is a table, and so a row, which can be changed, deleted and referred to.

Both are a rule about the structure of the database and not about the data in it. Both are checked when a row is written, never when
the structure is made, and both follow the contexts of the rows (`docs/contexts.md`): what a row may hold, or which row is its parent,
depends on the context of the row.

## 2. Lookup lists

### 2.1 What a list is

A list has a name, a **type**, an **order**, a setting for the **blank**, a kind (shared or ordinary, section 2.4) and its values.

```sql
CREATE SHARED LIST status ORDER BY POSITION VALUES ('PLANNED', 'OPEN', 'CLOSED');
CREATE SHARED LIST vat TYPE INT VALUES (25, 12, 6);
CREATE TABLE job (id INT PRIMARY KEY, state CHAR(20) NOT NULL IN LIST status DEFAULT 'PLANNED', tax INT IN LIST vat);
```

- **The type** is fixed when the list is made: `CHAR` (the default; `TEXT` is accepted and means the same), `INT` or `REAL`. A column
  uses a list of its own type: a `CHAR(n)` column a list of text, an `INT` column a list of `INT`, a `REAL` column a list of `REAL`.
  A `TEXT` column, which has no length, and a `DATE` column cannot use a list. A whole number is also a value of a list of `REAL` (`6`
  is `6.0`), so `6` and `6.0` are the same value. A `REAL` value must not be `NaN` or infinite.
- **A value of a list of text** is 1 to 255 bytes without control characters, so it can hold spaces, digits, both cases and any other
  characters, and no line break. It is compared **exactly**: `open` is not `OPEN` and `'10 DAYS '` is not `'10 DAYS'`. The value of a
  `CHAR(n)` column must also fit `n`. A value is a literal or a `?` parameter, never SQL text.
- **`NULL` is not a value of a list.** Whether a column may be `NULL` is for `NOT NULL` of the column, as for any column.
- **The blank** is the empty text. A list of text that has `ALLOW BLANK` has it as a value in every context, shown first (position 0);
  it is not added and cannot be removed, and without the setting the empty text is not a value. A list of numbers has no blank.
- **The order** is a setting of the whole list. `ORDER BY VALUE` (the default) sorts the values: a text with letters without regard to
  case and a number inside the text as a number (`5 days`, `10 DAYS`, `20 DAYS`), and numbers by size. `ORDER BY POSITION` keeps the
  order in which the values were put in; `ADD ... AT n` puts a value in front of the one at position `n`, and `MOVE ... TO n` gives a
  value position `n` among the others. The values are kept in the order in which they are shown, so a position is an index into the
  list.

### 2.2 When a value is checked

A value is checked **when a row is written**: at `INSERT` (also the default of the column and `INSERT ... SELECT`), at `UPDATE` (a value
that the statement puts in the column, also one that an `ON UPDATE` rule makes; a value that was there already is left alone) and at
`MOVE` (the row gets another context, which may hold other values). The error names the column, the value and the list, and says which
values the row can hold (`column 'state': 'DONE' is not a value of the list 'status' ('PLANNED', 'OPEN', 'CLOSED')`); for a row that
sees none, it says in which context the row is and where the values are.

**A list can always be given to a column** (`ALTER TABLE ... ALTER COLUMN c SET LIST l` and `ADD COLUMN ... IN LIST l`; `DROP LIST`
takes it away again), whatever the rows hold. The rows that exist are not changed and the statement does not fail because of them: the structure of a
database does not depend on its data, and a list of a column that is full of old values should not stop someone from making the rule.
The answer counts the rows that hold a value that their own context does not see in the list, and **`CHECK LISTS [table]`** shows them
(table, column, list, value, `row_context` and how many). The administrator who finds them changes the rows or adds the values.

The type, the length and the shape of the declaration are checked when the column gets the list: the list exists, its type is the
type of the column, and a shared table uses only shared lists (section 2.4).

### 2.3 Changing a list

- **`ALTER LIST l ADD v, ... [AT n]`, `REMOVE v` and `MOVE v TO n`** change the values. A session that may write can do it for the
  values of its own context.
- **A value that a row uses cannot be removed**, and the error says how many rows use it. A list that a column uses cannot be dropped.
  A context that has values of a list cannot be dropped, as one that has rows cannot.
- **The settings** (`SET ORDER BY`, `SET ALLOW BLANK`, `SET NO BLANK`, `SET SHARED`, `SET NOT SHARED`), `CREATE LIST`, `DROP LIST` and
  giving a column a list are the schema, and are for the administrator. A list of numbers cannot allow the blank, and a list cannot stop
  allowing it while a column holds it (the error names the column).
- **`ALTER LIST l RENAME TO m`** keeps the values, their contexts and the settings, and every column that uses the list follows. The
  list and the columns are both in the catalog, so the rename is one write of it (`docs/storage.md`, section 7): a crash leaves the
  old name or the new one, and no column is left pointing at a list that is not there.
- **A change of the values is not part of a transaction.** `ALTER LIST ... ADD`, as any change of the schema, is refused while a
  transaction is open (`docs/transactions.md`, section 3).

### 2.4 Shared and ordinary lists

A list is declared like a table, `SHARED` or not, and the two kinds behave like the two kinds of table (`docs/contexts.md`, section
8.1, has the whole table):

- A **shared list** is base data. A value has the context of the session that wrote it (global for the administrator in `ALL`), and a
  row holds it in that context and in the contexts below. A value is unique within a system, and a global one counts in every system.
- An **ordinary list** has values for one context each. A row holds only the values of its own context, the same text can be a value in
  two contexts, and the positions of `ORDER BY POSITION` are counted in each context.

A shared table needs shared lists, as it can refer only to a shared table: a shared row is seen from many contexts, and the value it
holds, or the row it refers to, would not be. `ALTER LIST l SET SHARED` is refused while a value is in two contexts of one system,
and `SET NOT SHARED` is allowed and counts the rows that no longer have their value in the list. The kind of a list and the kind of a
table share one reason and one set of rules, so a person who knows the one knows the other.

### 2.5 Reading a list, and what is stored

A list is read with `SELECT`, like a table: `SELECT * FROM status` gives the columns `value` and `position` (and `row_context` for the
administrator), of the values that the session sees, and `WHERE`, `ORDER BY`, `LIMIT` and `COUNT(*)` work on them. The temporary table
is built in memory for the statement. `SELECT * FROM l IN CONTEXT path` (the administrator; `ALL` for the global values) gives what a
row **in another context** can hold, which is what a drop-down for such a row needs; Sunset Studio uses it. `INSERT`, `UPDATE` and
`DELETE` on a list are refused with a message that says that it is a lookup list (`ALTER LIST` changes it). `SHOW LISTS` gives one row
for each list: the name, the type, the order, the blank, the number of values and the kind.

A table, a list and a view are the three things that can stand after `FROM`, so they share one set of names in a database: a name that
a table has cannot be given to a list or a view (`docs/views.md`, section 1). A list that a view reads cannot be dropped or renamed
(`docs/views.md`, section 5).

All the lists of a database are in its `catalog`, written after every change as the catalog always is (`docs/storage.md`, section
6.2). Each list is a `lookup` line (name, order, blank, type, kind) followed by one `item` line for each value, with the three numbers of
its context and then the text, spaces and all. The list of a column is a `list NAME` line after its `col` line (`docs/storage.md`,
section 3.1). A `lookup` line without a kind is read as shared, as every list was before ordinary lists; a damaged line is an error
and is not guessed at. A database of the older layout had the lists in a file `lists`; it is moved into the catalog when the database
is opened (`docs/storage.md`, section 3.3).

### 2.6 Cost

The lists are in memory, and the check of one value is a search from the start of the list. That is cheap for what a person chooses
between, a few dozen values, and not for a list of many thousands of values written by a program: for that, a table and a foreign key
(section 3) is the right tool, as a key is found through an index.
## 3. Foreign keys

### 3.1 What a foreign key is

```sql
CREATE TABLE customer (id INT PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE ord  (id INT PRIMARY KEY, cust INT NOT NULL REFERENCES customer, note TEXT);
CREATE TABLE line (id INT PRIMARY KEY, ord INT REFERENCES ord (id) ON DELETE CASCADE, qty INT);
CREATE TABLE stock (id INT PRIMARY KEY, pa INT, pb INT, FOREIGN KEY (pa, pb) REFERENCES part (a, b) ON DELETE RESTRICT);
ALTER TABLE ord ADD FOREIGN KEY (cust) REFERENCES customer;
ALTER TABLE ord DROP FOREIGN KEY (cust);
SHOW FOREIGN KEYS;
```

- **It refers to a key.** The columns that are referred to are the **primary key** of the parent (when no columns are named) or the
  columns of one of its **unique indexes**, in any order: a key of two columns is matched by the two. A key that is not unique would
  not point at one row, so it is refused, and the message says that a foreign key can only refer to a key.
- **The types are the same.** Each column of the foreign key has the type of the column it refers to, and for a `CHAR(n)` the same `n`.
  There is no conversion: a foreign key from an `INT` to a `REAL` is an error that names both columns.
- **`NULL` refers to nothing.** A row that has `NULL` in any column of a foreign key is not checked. Whether the column may be `NULL`
  is for `NOT NULL`.
- **A table can refer to itself** (`boss INT REFERENCES emp`). The rows of one statement can refer to each other, so a tree is put
  in by one `INSERT` (section 3.2). A second foreign key on the same columns is refused.
- **`ADD FOREIGN KEY`** (and `ADD COLUMN ... DEFAULT ...` with `REFERENCES`) checks the rows that exist, each in its own context, and
  fails with how many do not have a parent and an example. This is unlike a list (section 2.2) and is deliberate: a foreign key says that something is
  *there*, and a database that has already broken that cannot be said to have the rule.

### 3.2 Checking a row

A row is checked when it is written: at `INSERT` (also `INSERT ... SELECT`), at `UPDATE` when a column of the foreign key gets
another value (a row whose key columns stay as they are is not checked, so an update of other columns costs nothing), and at `MOVE`
(the parent has to be in the context that the row goes to). The check is a lookup in the unique index of the parent, with the context
of the child in front of the key, as every index has it (`docs/contexts.md`, section 7), so it costs one probe for each row and each foreign key.

An `UPDATE` sees the table **as it was before the statement**: a row cannot be given a key by another row of the same statement. A
set of new rows can refer to each other only in a table that refers to itself, and then the check sees the rows of the statement as
parents too (a small sorted array of them, built for the statement), so that a tree, or a row that refers to a row after it, can be
put in by one `INSERT`. The error says which row and which key: `foreign key ord(cust): no row of 'customer' has the key id = 99`.

### 3.3 `DELETE` and the cascade

When a row of the parent is deleted, the rows that refer to it are deleted too (`ON DELETE CASCADE`, the default), and the rows that
refer to those, and so on, through every table, **in the same statement**:

1. The statement finds the rows that it matches. The rows that refer to them are found through each foreign key that cascades, by the
   index on the child columns (section 3.5), and put in a queue with their table and their depth. The queue grows until nothing more
   refers to what is in it. A row that is reached twice (a diamond of tables) is in the set once.
2. For a foreign key that does not cascade (`ON DELETE RESTRICT`, or a key to a shared table, section 3.6), the rows that refer to a
   row of the set and are not in it are counted. If there are any the statement is refused and **nothing is deleted**: `cannot delete
   from 'customer': 3 rows of 'ord' refer to a row that is deleted (ON DELETE RESTRICT)`.
3. The statement waits for the cell locks that other sessions hold on any of the rows in the set, as a `DELETE` of those rows would
   (`docs/remote.md`, section 4), and, when another transaction is open, for the rows of it that refer to one of these
   (`docs/transactions.md`, section 4).
4. The tables are written **deepest first**: the rows that refer to others go before the rows that they refer to, and each table is
   written to its file (`docs/storage.md`, section 6.1). A stop in the middle, a crash, leaves rows whose children have been deleted
   and whose parent is still there, and never a row that refers to a row that is gone.

The answer says what the cascade took: `DELETE 1 (cascade: ord 3, line 12)`; over the API this is the field `detail`.

### 3.4 The key of a row that is referred to

An `UPDATE` that gives a row that is referred to **another key** is refused, and says how many rows refer to it. A row that nothing
refers to can change its key, and any other column of the row can be changed. There is no `ON UPDATE CASCADE`: changing a key means
changing it in every row that refers to it, in every context, and a key is the name of a row, which should not change.

### 3.5 The tables and the index

- **Tables and keys stay.** `DROP TABLE` of a table that another table refers to, `DROP COLUMN` of a column of a foreign key,
  `DROP PRIMARY KEY` and `DROP INDEX` of a key that a foreign key refers to are refused, and the message names the table that needs
  it. A table that has foreign keys can be dropped. A unique index that is the only key
  on its columns cannot be dropped; one of two unique indexes on the same columns can. `RENAME COLUMN`, `RENAME TO` and the
  renaming of a table are followed by the foreign keys, in the other tables too, because a foreign key keeps names and not column
  positions.
- **An index is made** on the columns of a foreign key, `fk_<table>_<columns>`, unless the table has an index that starts with those
  columns. Without it, finding the rows that refer to a row (for a `DELETE`) would read the whole child table. It is an ordinary
  index, and it stays when the foreign key is dropped. The name is cut to fit and numbered if it is taken.

### 3.6 Foreign keys and contexts

A key is unique only within a context, so which row is the parent depends on the contexts of the rows. The rules are in
`docs/contexts.md`, section 8.2; in short:

- A parent in an **ordinary table** is a row with exactly the context of the child, and a cascade stays in that context.
- A parent in a **shared table** is a row that the context of the child sees: its own context, or one above it, up to the global rows.
- A **shared table cannot refer to an ordinary one**, and a foreign key **to a shared table never cascades**: the rows that refer to a
  shared row are in the contexts below it, which the one who deletes may not own. Without `ON DELETE` it is `RESTRICT`, and `ON
  DELETE CASCADE` is refused when the key is declared.
- `MOVE` needs the parent in the target context. A row that other rows refer to cannot be moved and leave them behind; rows of a table
  that refers to itself can be moved together.

### 3.7 Foreign keys and transactions

A row that refers to a parent that an open transaction deletes, moves or gives another key waits for it, and so does the delete of a
parent of a row that an open transaction has added (`docs/transactions.md`, section 4). A cascade is one statement and is rolled back
as one with `ROLLBACK`, with the rows of every table that it took.

### 3.8 What is stored

The foreign keys are in the catalog, one `fk cascade|restrict COLS TABLE COLS` line after the columns of the child, with the columns
of both tables by name (`docs/storage.md`, section 3.1). A catalog that has a foreign key whose tables or key are not there is
refused when the database is opened, as a table file that does not fit its catalog is. A sunset from before foreign keys stops at a
catalog that has such a line, rather than reading it as something else. `DESCRIBE` has a column `references` (`customer(id) CASCADE`).

## 4. Decisions

| Question | Decision | Why |
|---|---|---|
| What a list is | a named object of its own, with a type, an order and a few settings, kept in one file for the database | values that a person chooses between are not rows with a key and attributes, and a list is shown in the order the person wants, which a table is not |
| The type of a list | `CHAR`, `INT` or `REAL`; a column uses a list of its own type; `TEXT` (no length) and `DATE` cannot use a list | the VAT rates are numbers, and a list is for short values; a `TEXT` column has no length to check a value against |
| Comparing values | exactly, in a list of text | `open` and `OPEN` are two values, as anywhere else in the language; nothing is converted in silence (`docs/types.md`, section 1) |
| `NULL` and the blank | `NULL` is never a value; the blank is a setting of the list and is in every context | whether a value is missing is for `NOT NULL`, and whether the empty text is a choice is for the one who makes the list |
| The order | `ORDER BY VALUE` (letters without regard to case, numbers as numbers) or `ORDER BY POSITION`, for the whole list | `5 days` comes before `10 DAYS`, and a status has an order of its own |
| When a list is checked | when a row is written, never when the list is given to a column; the rows that exist are only counted, and `CHECK LISTS` shows them | the structure must not depend on the data: a list can always be given, and the one who finds the old rows decides what to do with them |
| Shared and ordinary | `CREATE SHARED LIST` and `CREATE LIST` (ordinary), like tables; a shared table needs shared lists | the same two kinds of data as for tables, so the rules are not learned twice; the bare `CREATE LIST` was a shared list and became the ordinary one, and an old file is read as shared |
| A list in the namespace | tables, lists and views share their names | each can stand after `FROM` |
| How a list is read | `SELECT * FROM l`, and `IN CONTEXT` for the administrator; there is no `SHOW LIST` | a list is a relation, and tables are not read with `SHOW` |
| Renaming a list | `ALTER LIST ... RENAME TO` as one write of the catalog | the name is in the lists and in the columns, which are the same file, so a crash cannot leave a column that points at a list that is not there |
| Where a foreign key may point | at a primary key or the columns of a unique index | a key that is not unique does not point at one row; a table that has no primary key can still be a parent |
| What a delete does | cascades by default; `ON DELETE RESTRICT` refuses | the user's choice; the parent of an order line is the order, and the line should not outlive it |
| A foreign key to a shared table | `RESTRICT`, never a cascade | a cascade would delete rows of contexts that the one who deletes may not own |
| The key of a referred row | cannot be changed; no `ON UPDATE CASCADE` | a key is the name of a row; changing it in every row that refers to it, in every context, is not a small thing to do by accident |
| The order of a cascade | the deepest tables are written first | a crash leaves a row without its children and never a row that refers to nothing |
| NULL in a foreign key | the row refers to nothing | the usual meaning of `NULL`, and a way to say that a row has no parent |
| The index of a foreign key | made with the key, unless one that starts with the columns is there | a delete of a parent would read the whole child table without it |
| A key that is declared on rows that exist | checked, and refused with an example | a foreign key says that something is there; a list says only what may be written |

## 5. Not included

- **`ON UPDATE CASCADE`, `ON DELETE SET NULL` and `SET DEFAULT`.** A foreign key either cascades the delete or refuses it.
- **Checks that wait until the end of a transaction.** A foreign key is checked by each statement, in memory, before it changes
  anything. Only the rows of one statement can refer to each other, in a table that refers to itself.
- **A `MOVE` that takes the rows that refer to a row along with it.** The statement says to copy the rows and delete the old ones, which
  cascades.
- **A list of a `TEXT` or `DATE` column**, and a list of values that have more than a value (a code and a name): that is a table and a
  foreign key.
- **Renaming a value of a list.** A value is added and another removed, and removing one that a row uses is refused.
- **An index of a list.** A value is searched from the start of the list.
- **A foreign key to something that is not a key**, or across databases.
- **A general `CHECK` constraint.** A list is the check that Sunset has for a set of values.
- **Changing the type of a list** that has been made.

## 6. Tests

1. **The lists.** `tests/test_lists.c` tests the module, which knows nothing of tables: the order of values (`test_order`, `test_sorted`),
   the types and which values are valid (`test_values`, `test_numbers`), adding, removing and moving at a position
   (`test_add_remove_move`), shared and ordinary lists seen from contexts (`test_contexts`, `test_ordinary`), the catalog lines (`test_catalog_lines`) and the old file, written and read
   back, damaged and mutated (`test_file`), and copying a list (`test_copy`).
2. **The lists in statements.** `test_lookup_lists` and `test_numeric_lists` in `tests/test_engine.c` run the statements: where a value
   is checked, the messages, `SET LIST` and `ADD COLUMN` with rows that exist, `CHECK LISTS`, the rules for who may do what, and a
   restart. `tests/test_contexts.c` has `test_lookup_lists_contexts`, `test_ordinary_lists`, `test_list_values_elsewhere` and
   `test_rename_list` (the new name in the file and in the columns of both tables, the old name gone, and the same after a restart,
   with three deliberate faults in the steps of the rename that the test was seen to catch); the tokens and the sessions over the API are in
   `test_lookup_lists` of `tests/test_api.c`.
3. **The foreign keys.** `test_foreign_keys` in `tests/test_engine.c` has the declarations, the refusals (a table that has no key to
   refer to, a key of the wrong columns, other types, a second key on the same columns, a missing parent, a key that is changed while
   rows refer to it), the cascade from a customer through its orders to their lines, `RESTRICT`, a table that refers to itself, the
   guards of `DROP` and the following of `RENAME`, and the catalog after a restart. `test_foreign_keys_contexts` in
   `tests/test_contexts.c` has the rules of section 3.6, among them that a cascade never reaches another context.
   `test_keys_and_parents` in `tests/test_transactions.c` has the waits of section 3.7.
4. **The parser and the clients.** `test_lists` and `test_foreign_keys` in `tests/test_parser.c`; the grammar test, which checks that
   every word that Tab offers is accepted by the parser; and the browser test, which has the box of lists next to the box of tables in
   Sunset Studio.
5. **Fuzz.** The fuzz test has statements with lists and foreign keys among its seeds (`CREATE SHARED LIST`, `ALTER LIST ... SET SHARED`,
   `ADD FOREIGN KEY`, `DROP FOREIGN KEY`, `CHECK LISTS`), damaged at random and run in the debug build, which has the address and the
   undefined-behaviour sanitizers.
