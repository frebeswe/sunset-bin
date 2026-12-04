# Clients for programming languages

This document describes the clients in `clients/`: a small library for each programming language, by which a program uses a
Sunset server. It describes what a client does for the program that uses it, what stays in the server, how the Python client is
made, and how the clients are tested. It ends with the decisions, what was left out and the tests.

## 1. Purpose and scope

A server speaks HTTP and JSON (`docs/remote.md`), so any program can use it with the tools of its language. What the program
then has to write is the same in each: log in, send the session with each request, keep the session alive, log in again when the
server was restarted, turn the answers into values and the error answers into errors, and send the values of a statement as
parameters and not as text. A client is that code, once, for a language.

```python
from sunset_client import Sunset

db = Sunset.from_datadir("/srv/sunset/data", database="shop")
db.execute("INSERT INTO product (name, price) VALUES (?, ?)", "Apple", 9.5)
for name, price in db.execute("SELECT name, price FROM product WHERE price > ?", 5):
    print(name, price)
```

A client is thin on purpose. The SQL, the sessions, the locks, the transactions and the limits are in the server, and a client
sends a statement and gives back what the server answered. It does not parse SQL, build statements, map rows to classes or keep
a pool of connections.

## 2. The directory

```
clients/
  README.md             what a client does, the rules for a new one
  python/
    sunset_client.py    the client: one file, the standard library only
    test_sunset_client.py
    README.md
```

A client for another language is a directory of its own with the same three kinds of file: the library, its tests and a
README. Each is licensed as the rest of Sunset (the notice is at the top of each file), and none needs anything that the
language does not have: a program that uses one copies one file or one directory.

## 3. What a client does

1. **Where and who.** A client is made from an address and a token (`Sunset(url, token=...)`, or a file with the token), or from
   a data directory (`Sunset.from_datadir(path)`): the address is `listen` of its `server.conf` (the default of the server if
   there is none), the token is the file `token` of the directory, and a certificate in `tls/cert.pem` is trusted. A program on
   the same computer as the server needs the path of the directory and nothing else.
2. **Login by use.** The session is made when the first statement is run (or by `open()`), and ended by `close()`, which releases
   the locks and rolls back a transaction.
3. **A session that is kept.** A thread of the client sends `ping` when the session has been quiet for 20 seconds (the server ends
   a session after 60, `docs/remote.md`, section 3). A statement that is running is activity, so the ping waits for it.
4. **A session that is lost.** If the server answers `no_session` (it was restarted, or the session ran out), the client logs in
   again and sends the statement again: the statement did not run. But not if a transaction is open or a `LOCK` was run in the
   session: those were in the session and are gone with it, so the client raises `SessionLost`, and the next statement logs in
   again. A transaction is also ended by the server when it has been idle for the `transaction-timeout`, and is told once, as
   `TransactionLost`.
5. **A connection that is closed.** The server closes a connection that has been quiet for 30 seconds. A request that finds the
   connection closed by the server before it was read is sent again on a new connection. A request that fails in any other way
   is an error (`ConnectionFailed`), and is not sent again: the client does not know whether it ran.
6. **Values.** The values of a statement go as parameters (`?`), in order. A number, a text and `NULL` are what they are; a date
   or a time is sent as the text that Sunset reads; a truth value is sent as 1 or 0, since Sunset has no `BOOLEAN`. Anything else
   is an error before anything is sent.
7. **Answers.** A query is a `Result` with `columns` and `rows` (lists), which is iterated as its rows and has `dicts()`,
   `one()` and `scalar()`. Other statements have `status` and `rowcount` (and `detail`, which says what a cascade deleted).
8. **Many rows as arrays.** `columns(sql, ...)` asks for the columns format (`docs/remote.md`, section 5.2) and gives a `Columns`:
   each column as an array of numbers or a list of texts, with the places of the `NULL`s, and `numpy()` for NumPy arrays. A client
   for a language that has arrays should have it (section 6).
9. **Errors.** An error answer is an exception with the `code`, the message and the HTTP status of the server, and the other
   fields in `details`: `SqlError` for a wrong statement (with `position` for a syntax error), `AuthError`, `LockError` (with
   `details["held_by"]` and the cell), `TransactionLost`, `SessionLost` and `ConnectionFailed`, all of them a `SunsetError`.
10. **Transactions and locks** are statements: `with db.transaction():` is `BEGIN` and then `COMMIT`, or `ROLLBACK` if the block
   raised, and `LOCK` and `UNLOCK` are run as any statement, with `lock_timeout_ms` to say how long to wait.
11. **Threads.** One connection can be used from several threads; their requests are sent one at a time, as a session may have one
    request in flight.
12. **TLS.** `https://` is used with the certificate of the data directory, `cafile=` for a certificate of one's own, or
    `fingerprint="sha256:..."` for the certificate that `sunset cert init` printed, which is how the terminal client trusts a
    server too.

## 4. Starting the server

