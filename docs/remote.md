# Remote access and cell locking

This document describes how Sunset is used by several clients at once: the server (`sunset serve`) and its threads,
sessions, locks on single cells and how statements wait for them, the HTTP and JSON protocol with its errors and limits,
the settings of the server, group commit, the memory limit, security and TLS, the engine side that the server runs on,
and the clients: the terminal client, the local shell that finds a running server, Sunset Studio and others. It ends with
the decisions, what was left out and how it is tested. Contexts and tokens with grants are described in
`docs/contexts.md`, transactions in `docs/transactions.md`, and the threads of the server in `docs/io-threads.md`,
`docs/parallel-readers.md` and `docs/parallel-scans.md`.

## 1. Purpose and scope

- Several clients use one sunset database at the same time: people in a terminal, people in a web browser, and programs,
  on the same computer or on a local network, with the server and the clients on Linux or Windows.
- **Locks on the level of a single cell** (a row and a column), so that two users can change different columns of the same
  row at the same time. This is what sets sunset apart.
- No dependency on a web server or any other service: sunset itself listens for connections.
- Encrypted connections (TLS).
- One executable: `sunset` (`sunset.exe`) is the server, the terminal client and the local shell.

A `SELECT` is never blocked by a lock: reads never wait. Every statement is atomic by itself; a group of statements is
made atomic by a transaction (`docs/transactions.md`).

## 2. Overview

```
Terminal    sunset --connect server:8080 ──┐
Browser     https://server:8080/          ─┼─ HTTP/1.1 + JSON ─▶ sunset serve ─▶ engine ─▶ files
curl, programs                            ─┘

sunset (no arguments) ──────────────────────────────────────────────────────▶ engine ─▶ files
```

| Command | Role |
|---|---|
| `sunset` | Opens the data directory directly and runs the shell, or connects to a server that has it (section 9.2). |
| `sunset serve` | Owns the data directory, listens on a port, serves the API and Sunset Studio. |
| `sunset --connect host:port` | The shell, with the statements run on a server. |
| `sunset --server name`, `sunset databases` | The same for a server that has a name in the file of servers (section 9.5), and the list of those servers. |

**The engine thread** runs the statements that change anything, one at a time, so the engine needs no internal locking and
every statement is atomic with respect to the others. The cell locks below are about *waiting and ordering between
sessions*, not about protecting data structures. By default the server is this one thread with an event loop (`poll` on
Linux, `WSAPoll` on Windows). Two settings add threads without changing any answer: I/O threads take the sockets, TLS and
the reading of requests (section 5.8), and read threads run long `SELECT`s beside the engine thread and divide large scans
(section 5.10).

The data directory is locked by the process that has it. A second process on the same directory gets "already in use"; a
local `sunset` then connects to the server instead (section 9.2).

## 3. Sessions

- A session is created by `POST /v1/sessions` with a token. The id is 128 random bits (32 hex digits). Sessions exist only
  in memory: if the server stops, all sessions and locks are gone and clients log in again.
- A session expires after **60 seconds without a request** (`session-timeout`). Any request counts as activity; clients send
  `POST /v1/sessions/{id}/ping` about every 20 seconds while idle. The terminal client and Sunset Studio do this by
  themselves. **Time that the server is busy does not count:** while a statement or a job of the queue runs in the engine thread no
  request is read, so no session expires and no transaction is rolled back for being idle, and that time is not counted against
  `session-timeout` or `transaction-timeout` afterwards.
- When a session ends (closed with `DELETE /v1/sessions/{id}`, or expired) **all its locks are released** and its open
  transaction is rolled back, and the waiting requests are examined again.
- A session may have one request in flight. A second request while the first is waiting for a lock gets
  `409 session_busy`.
- A `client` name can be given at login (for example `alice-laptop`). It is used in messages such as "cell locked by
  session 3 (alice-laptop)", and is the value `CLIENT_ID` when no registered client certificate says more.
- At most 32 sessions at the same time by default; `max-sessions` (1 to 5 000) raises it for a server with many clients.
- A session belongs to the token that opened it (`docs/contexts.md`, section 4.3).
- **`SHOW SESSIONS`** and **`SELECT ... FROM $session`** say who is logged in. `$session` is a table of the server, like `$log`: it
  needs no `USE`, is read with a plain `SELECT` (`WHERE`, `ORDER BY`, `GROUP BY`, `LIMIT`; not joined, not written), and
  `DESCRIBE $session` lists its columns. A row for each open session: `id`, `client` (the name given at login), `token` (the id of
  the token that opened it) and `label`, `address`, `client_id` (the registered client of its certificate), `context` (`ALL` for the
  administrator) and `mode` (`write` or `read`), `state` (`idle`, `running` while a statement of it is being run in another thread,
  `waiting` for a lock), `waits_for` (the session that holds the lock, or is first in the queue, when it waits), `open_s` (seconds
  since it was opened), `idle_s` (seconds since it last did anything), `locks` (the cells it has locked), `transaction` (`yes` or
  `no`) and `mine` (`yes` for the session that asks). What a session has not got (no token, no address) is NULL. The administrator
  (a viewer too) sees every session; any other session sees **only those of its own token**, so that several users of one
  application, that log in with the same token, can see each other and nobody else. Give each of them a `client` name of its own
  (`alice-laptop`, `till-3`): it is what the locks, the log and the messages say about a session. The local shell has no
  sessions, and the table is empty there.

The owner of a lock is the **session**, not the TCP connection, so a client may reconnect or open a new connection without
losing its locks, and a client that disappears loses them after the timeout.

## 4. Cell locks

### 4.1 Model

A **cell** is `(table, row id, column)`. The row id is the internal id, which never changes when the row is updated. Locks
are kept in memory in a lock table: the cell, the owning session and the time it was taken.

There are two kinds of lock:

- An **explicit lock** is taken with `LOCK` and kept until it is released. It protects an edit that takes time: the user
  reads the current value, edits it, and writes it back.
- An **implicit lock** exists only while one statement runs. Since changes run one at a time it never outlives the
  statement, so it is not stored: it only means that a statement waits while another session has an explicit lock on a cell
  that it wants to write.

### 4.2 SQL

```sql
LOCK table [(column, ...)] [WHERE condition];      -- take explicit locks, return the current values
UNLOCK [table [(column, ...)] [WHERE condition]];  -- release locks (all of mine if no argument)
SHOW LOCKS [table];                                -- list the explicit locks
```

- `LOCK t (a, b) WHERE id = 1` locks the cells `a` and `b` of the rows that match *at that moment*. Without a column list,
  every column of those rows is locked; without `WHERE`, every row.
- `LOCK` is all or nothing. If any wanted cell is held by another session, the whole request waits (holding nothing while
  it waits) until all of them are free, or the wait times out.
- `LOCK` **returns the locked cells with their current values**, like a `SELECT` of the key columns and the locked
  columns. The client edits from that value, not from something that it read earlier. This is what makes explicit locks
  safe.
