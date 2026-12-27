# Contexts: keeping the data of different parties apart in one database

This document describes how Sunset keeps the data of several parties apart in one database: the contexts and their
hierarchy, the hidden stamp of every row, what a session sees, the catalog of contexts, the tokens and grants that give
access to contexts, issuer tokens for a front system, registered clients with certificates, sessions and their current
context, what each statement does in a context, keys and indexes, shared tables, lookup lists and foreign keys in
contexts, storage, Sunset Studio and the terminal client, and security. It ends with the decisions, what was left out
and how it is tested. Sessions, the administrator token, cell locks and the server are described in `docs/remote.md`.

## 1. Purpose and scope

- Several parties (companies, associations, departments, projects) use **one database** and **cannot see or change
  each other's data**. This is a property of the engine, not of the statements: a statement that forgets a
  `WHERE company = ?` cannot leak anything.
- A **context** has three levels: **system** (an application, an organisation, a whole installation), **domain** (a
  company, an association, a country) and **namespace** (a department, a machine, a group, a project). The three levels
  are a hierarchy: a namespace belongs to one domain, and a domain to one system. There can be many systems.
- The context is part of every row, at the same level as the `rowid`, and it is **hidden**: it is not a column, and
  nothing in an answer or an error message to a client tells which context a row is in.
- The context is set **when a client logs in** (by its token), and the client can **change to another context that it
  has access to**. The context of the session works as an invisible `WHERE` on every statement.
- A client with access at a higher level sees the levels below it in the same branch, and never the parallel branches
  or the levels above.
- Access is **read** or **write**, for each context.
- **Shared tables** hold common base data that everyone below a level can read.

Sunset has no users, roles or passwords: it knows contexts and tokens, not people. Who a client is, and which token it
may have, is decided by the application that sits in front (section 4). Security in the sense of users is left to that
application layer; contexts add the separation of data that the application cannot do safely by itself.

## 2. Concepts

### 2.1 Context paths

A context is a path of one to three names, written `acme`, `acme/sales` or `acme/sales/web`:

| Level | Name in SQL | Examples |
|---|---|---|
| 1 | `SYSTEM` | an application, an organisation, a whole installation |
| 2 | `DOMAIN` | a company, an association, a country |
| 3 | `NAMESPACE` | a department, a machine, a group, a project |

Names are made of letters, digits, `_` and `-`, at most 64 bytes, and are compared without regard to case: they are kept
in lowercase. In SQL a path is written as names with `/` between them (`acme/sales`), or as a string
(`'acme/2024-q1'`), which is needed for a name that starts with a digit or has a `-` that would read as a minus. `all` is
not a name, because `SET CONTEXT ALL` means every context. There is no single root: every system is a top level of its
own. The **global level** (the empty path, above everything) holds the rows that were written without a context: rows
from before the database had contexts, and rows that the administrator writes in `ALL` (section 2.4).

### 2.2 The stamp of a row

Every row has a **stamp**: three small numbers `(system, domain, namespace)`, where `0` means "no name at this level".
They are ids from the catalog of contexts (section 3), not names, so a rename changes one entry. A row stamped
`(7, 0, 0)` is at the system level, and a row stamped `(7, 3, 12)` at the namespace level. The stamp is set when the row
is inserted, from the context of the session, and **never changes through SQL** except by `MOVE` (section 6.7).

### 2.3 What a session sees

The context of a session is a path. For an ordinary table:

> a session in context **S** sees the rows whose stamp is **S or below S**.

A row at `acme` is therefore *not* visible to a session in `acme/sales` (nothing is visible upwards), and a row at
`acme/sales/web` is visible to `acme/sales` and to `acme`, but not to `acme/sales/ops` or to `acme/hr`. For a shared table
the rule is reversed: rows are visible downwards from where they are stamped (section 8).

### 2.4 The administrator

The **administrator** is the holder of the administrator token (`<datadir>/token`, `docs/remote.md`). Only the
administrator can create, change and drop tables and indexes, create and drop contexts and databases, issue and revoke
tokens (with the issuers of section 4.4), and move rows out of the global level.

The administrator's context is `ALL` at the start: all rows of all contexts, and the global rows, are visible. An
`INSERT` in that state makes a global row, which is right **in a shared table**. The rows of an ordinary table are seen
from their own context and below, and `ALL` is above them all, so a row written there would be seen from `ALL` only. In a
database with contexts that is nearly always a forgotten `SET CONTEXT`, so `INSERT` in `ALL` into an ordinary table is
refused (the error says what to do), and so is a value of an ordinary list written in `ALL` (`CREATE LIST ... VALUES`,
`ALTER LIST ... ADD`). A database without contexts has only `ALL`, and there everything can be written. Rows and values
that are there already stay, and can be read, moved and deleted. The administrator can also work *as a context* with
`SET CONTEXT acme/sales` (and back with `SET CONTEXT ALL`), which is how data is put into a context and how an
administrator checks what a client sees.

### 2.5 Modes

Every access is **read** or **write**; write includes read. Read refuses `INSERT`, `UPDATE`, `DELETE`, `MOVE`, `LOCK` and
everything that changes the schema. The mode that counts is the one of the context that the session is in, not that of
each row (section 4.2).

## 3. The context catalog

The hierarchy lives in **one catalog of contexts in each database**, the file `contexts` in the database directory,
written like `catalog` (to a temporary file, `fsync`, `rename`) after every change.

```
sunset-contexts 1
next 14
context 1 0 acme
context 2 1 sales
context 3 2 web
context 7 0 globex
```

- Each line is `context ID PARENT NAME`. The id is a number that is never used again; the parent is `0` for a system. The
  level is the depth in the tree.
- The catalog is read into memory when the database is opened (`src/context.c`). A database with no `contexts` file has
  no contexts.

**SQL (the administrator only):**

```sql
CREATE CONTEXT acme;                -- a system
CREATE CONTEXT acme/sales;          -- a domain (its system must exist)
CREATE CONTEXT acme/sales/web;      -- a namespace
RENAME CONTEXT acme/sales TO trade; -- renames the last name only; rows keep their id
DROP CONTEXT acme/sales/web;        -- refused if it has rows, values of lists or children
SHOW CONTEXTS;                      -- path, level, number of rows (all tables), children
```

`DROP CONTEXT` never deletes data: it fails with the number of rows in the way, and the administrator deletes or moves
them first. Contexts are not created by accident: a token can only be issued for a context that exists, so a misspelt
name is an error and not a new empty context.

## 4. Tokens and grants

### 4.1 The model

A **context token** is a bearer token like the administrator token, but it carries a list of **grants**, and it is not an
administrator.

```
grant:  a context path and a mode          acme/sales:write    acme/hr:read    globex:read
token:  an id, a label, a list of grants, a start context, an optional expiry, an optional database,
        an optional registered client
```

- A grant at a context covers that context and everything below it.
- The **start context** is where a session begins (by default the context of the first grant).
- A token can be tied to one database (`--database`); the sessions of such a token use that database and no other (a
  request that names another one is `403 forbidden`). Otherwise it works in every database where its paths exist. When
  the administrator renames a database (`ALTER DATABASE old RENAME TO new`), the tokens that are tied to it, and the
  sessions that they have open, follow the new name.
- A token can be tied to a registered client (section 4.5), and then works only on that client's connection.