`LocalServer(datadir)` starts `sunset serve` on a directory, on a free port, waits until `/v1/health` answers, and stops it at
the end. It is for a program that is the only user of its data and has no service to rely on, and for the tests. A server that
already has the directory is not taken over: the lock of the directory (`docs/storage.md`, section 2) makes the new one stop, and
`start()` says why. A server that is run as a service (`packaging/systemd/sunset.service`, or a user service) is the usual way,
and then the program only connects.

## 5. The Python client

- **One file.** `clients/python/sunset_client.py` uses `http.client`, `json`, `ssl` and the rest of the standard library, so
  that it can be copied into a program and needs no installation. `http.client` and not `urllib`, because the connection is
  kept open between requests and the proxy settings of the environment are not applied to a connection to the same computer.
- **Tested with Python 3.12**; it uses nothing that is new in it.
- **NumPy is not needed**, except by `Columns.numpy()`, which imports it when it is called. Without it `columns()` still gives
  `array.array` and lists.
- **`Columns`.** `column(name)` is an `array.array` (`'q'` for `INT` and `DATE`, `'d'` for `REAL`: made from the bytes with one
  copy) or a list of texts; `mask(name)` the rows that are `NULL`; `numpy()` makes `int64`, `float64` (a `NULL` is NaN),
  `datetime64[us]` (NaT) and arrays of objects for texts, and a masked array for an `INT` column that has a `NULL`, since NumPy
  has no `NULL` for an integer. `Columns.concat(parts)` puts together the answers of a table that is read in batches.
- **`rows()` of a `Columns` is not the same as `rows` of a `Result` in one thing:** a `DATE` is the microseconds as a number, where
  JSON has it as text.
- **A fingerprint.** `ssl` has no check of a fingerprint, so a connection with one makes the connection without a check of the
  certificate and compares the SHA-256 of the certificate that it was given, and closes the connection if it differs.
- **A request that may have run is not sent again.** The only request that is sent again is the one that the server
  has not read (a closed connection) or answered with `no_session`, and neither has run.

## 6. Reading many rows

A program that reads a long time series into arrays spends its time on the way from the rows of the engine to the arrays, not in the
engine: a scan of 1 000 000 rows that answers with one row takes 0.02 s, and the same rows as JSON, read into rows of Python and made
into an array take 2.7 s. `make client-bench` (`clients/python/bench_columns.py`, release build, this computer) reads a candle chart of
1 000 000 rows (`ts`, five numbers, a flag) into a NumPy array:

| | rows as JSON, `np.array(rows)` | `columns()`, `numpy()` | SQLite in memory, `fetchall`, `np.array` |
|---|---|---|---|
| one answer, REAL columns (s) | 2.75 | 0.20 | 1.06 |
| 62 batches of 16 384 rows by `ts`, with an index (s) | 3.15 | 0.33 | |
| numbers as TEXT: `float()` of each in Python (s) | 3.62 | | |
| numbers as TEXT: `columns()`, then `astype(float64)` (s) | | 1.82 | |
| numbers as TEXT: `CAST(text AS REAL)` in the `SELECT` (s) | | 0.55 | |

- **JSON costs most on `REAL`.** A real is written as the shortest text that reads back as the same number, and then read from that
  text; 1 000 000 rows of `REAL` columns took 2.5 s as JSON where the same rows with the numbers as text took 1.0 s. The columns
  format has none of it: the server copies 8 bytes for each number, and `numpy()` takes 0.01 s.
- **Numbers kept as `TEXT`** (to keep the digits of a source exactly) cost the most in the program: 0.8 s for the five columns in
  NumPy, 2.6 s in Python. The engine makes the same conversion faster: `CAST(text AS REAL)` in the `SELECT` takes 0.4 s for five
  columns of 1 000 000 rows, and the answer is then numbers. A `REAL` column in the table has no conversion at all, and a double
  has 15 digits that it keeps exactly, which is more than most sources have. A source that must be kept as written is kept in a
  text column beside it.
- **Batches** (a program that reads a table in parts, each with the range of a key) take one request each, which is 0.25 ms and
  more: with 62 batches that is the difference between 0.20 s and 0.33 s. The table has to have an index on the key: without one
  each batch reads the whole table, and 62 batches take 3 s.
- **What is left** over SQLite (1.06 s with `fetchall`, which has to make a Python object of each number) is that `columns()` makes
  none: NumPy gets the bytes.

## 7. Decisions

