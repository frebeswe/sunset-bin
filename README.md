# sunset

Sunset is a small relational database management system written in C17. Databases are made and used with SQL, from a
command line or over HTTP from a server, and all data is kept in files on disk.

What sets Sunset apart:

- **One program.** The database, the shell, the server and the web console are one self-contained executable for Linux and Windows.
- **Contexts.** One database keeps the data of different parties apart (customers, tenants); a token says which contexts a client may see ([contexts](docs/contexts.md)).
- **No users or passwords, by design.** Tokens and contexts instead; the application in front decides who gets which.
- **Locks on single cells.** `LOCK` a value while someone edits it; waiting is queued and deadlocks are found.
- **Transactions chosen for each database:** off, optional or always, kept at cell level ([transactions](docs/transactions.md)).
- **A server in the same program.** HTTP and JSON, TLS, sessions and tokens; the shell finds a running server by itself ([remote access](docs/remote.md)).
- **Sunset Studio.** A web console built into the program, with a SQL editor, result pages and the definition of each table ([Studio](docs/studio.md)).
- **Clients for programming languages.** One file for Python, which reads many rows straight into NumPy arrays ([clients](docs/clients.md)).
- **SQL with the modern parts:** joins, grouping, sub-queries, `UNION`, `WITH` and `WITH RECURSIVE`, writable views, `CASE` and `CAST` ([joins](docs/joins.md), [sub-queries](docs/subqueries.md), [views](docs/views.md)).
- **Values the database makes:** `NOW`, `GUID`, `IDENTITY` and `SEQUENCE` as defaults, with dates and intervals ([values](docs/values.md)).
- **Lookup lists and foreign keys** with cascade delete ([lists and foreign keys](docs/lists-and-foreign-keys.md)).
- **Plain files, safe against crashes.** Files are replaced atomically, and the server is tested by killing it in the middle of writes ([storage](docs/storage.md)).
- **Fast on many cores.** Long queries run on reader threads and large scans are divided among idle threads ([parallel readers](docs/parallel-readers.md)).
- **Output as** table, CSV, JSON, JSON Lines, YAML or XML.
- **Help built in:** `help` with examples, Tab completion that knows the SQL grammar, and a demo database (`sunset --demo`).
- **An in-memory database.** All of a database is held in RAM while it is open: reads never wait for the disk, and the data has to fit in memory, with a limit you can set (a table of a million rows with ten columns and two indexes takes about 330 MB; the whole story is in the README of the source, under "An in-memory database").
- **Free software:** AGPL-3.0 or later.

This repository holds the programs, ready to run, and the documentation. Nothing has to be installed or built: one file is
the whole program.

| Path | What it is |
|---|---|
| `linux/sunset` | the program for Linux (64-bit x86) |
| `windows/sunset.exe` | the program for Windows (64-bit) |
| `docs/` | the design documents; start with [docs/README.md](docs/README.md), and open [docs/help.html](docs/help.html) in a browser for a guide with examples |
| `VERSION` | which version and build the programs are, and which glibc the Linux program needs |
| `SHA256SUMS` | the checksums of the two programs: `sha256sum -c SHA256SUMS` (Linux) |
| `LICENSE` | the GNU Affero General Public License, version 3, which the programs are under (or any later version, at your option) |
| `LICENSE-mbedtls` | the licence of Mbed TLS, which is built into the programs |
| `LICENSE-mingw-w64` | the notices of the MinGW-w64 runtime, which is linked into `windows/sunset.exe` |

## Run it

**Linux.** The program needs a glibc that is as new as the one it was built with; `VERSION` says which. Run it from where
it is, or copy it to a directory on your `PATH`:

```
./linux/sunset
```

If the file has lost its permission to run (it happens when a file is downloaded as a zip), `chmod +x linux/sunset` gives it
back.

**Windows.** In PowerShell or the command prompt:

```
windows\sunset.exe
```

Copy `sunset.exe` to a directory that is on your `PATH` to run it as `sunset` anywhere.

`sunset --version` shows the version and the build.

## First steps

```
sunset --demo
sunset demo
```

`sunset --demo` makes a database called `demo`, with rows in it, and stops. `sunset demo` opens it at a prompt where you
write SQL; end each statement with `;`, and type `quit` to leave. To start with an empty database instead:

```
create database shop;
use shop
create table product (id int primary key, name text, price real);
insert into product values (1, 'Apple', 9.5), (2, 'Pear', 2.0);
select * from product;
```

`help` at the prompt lists what can be typed, and `help rows` or `help join` shows the statements of a topic.

The data is kept in the directory `~/.sunset` (`%USERPROFILE%\.sunset` on Windows). `-d DIR` or the environment variable
`SUNSET_DATA` chooses another one. Only one program at a time can have a data directory.

## As a server

```
sunset token
sunset serve
```

`sunset token` shows the token that clients need, which is made the first time it is asked for. `sunset serve` listens on
`127.0.0.1:8080`, so only this computer can reach it. Open `http://127.0.0.1:8080/` in a browser to get Sunset Studio, and
paste the token to log in. A plain `sunset` on the same computer connects to the server by itself.

To reach the server from another computer it needs a certificate and an address to listen on:

```
sunset cert init --name db.example.org
sunset serve --listen 0.0.0.0:8443
```

`sunset cert init` makes a certificate for the host names that are given with `--name` and prints its fingerprint. A client
then connects with

```
sunset --connect https://db.example.org:8443 --fingerprint sha256:... shop
```

with the token in `$SUNSET_TOKEN` (or `--token-file FILE`). `sunset --help` and `sunset serve --help` list every option, and
the documents in `docs/` say how it works, starting with [docs/remote.md](docs/remote.md).

## License and source

License: AGPL-3.0  
Copyright (C) 2026 Fredrik Berglund

Sunset is free software under the [GNU Affero General Public License, version 3](LICENSE), or (at your option) any later
version. The source code of the programs
in this repository is at https://github.com/frebeswe/sunset, and `VERSION` names the commit that they were built from, so the source of exactly
these programs is that commit. The programs contain Mbed TLS, whose licence is in [LICENSE-mbedtls](LICENSE-mbedtls), and
`windows/sunset.exe` the MinGW-w64 runtime, whose notices are in [LICENSE-mingw-w64](LICENSE-mingw-w64).
