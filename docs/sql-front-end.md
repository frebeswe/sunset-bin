# The SQL front end

This document describes how the text of a statement becomes something that the engine can run: the lexer that cuts it into tokens, the
parser that builds a tree of the statement and of its expressions, how `?` parameters are given, how an error says where it is, how
an expression is bound to a table and worked out, and where the front end ends and the engine begins. It also lists the limits of a
statement, and ends with the decisions, what was left out and how it is tested. The language itself, with every statement, is in the
README ([SQL reference](https://github.com/frebeswe/sunset/blob/main/README.md#sql-reference)) and in the other documents (`docs/types.md`, `docs/functions.md`, `docs/grouping.md`,
`docs/joins.md`, `docs/subqueries.md`, `docs/views.md`); this one is about how it is read.

## 1. Purpose and scope

A statement can come from a person at the shell, from a script, from a program through the API, or from anyone who has a token. The front
end has four aims:

- **Say exactly where a statement is wrong.** A syntax error is reported with the line and the column, and the word is marked, so that a
  person finds it and Sunset Studio can select it (section 3.4).
- **Be safe with text from outside.** A value that is given as a parameter is never read as SQL, and a statement cannot make the program
  use up its stack: the depth of everything that is nested is limited (section 6).
- **Be pure.** The lexer and the parser read a text and make a tree; they use no shared state. The server can therefore run them on the
  threads that read requests, outside the thread of the engine (`docs/io-threads.md`, section 4).
- **Be small and exact.** One statement is parsed by hand-written code in a few thousand lines, with no generator, so every message can
  say what was expected at that place.

## 2. The lexer

`lex` (`src/lexer.c`) turns the text into a list of **tokens**, ending with `TK_EOF`. A token has a kind, its text, its place in the text
(the first byte and the byte after the last) and, for a number, its value. The kinds are:

| Kind | What it is |
|---|---|
| `TK_WORD` | a word of letters, digits and `_` that does not start with a digit: a keyword or a name; kept as it was written and compared without regard to case |
| `TK_INT`, `TK_REAL` | a number: digits, then a decimal point and digits, then an exponent (`42`, `4.5`, `1e3`, `2.5e-1`); a number that is followed by a letter (`12abc`) is an error, and so is one that does not fit a 64-bit integer or a `double` |
| `TK_STRING` | text in single quotes, with a quote written as `''`; the token holds the text without the quotes |
| `TK_SYM` | one of `( ) , ; * = < > + - / % ? .` or one of the two-character `<= >= <> != \|\|` |
| `TK_RAW` | the characters of `FORMAT CSV (;,)` between the parentheses, as they are written (see below) |

A comment is `--` to the end of the line. White space between tokens does not matter, and a line break in a string stays in it. A character that
starts no token (`#`, a `"`, a lone `!`) is an error that shows the whole character, also one that takes several bytes in UTF-8. The
tokens are made in one pass, and their texts are kept in a pool, so lexing a statement allocates very little.

**A name is lower case.** A name of a database, table, index, column or list is made of `a-z`, `0-9` and `_`, does not start with a digit and
is at most 64 characters (`IDENT_MAX`). It may be written in any case and is stored in lower case, so that `Orders` and `orders` are the same table.
A context is a path (`acme/sales`); a context whose name has a `-` or starts with a digit is written as a string (`'acme/2024-q1'`).

**`FORMAT CSV (;,)`.** The two characters in the parentheses (the field separator and the decimal sign) are not SQL, and a `;` there is
not the end of a statement. The lexer treats a `(` right after `FORMAT CSV` as the start of such a group when its `)` comes on the same
line within 16 characters, and makes one `TK_RAW` token of what is between. Without a `)` it is SQL as usual. `sql_statement_end` follows the same
rule, so the shell and the server cut the text in the same places.

### 2.1 Cutting a text into statements

`sql_statement_end` gives the place after the first `;` that is not in a string, in a comment or in the characters of `FORMAT CSV`, or `0`
if the text holds no whole statement. The shell uses it to take the statements of a script or a pipe one at a time (`docs/shell.md`,
section 2.2), and the server uses it to refuse a request that holds more than one statement (`docs/remote.md`, section 5.2). `sql_is_blank`
says whether what is left is only white space and comments, so that a script that ends with a comment does not give an empty statement.

## 3. The parser

### 3.1 One statement, one tree

`parse_statement` (`src/parser.c`) reads exactly one statement, with an optional `;` after it, and gives a `Stmt` (`src/ast.h`). Text
after the end of the statement is an error (`unexpected 'p' after the end of the statement`), and an empty statement gives `ST_EMPTY`.
The parser is **recursive descent**: the first word chooses the function (`parse_create`, `parse_drop`, `parse_alter`, `parse_show`,
`parse_query`, ...), and each of them reads the words that it expects, in order, and gives an error at the first one that is wrong.

A `Stmt` is one record for every kind of statement: `kind` says which, and the fields that the kind uses are filled in (`name`, `table`,
`to`, the columns, the values, a `where`, a `limit`, and for a `SELECT` the joins, the groups and the sub-queries). That is a deliberate
choice (section 7): the engine has one function for each kind (`exec_select`, `exec_insert`, ...) that takes the same type, and a
statement can be copied, bound and freed by the same code.

A `SELECT` is a **query tree**. `parse_query` reads a `SELECT` with its `UNION`, `INTERSECT` and `EXCEPT`, each side being a `SELECT` or a
query in parentheses, so a set operation is a `Stmt` with a `setop`, a left side and a right side (`docs/subqueries.md`, section 2.4). A
`FROM` can name a table, a list or a view, an alias, and joins (`JOIN_MAX_TABLES`, 8), or hold a `(SELECT ...) alias`. A sub-query is
an expression, `EX_SUBQ`, that holds a `Stmt` of its own.

### 3.2 Expressions

An expression is a tree of `Expr` nodes: a literal, a column (with the table or alias in front, `o.id`), a parameter, `NOT`, a sign, a
binary operator, `IS [NOT] NULL`, `IN (...)`, a sub-query, a value that sunset makes (`NOW`, `GUID`, `TOKEN_LABEL`; `docs/values.md`), a function
(`docs/functions.md`), `CASE`, `CAST`, an interval and an aggregate. The parser has one function for each level of binding, from the
weakest to the strongest:

`or` → `and` → `not` → comparison (`= <> != < <= > >= IS IN LIKE`) → addition (`+ - ||`) → multiplication (`* / %`) → sign → the
primary (a literal, a name, a function call, a parenthesis, `CASE`, `CAST`, a sub-query).

So `a = 1 OR b = 2 AND c = 3` is `a = 1 OR (b = 2 AND c = 3)`, and `NOT a = 1` is `NOT (a = 1)`. There is no `BETWEEN`. A comparison that has a
value with no meaning in the language (a text with a number) is not an error of the parser: it is an error of the engine, which knows
the types (`docs/types.md`, section 3).

### 3.3 Names and reserved words

A name is a word that is not **reserved**. The reserved words are those that begin a clause or are values (`select from where insert
into values update set delete create drop table index database and or not null is like order by limit offset on primary unique use show
true false as default`), and a name may not be one of them. Every other word of the language (`count`, `status`, `list`, `context`, `data`)
is an ordinary word that a name may be, and a keyword is a keyword only at the place where the parser expects it: a column can be called
`type` or `rows`. The words that Tab completes and that help describes are kept in the table of `src/keywords.c`, which a test keeps in step with the
help.

### 3.4 Errors, and where they are

An error is a message and, for a syntax error, a **place**: the line and the column of the token where it was found, counted in characters
and not in bytes, from 1. The lexer and the parser know the byte (the tokens keep it), and `err_set_place` works out the line and the
column from the text; a tab stays as it is in the line that is shown, so the `^` is under the right character. `err_show_place` writes the
line and the mark. The message says what was expected and what was found (`expected a table name near 'p'`), and for words that were
meant as another word, what to use instead (an unknown type says which type to use, `docs/types.md`, section 2).

The shell shows the place as the line and a `^` under it (`docs/shell.md`, section 2.4); over the API the error has `"position": {"line": 5,
"column": 35}`, and Sunset Studio selects the word in the editor. An error that comes later, from the engine (a table that is not there,
a value that does not fit), has no place, since the tree does not keep the places of its nodes after the parsing.

### 3.5 Parameters

A `?` in a statement stands for a value that is given separately: `INSERT INTO product VALUES (?, ?, ?)`, `WHERE id = ? AND name LIKE ?`,
and the number after `LIMIT` and `OFFSET`. The parser numbers them in the order they are written (`EX_PARAM`, `Stmt.nparams`), and
`stmt_bind_params` puts the values in before the statement runs. The number of values must be the number of `?` (`ERR_PARAMS`), and a
value is a literal of the tree and **never text that is parsed**, so a value from outside cannot change what a statement does. A
parameter is a constant for the planner, so `WHERE id = ?` uses the index for `id` (`docs/planner.md`, section 4.1). Only a program that
uses the engine or the API can give them; the shell has no way to, and `?` there is an error.

### 3.6 Other things that are parsed

The parser has two more ways in, because the database keeps some of its parts as text and reads them again when it opens:

- **`parse_view_text`** reads the text of a view (a `SELECT`, with `WITH CHECK OPTION` at the end if the view has it), so a view is
  parsed once for each time it is used and the text in the file is what the person wrote (`docs/views.md`, section 6).
- **`parse_expression_text`** reads the `DEFAULT` and the `ON UPDATE` rule of a column as the catalog keeps them (`docs/values.md`,
  sections 3 and 4). `expr_print_exact` writes an expression back so that it reads as the same one in a table that has columns, which is what
  makes the catalog a text that can be read by a person and read back (`docs/storage.md`, section 3.1).

## 4. Binding and evaluating expressions

### 4.1 Binding

A tree that comes from the parser has names. `expr_bind` (`src/expr.c`) **binds** it to a table: each column is given its place in the
table (`col`), a column of a table in a join is looked for through its table or alias, an unknown column is an error that names it and the
table (`column 'x' does not exist in table 't'`), and a name that no table has is looked for in the context of the row (`ROW_CONTEXT`, administrator only). The tree is changed in
place, so a statement has its own tree and is used once. A statement that waits for a lock and is run again is parsed again
(`docs/io-threads.md`, section 4).

Three places have a form of binding of their own: a `WHERE` (`expr_bind_where`, which also works out the parts that are the same for the
whole statement, `NOW - INTERVAL '1 day'` and `TODAY`, so that an index can be used for `created >= TODAY`), a `DEFAULT`
(`expr_bind_default`: no columns, and `IDENTITY`, `SEQUENCE` and `COPY` only as the whole of it) and an `ON UPDATE` rule (`expr_bind_update`:
the row as it was, and `VERSION`).

### 4.2 Evaluating

`expr_eval` walks the tree for one row and gives a `Value`. The values follow the rules of `docs/types.md`: `NULL` goes through
arithmetic and comparison and gives `NULL`, a condition counts `NULL` as false (`expr_test`), `AND` and `OR` are three-valued, an `INT`
becomes a `REAL` where it is mixed with one, and nothing else is converted without `CAST`. `expr_static_type` gives the type that an
expression has for a table without running it, which the engine uses for the columns of a `SELECT` that is used as a table, and for deciding whether two sides of a join have the same
kind of value.

An expression that has no column and no value that changes (`2 + 3`, a literal, a `?`) is a **constant**, and `expr_const_value` gives
it to the planner; a sub-query whose answer is known before the rows are read is one too (`docs/subqueries.md`, section 3.1).

## 5. From the tree to the engine

`sunset_exec` parses the text and hands the tree to `run_stmt` (`src/engine.c`), which does the same for every kind:

1. **Bind the parameters** (`stmt_bind_params`).
2. **Find the context** the statement runs in, and for a statement that is only for the administrator (`admin_only`: the schema, the
   databases, the contexts, `SET SERVER`, `SHUTDOWN`, `RESTART`, the settings of transactions) refuse a session that is not one
   (`docs/contexts.md`, section 6.4).
3. **Look at the transaction** (`tx_before`: a change of the schema is refused while a transaction is open, `docs/transactions.md`,
   section 3).
4. **Set the values that are the same for the whole statement** (`NOW`, `TODAY`, the user, the context), so that two uses of `NOW` in one
   statement are the same moment (`docs/values.md`, section 2.1).
5. **Run the function of the kind** (`exec_select`, `exec_insert`, ...) and give back a `Result`.

The server does the first part, the parsing, before the statement reaches the engine thread: the thread that reads a request lexes and parses
it (about 9 500 instructions for a `SELECT` of one row by its key, a fifth of the work of such a request, `docs/io-threads.md`, section 1),
and the statement arrives as a tree. The kind of the tree and the size of the tables also decide how it is run: on the engine thread, on a
read thread, or divided among the read threads (`docs/parallel-readers.md`, section 3.1; `docs/parallel-scans.md`).

## 6. Limits

A statement can come from anyone with a token, so what can be nested or repeated is limited, and the limit is an error with a message
and not a crash. The code that binds, evaluates, copies and frees an expression calls itself once for each level, and the limits keep
the stack from being used up by a long chain such as `a + b + c + ...`.

| What | Limit | Where |
|---|---|---|
| Levels of an expression | 500 (`EXPR_MAX_DEPTH`), counted in the tree, so a chain of 1 000 additions is refused | `ast.h` |
| Sub-queries inside each other | 8 (`SUBQ_MAX_DEPTH`) | `ast.h` |
| `SELECT`s in one statement | 32 (`SELECT_MAX_COUNT`) | `ast.h` |
| Tables joined in one `FROM` | 8 (`JOIN_MAX_TABLES`) | `ast.h` |
| Values in `IN (...)` | 10 000 (`IN_LIST_MAX`) | `ast.h` |
| Arguments of a function | 32 (`FUNC_MAX_ARGS`) | `func.h` |
| A name | 64 characters (`IDENT_MAX`) | `util.h` |
| The size of a request to the server, of its statement, and the time and rows of the answer | set by the server | `docs/remote.md`, section 5.4 |

## 7. Decisions

| Question | Decision | Why |
|---|---|---|
| How the parser is written | by hand, recursive descent, one function for each statement and each level of an expression | every message can say what was expected at that place, and there is no generator or table to learn |
| What a statement is | one `Stmt` type with a kind and the fields that the kind uses | one copy, bind and free for all, and the engine has one function for each kind |
| One statement for each call | `parse_statement` reads one, and the cutting of a text is `sql_statement_end` | the shell, a script and the server cut a text in the same places, and a request to the server holds one statement |
| Where an error is | the line and the column in characters, found from the byte of the token; a tab stays in the line that is shown | a person finds the word, and Sunset Studio can select it |
| Names | lower case, `a-z 0-9 _`, at most 64, not reserved | the same table is the same in any case, and a name is a safe file name |
| Reserved words | a short list of the words that begin a clause or are values; all other words are names where a name is expected | a column can be called `type` or `status` without quotes |
| Quoted names | none; a context with a `-` is written as a string | a name that needs a quote would need a quote in every statement and in the catalog |
| Parameters | `?`, in the order they are written; a value is never parsed | no injection, and the planner sees a constant |
| `--` comments only | no `/* ... */` | one way to write a comment, and a line is a unit in a script |
| Limits | depth, number of `SELECT`s, joined tables, `IN` values and arguments, all with an error | a statement comes from anyone with the token |
| Binding | changes the tree in place, so a statement is used once and a retry parses again | a copy of every tree would cost more than parsing |
| Parsing | pure, without shared state | it can run on the threads that read requests |
| Stored text | views and the `DEFAULT` and `ON UPDATE` of a column are kept as text and parsed when used | the files are text that a person can read, and the catalog has one format |

## 8. Not included

- **Quoted names** (`"My Table"`) and names with other characters than letters, digits and `_`.
- **`/* ... */` comments.**
- **`BETWEEN`**, and other forms that can be written as a comparison of two parts.
- **Prepared statements that are kept** between calls. A statement is parsed at every call, which costs a fifth of a request for one that
  is short; a cache of trees would need a copy of each tree for each use, since binding changes it.
- **A tree that keeps the places of its nodes**, so that an error of the engine could point at a word.
- **Several statements in one request** to the server (the shell and a script cut them first).
- **Sharing the rows of a name** between its uses. `WITH` is a name that the parser puts in the tree as a `SELECT` as a table
  where it is used (`docs/with.md`, section 3.1), and a recursion is one such name that the engine runs again and again
  (`docs/with.md`, section 4).

## 9. Tests

1. **The parser.** `tests/test_parser.c`: the cutting of statements (`test_statement_splitting`: strings, comments, `''` in strings,
   `FORMAT CSV (;,)`), every kind of statement (`test_ddl`, `test_dml`, `test_alter_table`, `test_insert_select`, `test_locks`,
   `test_contexts`, `test_lists`, `test_foreign_keys`, `test_defaults`, `test_subqueries`, `test_format_clause`), the parameters
   (`test_parameters`), the texts of tokens (`test_token_texts`), the messages of errors (`test_errors`), their places (`test_error_places`:
   a line and a column in characters, a tab, a string that is not ended, a number followed by a letter, a word that is wrong at the first
   place) and the limit of depth (`test_expression_depth`: a long chain is an error and not a crash).
2. **The words.** `tests/test_complete.c` checks that the table of words is capitals without repeats and that the help uses only words
   that the language has. `tests/test_grammar.c` runs every word that Tab offers against the parser (`docs/shell.md`, section 9).
3. **Statements in the engine.** `tests/test_engine.c` and the other tests of the engine run text through `sunset_exec`, so every statement
   of the language is parsed and run, and the messages of the parser are seen as a person sees them.
4. **Fuzz.** `fuzz_sql` and `fuzz_sql_contextd` in `tests/test_fuzz.c` change good statements at random (and run the changed ones in an
   engine and in a client of a context) and check that nothing crashes, leaks or does something undefined (the debug build, which has the address and undefined-behaviour
   sanitizers, and `make memcheck` watch for it), and the rules that the test lists at each case.