| Question | Decision | Why |
|---|---|---|
| One library or a client for each language | a client for each language, in `clients/<language>/` | the language's own types, errors, threads and idioms matter more to a program than one shared core; the protocol is small enough to write once for each language |
| How thin | a client sends a statement and returns the rows; no SQL builder, no mapping of rows to classes, no pool | what a program wants from those differs between programs, and the server already holds the sessions, the locks and the limits |
| What is shared between the clients | the protocol (`docs/remote.md`) and the rules of section 3, in `clients/README.md` | a new client is written against them, and behaves as the others do |
| Where the code lives | in the source tree, in a directory of its own, with its tests | a change of the protocol and of the clients is one change; `make client-test` finds a mistake at once |
| Dependencies | none: the standard library of the language | a program can copy one file; nothing to install, nothing that is changed under it |
| A session that is gone | log in again and send the statement again, unless a transaction or a lock was in the session | the statement did not run, so sending it again is safe; a transaction and locks are gone with the session, and going on as if they were not would make the rest of a transaction run alone |
| `LOCK` and the session | after a `LOCK` the client never logs in again by itself, until the session is closed | the client does not know if the locks are released (`UNLOCK` can release some), and the safe answer is to say that the session is lost |
| A request that fails in the middle | an error, not sent again | the client does not know whether the server ran it |
| Where the address and the token come from | from the data directory, if the program has it | one path says it all, and the token does not need to be copied to a place of the program's own |
| Starting the server | `LocalServer`, separate from the client | most programs connect to a service; the one that starts its own server does not change how the client works |
| A truth value | sent as 1 or 0 | Sunset has no `BOOLEAN` |
| Rows as lists | `Result.rows` is a list of lists, not of tuples | the JSON reader makes lists, and the copy to tuples cost 0.23 s for 1 000 000 rows; a row is not used as a key in a dictionary |
| Many rows | an answer in the columns format, read into arrays by the client | measured (section 6): 13 times faster than JSON for 1 000 000 rows of numbers, and faster than SQLite's `fetchall` in the same process |
| The layout | a JSON header, then each column on its own, 8 bytes for a number, a bit for each `NULL`, every part at a multiple of 8 | a client makes an array from the bytes where they are; the header is JSON so that a client reads it with what it has, and the format can get a field |
| `NULL` in the columns format | a bit for each row, and only for a column that has a `NULL` | a column with none (most) has nothing to read or write for it; a value for `NULL` (NaN, the smallest integer) would be a value that can be a real one |
| A column of different types | the values as a JSON array, in a column of type `mixed` | an expression (`CASE`) can give an `INT`, a text and a `REAL` in one column; it is rare, so it has the simple form |
| A statement without rows in the columns format | JSON as always | there is nothing to put in columns, and the client reads the answer by its `Content-Type` |
| `NULL` in NumPy | NaN for a `REAL`, NaT for a date, a masked array for an `INT`, `None` in an array of texts | NumPy has a value for the first two and none for an integer, and 0 for a `NULL` would be a number in a sum |
| Tests | against a real server, not a made-up one | the protocol is what the client depends on, and a made-up server would only show that the client agrees with itself |
| In `make test` | no, its own `make client-test` | it needs python3, and takes about 40 seconds because of the times of sessions |

## 8. Not included

- Clients for other languages. `clients/README.md` says what a new one is to do.
- A package for `pip` (a `pyproject.toml`) and a copy of the clients in the zip files of a release: a client is copied from the
  source tree.
- An asynchronous client (`asyncio`). A program that wants one can run the client in a thread.
- A pool of connections. A session is one user and its locks; a program that wants more users makes more clients.
- A way to start the server as a service from the client: that is the work of the system (`packaging/systemd`).
- Result formats other than rows (CSV, YAML, XML): a program that wants one asks the server by `Accept` and does not need a
  client for it.
- The columns format for a result that is sent in parts (streaming), and a client that reads it in Java or C#: it is a part of the
  protocol, so a client for another language has it in its own way.
- Cursors and streaming: an answer is one JSON document, limited by `max-rows` and `max-answer` of the server.
## 9. Tests

`clients/python/test_sunset_client.py` starts a server on a new data directory and a free port for each group of tests (with
`LocalServer`) and runs the client against it. `make client-test` builds the server and runs it.

- Statements: values as parameters (including text with quotes and `;`, and a date), `NULL`, `Result` and its helpers, a wrong
  statement with its position, a value that cannot be sent, a wrong token, and a server that nobody listens to.
- Transactions: a commit, a rollback because the block raised, and what another session sees before the commit.
- Locks: a cell held by another session, with the name of the client that holds it, a lock that is released by `UNLOCK` and by
  `close()`.
- Threads: six threads with 20 statements each over one connection.
- `columns()`: the same values as the rows (a text with a Swedish letter, a `NULL`, a number larger than a float holds, a date),
  a `mixed` column, no rows, a statement that is not a query, parts put together (and refused if the columns differ), 90 000 rows,
  and `numpy()`: the types, NaN, NaT, the masked array, and a copy that can be changed. `tests/test_resultbin.c` tests the format
  itself: the bytes of a small table, a round trip of every type, an answer that is cut off at each length, and wrong offsets.
- A session that runs out (the server started with `--session-timeout 5`): the ping keeps it for eight seconds; without a ping
  the client logs in again; behind a lock it raises `SessionLost`; an idle transaction (`--transaction-timeout 5`) is told as
  `TransactionLost` and rolled back.
- A server that is stopped and started again on the same directory: the next statement logs in again.
- A directory that is in use: `LocalServer.start()` fails with the message of the server.
- `from_datadir`: the port of `server.conf` and the token of the directory; TLS by the certificate of the directory, by a
  fingerprint, and the refusal of a wrong fingerprint and of a certificate that nobody vouches for.