**Who issues tokens.** The administrator, and the **issuer tokens** that the administrator makes (section 4.4). The
application in front of sunset (a "front system") decides who a client is and hands the right token to that client; it
holds an issuer token, not the administrator token, and an issuer can only give what its own grants allow. The id of a
client never reaches sunset: if sunset gave a token to anyone who knew an id, the id would be a password, and ids are easy
to guess.

**Storage.** Tokens are kept in `<datadir>/tokens`, readable only by the owner, one line for each token: the id, the
SHA-256 of the token, the label, the grants, the start context, the time it was made, the expiry, the database, the role
(client or issuer), the issuer that made it, the registered client it is tied to, and for an issuer the longest life of
what it makes (`src/tokens.c`; the format is in the README). The file is version 3; versions 1 and 2, from before issuers
and registered clients, are still read and are written as version 3 the next time the file changes. The token itself is
shown **once**, when it is made, and is never written. A presented token is hashed, and the hash is compared with every
token in the file, whatever the answer, so that the time does not tell how much of a guess was right. The lockout of an
address after five wrong tokens applies to every kind of token.

**Two writers, one file.** `sunset token create` and `revoke` work on the file directly, also while a server runs, and the
file is replaced atomically. The server reads it again once a second (at its tick), and at once when it is shown a token
that it does not know, so a token that was made a moment ago works. A token that is revoked from the command line
therefore stops working, and its sessions end, within a second; one that is revoked through the API, at once. A damaged
file is an error for the commands (they do not write on top of it), and the server keeps the tokens that it had. A token
is known only by its id and its hash: the id is not a secret and is not accepted as a token.

### 4.2 Which grant counts

When a session is in context **S**, the grant that decides the mode is the **most specific** grant that covers S (the one
with the longest path). S must be covered by some grant, or the session cannot be there.

| Grants | In `acme` | In `acme/sales` | In `acme/hr` |
|---|---|---|---|
| `acme:read`, `acme/sales:write` | read | write | read |
| `acme:write`, `acme/hr:read` | write | write | read |
| `acme/sales:write`, `acme/hr:read` | not allowed | write | read |

So a client can write in one domain and only read in another with one token, and a more specific grant can both widen
and narrow what the broader one gives.

### 4.3 Commands and API

```
sunset token create --label "alice" --grant acme/sales:write --grant acme/hr:read \
                    [--start acme/sales] [--expires 30d] [--database shop] [--client NAME]
sunset token create --issuer --label "front" --grant acme:write \
                    [--max-expires 90d] [--expires 365d] [--database shop]
sunset token list                  # id, label, role, grants, expiry, client (never the token)
sunset token revoke ID
sunset token                       # the administrator token
sunset token --new                 # a new administrator token
```

Over HTTP (the administrator token, or for these an issuer token, is needed):

| Request | Meaning |
|---|---|
| `POST /v1/tokens` | `{"label":"alice","grants":[{"context":"acme/sales","mode":"write"}],"start":"acme/sales","expires_in":2592000}` → `{"id":"…","token":"…"}`; the administrator may add `"role":"issuer"` and `"max_expires_in"`; `"client":"NAME"` ties the token to a registered client |
| `GET /v1/tokens` | the list, without the tokens (an issuer sees the ones it made) |
| `DELETE /v1/tokens/{id}` | revoke; the sessions of the token end at once and their locks are released (an issuer: only its own) |
| `POST /v1/contexts` | `{"context":"acme/newcustomer","database":"shop"}` makes a context (section 4.4) |

`GET /v1/tokens` gives, for each token, `id`, `role` (`client` or `issuer`), `label`, `grants` (`context` and `mode`),
`start`, `created`, `expires` (seconds since 1970, or `null`), `database` (or `null`), `client` (or `null`), `issued_by`
(the id of the issuer that made it, or `null`), for an issuer `max_expires_in`, and `valid` (false after the expiry).
`POST /v1/tokens` takes `label`, `grants` (at least one), `start`, `expires_in` (seconds, at most ten years), `database`,
`client`, and for the administrator `role` and `max_expires_in`; a bad body is `400 bad_request` with the reason. A client
token gets `403 forbidden` on these paths, and a server without a token store has none of them (`404`).

