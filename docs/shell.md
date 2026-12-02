# The shell

This document describes the shell of Sunset: the program `sunset` as a person meets it in a terminal, and as a script runs it. It covers
how a statement is read, where it is sent, how the answer is shown, the commands of the shell that are not SQL, the line editor and its
history, the completion of words with Tab, the help, the colour and the settings, and then the decisions, what was left out and how it
is tested. The shell is a client of the engine and of the server and has no rules of its own about data: what the SQL means is in the
other documents, and the server and the way a client finds it are in `docs/remote.md` (sections 9.1 and 9.2). Every option and every
command is listed in the README ([The command line](https://github.com/frebeswe/sunset/blob/main/README.md#the-command-line)).

## 1. Purpose and scope

The shell is how a person, a script and a pipe give SQL to Sunset. The design has four aims:

- **One program, three ways in.** An interactive shell on a terminal, `-c` and `-f` for a script, and a pipe all run the same statements,
  and a statement does the same in each. What differs is only what helps a person: a prompt, a banner, line editing, history, colour,
  Tab and a reply that is set apart from what was typed.
- **The same shell for an engine and for a server.** The shell does not know whether the data directory is open in its own process or a
  server has it. It talks to a backend (section 2.1), and everything that is local to the computer, such as the history, the colour and
  the output format, stays on the computer of the person.
- **Quick to type.** A statement that is complete on one line runs when Enter is pressed, with no `;`, and a mistake is shown where it is.
- **No library.** The line editor, the colour, the settings and the help are built in, so the program is one file that runs on Linux and
  Windows (`docs/build.md`).

## 2. How a statement gets from the keyboard to the answer

### 2.1 The backend

`src/backend.c` is what the shell sends its statements to. It is one of three things, and the shell does not look at which:

- a **local backend**, which calls the engine in this process (`sunset_exec`), after the data directory has been opened and locked;
- a **remote backend**, which logs in to a server and sends each statement as a request (`src/client.c`, `docs/remote.md`, section 9.1);
- a **session backend**, which runs the statements of one session of an engine that already is open. Sunset Studio uses it to complete
  words with Tab in the same way as the shell (`docs/studio.md`, section 5).

A backend keeps the database that `USE` has chosen (a server has no current database, so the name is sent with every statement),
whether a transaction is open, and the context and whether it may write there. From these it builds the **prompt**: `sunset> `,
`sunset(shop)> `, `sunset(shop*)> ` while a transaction is open (`docs/transactions.md`, section 6), and, when the session is not in
the context where it began or may only read, `sunset(shop @acme/sales, read)> `. `USE` and `UNUSE` print nothing in the interactive
shell, since the prompt shows the change.

A plain `sunset` on a data directory that a server on this computer has connects to the server (`docs/remote.md`, section 9.2) and says
so on one line; `--local` refuses.

### 2.2 Reading a statement

The shell reads text and cuts it into statements with `sql_statement_end` (`src/lexer.c`): the first `;` that is not in a string, in a
comment or inside the parentheses of `FORMAT CSV (;,)`. In a script and in a pipe that is the whole rule, and the last statement may
lack its `;`. In the interactive shell there is more, because a person should not have to type `;`:

1. **A line that is a complete statement runs when Enter is pressed.** The shell asks the parser whether the line parses. If it does, or
   if it is wrong in a way that does not mean that more is coming, the shell adds the `;` itself (`sql_pending_add`, `src/parser.c`).
2. **A line that is not complete goes on.** An error that comes because the text ended (a name or a value that is missing, a `(` that
   is not closed, a text that is not ended) means that the statement goes on on the next line. The prompt becomes `      ...> `, and
   the statement ends with `;`.
3. **A line that ends in a backslash** goes on even if it is complete, and then `;` ends it.
4. **A line that is wrong is run at once**, so that the answer says what is wrong and the person does not wait for a `;`.
5. **Ctrl-C** drops the statement that is half typed.

`USE name` and `UNUSE` are recognised on one line before the parser is asked, since they are the statements that most often are typed
by themselves. A history entry is a whole statement: a statement of several lines is recalled as one line.

### 2.3 The commands of the shell

A few words are not SQL and are not sent: `help`, `quit` (also `exit`), `version` (also `build`), `clear`, `color`, `format` and `set`,
each with or without a leading `.` or a trailing `;`. They are recognised only at the start of a statement, never in the middle of
one that goes on over several lines. `SET CONTEXT` and `SET SERVER` begin with `set` but are statements, so `set` followed by one of
those words is sent to the engine. `quit` while a transaction is open says so and asks to be said again, and the second time the
transaction is rolled back with the session. Ctrl-D on an empty line is the same as `quit`.

### 2.4 Showing the answer

The engine gives a **result**: a status line (`INSERT 3`), or columns and rows, with a few flags (rows were returned, the database or
the context changed). `src/format.c` writes a result in one of six formats: `table` for a person, and `csv`, `json`, `jsonl`, `yaml` and
`xml` for a program. The choice comes from `-F`, `$SUNSET_FORMAT`, the saved setting (interactive shell only) or the `format` command, in
that order, and a statement that ends with `FORMAT name` is shown in that format for that statement only. The formats other than
the table are written in chunks of 8192 rows, and when a server has threads for it the chunks are made at the same time and put
together in order, byte for byte the same text (`docs/parallel-scans.md`, section 3.3); the table needs the widest value of each
column first, so it is made in one piece.

The table format puts the numbers to the right and the text to the left, writes `NULL` as the word `NULL` and ends with `(n rows)`. In
the interactive shell, the reply is **set apart from what was typed**: every line that the shell prints in reply to a command or a
statement starts with one space, a blank line comes before every table of rows, and a result in a format for programs is printed exactly
as it is, with no indent and no blank line, so that it can be copied. A script or a pipe never gets an indent or a blank line.

An error is written to the standard error as `ERROR: message`. A syntax error carries a place: the line and column (in characters; in
`-c` and `-f` those of the script, not of the statement), the line itself and a `^` under the word where the statement goes wrong.
The parser knows the place and the shell draws it; over the API the place is the field `position`, which Sunset Studio uses to select
the word.

### 2.5 Ending, errors and exit codes

The shell ends with `quit`, `exit`, `SHUTDOWN;` or Ctrl-D. The engine then compacts the table files that have many dead records, syncs
the files and saves the indexes (`docs/storage.md`, section 8). In `-c`, `-f` and a pipe the statements run in order and **stop at the
first error**; in the interactive shell an error ends nothing. The exit code is `0` if everything succeeded, `1` if a statement or the
shutdown failed, and `2` for a command line that is wrong. A signal that ends the program puts the terminal back as it was, and takes the
colour away (`le_restore_terminal`, `reset_color_and_die`).

**Ctrl-C while a statement waits for a lock** (against a server) closes the connection, so that the server forgets the request; the
session goes on, and the shell says that the statement was cancelled. A local engine has one session, so no statement waits for the lock of another.

## 3. The line editor

`src/lineedit.c` is a small editor of its own, used when the standard input and output are both terminals. It has the keys of a shell
(Left and Right, Home and End or Ctrl-A and Ctrl-E, Backspace and Delete, Up and Down or Ctrl-P and Ctrl-N for the history, Ctrl-U,
Ctrl-K and Ctrl-W for deleting, Ctrl-L, Ctrl-C and Ctrl-D, Tab), the text is UTF-8 (the cursor moves by characters, not bytes). It does not draw
again for every byte of a paste: while more input is waiting, it draws once, and a Tab that comes in the
middle of a paste is a Tab character and not a completion.

The **history** is in memory and in the file `history` of the data directory: at most the last 1000 entries, one per line, a statement
that repeats the one before is not added, and the file is created readable by the owner only, since a statement can hold private data.
The file is appended to as statements are run, so a shell that ends badly loses nothing. A shell that is not on a terminal has no editor
and no history.

The editor can be told to call a function while it waits for a key (`le_set_idle`), which the shell uses to **ping the server** every 20
seconds, so that a person who thinks for a while does not lose the session or its locks (`docs/remote.md`, section 9.1).

## 4. Tab: completing a word

Tab completes the word before the cursor when the cursor is at the end of a word that is not empty and not inside a text in quotes. The
editor only plans the change (`le_complete_plan`, which the tests look at too) and asks a **provider** for the words that fit. The shell's
provider, `src/complete.c`, has two levels:

- **The first level** knows the words of the language (`src/keywords.c`), the types, the generators (`NOW`, `GUID`, ...), the commands of
  the shell, and the names that are in the database: databases, tables, indexes, contexts (`a/b/c`), lists, views and the columns of
  the tables that the statement already names. It is what gives a word when nothing is known about the place.
- **The second level** (`src/grammar.c`, `grammar_expect`) knows **what may come at this place**: from the text of the statement so far it
  gives the reserved words that can follow and the kinds of names (a table, a column of a table that the statement names, a database, a
  context, a list, an index, a type, a view, or a column that the `CREATE TABLE` being typed has made). It is a set of rules for the
  statements of the language and not a parser. A statement or a place that it does not know gives `X_ANY`, which means everything (the
  first level), so a rule that is missing never takes away a word that was allowed. A place where a name is made up (`CREATE TABLE t`)
  gives nothing.

How the words are given: a reserved word is written in the case that was typed (`ren` gives `rename`, `REN` gives `RENAME`, `Ren` gives
`Rename`), a name as it is in the catalog. One word fits: it is filled in and a space follows (not after a context that has more below it, `acme/`).
Several fit: what they all start with is filled in, and if that is no more than what is there, **nothing happens** and the terminal
rings. The words are not listed: a list of everything that starts with `re` helps nobody. `-` after a letter or a digit is part of the
word (`acme-corp`, `bright-red`), comments are left out, and the first word of a line can also be a command of the shell, with its values
(`color ora`, `set format cs`).

The names are asked for from the backend (`SHOW DATABASES`, `SHOW TABLES`, `SHOW INDEXES`, `SHOW CONTEXTS`, `SHOW LISTS`, `SHOW VIEWS`, and
the columns of a table by `DESCRIBE`) when Tab is pressed and they are not known, and again after every statement that was run, so a new
table is found at once. Nothing is asked for while someone types. It works the same against an engine and against a server, because
it asks in SQL.

## 5. Help

The help is **data**, not text: `src/help.c` has the topics (`tables`, `rows`, `lists`, `contexts`, `functions`, `demo`, `shell`, ...) and
in each topic its entries, a statement with its syntax and a note, or a row of a table. One help serves three readers: the shell writes
it for a terminal (`help_write`), the server gives it to Sunset Studio as JSON (`GET /v1/help`) or as the text of the shell, and the
page `docs/help.html` is made from the same words. A statement is described in one place.

`help` alone lists the topics, `help lists` shows one, any other word is looked for in the entries (`help join`, `help alter list`), and
`help all` shows everything. The text is broken to the width of the terminal, with one statement on a line, the headings in bold and the
notes softer (when the shell has colour; the marks take no room on the screen, so the breaking is right). The shell's own commands are a
topic of their own that is given to the same function (`shell`), so that it is listed and looked in first. Tab completes the topics.

## 6. Colour and settings

**Colour.** In the interactive shell on a terminal all text, also what is typed, has one colour, orange (colour 202) by default. `color`
changes it at once and saves it. A colour is a name, a number of the 256-colour palette, `#rrggbb` or `off`. The colour that a session
starts with is chosen in this order: `$SUNSET_COLOR`, the saved colour, no colour if `$NO_COLOR` is set, the default. A value that is not a
colour gives a warning and the default. A shell that is not on a terminal never uses colour, so a script and a pipe are plain text.

**Settings.** The shell keeps `color`, `format`, `csv-delimiter` and `csv-decimal` in the file `settings` of the data directory, as
`key = value` lines. Blank lines and lines that start with `#` are ignored; a key that this version does not know is kept when the file
is saved, so a file that a newer version has written is not damaged; comments are not kept. The file is written atomically (to a
temporary file, synced, renamed over the old), as every file of Sunset (`docs/storage.md`, section 6.2). The settings belong to the data
directory, so a shell that is started with another `-d` has its own. A script (`-c`, `-f`, a pipe) neither reads nor writes them, so a
person who chose `format json` in the shell does not change what the scripts of the computer print.

## 7. Decisions

| Question | Decision | Why |
|---|---|---|
| What the shell is | one program for an engine and a server, behind a backend | a person and a script should not need to know where the data is, and the server needs no second client |
| What stays local | history, colour, format, settings, the banner | they belong to the person at the keyboard, not to the data |
| The end of a statement | `;`, but a line that is complete runs on Enter | typing `;` after every line is the most common complaint of a shell |
| A line that is wrong | is run at once | the answer says what is wrong; waiting for a `;` that does not come is worse |
| A script and a pipe | `;` ends a statement, the last one may lack it, and the first error stops it | a script must not go on after a failure |
| The editor | built in, UTF-8, no library | one file to copy, and the same editor on Windows |
| History | the last 1000 statements, readable by the owner only | a statement can hold private data |
| Tab | completes from what may come, and lists nothing | a list of everything that starts with `re` is no help; what is certain is filled in |
| Rules of Tab | a set of rules that is not the parser, and that gives everything where it does not know | a rule that is missing must never take away a word that was allowed |
| The format of the answer | six formats, one for people and five for programs, set by flag, environment, setting or command | a pipe wants `csv` or `json`, a person wants a table, and the one who chose should win |
| A reply and a typed line | a reply starts with a space, and a table with a blank line, in the interactive shell only | the reply is told apart from what was typed, and a program that reads the output is not disturbed |
| A syntax error | the line, the column and a `^` under the word | the person sees at once where the statement goes wrong |
| Help | data, with one help for the shell, Sunset Studio and the page | a statement is described in one place |
| Colour | one colour for everything, named or numbered, saved; `$SUNSET_COLOR` and then `$NO_COLOR` decide at the start | a terminal theme is the person's own, and `NO_COLOR` is a convention |
| Settings | a text file of `key = value`, unknown keys kept, written atomically, in the data directory | a person can edit it, and a newer version can share the file |
| Ctrl-C with a server | gives up the wait for a lock, and keeps the session | the person should not lose the other locks |

## 8. Not included

- **Editing in several lines.** A statement of several lines is typed line by line, and is recalled as one line.
- **A list of completions.** Tab fills in what is certain and rings otherwise.
- **Colour of the SQL** (words, strings and numbers in different colours as they are typed).
- **Reading the settings in a script.** `-c`, `-f` and pipes use only flags and the environment, so that they do not change with a person's choices.
- **A pager** for long answers, and a width setting for the table.
- **`\`-commands** as in other shells for databases (`\d`, `\q`). The commands of the shell are words, and everything else is SQL
  (`SHOW TABLES`, `DESCRIBE`).

## 9. Tests

1. **The editor.** `tests/test_lineedit.c`: the history in memory, its limit, the file (appended, read back, the mode), and Tab
   (`test_tab_completion`: one word, several words with what they share, a word in the middle of another, inside quotes, the case).
2. **Tab.** `tests/test_grammar.c` has two checks over a set of statements that are cut off where Tab is pressed. Every word that the
   rules offer is tried against the parser, and must not be refused at that word (it may be wrong further on, since the statement is not
   complete). And every reserved word of a set of whole statements must be offered where it stands (`x.code not` gives `in` and `like`,
   `show tables f` gives `format`). `tests/test_complete.c` checks the words and the names that the completer gives (the case, the commands of the shell as the first word, the databases, tables and columns of a real engine), and that the help uses only words that the language has.
3. **The backend and the prompt.** `tests/test_backend.c`: selecting a database (`USE` on an engine and on a server), `SHUTDOWN`, a session
   that is replaced and says so, the context in the prompt, and a local engine in a context.
4. **The formats.** `tests/test_format.c`: the table unchanged, every format with awkward names and values, a status line, an empty
   result, `REAL` in every format, the delimiter and the decimal sign of `csv`, and that the formats made in chunks by a crew give the same
   bytes as the ones made in one piece.
5. **Colour, settings, help.** `tests/test_color.c` (names, palette numbers, true colour, `off`, the list), `tests/test_settings.c` (the store,
   the known keys, the file with unknown keys, comments and a repeated key), `tests/test_help.c` (the topics, the list, a search by words, the
   width, the marks, and the JSON that Sunset Studio gets).
6. **The line logic.** `tests/test_parser.c` has the end of a statement (strings, comments, `FORMAT CSV (;,)`) and the rule that decides
   whether a line is complete.
7. **The program.** `make browser-test` and `make crash-test` run the built program; the shell loop itself is run by hand and through the
   scripts of the demo database (`examples/README.md`).