- Locking a cell that the session already owns renews its hold limit (section 4.3) and returns its current value.
- `SHOW LOCKS` returns the columns `table`, `row_id`, `column`, `session`, `client` and `held_s` (the seconds that the lock
  has been held), then `key` (the value of the primary key of the row, NULL if the table has none: `row_id` is the engine's
  own number, which a client cannot see in a `SELECT`) and `mine` (`yes` for the asking session's own locks, `no` for
  another's). The last two let a client that shows a table mark the locked cells. For a primary key of several columns `key`
  is the text of its values, like `3, 'y'`. The administrator gets a ninth column, `row_context` (`docs/contexts.md`,
  section 6.5).
- `LOCK`, `UNLOCK` and `SHOW LOCKS` through a view work on the table under it (`docs/writable-views.md`, section 5).

### 4.3 What each statement does

| Statement | Behaviour |
|---|---|
| `UPDATE` | For every cell that it assigns in every matching row: if another session holds an explicit lock on it, the statement **waits**; otherwise it runs. After the write, **the cells that it wrote are unlocked** if the session owned them (not in a transaction, where locks are held until it ends); its other locks stay. |
| `DELETE` | **Waits** while another session holds an explicit lock on any cell of any matching row (also of rows that a cascade deletes). The session's own locks on those rows go with the rows. |
| `INSERT`, `INSERT ... SELECT` | Takes no locks; the `SELECT` part never waits. |
| `DROP TABLE`, `DROP INDEX`, `DROP DATABASE`, `ALTER DATABASE ... RENAME TO` | **Wait** until no other session holds an explicit lock in the table (database). |
| `ALTER TABLE ... DROP COLUMN` | **Waits** like `DROP TABLE` (the columns after the dropped one change place, and a lock names a cell by its place); the locks of the session that does it, in that table, end. |
| `ALTER TABLE ... ADD COLUMN`, `RENAME COLUMN`, `RENAME TO`, `ADD PRIMARY KEY`, `DROP PRIMARY KEY`, `ALTER COLUMN ... SET NOT NULL`, `DROP NOT NULL` | Never wait, and the locks stay: no cell changes place. (`SHOW LOCKS` names a row by its primary key, so `key` is NULL while the table has none.) |
| `SELECT`, `EXPLAIN`, `SHOW`, `DESCRIBE` | Never wait and never lock. They see the committed values, so there are no dirty reads. |
| `LOCK` | As in section 4.2. |

A cell is unlocked when it is written by its owner with `UPDATE` (outside a transaction), `UNLOCK` is used, its row is
deleted, its table is dropped, its session ends, or the transaction that holds it ends.

**Warning.** A lock that is held for **10 seconds** (`lock-warn`, 0 for never) is written in the log, once, with the cell, the
session and its client (section 6, Logging). It does not end the lock: it says what to look at when someone waits.

**Hold limit.** A lock can be held for at most **5 minutes** (`hold-limit`, 0 for no limit), so that a forgotten browser tab
cannot block a cell for ever.

- The time is counted from the last `LOCK` of the cell. Locking a cell that the session already owns **renews** it, so a
  client whose user is still editing can renew the lock now and then.
- When the limit has passed, the lock is not removed at once: it is **taken back only when another request is waiting for
  the cell**. An owner who is still working is not disturbed as long as nobody else wants the cell.
- When a lock has been taken back, the next `UPDATE` by the old owner on that cell fails with `409 lock_lost` and changes
  nothing: it cannot silently overwrite a value that someone else has written meanwhile. The client has to `LOCK` the cell
  again and read its current value. The session remembers the cells that it lost until it has been told, or until it ends.
- A session with an open transaction keeps its locks past the hold limit (`docs/transactions.md`, section 5.3).

### 4.4 Waiting, timeouts and deadlocks

- Every request has a **lock timeout**, 10 seconds by default (`lock-timeout`). It can be changed for each request
  (`lock_timeout_ms`, 0 meaning "fail at once", at most `lock-timeout-max`, 120 seconds by default). When it runs out, the
  statement has done nothing and the answer is `409 lock_timeout`, which names the cell and the session that holds it.
- Waiting requests are served **in order of arrival**. A later request may go first only if the cells that it needs do not
  overlap with the cells of an earlier waiting request, so a request that needs many cells does not wait for ever.
- **The owner of a cell goes first.** A request is never held back by the queue for a cell that its own session holds (nor,
  for `DROP TABLE`, in a table where it holds a lock): the owner was there first, and making it wait behind a request that
  waits for its lock would never end, since the owner's write is what releases the cell.
- Whenever a lock is released, a statement that writes has finished, or a session ends, the waiting requests are looked at
  again, in order.
- **Deadlocks are found at once.** Session A holds cell x and waits for y, while session B holds y and waits for x. When a
  request starts to wait, the server follows the "waits for" links between sessions; if they lead back to the requesting
  session, that request fails at once with `409 deadlock` instead of waiting for its timeout. The search visits each session
  once, so it stays cheap with hundreds of sessions.
- A statement never waits while holding a partial result: it waits first and then runs completely.

### 4.5 UPDATE without LOCK

An `UPDATE` does not need a `LOCK` first. It takes effect at once, and it only waits if another session holds a lock on a
cell that it writes. Two unlocked updates of the same cell are **last writer wins**; two updates of different cells of the
same row both take effect, since each statement only changes the cells that it assigns, on top of the row as it is when it
runs.

The one thing to be aware of is the classic lost update: a client reads a value, another client changes it, and the first
client writes a new value computed from the old one. A client that computes a new value from an old one should use `LOCK`
(which returns the current value), a transaction, or a condition such as `UPDATE t SET a = 5 WHERE id = 1 AND a = 4`.

### 4.6 Where the locks live in the code

The lock table, the waiting and deadlock detection are part of the **engine**, not of the network layer: `src/locks.c` is a
hash table of cells, `src/sessions.c` has the sessions and the rules ("the gate"), and `src/engine.c` uses them for
`UPDATE`, `DELETE`, `DROP`, `LOCK`, `UNLOCK` and `SHOW LOCKS`. The engine API (in `src/engine.h`):

```c
Session *sunset_session_open(Sunset *s, const char *client, Err *err);
void sunset_session_close(Session *se);
SunsetStatus sunset_session_exec(Sunset *s, Session *se, const char *database, const char *sql,
                                 const Value *params, size_t nparams, Result *res, Err *err);
bool sunset_session_blocker(const Session *se, SunsetBlocker *out);
void sunset_session_cancel_wait(Session *se);
size_t sunset_expire_sessions(Sunset *s);
```

`SunsetStatus` is `OK`, `ERROR` or `WOULD_BLOCK`. For `WOULD_BLOCK` nothing has changed, `err` is `ERR_WOULD_BLOCK`, and
`sunset_session_blocker` names the cell and the session that holds it (or, for a request that waits in the queue, the one
ahead). The server then parks the request and runs the same statement again when something has changed, or calls
`sunset_session_cancel_wait` when the lock timeout has run out. The engine itself never waits, so all of the locking,
including waiting and deadlocks, is tested **without any network**, with several sessions in one test program.
`ERR_DEADLOCK`, `ERR_LOCK_LOST`, `ERR_NO_SESSION` and `ERR_SESSION_LIMIT` are the other codes of this part.

Statements run with `sunset_exec` (no session, as in the local shell) ignore locks, and `LOCK` and `UNLOCK` are errors
there.

## 5. Protocol

HTTP/1.1 with JSON, implemented in sunset itself. TLS is described in section 7.

### 5.1 Endpoints

| Request | Meaning |
|---|---|
| `GET /` | Sunset Studio (one page, built into the program). |
| `GET /v1/health` | `{"status":"ok","version":"…","build":"build 0a8c345, last change …, built …","started":"2026-12-17T10:58:54Z","uptime_seconds":3600,"license":"Copyright (C) …\nLicense: …"}`. No token needed. `started` (UTC) and `uptime_seconds` are the server's own: a `RESTART` is a start, so they begin again (the process id may not, on Linux). |
| `POST /v1/sessions` | Log in. Body `{"client":"alice-laptop"}`. Answer `{"session":"…","expires_in":60,"context":"…","mode":"write","admin":true,"platform":"Linux","host":"malta"}`: `platform` is the operating system of the server (`Linux`, `Windows`) and `host` the name of its computer, which the shell and Sunset Studio show (the address that a client used can be a tunnel to another computer; the name says which one). `SHOW INFO` gives the same and more as a statement; the context fields are in `docs/contexts.md`, section 5. |
| `DELETE /v1/sessions/{id}` | Log out; releases the locks of the session. |
| `POST /v1/sessions/{id}/ping` | Keep the session alive. |
| `GET /v1/sessions/{id}/contexts` | The contexts that the session can switch to (`docs/contexts.md`, section 5). |
| `POST /v1/execute` | Run one statement. |
| `GET /v1/help` | `{"sql":"…","topics":[…]}`: the SQL of the program, as all of the text of `help all` in the shell and as topics (`name`, `title`, `summary`, `intro`, and `entries` of `syntax`, `label`, `note`). `?topic=lists&width=80` gives `{"text":"…","found":true}`: what `help lists` writes in the shell, broken at that width (20 to 200; a word that is not a topic is looked for). |
| `POST /v1/prompt/split` | `{"pending": "…", "line": "…"}` → `{"statements": [...], "pending": "…"}`: a line typed in the Shell of Sunset Studio, added to the statement being typed as the shell does it (a line that is a whole statement gets its `;`, a `\` at the end goes on), and the statements that are whole. |
| `POST /v1/prompt/complete` | `{"database": "shop", "pending": "…", "line": "…", "pos": 17}` → `{"from": 14, "replace": "product "}` or `{"replace": null}`: what Tab does at `pos` (in characters) of the line, as in the shell, with the names that the session sees. Needs the session. |
| `GET`, `POST`, `DELETE /v1/tokens`, `POST /v1/contexts` | Tokens and contexts (`docs/contexts.md`, section 4.3; a read-only token for looking, `"role": "viewer"`, section 4.6). |

Everything except `/`, `/v1/health` and the assets of Sunset Studio needs the header `Authorization: Bearer <token>`.
`execute` and `ping` also need `X-Sunset-Session: <id>`.

A session knows where it comes from, and a statement can ask for it as a value (README, "Values that sunset makes"):
`CLIENT_IP` is the address that the session was opened from, `CLIENT_ID` the registered client of its certificate or else the
name that it gave at login, `TOKEN_ID` the id of its token (`admin` for the administrator) and `TOKEN_LABEL` the label of the token.
They can be the `DEFAULT` of a column, to keep who wrote a row.

### 5.2 Execute

```
POST /v1/execute
Authorization: Bearer …
X-Sunset-Session: …
Accept: application/json

{"sql": "UPDATE product SET price = ? WHERE id = ?",
 "params": [9.5, 3],
 "database": "shop",
 "lock_timeout_ms": 10000}
```

- **One statement for each request.** More than one is `400 bad_request`. (The shell splits what is typed into statements.)
- `database` is given with each request. The server keeps no "current database", so `USE` and `UNUSE` are refused by the
  server and are handled by the client.
- `params` are bound to the `?` placeholders in order. A parameter is a value and never SQL text, which is what protects
  against SQL injection. A JSON number with a decimal point or an exponent is a `REAL`, any other number an `INT`.

**The answer for a query** (`Accept: application/json`, the default):

```json
{"columns": ["id", "name", "price"], "rows": [[3, "Apple", 9.5], [4, null, 2.0]]}
```

An answer can have a line to show under the table, `note`, before `columns`: `SHOW CONTEXT` says how many contexts
`SHOW CONTEXTS` lists, `{"note": "9 contexts in this database: SHOW CONTEXTS lists them", "columns": [...], "rows": [...]}`.
The shell writes it under the table, and Sunset Studio after the number of rows.

Three more fields, also before `columns`, only say how the `table` format is to lay the rows out: `rules`, the numbers of the rows that a line is drawn before (`SHOW INFO` has one, before the first row of the database: the server is above the line and the database below), `heads`, a heading for
each column with its lines parted by `\n` (`SHOW STORAGE` has `"Total\n(MB)"` over `total_mb`), and `wrap`, the most
characters of a line in the last column, whose longer texts go on below (`SHOW SERVER SETTINGS` says 50 for `about`). The
shell that is connected makes the same table as the local one with them. The names in `columns` and the values are whole,
and the other formats look only at those.

**The answer for other statements**: `{"status": "UPDATE", "rows": 1}` or `{"status": "CREATE TABLE"}`. A `DELETE` that took
rows with it through a foreign key has a field `detail`: `{"status": "DELETE", "rows": 1, "detail": "cascade: ord 3, line
12"}`. (The examples have spaces to be readable; the server writes none.)

**An open transaction**: while the session has one after the statement, the answer has the header
`X-Sunset-Transaction: open`, whatever its status (`docs/transactions.md`, section 3). The shell puts a `*` in its prompt and
Sunset Studio shows its bar by it.

**Other formats.** `Accept` can ask for the formats of the shell: `text/csv`, `application/yaml`, `application/xml`,
`application/x-ndjson` (JSON Lines) and `text/plain` (the table). The body is then exactly what `format_result` makes. The
request field `"format"` (`rows`, `table`, `csv`, `json`, `jsonl`, `yaml`, `xml`) overrides `Accept`; `json` gives the array of
objects that the `json` format gives in the shell. Errors are always JSON. A statement that ends with `FORMAT csv` goes before
both, except when the answer is rows (the default, or `"format": "rows"`): the rows stay rows and say `"format": "csv"`, so
that a client that formats them itself (the shell, Sunset Studio) knows.

**The columns format.** `Accept: application/x-sunset-columns` (or `"format": "columns"`) gives the table as columns of bytes
(`src/resultbin.h` has the layout): a small JSON header with the names, the types and the number of rows, and then each column as it
is, with 8 bytes for each `INT`, `DATE` and `REAL`, in little-endian, the texts after a list of offsets, and a bit for each row where
the column has `NULL`. A program that wants arrays (NumPy) makes them from the bytes where they are, with no number to read from
text. It is for many rows: 1 000 000 rows of 7 numbers are 56 MB as bytes and 61 MB as JSON, so the gain is not in the size but in the
work, since the server copies the numbers where it would write each as text, and the client reads none of it (`docs/clients.md`,
section 6). A statement that gives no rows has no such form, and its answer is JSON as always. The limits of
section 5.4 count the bytes of the answer.

**The characters of CSV.** The fields `"csv_delimiter"` (`","`, `";"`, `"|"` or a tab, or `comma`, `semicolon`, `pipe`,
`tab`) and `"csv_decimal"` (`"."` or `","`, or `point`, `comma`: the decimal sign of a `REAL`) choose them (a comma and a
point by default; the same character twice is a `400`). A statement that ends with `FORMAT CSV (;,)` goes before them, and an
answer of rows says its characters: `{"format": "csv", "csv_delimiter": ";", "csv_decimal": ",", "columns": ...}`.

### 5.3 Errors

```json
{"error": {"code": "lock_timeout",
           "message": "cell product(row 3).price is locked by session 2 (alice-laptop)",
           "held_by": {"session": "…", "client": "alice-laptop"},
           "cell": {"table": "product", "row_id": 3, "column": "price"}}}
```

| HTTP | `code` | When |
|---|---|---|
| 400 | `sql_error` | The statement is wrong (syntax, unknown table, constraint). The message is sunset's own; a syntax error also says where it is in the statement: `"position": {"line": 5, "column": 35}` (from 1, in characters). |
| 400 | `bad_request` | Bad JSON, a missing field, more than one statement, a bad parameter. |
| 401 | `unauthorized` | A missing, wrong, revoked or expired token. |
| 403 | `forbidden` | The token may not do it (`docs/contexts.md`). |
| 404 | `no_session`, `no_database` | An unknown or expired session; an unknown database. |
| 408 | `statement_timeout` | One statement ran for longer than its limit (section 5.4). |
| 409 | `lock_timeout`, `deadlock`, `session_busy` | Sections 4.4 and 3. |
| 409 | `lock_lost` | The session's lock on a cell was taken back after the hold limit (section 4.3). |
| 409 | `transaction_lost` | The open transaction of the session was rolled back after `transaction-timeout`; said once, to the next statement. |
| 411 | | A chunked request body. |
| 413 | `too_large` | A request body larger than the limit, or an answer with too many rows or bytes. |
| 429 | `too_many_sessions` | The limit of sessions or connections is reached. |
| 503 | `shutting_down` | The server is stopping. |
| 503 | `answers_waiting` | A `SELECT`, `SHOW` or `DESCRIBE` whose answer would take the answers that wait for clients over `max-pending-answers` (section 5.9). Nothing was changed: ask again. |
| 507 | `memory_limit` | The statement would take the rows and indexes over `memory-limit` (section 5.9). Nothing was changed. |
| 500 | `sync_failed` | The sync of the disk failed with group commit (section 5.6). |
| 500 | `internal` | A bug. |

### 5.4 Limits

| What | Default |
|---|---|
| Request headers | 16 KiB, at most 50 headers |
| Request body | 1 MiB |
| Rows in an answer | 100 000 (then `413 too_large`; use `LIMIT`) |
| Bytes in an answer | 64 MiB (then `413 too_large`; rows can be wide) |
| Depth of an expression | 500 levels (`400 sql_error`, "too deeply nested") |
| Time to send the headers, and to finish a TLS handshake | 10 s |
| Idle keep-alive connection | 30 s |
| Time for one statement to run | 30 s (the engine looks at the clock now and then in long loops, and never while writing, so a stopped statement has changed nothing; the answer is `408 statement_timeout`) |
| Connections | 64 in total, 8 for each client address |
| Sessions | 32 at a time (`max-sessions`, 1 to 5 000) |
| Memory of rows and indexes | no limit (`memory-limit`, in megabytes; section 5.9) |
| Answers that wait for clients to read them | no limit (`max-pending-answers`, in megabytes; section 5.9) |

All of them but the header size and the expression depth are options of `sunset serve` and settings (`--max-rows`,
`--max-answer`, `--max-body`, `--statement-timeout`, `--header-timeout`, `--idle-timeout`, `--session-timeout`,
`--lock-timeout`, `--lock-timeout-max`, `--hold-limit`, `--lock-warn`, `--log-min-ms`, `--log-sql-ms`, `--log-buffer`,
`--transaction-timeout`, `--max-connections`, `--max-per-address`,
`--max-sessions`, `--memory-limit`, `--max-pending-answers`), and so are the three of the queue (`--queue-keep`,
`--queue-keep-failed`, `--queue-max-run`: `docs/queue.md`, section 5). Chunked request bodies are not supported (`411`);
answers always have a `Content-Length`.

### 5.5 The settings of the server

The settings of a server are in a file, `server.conf` in the data directory, and every one has a default that is used when
neither the file nor a flag says anything. A server belongs to one data directory, so its settings do too: two servers on one
computer are two data directories with two files, and the one thing that must differ is the port (`listen`).

```
sunset serve --init-config     # writes <datadir>/server.conf with every setting and a line about it
sunset serve --update-config   # adds the settings that an older server.conf has no line about
sunset serve --sort-config     # puts the settings of server.conf in the order of their names
sunset serve --show-config     # shows every setting in force and where it comes from
```

`--update-config` is for a file made by an earlier version: for each setting that the file has no line about (not even a
commented example) it adds, at the end, the comment about the setting and a line with the default, and prints the names that
it added. What is in the file, its comments and its order, is not changed, so it is safe to run again. A file that is not there
is an error (`--init-config` makes it), and `--init-config` does not replace a file that is there.

`--init-config` writes the settings in the order of their names. A file that has grown in another order (`--update-config` adds at
the end, and `SET SERVER` adds a line at the end for a setting that the file had none about) is put in that order by
`--sort-config`: each setting goes with the comment just above it (up to a blank line), the head of the file and any text of
yours that is not a setting's comment stay first, and a file that is in order is not written again.

The file is read when the server starts. Each line is `name = value`; a line that starts with `#` is a comment, and a value may
be in double quotes. The names are those of the flags without the dashes: `listen`, `tls-cert`, `tls-key`, `insecure-http`,
`allow-shutdown`, `require-client`, `queue` (yes or no; `queue` runs the statements queued with `BY QUEUE`,
`docs/queue.md`), `log`, `backup-dir` (where `BACKUP` writes, `docs/backup.md`), `anonymous-files` and `binary-catalog` (yes or no: how a
database that is made starts, `docs/storage.md`, section 3.4), the limits of section 5.4, and settings that are in the file only, with no flag: `cpu-affinity`, `cpu-priority`,
`group-commit-ms` (section 5.6), `io-threads` (section 5.8) and `read-threads` (section 5.10). The numbers are in the unit of the flag (seconds, kilobytes, megabytes). A path that is not absolute is taken
from the data directory.

What is in force is decided in this order, the strongest first:

1. a **flag** on the command line, for that run only (the file is not changed; `--no-allow-shutdown`, `--no-insecure-http` and
   `--no-require-client` switch off a yes/no setting that the file has on);
2. the **file**;
3. the **default** of the program (shown in `--help`, and written by `--init-config`).

The server says at its start which file it read and every setting that is not the default, with where it came from. The file
is read strictly: an unknown setting, a value that is not allowed, a setting that is there twice or a line that is not
`name = value` stops the server before it starts, with the name of the file and the number of the line. `-d` (or
`$SUNSET_DATA`) cannot be in the file, since it says where the file is.

**From the prompt.** The settings can be read and changed with two statements, in the shell, in Sunset Studio and over the API,
both for the administrator only:

```sql
SHOW SERVER SETTINGS;
SET SERVER 'max-connections' = 128;
```

`SHOW SERVER SETTINGS` is the table of `--show-config` from the running server: the name, the value, the unit, the source
(`default`, `server.conf`, `flag` or `online`) and whether the setting can be changed while the server runs (`online`) or
needs a restart (`restart`), what the next start will use if `server.conf` now says another value than the one in force (`pending`;
empty when it is the same, and when a flag decides), with a line about it, which the `table` format breaks after at most 50
characters. The rows are in the order of the names. It also
has two rows that are not settings and cannot be changed (`fixed`): `cores`, and `started`, the time the server started (UTC; a `RESTART` is a start). A shell that has the data directory itself, with no server, has no `started`.

`SET SERVER 'name' = value` (the name in quotes, as names have dashes; the value a number, a word or text in quotes) is checked
like a line of the file, and then:

- the **limits** (section 5.4, and `group-commit-ms`) change **at once**, for the next connection and statement, and the line of
  the setting in `server.conf` is changed too (in place; the rest of the file and its comments are kept, and the file is made if
  it is not there), so that what runs and what the file says agree; the log has a line about the change;
- `cpu-affinity`, `cpu-priority`, `io-threads` and `read-threads` are set when the server starts: the value is saved in the file
  and is **pending** until a restart (see the setting below);
- **`backup-dir`** changes at once too, and the backups of the old directory are moved to the new one (`docs/backup.md`, section
  4.1): by renaming, all or none, on the same file system, not while a backup is made, and not if a flag gave it;
- **`anonymous-files`** and **`binary-catalog`** change at once as well, and the next `CREATE DATABASE` follows them: its table and index
  files get names of 16 random characters (and no ending), and its catalog and contexts are kept in the binary form (`docs/storage.md`, section 3.4). A database that
  is there is not changed; `ALTER DATABASE ... SET FILE NAMES` and `SET CATALOG FORMAT` do that. The flags are `--anonymous-files`
  and `--binary-catalog`;
- the settings that decide where and how the server is reached, who may do what or where files are written (`listen`, `tls-cert`,
  `tls-key`, `log`, `insecure-http`, `allow-shutdown`, `require-client`, `queue`), and the four above, are read when the server
  starts, so **only the file changes**: the answer says that the value takes effect when the server is restarted, nothing that is in
  force changes, and `SHOW SERVER SETTINGS` has the value in the column `pending` until the server has started again (also for a line
  that was changed in the file by hand). A value that would stop the server from starting is refused and not saved, since nobody
  could reach the server to put it right: an address that is not one, `require-client` without TLS, an address on the network
  without TLS or `insecure-http`, and an `insecure-http` where the data directory has a certificate;
- a setting that the server was started with a **flag** for is changed and saved too, but the flag wins again after a restart,
  and the answer says so;
- the lock timeout cannot be longer than `lock-timeout-max`.

The shell that has the data directory to itself (no server runs) shows and changes the same file, and then every setting can be
changed: the change is for the next server that starts there.

`SHOW MEMORY` (also for the administrator, in the same places) is described in section 5.9.

### 5.6 Cores, priority and group commit

What can be chosen about the processor is **where** the server runs and **how much it yields**, and about the disk how writes
are synced. All three are in `server.conf` only.

```
cpu-affinity    = 0-3,6     # the cores that the server may run on (empty: the system chooses)
cpu-priority    = normal    # low, normal or high
group-commit-ms = 0         # 0: the disk is synced for every statement that writes; more: group commit
```

- **`cpu-affinity`** is a list of core numbers and ranges, for the whole process. The server is put on those cores when it
  starts (Linux: `sched_setaffinity`; Windows: the affinity mask of the process, cores 0 to 63; macOS has no way for a program to
  choose, and says so). A core that the computer does not have stops the server with a message.
- **`cpu-priority`**: `low` is nice 10 (Windows: below normal), `high` is nice -5 (Windows: above normal), and `normal` changes
  nothing, so a server that was started with `nice` keeps it. A user who may not ask for `high` gets a line at the start that
  says the priority was not set.
- The server says at its start which cores and which priority it runs with, and `--show-config` shows how many cores the
  computer has and how many the process may use.

**Group commit.** A statement that writes is not answered before the table file is on disk (a `fsync`), which takes
milliseconds and is what limits the writes: ten clients that write get the speed of one, about 240 statements a second on the
computer that measured it. With `group-commit-ms = N` (1 to 1 000) the server **holds the answers of writes** for up to N
milliseconds, runs the statements that arrive meanwhile, and then syncs the disk **once** and lets the answers go:

- Nothing is answered that is not on disk. If the server or the computer stops before the sync, no client has been told that its
  statement went through. A sync that fails is told to every client that waited, with `500 sync_failed`.
- Other sessions see the new rows in the window, as always (the rows are in memory at once); only the answer to the writer waits.
  A read is not held.
- A statement that does not write, and every statement of a server with `group-commit-ms = 0` (the default), is answered at
  once. The wait is at most N ms, and a window ends early when 256 answers wait or when the server stops.
- It helps when several clients write at the same time: with ten clients and 2 ms, about 1 800 writes a second against 250
  (`SUNSET_BENCH_GROUP_COMMIT_MS=2 make bench`). A single client that writes one statement after the other gets **slower**, by up
  to N ms for each statement, so 0 is the right setting for such a server.

### 5.7 Where the time of a statement goes

The work for one small statement decides how many a second the engine thread can do. It was measured with
`valgrind --tool=callgrind` on the release build (`SUNSET_BENCH_ONLY="by primary" SUNSET_BENCH_SECONDS=N`, two runs of different
length, so that the set-up cancels out), as the instructions that the server executes for one `SELECT` of one row by primary key.
Instructions are the same on every computer, so the shares carry over from a laptop to a server; the statements a second do not.

| Instructions for each statement (server side) | without the changes below | with them |
|---|---|---|
| Plain HTTP | 75 600 | 48 900 |
| TLS | 190 700 | 71 000 |

What made the difference:

1. **The SQL is read once.** The API reads a statement to see its kind, and the engine runs the tree that the API made
   (`sunset_session_exec_stmt`). A statement that does not parse goes to the engine as text, which says what is wrong.
2. **The header of an answer is written without `printf`** (the `Date:` line is made once a second), and `sb_printf` formats
   short text once, on the stack.
3. **The lexer keeps the text of all tokens in one buffer** and makes room for its tokens in one go.
4. **TLS.** `MBEDTLS_AESNI_C` turns on AES-NI and PCLMUL on x86-64 (checked when the library starts, so one binary serves every
   processor), and `MBEDTLS_USE_PSA_CRYPTO` is off, because with it the library copied and wiped a buffer the size of a whole
   record (16 KiB) for every record it protected: about half of what the server spent on a small answer over TLS.
5. **Allocations that grew with the table.** An `UPDATE` allocated and cleared one byte for every row of the table (to leave the
   changed rows out of the check of a unique key); it uses a sorted list of the rows that change. The JSON of an answer reserves
   its size, and `SELECT` hands its column names to the answer instead of copying them.
6. `str_ieq` stops at the first letter that differs, and a `REAL` that is a whole number is written without the search for the
   shortest text.

`malloc` and `free` are still 23 % of the work of a `SELECT` by key (about a hundred small calls spread over the lexer, the
parser, the expressions, the answer and the JSON), 16 % of a `SELECT` of 100 rows by an index and 40 % of a one-cell `UPDATE`.
An arena for each statement was considered and not built: the trees hold values whose text is allocated and freed one by one, so
a block that is only reset would leak or free twice, and the gain was estimated at 10 to 12 % for a simple statement.

What is left for a `SELECT` by key is spread out: reading the request (HTTP and JSON) about a fifth, the SQL and the engine about
a third, and the JSON of the answer a seventh. On the development computer, with the clients in the server's thread, that is
about 70 000 statements a second without TLS and 53 000 with it (`make bench`, ten clients; the engine alone does 350 000),
22 000 for 100 rows by an index, 1 800 scans of 10 000 rows, and about 220 writes a second without group commit. The threads
of sections 5.8 and 5.10 take it further.

### 5.8 I/O threads

With

```
io-threads = 2        # 0 (the default): one thread does everything; N: N threads for the I/O and one for the engine
```

in `server.conf` (no flag, and a restart is needed) the server starts N **I/O threads** that own the sockets, the TLS, and the
reading and parsing of requests, while the engine thread runs the statements. Nothing is different for a client except the
speed. The design and the measurements are in `docs/io-threads.md`. In short (`SELECT` by key, 32 clients):

| | `io-threads = 0` | 1 | 2 | 4 |
|---|---|---|---|---|
| plain HTTP | 76 000 a second | 93 000 | **129 000** | 89 000 |
| TLS | 64 000 | 74 000 | **122 000** | 87 000 |

- **Many clients, and TLS:** about 1.7 to 1.9 times faster with two threads, and a TLS handshake (about 0.8 ms of the server)
  no longer stops everybody else.
- **One or a few clients:** not faster, and a lone TLS client is about 40 µs a statement slower (two hand-overs between
  threads), which is why 0 is the default.
- **How many:** never more than the cores of the computer minus one (the server warns when it is more). Writes are not helped:
  the disk, or group commit, limits them.
- A client that gives up (closes its connection) and at once opens another one with the same session can, with threads, be told
  `session_busy` for a moment, until the server has seen that the old connection is gone; it asks again.
- There are at most `max-sessions` sessions, whatever `max-connections` says: a server for many clients raises both.

### 5.9 The memory limit

The whole database is held in memory while it is open (README, Limitations), so what a data set costs is what it takes in RAM:
about 330 bytes a row for four columns with two indexes. **`SHOW MEMORY`** tells how much the server holds: the process
(`resident` and `peak`), each open database, table and index with its rows and bytes, the total of the rows and indexes, the
answers that wait for clients, and what is left over (`other`). It is an estimate of what the allocator takes for the rows and the
keys, within a few percent of the resident size on glibc. **`memory-limit = N`** (megabytes, 0 for no limit, the default) says
how much the rows and indexes of the open databases may take together, counted as `SHOW MEMORY` counts them:

```
memory-limit = 4096     # the rows and indexes may take 4 GiB; a statement that would go over is refused
```

- **A statement that would make the total go over is refused with `507 memory_limit`** and changes nothing: an `INSERT` (the
  rows, their values, their text and an entry in every index), an `UPDATE` that makes rows bigger, `CREATE INDEX` (the index is
  built and taken away again if it does not fit), `ALTER TABLE ... ADD COLUMN`, `USE` of a database that does not fit (it is
  closed again), the changes of open transactions, the joined rows of a join and the groups of a grouping. The message says what
  the limit is, what the databases hold, and about how much more the statement needs. Reading the rows is never limited, and
  `DELETE`, `DROP`, an `UPDATE` that makes rows smaller or the same size, and everything else that does not grow always work: a
  server that is full can always be emptied.
- **Why a limit and not a reserved area.** The operating system does not give memory that is "reserved" before it is used (on
  Linux a program that has asked for it can still be killed when the computer runs out), and the rows are held in memory in any
  case: there is no cache to size. The limit gives a clear error that the client sees and the administrator can act on, instead of
  a server that is killed in the middle of a write. Set it a little below the memory that the server may use, and leave room for
  what is not counted (`other` in `SHOW MEMORY`).
- **A table on disk** (`ALTER TABLE t SET STORAGE DISK`, `docs/disk-rows.md`) counts only its list of rows, the rows that are not
  mapped yet and the lists of the blocks of its indexes (`docs/disk-indexes.md`): its rows and the entries of its indexes are read from
  their files, which the operating system keeps in memory as it needs, and that is not counted. The table has a row of kind `disk`
  in `SHOW MEMORY` with the size of its file, and each index one with the size of its file; they are not in the total. `resident` of
  the process does include the pages of the file that have been read, since the system counts a mapped file as the process's; they
  are given back when something else needs them.
- **`SHOW MEMORY` has `mb` as well as `bytes`**: the same figure in megabytes (MiB), to three decimals. It is the RAM. With a
  database selected in the session only that database is told (with the process, the answers, the limit and `other`), and with
  none selected every open database is. `SHOW MEMORY TABLES` and `SHOW MEMORY INDEXES` give only those rows of the database or
  databases, and their total (no process rows). The limit is held against all the open databases, whatever is shown.
- **`SHOW STORAGE`** is the other side, the disk: a row for the selected database, or for each database of the data directory
  (open or not) when none is selected, with `block_size` (the file system's, in bytes), `total_mb`, `tables_mb`, `catalog_b`,
  `contexts_b`, `indexes_mb` and `archive_mb`, and the blocks of each (`total_blk`, `tables_blk`, `catalog_blk`, `contexts_blk`,
  `indexes_blk`, `archive_blk`). It adds up the files (`.tbl`, `catalog`, `contexts`, `.idx`, the segments of the archives); `total` is every file in the directory, so a
  journal that a crash left is in it and in none of the parts. Blocks are what the file system has given the files (whole
  blocks; on Windows the size rounded up to 4096). Only the administrator may run it (as `SHOW MEMORY`). The index files are
  written when a database is closed, so for an open database the indexes are what the last closing wrote. The `table`
  format writes headings of two lines instead of the names (`Total` over `(MB)`), which keeps the table narrower.
- **It changes at once**: `SET SERVER 'memory-limit' = 4096;`, also saved in `server.conf`. Lowering it below what is held takes
  nothing away; it stops what would grow, until something is deleted. `SHOW MEMORY` has the rows `limit` and `free` when there is
  a limit.
- **The count is kept as the data changes**, row by row and entry by entry, so checking the limit costs nothing noticeable even in
  a database of millions of rows. A bulk insert adds its index entries in one go (`index_add_many`).
- **What it does not cover:** the memory of an answer while it is being made (limited by `max-rows` and `max-answer`), and the
  peak while a database is opened or an index is built.

**Answers that wait for clients.** A client that asks for a large answer and reads it slowly leaves it in the memory of the server
until it has read it, and many such clients can hold many answers at once, 64 MiB each by default. **`max-pending-answers = N`**
(megabytes, 0 for no limit, the default) limits the bytes of answers that are made and not yet written to a client:

- An answer to a **`SELECT`, `SHOW` or `DESCRIBE`** that would make the total larger than the limit is not sent: the client gets
  `503 answers_waiting`, which says how large its answer was and how much waits, and asks again or asks for less. An answer larger
  than the limit by itself can never be sent, so the limit should be at least `max-answer`.
- **A statement that writes is never refused**: it has been done when the answer is made, and its answer is small. Nor is anything
  that is not a statement (Sunset Studio, `/v1/health`).
- The bytes count from when the answer is made until the last of it is written, or the client has gone (an answer to a closed
  connection is dropped). They are one count for all the I/O threads. `SHOW MEMORY` has a row `answers` with the bytes that wait
  now.
- It changes at once: `SET SERVER 'max-pending-answers' = 512;`, saved in `server.conf`.

### 5.10 Read threads

The engine thread runs one statement at a time, so a statement that runs for 8 ms stops every other client for 8 ms: with one
client that scans a table of 300 000 rows over and over, the others' reads by key go from 0.1 ms to 8 ms (and from 66 000 to
1 100 statements a second), and with four scanners to 29 ms. With

```
read-threads = 2      # 0 (the default): every statement runs in the engine thread; N: N threads for the long SELECTs
```

in `server.conf` (no flag, and a restart is needed) a `SELECT` that is expected to look at more than 20 000 rows is run by one of
N **read threads**, and the engine thread goes on with the next statement. The design is in `docs/parallel-readers.md`:

- **The same answers, in the same order.** A client sees its statements run one after the other, and a statement sees what the
  ones before it did.
- **A statement that changes anything is alone**: it runs when the reads that run have ended. Until then it waits in a list, and
  the engine thread does not wait with it: the short statements of other sessions go on, while the statements of its own session,
  and the long reads and changes that come after it, wait behind it. Writers therefore go at the pace of the scans when a scan
  always runs, while the reads by key stay at 0.1 ms.
- **A large scan is divided among the read threads that are idle** (`docs/parallel-scans.md`), and so is the search for the rows of
  an `UPDATE` or `DELETE`, the joined rows of a join, a grouping, the rows of the answer and its text in every format but `table`.
  The answer is the same rows in the same order, and the same error. With 4 threads a plain condition over a million rows takes
  1/3.7 of the time and `SELECT *` of a million rows with its JSON 1/1.7; up to about 8 threads help a cheap condition. The threads
  that divide a scan are real threads on real cores: on a computer that is also busy with other work, the short statements lose a
  little to them, so the number is chosen by the cores that the server may have.
- A wrong guess costs speed and never an answer.
- A read ends by `statement-timeout` at the latest, and so does the wait of a change for it.

`SELECT` by key with scanners (`make bench` with `SUNSET_BENCH_SLOW=k`, a table of 300 000 rows, ten clients, plain HTTP):

| Scanners | `read-threads = 0`: reads by key | the scans | `read-threads = 2` | the scans | `read-threads = 4` | the scans |
|---|---|---|---|---|---|---|
| 1 | 1 210 a second, median 7.3 ms | 134 a second | **68 900, 0.1 ms** | 128 | **69 800, 0.1 ms** | 125 |
| 4 | 208 a second, median 28.5 ms | 139 | **65 500, 0.1 ms** | 271 (14.7 ms each) | **56 000, 0.1 ms** | 487 (8.2 ms each) |

Without scanners nothing changes. Use at most the cores of the computer minus the I/O threads and one for the engine.

## 6. Security

- **The administrator token.** `sunset serve` makes a random 256-bit token the first time and keeps it in `<datadir>/token`,
  readable only by its owner. `sunset token` prints it, and `sunset token --new` replaces it. Tokens with grants for contexts,
  issuer tokens and registered clients are in `docs/contexts.md`, section 4. Comparisons take the same time whatever the input,
  failed logins are slowed down and limited for each client address (a lockout after five wrong tokens), and a token is never
  written to the log.
- **Where it listens.** `127.0.0.1` by default. `--listen 0.0.0.0:8080` (or one address) opens it to the network, and that
  **requires TLS**: without it the server refuses to start unless `--insecure-http` is given, which means "I accept that the token
  and the data are sent unencrypted".
- **Strict HTTP.** Ambiguous requests are refused rather than guessed at: both `Content-Length` and `Transfer-Encoding`, a repeated
  `Content-Length`, folded headers, control characters, request lines or URLs that are too long. The JSON reader has limits for
  size and nesting (16 levels) and checks that text is valid UTF-8. Timeouts apply to every state of a connection, so slow clients
  cannot fill the connection table.
- **No CSRF and no CORS.** The API needs the `Authorization` header, never a cookie, so a page on another site cannot use a
  logged-in browser. No `Access-Control-*` headers are sent.
- **Sunset Studio** is served with `Content-Security-Policy: default-src 'none'; script-src 'sha256-…'; style-src 'sha256-…';
  connect-src 'self'`, `X-Content-Type-Options: nosniff` and `Cache-Control: no-store`. The hashes are computed from the page when
  the server first needs them (`src/sha256.c`), so they cannot be out of date. The page has no inline handlers or styles, sets text
  only with `textContent`, never puts a value on the page as HTML, and keeps the token in the page's memory (not in
  `localStorage`).
- **Logging.** One line for each request, on standard error or in a file: the time, the client address, the session, the token id,
  the context, the registered client, the kind of statement, its duration and its outcome. Never a token. **`log-sql-ms`** (0 by default, which is never; changed while the server runs) adds the start of the statement itself,
  as ` sql="SELECT ..."`, to the line of a request that took at least that many milliseconds: one line (white space made one space,
  `"` and `\` with a backslash before them), at most about 200 bytes and then `...`. It is for finding out which statement it is that
  is slow when `log-min-ms` shows that one is: `POST /v1/execute 200 1295ms SELECT ... sql="SELECT ... FROM candles WHERE ..."`. The
  text is what the client sent, **with the value of each parameter where its `?` was** (a number as it is, a text in quotes with a
  quote doubled, `NULL`; a `?` in a string or in a comment is not a parameter, and a `?` that has no value stays), so that the
  statement can be read, and run again, as it ran. A statement holds values that are not for everyone who reads the log, so it is off until someone
  turns it on, and only a request that is slow enough has it (a quick one that failed has not). **`log-buffer`** (5000 by default, at most 100 000, 0 for none; changed while the server runs) keeps the last requests
  in memory too, **all of them**, whatever `log-min-ms` says, and the administrator reads them as a table, in the shell and in Sunset
  Studio (the tab *Log*): `SELECT id, time, ms, kind, code, sql FROM $log WHERE ms > 500 ORDER BY id DESC LIMIT 20`. The columns are `id` (a
  number that goes up with every request, so a client can ask for `id > 1234` to read only what is new), `time`, `peer`, `session`,
  `method`, `path`, `status`, `ms`, `kind`, `code`, `token`, `context`, `client` and `sql`; what a request did not have is NULL, and
  `DESCRIBE $log` lists them. Unlike the file, the buffer has the statement of every request, **whole** as the client sent it (white
  space and all; at most 4096 bytes, and then `...`), which is why only the administrator (a viewer too) may read it: a token of a
  context gets `forbidden`. It is in the memory of the server, about 330 bytes a request and the text of its statement, with the text
  of all of them at most 32 MB (the oldest requests go first when it is more; `memory-limit` does not count it), and is gone when
  the server restarts: the file, or the journal, is what stays. In the tab *Log* of Sunset Studio a double-click on a row (or Enter on
  it) opens a window with everything the buffer has about the request, and the statement whole in a larger box that can be copied. `$log` is a table of the server and not of a database: it needs no `USE`, and it is read with a plain
  `SELECT` (with `WHERE`, `GROUP BY`, `ORDER BY` and `LIMIT`; not joined, not written). A lock that is held for `lock-warn` seconds (10 by default, 0 for never) is written once as
  `lock held: product(row 3).price held for 12 s by session 7 (client agent)`, and `lock held in a transaction` if the session has a
  transaction: whoever waits for a cell can then be told what holds it, afterwards too. A lock that is renewed is written again
  after another `lock-warn` seconds. **`log-min-ms`** (0 by default, changed while the server runs) keeps the log of a busy server
  small: with 100, say, a request is written only if it took at least 100 ms or was refused or failed (a status of 300 or more),
  so that what is left is what there is a reason to look at. The other lines (a lock that is held, a setting that is changed, a
  backup that is made or fails) are written as before. What went well and quickly leaves no trace then, also a login or a token that was made: a server whose log is
  to show who did what keeps 0.
- **Remote `SHUTDOWN` and `RESTART`** are for the administrator only (not a viewer, not a token of a context), and are refused if the
  server runs with `--no-allow-shutdown` or `allow-shutdown = no`. The default is yes: the administrator's token already allows
  everything in the databases (`DROP DATABASE` too), and a server whose administrator cannot restart it, to read `server.conf` again or
  to run a new program file, has to be reached by hand each time. A server that is open to many administrators, or whose process is
  not looked after by anything that starts it again after a `SHUTDOWN`, can switch it off. `RESTART` is `SHUTDOWN` and then the program again: the server answers, closes every connection and database and
  releases the lock and the port, and then starts `sunset serve` again with **the arguments it was started with** (`-d`, `--listen`, flags),
  reading `server.conf` again, so a setting that needs a restart (`listen`, `tls-cert`, `queue`, ...) takes effect, and so does a new
  program file. On Linux the program takes the place of the process (`execv`: the same process id, so a service manager sees nothing), and
  it starts the file that is at the path of the running program now, which is the new one after an upgrade replaced it. On Windows a new
  `sunset.exe` is started with the same standard output and error, and the old one ends. The statement `RESTART` in `sunset --connect`
  shows `RESTART` and the shell ends, as it does after `SHUTDOWN`: the session is gone with the process, and a new one is made by
  starting the shell again (the server is back in a second or two). A shell on a database with no server refuses it. If the program cannot be started again the server is gone
  (the message is in the log, and the exit code is 1): a service that is set to restart on failure (`Restart=on-failure`) then starts it.
- **What clients control** is checked: a database name is checked as an identifier (no path can be made of it), the SQL text and
  parameters are parsed with limits, the JSON and HTTP readers have size limits, and an answer has limits on rows and bytes.
- **Not covered:** someone who has the administrator token, and denial of service by an authenticated client beyond the limits of
  section 5.4.

## 7. TLS

TLS cannot be written by hand safely, so it uses a library: **Mbed TLS** (small, written in C, Apache-2.0, builds for Linux and for
Windows with MinGW). Release **3.6.7**, of the long-term support branch, is kept as source in `third_party/mbedtls` (`include/` and
`library/` of the release, unchanged, and `LICENSE`), with `sunset_config.h`, a configuration that enables only what is needed: TLS
1.2 and 1.3 as client and as server, ECDHE key exchange only, AES-GCM and ChaCha20-Poly1305 only, SHA-256 and SHA-384, ECDSA (P-256
and P-384) and RSA certificates, and the code to read, check and make certificates. Nothing old is built (no CBC, RC4, 3DES, SHA-1
for signatures, static RSA key exchange or renegotiation), and there are no sessions or tickets, no DTLS, and no networking or file
access inside the library: sunset reads and writes the sockets itself. The library locks what connections share (the random
generator, the key store of PSA) with pthread mutexes, so that threads can run connections (`docs/io-threads.md`, section 6). On
x86-64 AES and the GCM multiplication use the instructions of the processor (section 5.7).

The Makefile builds the library into one static archive for each build mode, always with `-O2` and without the sanitizers (the
big-number code is far too slow without optimisation), and links it into the executable, so `sunset.exe` stays one file with no DLLs.
`USE_SYSTEM_MBEDTLS=1` links a distribution's library instead (`-lmbedtls -lmbedx509 -lmbedcrypto`, version 3.6 or later); that is not
tested. Security fixes of the library are taken by hand: a new release is copied in, `make test` and `make OS=windows test` are run,
and `third_party/mbedtls/VERSION` is changed. `sunset --version` shows the version that is built in.

- **One file uses the library.** `src/tls.c` (interface in `src/tls.h`) wraps it: a context (a server's certificate and key, or a
  client's way of trusting a server) and a connection on a non-blocking socket. Its reads and writes give the same results as
  `plat_sock_read` and `plat_sock_write`, so TLS sits between the socket and the HTTP code and nothing else changes. The handshake is
  done by the first reads and writes; a read can need the socket to be writable (and a write readable), so the server's loop asks the
  connection what to wait for, and also looks at connections that hold bytes already decrypted.
- **Handshakes have a time limit.** A connection that has not finished its handshake within `header-timeout` of being accepted is
  closed, so that slow clients cannot fill the connection table. A connection beyond the connection limits is closed without an answer
  (there is no way to say `429` before a handshake). A client that speaks plain HTTP to a TLS port is closed at once; a TLS client on a
  plain port is refused at once with `400`, "this is a plain HTTP server: it does not use TLS", which the client shows. Failed
  handshakes are logged (`tls_handshake_failed: ...`, never a secret).
- **Certificates.** `sunset cert init` makes a self-signed certificate and a key (ECDSA P-256, valid for ten years from yesterday, so
  that a clock that is a little behind does not matter) in `<datadir>/tls/cert.pem` and `key.pem` (the key readable only by its owner,
  and made so before anything is written to it), for `localhost`, `127.0.0.1`, `::1` and every `--name` (a host name or an IP
  address), and prints the SHA-256 **fingerprint**. It does not replace a certificate without `--force`, since a new certificate has
  another fingerprint and every client that pinned the old one must be told. `sunset cert show` prints the fingerprint, the names and
  the dates. `--tls-cert` and `--tls-key` use a certificate and key from a real certificate authority instead; the certificate file may
  hold the authority's certificates after the server's.
- **The server decides by what it finds.** `sunset serve` uses TLS if `--tls-cert` and `--tls-key` are given, or else if `sunset cert
  init` has made a certificate in the data directory; otherwise it serves plain HTTP. `--insecure-http` means "no encryption", so it is
  refused together with a certificate (also one found in the data directory), so that an old option cannot silently turn encryption off.
  The start-up message says which it is and prints the fingerprint.
- **Clients.** `--connect https://host:port` is encrypted. The server is known in one of two ways, and a client that has neither is
  refused (it never sends a token to a server that it does not know):
  - `--fingerprint sha256:…` (or `$SUNSET_FINGERPRINT`): pinning, as SSH does for a known host. The hash must be that of the server's
    certificate, and nothing else is looked at, not the name and not the dates. A server that shows another certificate is refused with a
    message that has both fingerprints. The fingerprint may be written with or without `sha256:`, in either case, with or without colons
    (as `openssl x509 -fingerprint` writes it).
  - `--cacert FILE` (certificates to trust, PEM; or, when neither option is given, the bundle of the operating system where it is a file:
    `/etc/ssl/certs/ca-certificates.crt`, `/etc/pki/tls/certs/ca-bundle.crt`, `/etc/ssl/cert.pem` or `/etc/ssl/ca-bundle.pem`): the usual
    check. The certificate must lead to one of them, be valid now and be made for the name that the client connects to (a DNS name or an
    IP address). A server that is not trusted is refused with a message that has the fingerprint that it showed, and a hint to pin it if it
    is the right one.
  - A plain `sunset` that finds the server by itself (section 9.2) uses the fingerprint that the server wrote in `server.json`, which is as
    trustworthy as the token that it reads from the same directory.
  - `curl` uses `--cacert cert.pem`, or `--pinnedpubkey` with the hash of the public key.
- **Browsers** show a warning for a self-signed certificate, which the user has to accept or install, and cannot pin a fingerprint. For
  Sunset Studio a certificate from a certificate authority is better. On a trusted network plain HTTP is allowed explicitly with
  `--insecure-http`.
- **Client certificates** (mutual TLS) tie a token to a registered client (`docs/contexts.md`, section 4.5).
- TLS 1.2 or later. The server offers TLS 1.3 first, and has no option for old versions or ciphers. The curves are X25519, P-256 and P-384.
- **Not covered:** a certificate that is renewed has another fingerprint, and the old one is not revoked anywhere (a client that pinned it
  keeps trusting it until it is told); the private key is not encrypted on disk (the file is private to its owner); there is no revocation
  checking for certificates from authorities; and the certificate store of Windows is not used (give `--cacert` or `--fingerprint` there).

## 8. The engine side

The server runs on the engine through a small interface that a test program can also use directly:

- **Several databases open at once.** `sunset_exec_in(s, database, sql, params, nparams, ...)` runs a statement on a named database.
  Databases are opened when first named, and closed at shutdown or when dropped. `USE` and `UNUSE` are refused there: the client keeps
  the database.
- **Sessions and the lock table** (section 4.6), with `WOULD_BLOCK`.
- **Parameters.** `?` is a value bound when the statement runs, also in `LIMIT ?` and `OFFSET ?`.
- **Error codes.** `Err` has a `code` (`ERR_SQL`, `ERR_NO_DATABASE`, `ERR_PARAMS`, `ERR_TOO_MANY_ROWS`, `ERR_STATEMENT_TIMEOUT`,
  `ERR_FORBIDDEN` and the codes of the locks) that the server maps to HTTP status codes.
- **Limits and deadlines.** `sunset_set_limits(s, max_rows, timeout_ms)` and a clock hook for tests. The time is checked in the loops
  that only read (finding rows, sorting, building the answer) and never while writing, so a stopped statement has changed nothing.
- **JSON.** `src/json.c` is a strict JSON reader (a size limit given by the caller, 16 levels, 256 members to an object, valid UTF-8
  and `\u` escapes, no repeated keys, `INT` and `REAL` kept apart), with the writing helpers that `src/format.c` shares;
  `src/resultjson.c` has `result_to_json` and `result_from_json`, the "columns and rows" form of section 5.2, and
  `src/resultbin.c` has `result_to_columns` and `result_from_columns`, the columns format of the same section.
- **Sockets in the platform layer**: `plat_listen`, `plat_accept`, `plat_connect`, `plat_sock_read`, `plat_sock_write`,
  `plat_sock_close` and `plat_poll` (non-blocking; `poll` on Linux and `WSAPoll` on Windows), and `plat_random_bytes`.
- **The server.** `src/http.c` is the strict HTTP/1.1 reader and the writer of answers; `src/api.c` the routes as a function
  (`api_handle`), with the tokens, the lockout, the sessions and the mapping of errors (a request that has to wait is `API_PENDING`);
  `src/server.c` the engine side and `src/netio.c` the I/O side (`docs/io-threads.md`, section 5); `src/serve.c` the commands
  `sunset serve` and `sunset token`.

The storage format is the same as for the local shell. An update writes the whole new version of the row at the end of the file.

## 9. Clients

### 9.1 The terminal client

`sunset --connect [https://]host:port [--token T | --token-file F | $SUNSET_TOKEN] [--fingerprint sha256:… | --cacert FILE]
[--cert FILE --key FILE]` runs the usual shell. The line editor, history, colours, `format`, `set`, help and the banner are local; only
SQL goes to the server, one statement for each request. The answer is read as "columns and rows" and printed by the formats that the
client already has, so `format csv` needs no extra request.

`--token T` or `--token-file F` without `--connect` is the short form for the server of this computer: `sunset temp --token T` logs in to the server that has the data directory (the one that a plain `sunset` connects to, with the token of the data directory) with the token that is given, and starts in the database `temp`; that is how a token of one database and some contexts is used on the computer of the server. It is refused with `--local`, and when no server has the data directory (the shell does not open the data directory with a token). `--fingerprint`, `--cacert`, `--cert` and `--key` stay for `--connect`.

A token on the command line is in the history of the command window (PowerShell keeps it in a file) and in the list of processes, where others on the computer can read it. `--token -` asks for it instead: on a terminal with `Token: ` and no echo, from a pipe as the first line (the statements that follow are read as always). `--token` with no value, last on the line or before another option, does the same (a token never starts with a dash). `--token-file F` and `$SUNSET_TOKEN` keep the token off the command line too; `--token TOKEN` is for scripts and tests, and the help says so.

- `use name` sets the database that the client sends with every request, after it has checked that the database exists. The client
  also handles `UNUSE`, `DROP DATABASE` and `ALTER DATABASE ... RENAME TO` of the selected one (it goes on with the new name), and
  `SHUTDOWN` and `RESTART`, which end the client (the session is gone with the server).
- The client opens a session when it starts and closes it with `quit`. A session that has ended is replaced, and the client says so,
  since the locks are gone; it enters its context again (`docs/contexts.md`, section 10). A connection that the server closed while it
  was quiet is opened again (`src/client.c`).
- While the editor waits for keys it sends a ping every 20 seconds (it looks every 5 seconds).
- `LOCK` and `UNLOCK` are plain SQL, sent like the rest.
- Ctrl-C while a request waits for a lock cancels the wait: the connection is closed, and the server forgets the request.
- `-c`, `-f` and pipes work the same way. The banner and `version` show the platform of the shell and the name and platform of the computer of the server; `SHOW INFO` asks where the shell is (the computer, the program, when the server started (`live since`, in UTC; the banner says it in the time of the shell), the context and the session, and under a line the database that is selected: when it was made, by whom and from what).

### 9.2 Finding the server

When `sunset serve` starts, it writes `<datadir>/server.json` (`scheme`, `host`, `port` and, with TLS, the fingerprint of its
certificate; never the token, and no process id, since the lock of the data directory says whether a process has it) and removes it
when it stops. A plain `sunset` (and `-c`, `-f` and pipes) on the same computer and data directory then **connects to the server by
itself**, using `<datadir>/token`, and says so on one line. It reads the file only when the data directory is locked by another
process, and the server must answer `GET /v1/health`. It connects only to a loopback address (a server that listens on `0.0.0.0` is
reached on `127.0.0.1`); for a server on another address it says to use `--connect`. `--local` refuses to connect and gives the
"already in use" error instead.

**A Windows shell and a database in WSL.** Windows and WSL have separate data directories (`%USERPROFILE%\.sunset` and `~/.sunset`), so a
plain `sunset.exe` does not see a database that was made in WSL. A server in WSL serves it, and Windows connects with
`sunset --connect 127.0.0.1:8080 shop` and the token of WSL (`sunset token` there) in `$env:SUNSET_TOKEN` or `--token-file`. Windows
reaches `127.0.0.1` in WSL2 through the localhost forwarding of WSL; without it the server has to listen beyond the computer, which needs
a certificate (section 7). `-d` is not pointed at `\\wsl$\...`: the lock of the data directory is not reliable between Windows and Linux,
and two processes could open the same database.

### 9.3 Sunset Studio

A single page built into the program (`web/console.html`, embedded by `tools/embed.sh`), served at `/`. It uses only the API above. It
logs in when the token is entered, pings while the page is open, and its session ends by itself some time after the tab is closed. All
its requests go one after the other, since a session may have one request in flight.

- **The layout.** Before the login only the login box is shown. Once logged in, the **SQL • DDL • DML • MONITORING** frame fills the
  width that is left, with **Help** and the **Shell** (the command line of sunset in the page) as palettes on the right, open when the window is at least
  1 100 px wide; **Trace** (the statements that the page sends) takes the place of the Shell when it is opened. The header shows the
  context and the computer of the server with its platform (`malta · Linux`; the name of the page address alone can be a tunnel).
- **Inside the frame** come the database, the transactions and the context, then eight tabs: **Statement**, **Job queue**, **Locks**, **Sessions**, **Backups**, **Log**, **Database info** and **Server settings**. The chooser of the database has the names only (the level of the transactions of a database is under **Database info**).
  An error from the row above them goes to the Statement tab, where it is shown.
- **The Statement tab** has the groups **Tables**, **Lists** and **Views**, each with its chips and its `+ New table`,
  `+ New list` or `+ New view`, and the boxes **Join on click** and **Read**. A group shows its chips on three rows; when there are more, the third row
  ends with a chip `…` that shows them all (the chip then says `less`), on ten rows at most with a scrollbar for the rest. A click on a chip chooses it and writes a `SELECT` of it in the SQL editor;
  with **Join on click** ticked it joins it to the `SELECT` that is there (`docs/joins.md`, section 6). **Read** says which rows of a table that `SELECT`
  reads: the live rows (to start with, and as a `SELECT` always reads), the live and the archived rows (`INCLUDING ARCHIVE`) or the archived rows only
  (`ONLY ARCHIVE`, `docs/archiving.md`, section 4.1); the words go after the name of the table, in a join after the name of the joined table too, and in
  the template **select**, and not for a list or a view. A table that has rows in an archive has a dashed chip, whose tip says how many rows and segments. In the answer of a `SELECT` of rows that reads the archive, the rows that are in it have a dashed line and are greyed, the message says how many of them there are, and they cannot be locked or changed (the page asks for `ROW_ARCHIVED` for it, `docs/archiving.md`, section 4.1, and does not draw the column). Where the rows of a table can be addressed by their key, each row of the archive has a button **Unarchive** that brings it back (`UNARCHIVE`). The chip **Hide** beside the title of the frame hides the tabs (**Statement**, **Job queue** and the rest) and these groups, so that the tabs
  of the SQL editor take their place and there is more room for it; it then says **Show**, which brings them back. It is for the **Statement** tab: on another tab it is dimmed and nothing is hidden, and
  the choice is there again when you come back. It stays so while the page is open, and a new page starts with everything shown. Below are the tabs:
  - **SQL editor** has templates for the chosen table, the statement box (its grey example, a `SELECT` of the first table, is written in
    by Tab in the empty box), **Run**, **Clear**, the output format, the edit mode, and the answer, 15 rows to a page with First,
    Previous, Next and Last. **Tab completes** the word before the caret as in the shell (`POST /v1/prompt/complete`, with the lines
    above the caret as the lines that the shell has collected): a name, a keyword or a column, as far as all the candidates agree.
    Where there is nothing to complete Tab does nothing, and the focus stays in the box; Shift+Tab goes on. The box of **+ New job**
    on the Job queue tab completes the same way.
  - **Explain** shows the plan that `EXPLAIN` gives for the statement that was run last (before one is run, the one in the SQL editor),
    under the statement itself. It is asked when the tab is chosen. A statement that is not a `SELECT` (or `WITH`) is said not to
    have a plan.
  - **Definition** is the structure of a table (with a line on what it has in an archive, when it has rows there or a rule: how many rows in how many
    segments, what they take on disk, the live rows and the rule) with its forms, the values and settings of a list, or the `SELECT` of a view to change
    (`ALTER VIEW ... AS`), a new name and *Drop*. Under the line of the archive is a box **Rows of the archive: WHERE** (empty: every
    row) with **Archive rows**, **Bring back** and **Purge**, which run `ARCHIVE`, `UNARCHIVE` and `PURGE ARCHIVE`
    (`docs/archiving.md`, section 5): the first click counts the rows that the condition picks and asks with that number, the second
    runs the statement, and a condition that picks nothing says so. Below it is the rule of the archive: a box for the condition and one for the
    schedule (empty: `DAILY AT 03:00`), **Set the rule** and **Remove the rule** (`ALTER TABLE ... SET ARCHIVE WHERE ... [schedule]` and
    `SET ARCHIVE OFF`, `docs/archiving.md`, section 7.2). The boxes hold the rule that the table has, to change it; **Set the rule** counts
    the rows that the condition picks now (they move at the next run) and asks with that number, and a database that has no queue says so
    (`INIT QUEUE` makes it, on the page of **Job queue**). It is not there for a viewer or in a context that is read only.
    It is for the administrator, and for a list also for a client that may write it. The
    forms of `+ New table`, `+ New list` and `+ New view` are shown here too.
  - **DDL info** shows how the chosen object is declared, as statements and nothing else, with an empty line between them. For a table:
    the `CREATE LIST` of the lists that its columns use, `CREATE [SHARED] TABLE` with the columns, `ALTER TABLE ... ADD PRIMARY KEY`, a
    `CREATE [UNIQUE] INDEX` for each index made by hand, and `ALTER TABLE ... ADD FOREIGN KEY` for each foreign key (read with
    `DESCRIBE`, `SHOW INDEXES`, `SHOW FOREIGN KEYS`, `SHOW TABLES`, `SHOW LISTS` and `SELECT` from a list); for a list its `CREATE LIST`;
    for a view its `CREATE VIEW`. The index that the server makes with a key is not a statement of its own. A foreign key that has an
    index of its own (`fk_table_columns`) comes before the indexes; one that was made after an index that covers its columns, and uses
    it, comes after them, so that the text makes the same indexes. It runs as it is in an empty database and makes the same object.

  Choosing another object when Definition or DDL info is shown keeps that tab, now for the new one. **Choosing another database** empties
  the answer and the statement box, and the session goes back to where it begins (all contexts for the administrator, the start context
  of a token for any other).
- **Cells, not rows.** In a `SELECT` of one table whose primary key is among the columns (or of a view that can be written and shows the
  key: `docs/writable-views.md`, section 7), a click on a cell sends `LOCK table (column) WHERE key = ?` (or `UNLOCK` for a cell of its
  own), with `lock_timeout_ms` 0, so that a cell held by someone else is answered at once with who holds it. After the table is drawn,
  `SHOW LOCKS table` tells which cells are locked, and by whom (`key` and `mine`).
- **Edit mode** is possible in the table format. A click on a cell locks it, reads the value that the server returns from `LOCK` (not the
  one that was drawn), and opens an input; saving is `UPDATE table SET column = ? WHERE key = ?`, which lets go of the cell; cancelling is
  `UNLOCK`. A new row is an `INSERT` of the fields that were filled in (an empty field is NULL), and a delete is
  `DELETE ... WHERE key = ?`. Values are sent as parameters, never put into the statement, and are checked against the column's type
  first. A key of several columns names a row as `a = ? AND b = ?` everywhere; the order of its columns is read from the index
  `pk_<table>` in `SHOW INDEXES`, since `DESCRIBE` lists the columns in the order of the table. A lock is matched to a cell by the `key` of
  `SHOW LOCKS`, which for several columns is the text of the values (a `REAL` is written as the server writes it, `%.15g` with `.0` added
  to a whole number, so that the two agree). A date that is a key is compared with `CAST(? AS DATE)` (`docs/functions.md`, section 4).
- **Designing tables.** `+ New table` opens a form: a name, and for each column a name, a type (`INT`, `REAL`, `TEXT`, `DATE`, or `CHAR`
  with a length of 1 to 255), a primary key choice, not null, and an index choice. The statements that it will run are shown while it is
  filled in, and are run in order (`CREATE TABLE`, then a `CREATE [UNIQUE] INDEX ix_<table>_<column>` for each indexed column). The
  columns marked as primary key make one key in the order of the rows (a row is moved by dragging its grip, or with the arrows, which also
  work without a mouse); the columns of an index are chosen by clicking buttons that number themselves in the order of the clicks, and the
  choice follows the row, not the name, so a column renamed while the form is filled in stays in the index. A column that a unique index
  uses is shown as not null (the server makes it so). The structure of a table has forms for `ALTER TABLE ... RENAME TO`,
  `RENAME COLUMN`, `ADD COLUMN`, `DROP COLUMN`, `MOVE COLUMN`, `ADD PRIMARY KEY` (columns clicked in order) and `DROP PRIMARY KEY` (after
  a second click), a button for `SET NOT NULL` and `DROP NOT NULL` on each column, `CREATE INDEX`, `DROP INDEX` and `DROP TABLE`. Names are
  checked in the page (`a-z`, `0-9` and `_`, at most 64) and again by the server; the page shows what the server refuses as it is.
- **The Locks tab** has the answer of `SHOW LOCKS` (table, key, column, client, seconds, and whether the lock
  is the session's own). It is asked again after every `LOCK`, `UNLOCK`, `UPDATE`, `DELETE` and `DROP` of the page and every five seconds,
  as a background request that does not stop the page from being used. Both happen only while the tab is shown.
- **The Sessions tab** has the answer of `SHOW SESSIONS` (section 3): id, client, token, address, context, mode, state, who it waits
  for, how long it has been open and quiet, its locks, whether it has a transaction, and whether it is the session of the page. A
  session that waits for a lock is marked, and the message says how many wait. It does not depend on the database that is chosen.
  The administrator sees every session, any other token those of its own token. It is read every five seconds while the tab is shown
  (not in the Trace); **Refresh** reads it at once, puts the statement in the Trace and says when it was read.
- **The Job queue tab** has the jobs of the database, with the seconds that the last run took, Run, Pause or Resume and Cancel,
  their statements and latest runs, and **Create the queue** and **+ New job** (`docs/queue.md`, section 7).
- **The Database info tab** is what the server knows of the chosen database, in groups, read again every 30 seconds while it is shown (those reads are not in the Trace). The button **Refresh** reads it at once, puts the statements in the Trace (with *Show reads*), and says under the title when it was read (`Read 10:54:22.`, UTC), also when nothing has changed:
  **Database** (name, path, the server, when it started (`live since`), version, computer, level of transactions, context, when it was made, by whom and from what: `not known` for a database from before the catalog said it; these come with `SHOW INFO`, which a token session may ask, and not from `SHOW DATABASES`, which is for the administrator),
  **Size** (on disk with the blocks and the block size, for tables, indexes and archive; live, which is what rows and indexes take in
  memory, and with how many rows; the rows that are kept on disk; archived rows, segments and bytes, also before compressing),
  **Archive** (the rule of the database, the rule of each table that has one, and the minimum size), **Contents** (tables, indexes,
  foreign keys, lists, views and contexts: not the tables of the system), **Backups** (the last one of the database, its time, how long
  it took and its size), **Queue** (jobs, next and last run with its seconds) and the **tokens that reach the database**: their
  number, name, kind, database, contexts, expiry and whether they are valid (`GET /v1/tokens`, the administrator and the issuers). It is made of
  the statements `SHOW INFO`, `SHOW STORAGE`, `SHOW MEMORY`, `SHOW ARCHIVE`, `SHOW BACKUPS`, `SHOW QUEUE` and the SHOW of the objects. What
  the server refuses is not left out silently: a database without a queue says so under **Queue**, and a group that could not be read
  is named under **Could not be read** with the reason (a token for another database, a database that does not fit in memory). The administrator also has **Copy the database** under it: a name for
  the copy (empty: the name that `COPY DATABASE` makes up) and a button (`docs/copy.md`, section 7); the structure of a table has the
  same for a table, **Copy table**, with **Without data**.
- **The Backups tab** has the backups that the server has in its `backup-dir` (`SHOW BACKUPS`, read again every ten seconds): those
  that hold the database that is chosen (the message says how many there are in all), or, with **All databases**, every one. The
  form of Restore offers the chosen database first. The administrator has **+ Back up** (a database or all of them, a name or one made from the
  time, and Keep: `BACKUP`), **Restore…** on each backup (a database of it, or all, under its own name or another: `RESTORE`; a database
  that is there is never written over) and **Remove**, which asks twice (`DROP BACKUP`). A read-only token sees the list and has no
  buttons; a client of a context is told that backups are the administrator's, and a server without `backup-dir` says so
  (`docs/backup.md`, section 5.2).
- **The Server settings tab** is `SHOW SERVER SETTINGS` as a table, with when the server started and how long it has run (`started` and
  `uptime_seconds` of `GET /v1/health`, so they are the server's own clock). The rows are in the order of the names. A setting has a box
  and a **Set** button: `SET SERVER`, which checks the value (what it refuses is said above the table). An `online` setting takes effect
  at once and is saved in `server.conf`. A `restart` setting is saved only, and its row is marked **pending**, with the value that
  waits and the one in force, and the **Restart server** button is coloured, until the server has started again (section 5.5). **Restart server** asks once and then sends `RESTART`; the
  page waits until the server has started again, opens a new session and reads the settings again. The button is off if the server
  runs with `allow-shutdown = no`, and says so. Only the administrator has the tab; anyone else is told that it is the
  administrator's.
- **Formats.** The page asks for `format` `csv`, `json`, `jsonl`, `yaml` or `xml` and shows the text as it is. In the `table` format it
  asks for rows and draws its own table.
- **Contexts and transactions** have their own parts: the breadcrumb and the Context dropdown (`docs/contexts.md`, section 10), and the
  bar of an open transaction (`docs/transactions.md`, section 6).

### 9.4 Other clients

- `curl` is the first tool for trying every request.
- A driver for a language is a few dozen lines: log in, ping, post statements, read JSON.

### 9.5 Servers with names

A person who reaches several servers (a local one, a test server, one through an SSH tunnel) should not have to write the address, the
token file and the fingerprint each time. The file `servers` (`~/.config/sunset/servers`, or `$SUNSET_SERVERS`) gives each of them a
name, with a section for each:

```
# a comment
[paper]
connect    = 127.0.0.1:48081                 # as --connect: HOST:PORT, or https://HOST:PORT
token-file = ~/.config/sunset/paper.token
database   = bitvavo_paper_malta             # the shell starts with USE of this one

[secure]
connect     = https://db.example.org:8443
fingerprint = sha256:...                     # or cacert = FILE; with cert = FILE and key = FILE for a registered client
token-file  = ~/.config/sunset/secure.token

[prod]
data = /srv/sunset/data                      # a server on this computer, found by its data directory (section 9.2)
```

- `sunset --server paper` (or `-s paper`) opens the shell on that server, and `sunset -s paper -c "..."` and a database after the name work
  as with `--connect`. What the file says is used unless the command line gives it: `--token`, `--token-file`, `--fingerprint`,
  `--cacert`, `--cert`, `--key`, `--context` and a database come before the file. `--server` cannot be combined with `--connect`, `--local`
  or `-d`.
- A server with `data` has no address, token or fingerprint in the file: they are found in the data directory, as a plain `sunset` finds
  them. The shell never starts an engine of its own on such a directory: when no server answers it says so.
- `sunset databases [NAME...]` (`sunset servers` is the older name and works too) asks each server (all, or those named) which build it has, on which computer, and what databases: one row
  for each database, with the columns `computer` (the physical machine, as the server says it in `SHOW INFO`; empty for a server that
  did not answer), `name` (the name in the file, which is what `--server` takes: a computer can have several Sunset servers, one server is reached
  from several computers, and one server can have several names, for instance one for each token), `where`, `state`, `database` and `transactions`. A server that cannot be reached gets one row, with the reason in a few words in `state` (`not reached`, `refused`, `not trusted`, `file not found`, `no directory`), short enough for a console line; `sunset --server NAME` says the whole reason.
  In a table `where` is made to fit the terminal: the home directory is written `~` and a long directory loses its middle
  (`data ~/.../data/sunset`); `-F json` and the other formats keep the whole path.
  A `data` directory that no server has is not an error: its databases are read from the directory, as `SHOW DATABASES` does for
  databases that are not open, and `state` says `no server running`. Nothing is started, locked or changed, and `--server` still
  refuses to open such a directory. `-F` chooses the format as for the shell; `--path` shows where the file is.
- **The file never holds a token**, only where it is, so it can be copied and kept in a repository. It is read strictly, like
  `server.conf`: an unknown setting, a name that is given twice or a section without `connect` or `data` is refused with its line.
  Starting a server from the file, or opening an SSH tunnel for it, is not done: a tunnel is the job of `ssh`.

## 10. Decisions

| Question | Decision | Why |
|---|---|---|
| Clients | a terminal, programs, and Sunset Studio in a browser | the ways a database is used |
| One program or several | one: `sunset serve`, `sunset --connect`, and the local `sunset` | nothing to install but one file |
| Protocol | HTTP/1.1 with JSON, implemented in sunset | no web server, and every language can speak it |
| Locks | explicit locks on cells, owned by sessions; reads never wait | two users can change different columns of one row at the same time |
| Waiting | a statement waits, with a timeout of 10 s; deadlocks are found and fail at once | a short wait is what a user expects; a deadlock would only wait for its timeout |
| Deleting a row, dropping a table | waits while another session holds a lock on a cell of the row (in the table) | a locked edit is never lost under the user |
| `UPDATE` without `LOCK` | allowed; waits only if someone else holds a lock on the cell | simple statements stay simple; the lost update is documented |
| Sessions | end after 60 s without a request, and all their locks are released | a client that disappears does not hold cells |
| Hold limit | 5 minutes from the last `LOCK` of a cell; taken back only when another request waits for it; the old owner's `UPDATE` then fails with `lock_lost` | a forgotten tab cannot block a cell for ever, and a slow editor is not disturbed when nobody else waits |
| TLS | included, with Mbed TLS 3.6.7 (LTS) as source in `third_party/mbedtls`, linked into the executable | it cannot be written safely by hand, and one file with no DLLs is kept |
| Listening on the network | needs TLS; without it the server refuses to start unless `--insecure-http` is given, which cannot be combined with a certificate | the token is never sent unencrypted by accident |
| Limits | 100 000 rows in an answer, 30 s for a statement, and the others of section 5.4; changed by flags and `server.conf` | one client cannot hold the server or fill its memory |
| Settings | a file `server.conf` in the data directory, strictly read; flag before file before default; limits changed online with `SET SERVER`, settings that open the server refused online | a server belongs to its data directory, and a prompt reachable over a network must not open the server |
| Group commit | off by default; `group-commit-ms` holds the answers of writes and syncs once | it helps many writers and hurts one |
| Running the server | in a console (`sunset serve`), with an example systemd unit; on Windows by the Task Scheduler or NSSM | a service wrapper is the operating system's job |
| Finding the server | a local `sunset` connects by itself to a server on the same data directory; a remote one needs `--connect` | the local shell keeps working while a server runs, and nothing connects to another computer unasked |
| Servers with names | a file `servers` of sections (`connect` or `data`, token file, fingerprint, database), `--server NAME` and `sunset databases`; never a token in the file, never an engine started on a `data` directory; the overview names the computer and the server in separate columns, and lists the databases of a directory that has no server by reading it | one word instead of five options, and the file can be shared and kept in a repository; a server is not a computer; a stopped server's databases are still there to see |

## 11. Not included

- Reaching the server over the internet, and replication.
- Records that patch a cell (an update writes the whole row).
- A Windows service of its own (the server is a console program).
- gRPC, which would need Protobuf first.
- Chunked request bodies.
- An arena for the allocations of a statement (section 5.7).

## 12. Tests

- **Locks without a network.** `tests/test_locks.c` tests the lock table with a fake clock: acquire, release, all or nothing, the order
  of waiting, overlap, timeout, deadlock detection, ending a session. `tests/test_engine.c` runs several sessions in one program with
  scripted interleavings ("A locks `price`, B updates `name` (goes through), B updates `price` (waits), A updates `price` (B goes
  through)", `DELETE` and `DROP TABLE` waiting, expiry), and a randomised simulation: ten sessions that lock two rows in random order, so
  that deadlocks happen, and that give up, crash and write without locks; after every run each cell has exactly the value that the
  successful writes give, every session gets through, and no lock is left.
- **The server.** `tests/test_net.c`, `test_http.c`, `test_api.c` (with fake clocks) and `test_server.c` (real connections to a server in
  the test process: conversation, pipelining of 1 000 requests, bad and damaged requests, the timeouts and limits, waiting and abandoned
  requests, stopping, and ten clients on ten connections that lock two rows in random order, so that deadlocks and lock timeouts happen,
  and whose answers add up exactly to the final values); `test_serve.c` (the options, `server.json`, `--connect` targets, `server.conf`);
  `test_settings.c`; `test_servers.c` (the file of servers: every setting, `~`, what is refused and on which line, the overview of
  servers that do not answer, and of a data directory without a server). `make servers-test` runs `sunset databases` and `sunset --server` against two real servers.
- **The clients.** `tests/test_client.c` (login errors, statements and types, reconnecting after the server closed the connection,
  session expiry, waiting, lock timeout, cancel, closing releases locks, TLS), `test_backend.c`, `test_console.c` (the policy matches the
  page, and rules such as no `innerHTML` and no storage), `test_sha256.c`, and `make browser-test`, which drives the real page in headless
  Firefox through WebDriver (login, tables, `NULL` and values that look like HTML, locking cells against a second session, the edit mode,
  the formats, errors, a wait and its cancel, a disconnect, and the page over HTTPS after the certificate is accepted).
- **TLS.** `tests/test_tls.c`: fingerprints in all their spellings, certificates and their names, handshakes in TLS 1.2 and 1.3 over real
  sockets with 3 MiB each way, a wrong fingerprint, trust by certificate with a good name, a bad name, another certificate and an expired
  one, 80 connections at once (a guard for the dynamic key store that TLS 1.3 needs), plain HTTP against TLS and TLS against plain,
  garbage, and 200 damaged copies of a real ClientHello, also under valgrind. By hand: `openssl s_client` (TLS 1.3 and 1.2, name and IP
  checks), `curl` (`--cacert`, `--pinnedpubkey`, a wrong name, no trust), Firefox, and on Windows `sunset.exe` serving and connecting and
  `curl.exe`, which uses the operating system's own TLS (schannel).
- **The fuzz test** (`tests/test_fuzz.c`, part of `make test`; `make fuzz` runs it longer with several seeds) sends damaged copies of good
  input to the HTTP reader (also checking that a request that is complete or refused after k bytes is the same when more has arrived), the
  JSON and result readers, the API (with a real session, so that statements run, wait and time out; every answer must be well formed), the
  SQL parser and engine (the files must still load after a run), and a running server over real connections (small pieces, stopped requests,
  closed connections, timeouts; afterwards a good client must still be served), under AddressSanitizer and UBSan. It found three problems,
  all fixed: a long chain of operators overflowed the stack in the evaluator (expressions are now limited to 500 levels,
  `EXPR_MAX_DEPTH`); an error message that repeated a byte that was not valid UTF-8 made the answer invalid JSON (`json_write_string` writes
  such a byte as U+FFFD); and with no free file descriptors the listening socket stayed readable and the loop spun at full speed (accepting
  pauses for 100 ms after a failure, tested with `setrlimit`).
- **The crash test** (`make crash-test`, `tests/crash/crash_test.py`, Linux): six clients insert rows, add to counters, and make, fill and
  drop tables while the server is killed with SIGKILL at a random moment, twelve times; after each restart every answered row must be
  there, no row that was not sent, every counter between what was answered and that plus the one request each client had on its way, every
  table readable, and no locks left. It also runs with two I/O threads, with group commit and with read threads, and has the parts of
  contexts and transactions (`docs/contexts.md`, `docs/transactions.md`).
- **Packaging.** `packaging/systemd/sunset.service` was tried under its sandbox settings with the real program (writes, indexes and a clean
  stop with SIGTERM). On Windows the README says how to start the server with the Task Scheduler or NSSM, and that ending it hard is safe.
- **Speed.** `make bench` (`bench/bench_server.c`): clients on real connections, with options for TLS, I/O threads, read threads, group
  commit and slow scanners.