A revoked or expired token is `401 unauthorized`. A token that is revoked or expires does not leave a session behind that
keeps working: its sessions end at the next tick (at once for `DELETE`), which releases their locks, and a request that
waits for such a lock goes on. A session belongs to the token that opened it: another token (also the administrator's)
that names its session gets `404 no_session`, as if it did not exist.

### 4.4 Issuers: a front system without the administrator token

The administrator token gives everything: the schema, every context and all the data. A system in front of sunset that
only takes on new customers should not hold it. An **issuer token** is for such a system.

| | administrator | issuer | client token |
|---|---|---|---|
| For | operation, setup, looking at all data | handing out tokens and contexts to the system's own clients | working in some contexts |
| Opens sessions, runs SQL | everything | **no** (`403 forbidden`) | within its grants |
| Makes tokens | any (also issuers) | client tokens inside its ceiling | no |
| Lists and revokes tokens | all | the ones it made | no |
| Makes contexts | any | under its ceiling (it needs write there) | no |
| Renames and drops contexts, DDL, databases, `SHUTDOWN`, `RESTART` | yes | no | no |

The **ceiling** is the grants of the issuer: a token that it makes can have no more than they give. When a rule is broken
the answer is `403 forbidden` with the reason, and nothing is made (`tokens_create`).

- Each grant of the new token is at or below a grant of the issuer, and not of a higher mode. The most specific grant of
  the issuer that covers the context decides, as in section 4.2: with the ceiling `acme:write, acme/hr:read` the issuer can
  give write in `acme/sales`, and read but not write in `acme/hr`.
- If the issuer is tied to a database, so are its tokens: they get it when the request names none, and a request that
  names another one is refused.
- If the issuer has a longest life (`--max-expires 90d`), a token that it makes must have an expiry that is not longer, and
  a token that never expires is refused. Without it there is no limit. The expiry of the issuer token itself is another
  thing (`--expires`).
- An issuer may tie a token to any registered client: a tie only takes power away.
- What an issuer makes is always a client token: only the administrator makes issuers (`sunset token create --issuer`, or
  `"role": "issuer"` over the API). An issuer has no start context, as it opens no sessions.

**Contexts.** A new customer is a new context and a token for it. `POST /v1/contexts` with
`{"context": "acme/newcustomer", "database": "shop"}` makes the context (the parent must exist; the database is the
issuer's if it has one, otherwise it is named). The administrator may make any context, and names the database; an issuer
one that a write grant of its own covers. The statement is `CREATE CONTEXT`, run by a short session of its own that ends at
once, so the issuer opens no session. Renaming and dropping stay with the administrator.

**Revoking and rotating.** An issuer lists and revokes only the tokens that it has made: any other id is `404 not_found`,
as if it did not exist (also its own id). A token that an issuer made stays when the issuer is revoked or expires, so that
changing the token of the front system does not log all its customers out. The administrator sees who made each token
(`issued_by`) and can revoke it. A revoked issuer is refused with `401` at once, also in the middle of a request.

**What a stolen issuer token gives.** The issuer cannot read data itself, but it can make a token that can, so the ceiling
is the limit of the damage: the data inside the ceiling, nothing outside it. Give the front system the narrowest ceiling
that does its job (one system, one database, a longest life for the tokens), and revoke the issuer if it is lost. An issuer
can also fill the list of tokens (there is room for 10 000): revoke the issuer and the tokens that it made. The log names
the issuer on every request that it makes.

A front system works like this:

```
# once, by the administrator
sunset token create --issuer --label front --grant acme:write --database shop --max-expires 90d

# for each new customer, by the front system (with the issuer token)
POST /v1/contexts   {"context": "acme/newcustomer"}
POST /v1/tokens     {"label": "newcustomer", "grants": [{"context": "acme/newcustomer", "mode": "write"}],
                     "expires_in": 2592000}               # the answer has the token, shown once
# the token goes to the customer's application, which logs in with it
DELETE /v1/tokens/ID                                     # when the customer leaves
```

### 4.5 Registered clients (mTLS)

A stolen token is useless without the key of the client that it was made for. A client id is not enough for that, since
an id is not a secret (it is in the log), so the identity of a client is a **client certificate**.

- **The register.** The file `clients` in the data directory (`sunset-clients 1`, one line for each client: a name, the
  SHA-256 fingerprint of its certificate, the time it was made, an optional expiry and a label), replaced atomically and
  read again when it changes (`src/clients.c`). The commands (`src/clientcmd.c`): `sunset client add NAME --fingerprint
  sha256:…`, `sunset client new NAME`, which makes the certificate and the key (the key readable only by its owner) and
  registers it, `sunset client list` and `sunset client remove NAME`. Only the administrator registers clients.
- **The handshake.** The server asks for a client certificate, and nothing is checked against an authority (Mbed TLS
  verify "optional", no CA chain); the connection gets the fingerprint of what the client showed, or none. This works in
  TLS 1.3 and 1.2. `sunset --connect` sends a certificate with `--cert FILE --key FILE` (or `$SUNSET_CERT` and
  `$SUNSET_KEY`). **The server asks only while it has registered clients** (or with `--require-client`), and decides again
  at every tick, so that a browser with certificates of its own is not asked for one by a server that does not care, and
  the first client that is registered needs no restart.
- **The binding.** `sunset token create --client NAME`, or `"client"` in `POST /v1/tokens`, ties a token to a registered
  client. A tied token works only on a connection whose certificate is that client's: otherwise `401`, counted for the
  lockout like a wrong token. This is checked for every request that uses a session too, so a session id that leaks is no
  use to another client. The register is read again once when a fingerprint is not found, since it may have been added a
  moment ago. Without the binding, a client with any registered certificate could use a stolen token of another client.
- **`--require-client`.** Every connection must show the certificate of a registered client, and a token that is not tied
  is refused (`POST /v1/tokens` without a client is `400`). The administrator token is also accepted without a certificate
  from the server's own computer (a loopback address): the shell that finds the server by itself, and Sunset Studio in a
  browser on that computer. It needs TLS.
- **Ending it.** `sunset client remove`, or an expiry, ends the sessions of the tokens that are tied to the client within a
  tick and releases their locks, as revoking a token does; the next request of such a token is `401`. A leaked certificate
  is removed the same way: there is no revocation list, the register is the list.
- **The log and the answers.** The log has ` client=NAME` next to the token id and the context, also on a request that was
  refused when the certificate was a registered one, so that a client that tries a token that is not its own can be found.
  `GET /v1/tokens` and `sunset token list` show the client of each token. The `held_by` of a lock message is the free text
  that the client gave when it logged in, which is not an identity.
- **What it does not cover.** A client computer that is broken into gives both the key and the token. A browser needs the
  certificate installed to use a tied token, so Sunset Studio is used with the administrator token from the server's
  computer, or with tokens that are not tied. Contexts and grants are still what limits the damage of a client that is
  trusted but misused.

### 4.6 Viewer tokens (read only, for looking)

The administrator token reads and writes everything; a context token sees only the contexts of its grants. Neither is right for
someone who only has to **look** at a database that is in use: a person with Sunset Studio open on the data of a running
system, a dashboard, a colleague. A context token cannot do it, since rows with no context (the global ones, and every row of
a database that has no contexts) are above every grant, and the administrator token can change and lock what is in use.

A **viewer token** is the third kind (after the client token and the issuer token):

```
sunset token create --read-only --label "studio" [--database shop] [--expires 30d] [--client NAME]
POST /v1/tokens     {"role": "viewer", "label": "studio", "database": "shop", "expires_in": 2592000}
```

- **What it sees.** Everything, as the administrator does: `ALL` at the start, `SET CONTEXT` to any context and back, the rows of
  every context and the global ones, `ROW_CONTEXT`, `SHOW CONTEXTS` with the numbers of rows, `SHOW DATABASES` and `USE`,
  `SHOW LOCKS`, `SHOW MEMORY`, `SHOW TRANSACTIONS`, `EXPLAIN`.
- **What it may not do.** Everything that changes anything, and for that it gets `403 forbidden`, never `sql_error`: `INSERT`,
  `UPDATE`, `DELETE`, `MOVE` and `LOCK` (the context is in the read mode wherever it goes: "the context 'ALL' is read only"),
  every statement that changes the schema, the databases, the contexts, the lists or the views, and `SHOW SERVER SETTINGS` and
  `SET SERVER`. It makes no tokens and reads none (`GET` and `POST /v1/tokens` are `403`), and `SHUTDOWN` and `RESTART` stay refused
  for clients.
- **How it is made.** A session of a viewer is an administrator's with a flag (`ContextState.read_only`) that keeps the mode at
  read, and the engine refuses the statements of the administrator that are not for reading. The login says
  `"admin": true, "mode": "read", "read_only": true`; Sunset Studio draws the breadcrumb as "admin, read only", offers no new
  table, view or list and no editing of definitions, and does not allow editing of values (the same as for a read-only context).
- **The file.** One line in `tokens` with the role `viewer` and `-` for the grants. It is a version 3 file, but a program from
  before the viewers refuses a file that has one ("a damaged token line"): upgrade the program before the first viewer token is
  made. Only the administrator makes a viewer token (an issuer is `403`), and `--database` ties it to one database as for any
  token. `sunset token list` shows `[read only]`. A viewer that is tied to a database is **told of that database only**: `SHOW
  DATABASES` lists it alone (so do Studio's chooser, `sunset databases` and the Tab of the shell), `SHOW BACKUPS` has the backups
  that hold it and names no other database in them, and `SHOW MEMORY` and `SHOW STORAGE` tell of it only.
- **What it does not give.** It is not a way to hide data: a viewer sees all of it. For who may see only a part, the grants of a
  context token are the tool.

## 5. Sessions and the current context

A session has a **current context** and the **mode** that follows from it. It is state of the session, set at login and
changed with `SET CONTEXT`.

```sql
SET CONTEXT acme/sales;      -- change to another context that the token covers
SET CONTEXT;                 -- back to the start context of the token
SHOW CONTEXT;                -- the current path and mode (one row), and under it how many
                             -- contexts SHOW CONTEXTS lists for the session
```

`USE` chooses a **database**, which is why the context has words of its own.

**Rules**

- `SET CONTEXT p` is allowed if `p` exists and some grant of the token covers it. Going **down** from the current context is
  always covered by the same grant; going to another grant is covered by that one. Nothing outside the grants can be
  entered, and there is no way to go up past a grant.
- It is refused while the session **holds cell locks** ("release the locks first"), and while it has an open transaction.
- The administrator can go anywhere, and `SET CONTEXT ALL` is only for the administrator.
- A session keeps the *path* of its context and looks it up in the database at every statement, so a `RENAME CONTEXT` of the
  context that the session is in makes its statements fail ("the context does not exist in database") until it goes to a
  context that exists.
- `USE` of **another database** (and `UNUSE`) puts the context back at its start (`ALL` for the administrator), in the shell
  and in the terminal client, since the context was chosen in the database that was left and the new one may not have it.
  `USE` of the database that is already in use changes nothing, and a session that holds locks stays where it is. Sunset
  Studio does the same when another database is chosen. A session that names the database in each request (the API) is not
  touched: it uses `SET CONTEXT`.
- A session that ends (expiry, logout, a revoked token) forgets its context. A client that logs in again after an expiry gets
  the start context; the terminal client and Sunset Studio remember the context that they were in and set it again, and say
  so, or say why they could not (the context may have been dropped or renamed meanwhile, or the token may no longer cover
  it).

**The login answer** (`POST /v1/sessions`):

```json
{"session": "…", "expires_in": 60,
 "context": "acme/sales", "mode": "write", "admin": false, "platform": "Linux"}
```

`GET /v1/sessions/{id}/contexts?database=NAME` lists the contexts that the session can switch to (each grant and the
contexts below it that the database has, sorted by path, 1 000 at most) with the level and the mode of each:
`{"contexts": [{"context": "acme/sales", "level": 2, "mode": "write"}], "truncated": false}`. With `&parent=acme` only the
contexts right below `acme` are listed, which is the way to look further down when the list is cut at 1 000; a parent that
the session cannot enter has only the children that it can. The database is the token's if it has one. The administrator
gets every context of the database, all in `write`. The list is made by `SHOW CONTEXTS` (section 6.6), and Sunset Studio
fills its dropdown from it. A switch is an ordinary statement (`SET CONTEXT`), which the server checks every time; the
dropdown is a convenience, not a protection.

**The context in the data.** A client that wants to show the context to its users, or keep it with a row, makes an ordinary
column and keeps it up to date itself. The value `CONTEXT` (the path of the session's context, README, "Values that sunset
makes") can fill it as a default.

## 6. What each statement does

"Visible" below is the rule of section 2.3 for ordinary tables and section 8 for shared ones.

### 6.1 SELECT, joins and EXPLAIN

Every table in a statement is read through the visibility rule. In a join, two rows are joined only when their contexts fit
(`docs/joins.md`, section 4), and a sub-query sees, for an outer row, what a join would join with it (`docs/subqueries.md`,
section 4). `COUNT`, `SUM` and the other aggregates only count visible rows. `EXPLAIN` says only that the context is applied
(`(context filter)` at the end of a table's line, for a session that is not in `ALL`), never which context or how many rows
other contexts have. An empty answer and an answer from an unknown table are different; nothing is said about rows that are
not visible.

**`ROW_CONTEXT`: the context of a row.** The stamp of a row is never part of `SELECT *`. The administrator can ask for it
with the column `ROW_CONTEXT`, which is not a column of the table (a table that has a column of that name uses its own) but
the context of the row that the statement sees:

```sql
SELECT *, ROW_CONTEXT FROM cart;                    -- the path of the context of each row
SELECT id FROM cart WHERE ROW_CONTEXT = 'acme';     -- filter on it
SELECT COUNT(*) FROM cart WHERE ROW_CONTEXT = '';   -- the rows of ALL
SELECT id FROM cart ORDER BY ROW_CONTEXT, id;
SELECT row_context, COUNT(*) FROM cart GROUP BY row_context;
```

The value is text: the path (`acme/sales`), and the **empty text for a global row**, which an answer shows as an empty cell;
`ALL` is the word of the statements (`SET CONTEXT ALL`, `SELECT * FROM l IN CONTEXT ALL`), not a value of the column. It can
be used where there is a row: in the select list, `WHERE`, `GROUP BY` and `ORDER BY` of a `SELECT`, and in the expressions and
`WHERE` of an `UPDATE`, a `DELETE` and a lock; not where there is no row (`SELECT ROW_CONTEXT`, `INSERT ... VALUES`). In a join
`o.row_context` is the context of the row of `o`, and a plain `row_context` that of the joined row (`docs/joins.md`, section
2); through a view it is the context of the row of the table at the bottom (`docs/writable-views.md`, section 6). It is **for
the administrator**: a context token gets `403 forbidden`, since the stamp of a row is not a thing a client is told. It uses no
index. The path of a context is looked up in the catalog once for each context in a statement and then copied for each row.
`SELECT` from a list and `CHECK LISTS` tell the administrator the context of a value or of a row in a column of the same name,
`row_context`, in the same way.

### 6.2 INSERT and INSERT … SELECT

The new row gets the stamp of the current context, and read mode is refused. For `INSERT … SELECT`, the `SELECT` is read
through the visibility rule and the new rows are stamped with the current context, so a `SELECT` in `acme` that reads rows of
`acme/sales` and `acme/hr` puts them all at the level of `acme`. The `NOT NULL` and unique rules are checked within the
context of the new row (section 7).

### 6.3 UPDATE and DELETE

They work on the visible rows that match the `WHERE`, and need write mode. A session in `acme` with write mode changes
matching rows in all the contexts below, which is what a broad write grant means. A row is never moved by `UPDATE`, and a key
can be changed to any value that is free in the context of the row. With foreign keys (section 8.2) a `DELETE` also deletes
the rows of the same context that refer to the deleted rows, and the key of a row that other rows refer to cannot change.

### 6.4 DDL

`CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`, `CREATE INDEX`, `DROP INDEX`, and the statements for lists and views that change
the schema, are for the administrator only; a context token gets `forbidden`. `DESCRIBE`, `SHOW TABLES` and `EXPLAIN` are open
to every token: the schema is the same for everyone, and whether a table is shared is part of the schema.

### 6.5 Locks

`LOCK`, `UNLOCK` and `SHOW LOCKS` work as described in `docs/remote.md`, with these rules for contexts:

- `LOCK` needs write mode.
- A cell is (table, row id, column), and the row id is unique in the table across all contexts, so a lock can never touch a
  row of another context.
- `SHOW LOCKS` lists the locks on the rows that the session can see. The administrator also gets the column `row_context`,
  which says which row a lock is on when its key is in several contexts.
- **`LOCK` is refused when it would lock two rows with the same primary key** (they are in different contexts below the
  current one): "the key 3 matches rows in several contexts: narrow with SET CONTEXT". A client that edits one row by its key
  (Sunset Studio) then has to be in a context where the key means one row. The message does not tell where the rows are. The
  administrator can say which row: `LOCK t WHERE id = 3 AND ROW_CONTEXT = 'acme/hr'` names one of them, and Sunset Studio does
  that for the administrator (it reads `ROW_CONTEXT` with the rows, and draws the column only when **Show context** is
  ticked), so a lock, an edit or a delete in `ALL` reaches the row that was clicked and not every row with that key.

### 6.6 SHOW and the rest

`SHOW CONTEXTS` for a client lists only the contexts that it can go to, with the columns `context`, `level` and `mode` (no
row counts, and not the names of other parties); `GET /v1/sessions/{id}/contexts` is made from it. Counts of rows for each
table, wherever they are shown, are counts of visible rows.

### 6.7 MOVE

```sql
MOVE products WHERE id = 7 TO acme/sales;
```

`MOVE` changes the stamp of the visible rows that match the `WHERE` to the target context, in one statement. It is how rows
that were written without a context get one, and how a client with access to two contexts moves rows between them.

- The rows must be **writable** (the current context is in write mode), and the target must be covered by a **write grant**
  of the token, so a client needs access to both contexts.
- The administrator, who sees the global rows, can move them into any context. A context token cannot move rows *out of* the
  global level, because it cannot see them.
- The whole `MOVE` fails if it would give two rows the same key in the target, if a row holds a value of a list that the
  target does not hold (section 8.1), or if a row is locked by another session (it waits as `UPDATE` does).
- With foreign keys (section 8.2) a moved row needs its parent in the target context, and a row that other rows refer to is
  not moved away from them.

## 7. Keys and indexes

- **Primary keys and unique indexes are unique within a context**, that is, among rows with exactly the same stamp. Two
  companies can both have customer 1, and the `duplicate key` error never tells that another context has the value.
- **`DEFAULT SEQUENCE` counts in each context.** A column with this default gets 1, 2, 3 ... in every context by itself (the
  counter of a context starts after the highest number that the column has in the rows with exactly that context), which is
  what a key that is unique within a context needs: each company has its customer 1. `DEFAULT IDENTITY` is one counter for
  the whole table.
- A session in a higher context sees the rows of several contexts and can therefore see the same key more than once. That is
  allowed, and is the reason for the lock rule of section 6.5.
- **An index has the stamp in front of the key**: an index on `(a, b)` is stored in the order `(stamp, a, b, rowid)`. A lookup
  in a leaf context is one search; in a higher context it is one search for each context below it that exists in the catalog,
  or a scan when that is cheaper. Up to 64 contexts (`PROBE_LIMIT` in `src/engine.c`) every context is searched; above that,
  the planner compares the cost of the searches (about 32 rows each, `PROBE_COST`) with the number of rows that the statement
  sees, which the index of the contexts knows, and reads the rows when that is cheaper. A session in a leaf context skips the
  look through the catalog. `EXPLAIN` shows the plan that is used.
- **Every table also has an index of the stamps**, a sorted list of `(stamp, rowid)` in blocks of at most 512 entries, like an
  ordinary index: it *is* an index with no columns (`src/stampix.h`, over `src/index.c`). It lives in memory: it is built when
  the table is loaded and kept up to date by every insert, `MOVE` and delete. For a table on disk it is in a file of its own,
  `<table>.ctx`, as the indexes of the table are (`docs/disk-contexts.md`). A statement that has no key to search for reads the rows of the
  contexts that it sees through it, and not the whole table: `scan_by_context` collects the row ids of those contexts, sorts
  them into row id order and looks the rows up. It is not used when the administrator is in `ALL` (everything is seen), or
  when the contexts hold half of the table or more (reading the table is as quick). A delete takes its rows out of the index
  one by one. It builds the index again instead when more than an eighth of the table goes (and more than 16 rows), or when
  the rows that have gone have left the blocks less than a quarter full on the average. Building costs time for every row that
  stays: building for any delete of more than 16 rows made a delete of 100 rows in a table of a million take 65 ms instead of
  7. The counts of `SHOW TABLES` come from the index.
- **Measured** (`make bench-contexts`: 1 000 leaf contexts with 100 rows each, in one table of 100 000 rows, one statement at a
  time, a laptop under WSL; the time of one statement):

  | where the session is | point (primary key) | scan (no key) |
  |---|---|---|
  | a table without contexts | 2.5 µs | 4 600 µs |
  | its own table (the 100 rows of one leaf) | 6 µs | 5 µs |
  | a leaf context | 2.4 µs | 5.7 µs |
  | a domain (10 leaves, 1 000 rows) | 7 µs | 64 µs |
  | a system (100 leaves, 10 000 rows) | 47 µs | 900 µs |
  | the administrator in ALL | 1 100 µs | 4 100 µs |

  A leaf context is as fast as a table of its own, for a lookup and for a scan (without the index of the stamps the scan took
  570 µs). An `INSERT` is about 4 ms with or without contexts (the disk). The one slow case is a lookup by key by the
  administrator in `ALL` with very many contexts: one search for each context, about a millisecond for 1 000. A second order
  of the key index (the key first and then the stamp, so that one search finds the rows of all contexts) was therefore not
  made: the administrator is not the client that must be fast, and everyone else is in a narrower context. It can be added
  without changing anything else, if a session in a very wide context turns out to matter.
- The index file is version 3 (the stamp is in the key). Older index files are ignored and rebuilt, which is safe because an
  index file is only a cache. The index of the stamps has no file.

## 8. Shared tables

A **shared table** holds base data that everyone below a level can read: the countries, units or VAT rates of a system.

```sql
CREATE SHARED TABLE country (code CHAR(2) PRIMARY KEY, name TEXT NOT NULL);
```

| | Ordinary table | Shared table |
|---|---|---|
| A session in context S **sees** | rows stamped S and below | rows stamped S **and above** (S, its parent, … up to the global level) |
| A session **writes** | the visible rows | only rows stamped with exactly S |
| **Unique** keys | within a stamp | within a system (see below) |

- Rows written by a session in `acme` are seen by `acme`, `acme/sales` and `acme/sales/web`, and by nobody else. Rows written by
  the administrator in `ALL` are global and are seen by everyone, in every system.
- A session below can never change the rows above it: an `UPDATE`, `DELETE`, `LOCK` or `MOVE` that reaches a row of a higher
  context is an error ("the row belongs to a higher context and is read-only"), not a silent skip, and nothing changes.
- **Keys in a shared table are unique within a system**: two rows conflict if they have the same key and are in the same
  system, or if one of them is global. A lower context therefore cannot put a second `'SE'` next to the one above, and the
  answer to a lookup is never ambiguous. The price is that a refused `INSERT` tells the writer that someone in the same system
  already has that key. Shared tables are written at the top and read below, so this is accepted. An index that is made
  unique on a shared table that has rows is checked by the same rule.
- `SHOW TABLES` has a column `shared`.
- **The kind can be changed.** It is set when the table is created (`CREATE SHARED TABLE`) and changed by
  `ALTER TABLE t SET SHARED` or `ALTER TABLE t SET NOT SHARED` (the administrator). Only the catalog changes: the rows keep
  their contexts, and the indexes are the same for both. The change is refused when it would break a rule of shared tables:
  - **To shared:** a key (of the primary key or of a unique index) that is in more than one context of one system, or in a
    global row and another row, is refused. The table cannot refer to an ordinary table, and its lists must be shared. A
    foreign key to the table that is `ON DELETE CASCADE` is refused (drop it and add it again as `RESTRICT`).
  - **To ordinary:** a shared table that refers to it is refused (a shared table cannot refer to an ordinary one), and so is a
    row that refers to a parent in a context above it (an ordinary parent is in the same context as the child). Afterwards the
    global rows are seen only by the administrator in `ALL`, and the rows of a context are no longer seen from below.

### 8.1 Lookup lists

A **lookup list** is a named list of values (`PLANNED`, `OPEN`, `CLOSED`; `10 DAYS`, `20 DAYS`) that a column points to: the
column can then only hold a value of the list. A list has a type (`CHAR` for `CHAR(n)` columns, `INT` or `REAL`: the VAT rates
6, 12 and 25, say), and a column uses a list of its own type. The statements and the rules for the values are in the README
([Lookup lists](https://github.com/frebeswe/sunset/blob/main/README.md#lookup-lists)) and in `docs/lists-and-foreign-keys.md` (section 2); this section is about how they fit
the contexts.

**A list is declared like a table: `SHARED` or ordinary.** The two kinds of list work like the two kinds of table:

| | Ordinary list (`CREATE LIST`) | Shared list (`CREATE SHARED LIST`) |
|---|---|---|
| A value belongs to | one context (the one that wrote it) | one context, and is inherited downwards |
| A row in context R **holds** | only the values of R | the values of R **and above** (up to the global ones) |
| A session in S **sees** | values of S **and below** (ALL: every context's) | values of S **and above** (ALL: every context's) |
| A session **writes** | values with exactly its context | values with exactly its context |
| A value is **unique** | within a context (the same text can be in two) | within a system (a global one counts in every system) |
| Positions of `ORDER BY POSITION` | counted in each context | counted over what is seen |
| Like | an ordinary table | a shared table |

```sql
CREATE SHARED LIST status ORDER BY POSITION VALUES ('OPEN', 'CLOSED');   -- global values (the administrator in ALL)
CREATE TABLE job (id INT PRIMARY KEY, state CHAR(20) IN LIST status);
-- a client in acme, with write access:
ALTER LIST status ADD 'ACME ONLY';      -- held from acme and below, from nowhere else
```

- **A shared table needs shared lists.** A shared table is seen from many contexts, and an ordinary list has values for one
  context only, so a column of a shared table cannot use an ordinary list, as a shared table cannot refer to an ordinary one.
  `CREATE SHARED TABLE`, `ALTER COLUMN ... SET LIST` and `ALTER TABLE ... SET SHARED` refuse it, and `ALTER LIST ... SET NOT
  SHARED` refuses a list that a column of a shared table uses. It is a rule about the structure and not about the data.
- **The kind of a list can be changed.** `ALTER LIST l SET SHARED` is refused while a value is in two contexts of one system
  (or global and in a context), since a shared list has each value once in a system. `ALTER LIST l SET NOT SHARED` is
  allowed; the answer counts the rows that hold a value that their own context no longer sees in the list, and `CHECK LISTS`
  shows them.
- **A list can be renamed.** `ALTER LIST l RENAME TO m` (the administrator) gives the list another name; its values, their
  contexts and its settings stay, and every column that uses it follows. A name that is in use, or is not a name, is refused.
  The list and the columns are both in the catalog, so it is one write of it: a crash leaves the old name or the new one, and no
  column is left pointing at a list that is not there.
- **`CREATE LIST` without `SHARED` is an ordinary list.** In the catalog the kind is on the `lookup` line of a list, and a line
  without it is a shared list, so the lists of a database from before there were ordinary lists keep their meaning.
- **A list can always be given to a column**, whatever the rows hold and in whichever contexts they are: the structure does
  not depend on the data, and the contexts only decide what a row sees. The rows that exist are not changed; the answer counts
  the rows whose context does not hold their value, and `CHECK LISTS` shows them. A row is checked when it is written
  (`INSERT`, the columns that an `UPDATE` changes, `MOVE`), and the error says in which context the row is and where the
  values are.
- **A session writes only its own context.** A value written by a session gets the stamp of its context; one that reaches the
  value of another context gets "belongs to another context, and can only be changed from there", and one that cannot see it
  is told that the list has no such value. The administrator in `ALL` writes global values; to change the values of a
  context it goes there with `SET CONTEXT`. In a shared list a value written in `ALL` is seen from every context, so `acme` can
  have `ACME ONLY` next to the global `OPEN` and `CLOSED`.
- **A list that is made in a context has its values there.** The administrator who goes to `acme` and makes a list writes its
  values in `acme`: a global row cannot hold them (and, in an ordinary list, neither can any other context). Global values are
  made from `ALL`; a value of a shared list cannot be added in `ALL` while the same value is in a context (it is taken away
  there first). Sunset Studio says in which context the values of a new list are written, and what that means for the kind of
  list.
- **A list is read with `SELECT`**, like a table (`SELECT * FROM l`: the columns `value`, `position` and, for the
  administrator, `row_context`): a session gets the values of its own context, which is what a row that it writes can hold.
  **What a row in another context can hold** is asked for by the administrator with `SELECT * FROM l IN CONTEXT path` (`ALL`
  for the global ones); a client is refused the clause. Sunset Studio uses it for the drop-down of a cell and of a new row (the
  context of the row is its `ROW_CONTEXT`).
- **What a row can hold depends on the context of the row**, not of the session that writes it: a row in `acme/sales` holds,
  from a shared list, the values of `acme/sales`, `acme` and the global ones; from an ordinary list only those of `acme/sales`.
  An `INSERT` puts the row in the context of the session, so the two are the same; for `UPDATE` the row keeps its context, and
  for `MOVE` it is the target: `MOVE` fails, and nothing moves, if a row holds a value that the target context does not hold.
  A global row can only hold global values.
- **The settings** of a list (the order, whether the blank is a value, and the kind) are for the whole list and are set by the
  administrator, as everything that is the schema. The position in `AT n` and `MOVE ... TO n` counts the values that the
  session sees in a shared list, and the values of its own context in an ordinary one. A client is not told which context a
  value is in.
- **Taking a value or a context away.** A value cannot be removed while a row uses it (in a shared list a row at or below the
  context of the value, in an ordinary list a row of that context). `DROP CONTEXT` is refused while the context has values of
  a list, as it is while it has rows.
- **What it costs.** The lists are in memory and the check of a value is a search through the values of the list; a list is
  meant for what a person chooses between. The lists are in the catalog (section 9).

### 8.2 Foreign keys

A **foreign key** says that columns of a table hold the key (the primary key, or the columns of a unique index) of a row of
another table, and a `DELETE` of that row takes the rows that refer to it too. The statements and the rules for the keys are in
the README ([Foreign keys](https://github.com/frebeswe/sunset/blob/main/README.md#foreign-keys)) and in `docs/lists-and-foreign-keys.md` (section 3); this section is about
how they fit the contexts.

```sql
CREATE SHARED TABLE country (code CHAR(2) PRIMARY KEY, name TEXT);
CREATE TABLE cust (id INT PRIMARY KEY, cc CHAR(2) REFERENCES country, name TEXT);   -- to a shared table
CREATE TABLE ord  (id INT PRIMARY KEY, cust INT REFERENCES cust);                    -- to an ordinary one
```

- **Which row is the parent** follows the contexts of the rows, since a key is only unique within a context in an ordinary
  table (section 7). A row of an ordinary child table refers to
  - the row of an **ordinary** parent with *exactly the same context* (so `acme` and `globex` can both have customer 1, and the
    order of each refers to its own), and
  - the row of a **shared** parent that its context *sees*: stamped with its own context or one above it, up to the global
    rows. The keys of a shared table are unique within a system, so there is at most one.

  A global row refers to global rows only.
- **A shared table cannot refer to an ordinary one.** A shared row is seen from every context below it, and the ordinary row
  that it would refer to is seen from only one of them. It is refused when the table is made. A shared table can refer to a
  shared one: the parent is stamped with the context of the child or above it.
- **A cascade stays in the context of the row that is deleted.** The rows to delete are found through the foreign keys that
  cascade, and they have the context of the parent row, so deleting customer 1 of `acme` never deletes the orders of `globex`.
  The statement sees the rows below its context, as any statement does: a `DELETE` in `acme` also matches customer 1 of
  `acme/sales`, and the orders of each follow their own customer. A cascade can only reach rows that the statement could have
  deleted itself.
- **A foreign key to a shared table never cascades.** The rows that refer to a shared row are in the contexts at or below it,
  and a session that deletes a shared row is only in the context of the row; it could take rows from contexts that it does not
  own, and the administrator in `ALL` would take rows from every tenant. So the `DELETE` is refused while any row refers to the
  row, and says how many (a session that owns the shared row counts only rows of its own contexts below it). A foreign key to a
  shared table is `RESTRICT` without `ON DELETE`, and `ON DELETE CASCADE` is refused for it when the table is made. This is the
  same leak of one bit that the keys of a shared table have (section 8).
- **`MOVE`.** A row that is moved to a context needs its parent there (the same rule as an `INSERT` in that context), and a row
  that other rows refer to cannot be moved away from them: the statement is refused, and nothing moves. To move a customer
  with its orders, insert them in the other context and delete the old ones (the cascade takes the orders). Rows of a table
  that refers to itself can be moved together.
- **Locks.** A cascade changes rows of several tables. Before anything is deleted, it waits for the cell locks that other
  sessions hold on any of the rows that it will delete (the same rule as for a `DELETE` of those rows), and the locks of the
  session on them end with the rows.
- **`DROP CONTEXT`** needs no rule of its own: a context with rows is refused, and the rows that refer to each other are in the
  same context.

## 9. Storage and compatibility

| What | Change |
|---|---|
| `contexts` | A file in each database directory (section 3). |
| `catalog` | A line with the single word `shared` right after the `table` line of a shared table. |
| `.tbl` | Version 2: the payload of a record is `u64 rowid`, `u32 system`, `u32 domain`, `u32 namespace`, then the values, 12 bytes more for each row. A version 1 file is read as "all rows global" and is rewritten as version 2 when the database is first opened (a new file and an atomic commit of the catalog, like `ALTER TABLE`). |
| `.idx` | Version 3 (section 7). |
| `tokens` | A file in the data directory (section 4.1). |
| `clients` | A file in the data directory (section 4.5). |
| `catalog` (foreign keys) | A line `fk cascade\|restrict COLUMNS TABLE COLUMNS` for each foreign key of a table, after its `col` lines (section 8.2 and the README). |
| `lookup` | Lines of the `catalog` with all the lookup lists and their values (`item` lines; each value has a stamp), section 8.1 and the README. A line `list NAME` after a `col` line names the list of a column. A database from before version 2 of the catalog had them in a file `lists`. |

A database that never uses contexts behaves as one without them: all rows are global and the administrator is the only client.
An existing database gets no new behaviour until the administrator creates a context and moves rows into it.

**The engine API.** A `Session` has a context state (`ContextState`: the stamp, the mode and the grants), set by the server from
the token (`sunset_session_restrict`), and every statement applies it. The local shell and a program that uses the engine
directly are administrators; for testing, `sunset --context acme/sales[:read]` starts the local shell as a client of a
context.

## 10. Sunset Studio and the terminal client

- After login, the header of Sunset Studio shows the **context as a breadcrumb**, `acme › sales › web · write`, or
  `all contexts · admin` for the administrator, so it is always clear where one is.
- A **Context dropdown** next to it lists the contexts that the token can switch to (from `GET /v1/sessions/{id}/contexts`),
  grouped by level, with *All contexts* for the administrator; choosing one sends `SET CONTEXT`. It is disabled while the
  session holds locks or has no database, with a note why. A `SET CONTEXT` typed in the editor works too.
- In **read mode** the edit mode, the table designer and the structure editor are disabled, and the page says that it is read
  only. Schema editing (the structure editor, **+ New table**) is shown for the administrator only.
- The lock rule of section 6.5 gives a message with a button, **Choose a context**, that opens the dropdown.
- A token cannot list the databases (`SHOW DATABASES` is for the administrator), so Sunset Studio gives it a field for the name
  of a database, which it checks with `SHOW TABLES`; a token for one database starts with it chosen.
- The page never shows the stamp of a row unless the administrator ticks **Show context**, which reads `ROW_CONTEXT` with the
  rows (section 6.1).
- After a new session, Sunset Studio enters its context again.

The **terminal client** shows the context in its prompt when it is not the start context (`sunset(shop@acme/sales)>`), and
`read` when the session may not write (`sunset(shop, read)>`, also in the start context, because it matters at once). It has
`--context PATH` to start somewhere and a line `Context:` in its banner, understands `SET CONTEXT` and `SHOW CONTEXT`, and
enters its context again after a new session, saying so, or saying why it could not (`restore_context` in `src/backend.c`).

## 11. Security

What the design gives: a client with a token for `acme/sales` cannot read, change, count, lock or find out the existence of
rows outside `acme/sales` and below, by any statement, because the engine applies the context to every table of every
statement and a session cannot leave the grants of its token. The token is the one thing that the client has to keep safe, as
with the administrator token, and the connection should be TLS (`docs/remote.md`).

What it does not give, and what to know:

- **A stolen token** gives its context and mode for as long as it is valid. Short expiries and `token revoke` are the defence.
  A token that is tied to a registered client is useless without that client's private key, which is then the thing to keep
  safe (section 4.5). The administrator token gives everything.
- **An issuer token** can make tokens and contexts inside its ceiling, and so reach the data inside it (section 4.4): keep the
  ceiling narrow.
- **The administrator** can see and change every context. There is no separation from the person who runs the server, and the
  files in the data directory are not encrypted.
- **Shared tables** leak one bit by design: whether a key exists in the same system (section 8).
- **Resources are shared.** One context can fill the memory of the server or use the time of the engine thread; `lock_timeout`
  and `statement_timeout` are the limits.
- **Timing** of statements is not hidden: a heavy statement of another context can make yours slower.
- **Logs.** The server log has the token id, the context path and the registered client of each request, next to the kind of
  statement, its duration and its outcome. It never writes tokens or the values of parameters.

## 12. Decisions

| Question | Decision | Why |
|---|---|---|
| Purpose | parties in one database cannot see each other's data, enforced by the engine | a statement that forgets a condition must not be able to leak |
| Levels | three, as a hierarchy: system, domain, namespace; many systems | what organisations look like, and few enough to keep in a stamp of three numbers |
| Where the context is | in every row, with the `rowid`, hidden (no column; only the administrator can ask for `ROW_CONTEXT`) | an answer to a client never says more than was asked |
| Visibility | a session sees its own context and the contexts below it, never parallel branches or levels above | a broad grant reaches its subtree and nothing else |
| Modes | `read` and `write` for each context; write includes read | the two that an application needs |
| The current context | state of the session, set by the token at login, changed with `SET CONTEXT` within the grants, refused while holding locks | one context at a time is simple to reason about, and a lock taken in one context must not be carried to another |
| Tokens | one token has a list of grants; issued by the administrator or an issuer inside its ceiling, never for a client id | an id is not a secret; the application in front decides who gets which token |
| A token and a database | optional `--database`; a token without it works wherever its paths exist | the paths of a token mean something only in the catalog of a database |
| Issuers | a token that makes client tokens and contexts and opens no sessions; its grants are the ceiling | a front system should not hold the administrator token |
| Looking without changing | a viewer token: an administrator's session that is read only, made by the administrator, no grants | a context token cannot see the global rows, and the administrator token can change what is in use |
| Client identity | a client certificate in a register of fingerprints; a token tied to a client works only on that client's connection; the server asks for certificates only while it has clients; `--require-client` makes it a rule | a stolen token alone is then useless, and a server without clients is not changed |
| Token storage | the file `tokens` holds hashes (SHA-256), never the tokens; the commands and the server share it, and the server reads it again every second | a copy of the file gives no token, and the commands work while a server runs |
| Ending a token | revoked or expired: `401` from then on, and its sessions end (locks released) within a tick; a session belongs to the token that opened it | a revoked token must not leave a session that works |
| Mixed access | the most specific grant counts | read in one context and write in another with one token |
| The hierarchy in the engine | a catalog of contexts for each database, administered with `CREATE`, `RENAME` and `DROP CONTEXT` | contexts are data of the database, and are not made by accident |
| The schema | the same for all contexts; DDL for the administrator only | only the rows are separated |
| Keys | unique within a context; a lock on a key that matches rows in several contexts is refused | each party has its own keys, and a lock reaches one row |
| The index order | the stamp first; no second order | cheap in a leaf context, and the benchmark shows that the administrator's slow case does not need more |
| Context names | letters, digits, `_` and `-`, compared without regard to case, kept in lowercase | names that read the same are the same |
| Moving rows | `MOVE`, with write access to both contexts; only the administrator moves global rows | a client cannot reach rows that it cannot see |
| Shared tables | read downwards from where a row is stamped, written only at the exact level, keys unique within a system; the kind can be changed with `ALTER TABLE ... SET [NOT] SHARED` when the rules hold | base data is written at the top and read below, and a lookup is never ambiguous |
| Lists | `SHARED` or ordinary, like tables; a shared table needs shared lists | the same two kinds of data |
| Foreign keys | a parent in the same context (ordinary) or above it (shared); a cascade stays in the context; a foreign key to a shared table never cascades | a key means one row, and a delete never reaches another party's rows |
| Users and roles | none: the application in front decides who gets which token | security of users is the application's layer |

## 13. Not included

- Users, roles and passwords (section 1).
- A separate schema for each context: the tables, columns and indexes are the same for all contexts.
- Quotas or limits for each context: one context can use all the memory of the server.
- Reading in several contexts at once (`SET CONTEXT a, b`), for a join across two domains.
- Encrypting the data of a context with its own key.
- `DROP CONTEXT … CASCADE`, which would delete the rows too.
- A `MOVE` that takes the rows that refer to a row along with it.
- A second order of the key index (the key first), for sessions in very wide contexts (section 7).
- Registering clients by an issuer (for the clients of its own customers).
- A fuzz test of the second flight of a handshake (the client's certificate); the handshake itself is Mbed TLS.

## 14. Tests

1. **The model test.** `tests/test_contexts.c` runs a random workload of 1 500 statements (more with `SUNSET_CONTEXT_STEPS`
   and `SUNSET_CONTEXT_SEED`) of inserts, updates, deletes, selects, locks and moves, on an ordinary and a shared table, with 11
   clients, and compares every answer with a model.
2. **The leak test.** A context token tries a long list of statements (`SELECT *`, `COUNT`, `EXPLAIN`, `SHOW LOCKS`, wrong keys,
   duplicate keys, `LOCK` of keys that exist elsewhere, `SET CONTEXT` to paths outside the grants, to paths that do not exist,
   with odd case and spelling, `MOVE` to other contexts), and nothing in an answer or an error may depend on another context's
   data.
3. **Unit and statement tests** in `tests/test_contexts.c`: the grant rules of section 4.2, visibility of ordinary and shared
   tables, uniqueness (also for rows that one statement gives the same key), `MOVE`, locks, the catalog of contexts, old table
   files, restarts, permissions, `ROW_CONTEXT`, lists and foreign keys in contexts, joins, views and sub-queries in contexts;
   `test_stamp_index` (scans in a leaf, a domain, the administrator and a shared table, many contexts taking turns so that
   their row ids are mixed, a bulk `DELETE`, `MOVE`, and a restart that builds the index again); `tests/test_stampix.c` (random
   adds, removals and moves against a model, and bulk building).
4. **Tokens and clients.** `tests/test_tokens.c` (the store: the file, the hashes, damaged and mutated files, the client field,
   older versions), `tests/test_clients.c` (the register: names, adding and refusing, two stores of one file, expiry, damaged
   files), `test_client_certificate` in `tests/test_tls.c` (the certificate reaches the server, none, a server that does not
   ask, a key that does not fit, in TLS 1.3 and 1.2).
5. **The API.** `tests/test_api.c`, `tests/test_sessions.c` and `tests/test_serve.c`: tokens made, listed, revoked and expired;
   the ownership of sessions; `403` for everything that is for the administrator; the database of a token; the list of
   contexts; the lockout; the log fields; issuers (every rule broken on purpose, the file, the API, the commands, a front system
   over real connections); registered clients (the right certificate, another registered one, none, unknown, no TLS, the
   lockout, a client registered or removed meanwhile, expiry, `--require-client` from this computer and from elsewhere, an
   issuer naming a client); and over real connections a token revoked from the command line while a request waits for its
   lock, and certificates asked for only when needed (`tests/test_client.c`).
6. **The clients.** `tests/test_backend.c` (the prompt, `SET CONTEXT`, a session that is replaced after silence, with its context
   entered again and with a context that was dropped) and the browser test (the administrator and a read token, the dropdown
   and its groups, read only, locks that disable the dropdown, a typed `SET CONTEXT`, a context outside the grants, a token for
   one database, the lock rule and its button, and a session that is replaced).
7. **Fuzz and crash.** The fuzz test has the statements of contexts, also run by clients of contexts, and `fuzz_token_api`
   sends damaged requests to the token and context routes as the administrator, a client, an issuer, and revoked and wrong
   tokens, with a tied token and all sorts of certificates, and checks the rules that must always hold: a client token makes no
   tokens or contexts, an issuer opens no session and runs no statement, everything that an issuer makes is inside its ceiling,
   and a tied token never works without its client's certificate. `make crash-test` kills the server during `MOVE` and
   `CREATE CONTEXT`: every answered `CREATE CONTEXT` is still there and none that was not asked for, and the rows of a batch that
   was put in one context and moved to another are never lost or doubled; a batch that was answered as moved is all in the new
   context. A `MOVE` that was cut off may have moved only some of its rows, as a statement is not one write (the same holds for
   `UPDATE`): the guarantee is for what was answered.
8. **The benchmark** (`make bench-contexts`) with 1 000 contexts in one table: section 7.
