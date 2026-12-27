# Storage and recovery

This document describes how Sunset keeps a database on disk: the data directory and what is in it, how a database is
defined by its text files, the table file and the index file, what a statement writes and when it is synced, how the
schema is changed without ever leaving a half-changed database, what is done when a database is opened and closed, and what
a crash can leave behind and how it is repaired. It ends with the decisions, what was left out and how it is tested. The
journal that makes a transaction lasting is described in `docs/transactions.md`, the memory limit in `docs/remote.md`
(section 5.9), the structure of an index in memory in `docs/planner.md`, and the files of tokens and clients in
`docs/contexts.md`.

## 1. Purpose and scope

A database is held **in memory** while it is open: every row of every table, and every index. The files are what survives. (The
rows of a stored table are kept packed, one block of memory for the values of a row, and an index keeps the texts of its keys once:
`src/rowpack.c` and `src/strpool.c`. On a table of a million rows with ten columns and two indexes that is 330 MB, where the
values as plain `Value`s with an allocation for each text took 575 MB.) A table can instead keep its rows in its file, which
is mapped into memory (`docs/disk-rows.md`): its indexes, its contexts and the list of its rows are in files too (`docs/disk-rowlist.md`). The design follows from
that:

- **Nothing that was answered is lost.** A statement that changes rows is written to its table file and synced before it is
  answered. A server that is killed (`kill -9`, the task manager) loses nothing that a client was told had worked.
- **A crash is repaired, not feared.** When a data directory is opened again, a half-written record at the end of a file is cut
  off, an index that does not match its table is built again, and a change that was being made to the schema is either all there
  or not there at all.
- **A database is its text files.** The catalog, the contexts, the lists and the views are plain text that a person can read,
  copy and write by hand. The table files only hold rows, and the index files are a cache. A directory of text files opens as the
  same database without data.
- **Simple files.** A table file is appended to and only ever changed by marking a record dead; the file is compacted when it is
  closed. There is no write-ahead log for single statements (a transaction has its own journal), no pages and no buffer cache.
- **One process owns a data directory.** Inside it, changes run one at a time.

The format of the files is little endian throughout. A database can hold as much as fits in memory, which is the main limit
(README, "Limitations"; `memory-limit` in `docs/remote.md`, section 5.9).

## 2. The data directory

```
<data directory>/
├── sunset.lock          # the lock of the directory; holds the pid of the process that owns it
├── token                # the administrator token (docs/remote.md)
├── tokens, clients      # context tokens and registered clients (docs/contexts.md)
├── server.conf          # the settings of the server (docs/remote.md, section 5.5)
├── server.json          # where a running server listens (docs/remote.md, section 9.2)
├── tls/                 # the certificate and key of the server
├── history, settings    # the shell's history and settings (not part of any database)
└── <database>/
    ├── catalog          # text (or the binary form, section 3.4): the tables, columns, keys, indexes and foreign keys
    ├── contexts         # text (or binary): the contexts of the database (only if it has any)
    ├── lists            # text: the lookup lists (only if it has any)
    ├── views            # text: the views (only if it has any)
    ├── journal          # a transaction that was being made lasting (only after a crash)
    ├── <table>.tbl      # the rows of a table (binary); the name is the table's, or another (section 3.4)
    ├── <index>.idx      # an index (binary, a cache); the name is the index's, or another
    ├── <table>.ctx      # the index of the contexts of a table on disk (a cache; docs/disk-contexts.md)
    └── <table>.rows     # the list of the rows of a table on disk (a cache; docs/disk-rowlist.md)
```

- **Names are checked.** The name of a database, a table and an index is `a-z`, `0-9` and `_`, so an SQL statement cannot make a
  path that leaves the directory of the database.
- **The lock.** `sunset.lock` is locked with `fcntl(F_SETLK)` on POSIX and, on Windows, by opening it with no sharing at all (a
  second open fails with a sharing violation); on POSIX the process that holds it writes its pid in it. A second process on the same directory is told that it is already in use (a local `sunset` then connects
  to the server that has it: `docs/remote.md`, section 9.2). The operating system releases the lock when the process ends, also
  after a crash, so there is no stale lock to remove. Do not point `-d` at a directory that another operating system also opens
  (a Windows program on `\\wsl$\...`): the lock is not reliable between the two.
- **`SHOW STORAGE` tells what the files take.** For the selected database, or for each database of the directory (open or not)
  when none is selected, it adds up the sizes of the files: `total_mb` is every file in the directory of the database, and
  `tables_mb` (`.tbl`), `catalog_b`, `contexts_b` (bytes), `indexes_mb` (`.idx`) and `archive_mb` (the segments of the archives) are the parts, with the whole blocks that the
  file system has given each (`_blk`, of `block_size` bytes). The index files are written when the database is closed
  (section 5), so for an open database the indexes are what the last closing left. `SHOW MEMORY` is the RAM, and this is the disk.
- **All the files that are replaced are replaced the same way** (section 6.2).

## 3. A database is its text files

`catalog` and `contexts` define a database completely: the tables, columns, keys, indexes, foreign keys, shared
tables, lookup lists with their values and views, and the level of transactions are in the catalog, and the contexts in `contexts`.
The `.tbl` files only hold the rows. So a directory with
just the text files, copied from another database or written by hand, opens as the same database **without data**:

- a table that the catalog names and that has no `.tbl` file starts empty (its file is made), and `sunset` says so once when the
  database is opened ("3 tables had no data file and start empty (customer, job, country)"). A table file that is missing from a
  database that has data is also made empty, with the same message: it is worth looking at if it was not expected;
- an index without a file is built from the rows;
- a catalog may leave out the index of the primary key and `notnull` on key columns: a column marked `pk` is a key column, so
  `pk_<table>` is made on the key columns in the order of the table, and the columns cannot be NULL. A key in another order than
  the table is written with its own `index pk_<table> ...` line;
- `contexts` may be left out. A column that uses a list that the catalog does not have is refused when a row is written.

This is the way to move a schema: copy `catalog` and `contexts` into `<data directory>/<database>/` and start
`sunset`. The demo database is built into the program this way (`CREATE DATABASE name FROM DEMO`): its text files are embedded,
written, and opened (README, "A demo database").

### 3.1 The catalog

Line-based text. The first line is `sunset-catalog 3`; after it come the level of transactions if it is not off, the settings of the
database and the lines that say where it comes from (section 3.5), then, for each table, its lines, then the lookup lists and then
the views:

```
sunset-catalog 3
transactions optional
created 2026-12-19T10:54:22Z
createdby token 4f2a (reports) from 10.0.0.5 with studio
table products
col id int pk notnull
col name text notnull default 'unnamed'
onupdate NOW
col price real
col stock int
col state char(20) notnull
list status
fk restrict part products id
index pk_products products id unique pk
index idx_price products price
index idx_name_price products name,price unique
lookup status value noblank text shared
item 0 0 0 NEW
item 0 0 0 DONE
view cheap SELECT id FROM products WHERE price < 10
```

- `table NAME [FILE]`: the table, and the name of its file without `.tbl` when that is not the name of the table (section 7). A
  line `shared` right after it makes the table shared (`docs/contexts.md`, section 8), and a line `storage disk` makes it a table
  that has its rows in its file (`docs/disk-rows.md`).
- `col NAME TYPE [pk] [notnull] [default TEXT]`: a column. The type is `int`, `real`, `text`, `date` or `char(n)`. `default` runs
  to the end of the line, which is the text of the default expression (README, "DEFAULT"). The flags are `pk` and `notnull`.
- `onupdate TEXT` after a `col`: the `ON UPDATE` rule of that column. `list NAME`: the lookup list of that column.
- `fk cascade|restrict COLS TABLE COLS`: a foreign key of the table, its columns and the columns that it refers to, in the same
  order (README, "Foreign keys").
- `index NAME TABLE COLS [unique] [pk] [file NAME]`: an index, its columns in the order of the key, separated by commas, and the
  name of its file without `.idx` when that is not the name of the index (section 3.4).
- `filenames anonymous` (after `transactions`, when there is one): the files that are made from now on get names of 16 random characters
  (section 3.4). Without the line they are named after the table and the index.
- `defaultstorage disk` (after `filenames`, when it has been set): the tables that are made get their rows on disk (`docs/disk-rows.md`,
  section 6); `ALTER DATABASE d SET STORAGE DISK | MEMORY` sets it and writes every table again.
- `archivemin N` (after `defaultstorage`, when it has been set): the least size in MB of a table for a rule of the archive to move rows from it (`docs/archiving.md`, section 7.2; 50 when there is no such line).
- `created TIME`, `createdby TEXT` and `createdfrom TEXT` (after `archivemin`, before the first table): when the database was made, by
  whom and from what (section 3.5). Each is there only when it is known.
- `lookup NAME value|position blank|noblank text|int|real [shared|ordinary]`: a lookup list (README, "Lookup lists"), and one line
  `item S D N VALUE` for each of its values in the order of their positions. The three numbers are the ids of the context of the
  value (all 0 for a value of every context), and the rest of the line, after one space, is the value as text with its spaces. A
  `lookup` line without a kind is a shared list, as every list was before there were ordinary lists. The word is `lookup` and not
  `list` because `list NAME` after a `col` line is already the list of a column.
- `view NAME TEXT`: a view, and the `SELECT` as it was written, with a backslash, a newline, a return and a tab written as `\\`,
  `\n`, `\r` and `\t` (`docs/views.md`, section 6). The text is parsed when the view is read, so a view that no longer parses is
  not valid, and the database still opens.

A sunset from before a kind of line stops at a catalog that has it, instead of reading it wrong: it cannot damage table files that
it does not understand. The catalog is read strictly: a bad line, an unknown type, a foreign key that does not have its tables and
key, or an empty file, stops the opening of that database with the name of the directory.

### 3.2 The contexts file

**`contexts`** (`sunset-contexts 1`): `next ID` and a line `context ID PARENT NAME` for each context (`docs/contexts.md`,
section 3). It is a file of its own because it is not the structure of the database: it names the places that the data is kept
apart in, as the rows and the values of lists are data. Both files are written the same way after every change (section 6.2). A
damaged `catalog` or `contexts` (a bad line, a name that is not a name, or the same name twice) stops the database from opening,
with the name of the file.

The values of a list name their contexts by id. A value of a context that `contexts` does not have (a catalog that was copied
without its contexts) is left out when the database is opened, and `sunset` says so once ("3 list values belong to contexts that do
not exist and are left out"). A context is written to `contexts` before a value can name it, and `DROP CONTEXT` is refused while
list values or rows are in it, so a crash cannot leave a value of a context that is not there.

### 3.3 Databases of the older layout

A database of catalog version 1 has the lists in a file `lists` (`sunset-lists 1`, a line `list NAME ...` for each list) and the
views in a file `views` (`sunset-views 1`, one line for each view: its name, a tab and the escaped text). Opening such a database
reads the two files, and writes the catalog again with the lists and the views in it (as version 3 since section 3.5). That write is the commit point:
the old files are removed after it, and a crash in between leaves a version-2 catalog with two files that nothing reads (they are
removed by the next write of the catalog). If the catalog cannot be written when the database is opened, the old files are kept and
it is tried again at the next opening (or the next start of the program, which does the same for the databases that nobody opens). A sunset from before version 2 stops at a catalog of version 2, as for every new kind of
line (section 3.1), so a database that has been opened by the new program is not opened by the old one.

### 3.4 File names and the form of the catalog

A directory of files that are named after the tables, with a catalog that anyone can read, says what the database holds before a
single file is opened. Two choices change that, for a database or for every database that is made, and each can be undone.

**The names of the files.** A table file is `<table>.tbl` and an index file `<index>.idx` unless the catalog says otherwise: the `table`
line has always been able to name the file (a renamed table keeps its file, section 7) and the `index` line now can too (`file NAME`).
So the names of the files are the catalog's and not the tables'. A name is lowercase letters, digits, `_` and `.`, not starting with a
dot and not `..` inside, at most 96 characters; that is what keeps it inside the directory of the database.

- `ALTER TABLE t RENAME FILE TO 'name'` and `ALTER INDEX i RENAME FILE TO 'name'` give one file the name that a person chooses.
  A name that another table (or index) uses, one that the table has already, and one that a file in the directory has (a file that
  nothing uses and that is not to be written over) are refused. For an index, the name of the index itself means that the file
  follows the name again.
- `ALTER DATABASE d SET FILE NAMES ANONYMOUS` gives every file a name of 16 random characters (`40a1c7e5b2d96f38`) and makes the files that are
  made later such names too: a new table, an index, the file that `ADD COLUMN` writes. The name has no ending, so a file does not say
  whether it holds a table or an index (the directory of a database that is to be encrypted later should not). Such a name is a
  digit and then 15 characters of 0-9 and a-f: a table and an index are named like an identifier, which does not start with a digit,
  so the name tells whether a file has been made anonymous, and so whether it has an ending (`file_name_is_anonymous`). The
  characters come from the random bytes of the system and are checked against every file name that the database uses and every file
  in the directory. What a file is, where the name does not say, is told by its first four bytes (`SNTB` for a table, `SIDX` for an
  index): `BACKUP` and `SHOW STORAGE` read them (an index is only a cache and is not copied). A database that was made anonymous by
  an earlier version has names of 8 digits and the endings: they are named files like any other, and the same statement gives them
  the new names.
- The same statement gives the catalog and the file of contexts names of that kind too, and `NAMED` gives back `catalog` and
  `contexts`. They are found by what they begin with: the catalog by the line `sunset-catalog 2`, the file of contexts by
  `sunset-contexts 1` (in the text form, or as the first word of the binary form, `binfmt_what`), among the files of the directory
  that have an anonymous name; a file called `catalog` or `contexts` is looked for first (`db_meta_path`). The catalog is written
  where it is, atomically, and then moved to the name it should have with one rename, so the directory has one catalog at any
  moment; a stop between the two leaves it under the old name, where it is found, and it is moved when the database is opened.
  Finding a database costs a look at the first bytes of its files while it has no file called `catalog`, so an open database is
  not looked for again at each statement. The journal of a commit (`journal`) is in the directory only while a COMMIT is made. `SET FILE NAMES NAMED` goes back: the files of the tables are named after
  the tables (`customer`, or `customer.1` if that is used), and the files of the indexes after the indexes.
- A table is moved to its new file the way `ADD COLUMN` moves it (section 7): the rows are written to a new file and synced, the
  catalog is replaced to point at it, and the old file is deleted. A stop at any moment leaves the table whole under one name or the
  other, at worst with a file that nothing uses. The cost is writing the table once and holding its rows in memory twice for the
  time (the memory limit is checked first). An index is a cache, so it only gets its name in the catalog, its old file is deleted,
  and it is saved under the new name when the database is closed.
- `SET FILE NAMES` goes through the tables one at a time, each safe by itself, and then the indexes with one write of the catalog. A
  stop or a failure half way leaves a database that works with some files named one way and some the other; the same statement
  goes on with the files that are left. It is refused while a transaction is open in the database or a session holds a lock in it,
  and it waits while the database is being copied by `BACKUP` (`docs/backup.md`). It says how many files were given new names.

**The form of the catalog.** `ALTER DATABASE d SET CATALOG FORMAT BINARY` writes `catalog` and `contexts` in a binary form, and `TEXT`
writes them as text again. The binary form is the same lines in a container (`src/binfmt.h`):

```
0x89 'S' 'N' 'B'   a byte that no text file begins with, and the name of the form
version            1 byte, 1
flags              1 byte; bit 0: the text does not end with a newline
length             4 bytes: the bytes of the lines
check              4 bytes: CRC-32 of the lines
the lines          for each line a code byte and then a length and the bytes of the rest of the line
```

The code is the place in a short list of the words that a line can start with (`table`, `col`, `index`, `lookup` ...) plus one, or 0 for
a line that starts with another word and is held whole. A reader that has the lines as text parses them as it always has: a
database does not know which form its files were in, except that it writes them in that form again. The check makes a file that is
cut off or changed a file that does not open, with its name, and not a catalog that says something else. The list of words only
grows, so an older file is read by every later version; a catalog that has a line that a program does not know is stopped at, as
before (section 3.1).

- A database is opened whatever the form of each of its two files is, so a copy of `catalog` as text into a database that has a binary
  catalog works, and the next write puts it in the form of the database. The form is a fact about the files and not a line in them:
  there is nothing in the catalog to say it.
- It is not encryption. The names of the tables and columns, the defaults and the views are in it as text, and the index files
  hold the values of their keys. It is for a directory that is not to be read by looking at it, and not for one that someone
  who has the files must not read. For that the disk must be encrypted. A binary catalog is also no longer something to write by hand
  (section 3): to copy a schema or edit it, `ALTER DATABASE ... SET CATALOG FORMAT TEXT` comes first.
- A database is backed up and restored as its files are, so a backup of a database with anonymous names and a binary catalog is one
  too, and `RESTORE` puts it back so (`docs/backup.md`).

**Defaults for new databases.** The settings `anonymous-files` and `binary-catalog` of `server.conf` (`docs/remote.md`, section
5.5; both yes or no, no by default) say how `CREATE DATABASE` makes a database, also from the demo. They are changed while the server
runs (`SET SERVER`), take effect for the next database, and change nothing that exists. The shell reads the same file for the data
directory that it opens.

### 3.5 Where a database comes from

A catalog of version 3 can say when its database was made, by whom, and from what, in three lines: `created` (a time in UTC, as
`2026-12-19T10:54:22Z`), `createdby` (a text) and `createdfrom` (a text). `SHOW DATABASES` has them as the columns `created`,
`created_by` and `created_from`, and Sunset Studio shows them under *Database info*.

- **Who.** What the session says: `admin`, or `token 4f2a (reports)` for a token with its name, then ` from 10.0.0.5` when the
  address is known and ` with studio` for the client; `queue` for the queue; `shell (fredrik)` for a statement of the shell, with the
  user of the operating system.
- **From what.** Empty for a database that `CREATE DATABASE` makes. `the demo` for `FROM DEMO`; `copy of shop` for `COPY DATABASE`
  (`copy of shop, without data` for `WITHOUT DATA`); `restored from the backup NAME` for `RESTORE`, and `, as the database shop`
  when it has another name than in the backup.
- **A copy and a restored database are new.** The files of a copy are the files of the original, but the catalog says that it was made
  when the copy was made, by the one who asked for it, from the original: the lines are changed in the text of the catalog, and
  nothing else of it. A rename (`ALTER DATABASE d RENAME TO e`) keeps the lines, as every other change of the database does.
- **Older databases.** A catalog of version 2 is written again as version 3 when the program starts (the first line is all that
  changes, and the database is not opened for it), and so is one of version 1: the lists and the views that are in files of their own are read into the catalog and the files go (section 3.3), and no table is loaded for it. Neither says: the columns are NULL, since the time cannot be known. Nothing else in it changes. As for
  every new kind of line (section 3.1) an older program stops at a catalog of version 3: **a database that the new program has
  opened is not opened by the old one**, so going back to an older program means going back to a backup that was made before.
  This is why the version of the program is 0.2.0, the first that writes catalog 3: the number is changed by hand when something
  breaks compatibility like this, and not at each build.
- **A text that cannot be one line.** A line break or another control character in the text is a space, and it is cut at 199 bytes (not in
  the middle of a character).

## 4. The table file

A heap file: a header, then records in the order in which they were added.

```
header (12 bytes): "SNTB"  u32 version (= 2, or 3 for a table on disk)  u32 number of columns
record:            u8 live (1) / dead (0)
                   u32 length of the payload
                   payload: u64 rowid, u32 system, u32 domain, u32 namespace (the stamp of the row:
                            ids of its context, 0 for none), then one value for each column
value:             u8 tag  0 = NULL
                           1 = INT   + i64 (8 bytes)
                           2 = REAL  + f64 (8 bytes, the bits)
                           3 = TEXT  + u32 length + bytes (UTF-8, no terminating NUL; in a file of
                                       version 3 one NUL byte follows, which the length does not count)
                           4 = DATE  + i64 microseconds since 1970-01-01T00:00:00Z (8 bytes)
```

- **A row has an id that is never reused.** Row ids count up from the highest one that is in the file; they are what locks name
  (`docs/remote.md`, section 4.1), what an index points at, and what keeps a row where it is in memory (`docs/planner.md`,
  section 3.4). The stamp is the context of the row (`docs/contexts.md`, section 2.2); a file of version 1, from before contexts,
  has no stamp in its records, is read as "all rows global" and is written again as version 2 when the database is opened.
- **`INSERT`** appends records at the end of the file with the next free row ids. All the rows of a statement are appended in one
  write.
- **`DELETE`** sets the first byte of each record to 0, in place. The marks of a statement are put in order of the file and
  written together: where 32 or more records of one 64 KB block are marked, the block is read, changed and written again; the
  other marks are written one by one (a mark of its own costs a seek and a write, about 1.3 µs, which was 130 ms of a delete of a
  hundred thousand rows). The same is done for the old records of an `UPDATE` and for the records marked at `COMMIT`.
- **`UPDATE`** appends a new record with the same row id and marks the old one dead. The new records of a statement are written in
  one write, then the old ones are marked dead.
- **Dead records stay** in the file until it is compacted. The number of rows, the number of dead records and the size of the file
  are what an index file is checked against (section 5).
- **Compaction.** When a database is closed, a table whose file has at least a quarter of its records dead is rewritten without
  them, to a new file that replaces the old one atomically (section 6.2). A load of a version 1 file does the same, to write it as
  version 2.

So while a database is open, a table file only grows at its end, and the one change to bytes already written is that "live" byte.
A backup of a running server rests on both (`docs/backup.md`, section 3): a change to this format or to how it is written has to
keep them, or change how a backup is made.

**Loading.** The whole file is read into memory when the database is opened, one record at a time (the file itself is never in
memory beside the rows: a table file of 2 GB would otherwise take 2 GB more while it is read, and an index file is put into its
blocks as it is read, not collected first), and the rows are sorted by row id (an
update puts the new record last, so file order is not row id order). Each row remembers where its record is in the file, which is
what makes a delete or an update able to mark the old record dead without searching. Two things in a file are repaired by the load:

- **A torn last record.** If the last record is incomplete (its length goes past the end of the file, or the header is cut), the
  file is cut off at the end of the last whole record. Records that are complete are never touched.
- **The same row id twice.** A crash between "write the new record" and "mark the old one dead" in an `UPDATE` leaves two live
  records with one id. The newest, the one that is later in the file, wins, and the other is marked dead.

A record that is whole but wrong (an unknown tag, a payload that is not the sum of its values, a table with another number of
columns than the catalog) is not repaired: the file is corrupt, and the database does not open, with the name of the file and the
offset.

## 5. The index file

An index is a sorted list of entries in memory (`docs/planner.md`, section 3), and the file is **only a cache** of it:

```
header:  "SIDX"  u32 version (= 3)  u32 number of columns of the index
         u64 size of the table file   ┐
         u64 number of live rows      ├─ the stamp of the table that the index describes
         u64 number of dead records   ┘
         u64 number of entries
entries: u32 system, u32 domain, u32 namespace (the context of the row),
         one value for each column of the key (the encoding of section 4), u64 row id
         -- sorted by (context, key, row id)
```

- **It is saved when the database is closed**, if anything changed in it, and loaded when the database is opened.
- **It is trusted only if it matches.** When an index file is loaded, its stamp must be the stamp of the table file as it is now
  (the size of the file, the live rows and the dead records), and its entries must be in order. Otherwise the file is thrown away
  and the index is built from the rows (`table_rebuild_index`): sorted, and checked for duplicates when it is unique. So after a
  crash, or when an index file is missing, old, damaged or from an older version of the format, the index is built again, and no
  data is lost. An index file can be deleted at any time.
- **A statement never leaves a trusted file behind.** Every change to a table changes its stamp, so an index file that was written
  before is no longer trusted. This is why an index file written at close is enough, and nothing has to be written to it while
  statements run: an index that has not been saved since a change is simply built again after a crash.

Building an index costs a sort of the rows, so a very large table with several indexes opens more slowly after a crash than after a
clean close.

**The index file of a table on disk** is another file under the same name, of version 4 (`docs/disk-indexes.md`): the blocks of the
index in memory, in a file that is mapped and changed in place, so that the entries are not in memory. It is a cache in the same way: a
header says whether it was closed after the last change and with which stamp of the table file, and a file that was not closed, or
whose stamp is not the table's, or that is of the other version, is built again. A table in memory has an index file of version 3
as above, and a table on disk one of version 4; `SET STORAGE` writes each in the form that the table gets.

## 6. Writing

### 6.1 A statement that changes rows

1. The statement is checked and its new rows are made, in memory, before anything is written: the types, the keys, the foreign keys,
   the lists, the memory limit. A statement that fails changes nothing, on disk or in memory.
2. The records are written to the end of the table file in one write, and the old records of an update or delete are marked dead
   (section 4).
3. The indexes are brought up to date in memory.
4. **The file is synced** (`fsync`) before the statement is answered. With group commit (`group-commit-ms`, `docs/remote.md`,
   section 5.6) the sync is left for the end of a short window, shared by every statement in it, and the answers wait; nothing is
   answered that is not on disk.

A single statement that changes many rows is **not one write**: a crash in the middle of an `UPDATE` of a thousand rows may leave
some of them changed. What is guaranteed is what was answered. A group of statements that must be all or nothing is a transaction
(`docs/transactions.md`), which writes its changes to a journal that is either there whole or not at all.

### 6.2 Replacing a whole file

The catalog, the contexts file, the files of tokens and clients, a compacted table file, a new table file after `ALTER TABLE`, and
an index file are written in one way (`fs_write_atomic`): the new contents are written to `<file>.tmp`, flushed and synced, and the
file is renamed over the old one (`rename` on POSIX; `MoveFileEx` with `MOVEFILE_REPLACE_EXISTING` and `MOVEFILE_WRITE_THROUGH` on
Windows). A reader, or a crash, finds the old file or the new file, never a mixture. A table file is closed while it is replaced,
since Windows cannot replace an open file, and is opened again afterwards, also when writing failed.

The directory itself is not synced after the rename. A power cut at the worst moment can therefore lose the rename, which leaves the
old file in place, still a whole file. A power cut cannot be tested here, and the guarantee about it is only as good as the disk's
promise to keep what it has been told to sync.

## 7. Changing the schema

The **catalog is the commit point** of every change to the schema: the change is made so that a crash before the catalog is
replaced leaves the old database, and a crash after leaves the new one. Anything that is left over is a file that nothing refers to.

- **`CREATE TABLE`**: the table file is written, then the catalog. A crash in between leaves a file that nothing uses.
- **`DROP TABLE`**: the catalog is written without the table, then its files are removed. A crash in between leaves files that
  nothing uses. A table that a foreign key refers to is not dropped.
- **`CREATE INDEX`**: the index is built from the rows (a unique index that finds a duplicate is refused), then the catalog is
  written. The index file is written when the database is closed.
- **`ADD COLUMN`, `DROP COLUMN`, `MOVE COLUMN`**: the columns of a table change place or number, so a **new table file** is written
  (`<table>.1.tbl`, or the next name that no table uses) and synced, then the catalog is replaced to point at it, then the old file is
  deleted. In memory the new rows and file are swapped in first and swapped back if the catalog cannot be written (`TableAlter` in
  `src/table.c`), so a failed change leaves the table as it was. The indexes name their columns by number, so they are renumbered at
  the swap, and are saved again when the database is closed.
- **`RENAME FILE`, and `SET FILE NAMES`** for a table: the rows are written to a new file, then the catalog is replaced, then the old
  file is deleted, as for a change of the columns, but the columns stay (section 3.4).
- **Changes that touch only the catalog**: renaming a table (the file keeps its name, which is why a `table` line can name a file),
  renaming a column, an index or a list (the list, the values and the columns that use it are one write), creating, changing and
  dropping lists and views, `ADD PRIMARY KEY`, `DROP PRIMARY KEY`, `SET NOT NULL`, `DROP NOT NULL`, adding and dropping a foreign
  key, `SET SHARED` and `SET NOT SHARED`, a list for a column, and the level of transactions. The rows are not rewritten.
- **`ALTER DATABASE ... RENAME TO`**: the database is closed (its files written), its directory is renamed, and it is opened again.
  The tokens that are tied to it follow the new name (`docs/contexts.md`, section 4.1).
- **`DROP DATABASE`**: the database is closed and its directory removed.

A change to the schema waits for the locks that it would break (`docs/remote.md`, section 4.3) and is refused while a transaction is
open in the database (`docs/transactions.md`, section 3).

## 8. Opening and closing a database

**Opening** (`db_open`), in this order:

1. A transaction that a crash cut off is finished: if a `journal` is there it is written to the table files again, and removed
   (`docs/transactions.md`, section 5.2). Writing it twice is harmless.
2. The catalog is read, and the keys that a hand-written catalog left out are completed.
3. Every foreign key is checked to have its tables and key.
4. `contexts` is read (and, for a catalog of version 1, the files `lists` and `views`, section 3.3); the values of lists that name a
   context that is not there are left out.
5. For each table: its file is loaded (and repaired, section 4), or made if it is missing; then each of its indexes is loaded from
   its file, or built when the file does not match.
6. The tables are made ready for reading by several threads (`docs/parallel-readers.md`, section 3.5).

A database is opened when a statement first names it, and stays open. A server holds all that it has been asked for.

**Closing** (`db_close`), for each table: the file is compacted if a quarter of it is dead, synced, and the index files that changed
are saved. A database is closed by `USE` of another database (in the shell, which has one open database), by `DROP DATABASE`, by
`ALTER DATABASE ... RENAME TO`, and when the server or the shell stops. A server that is killed does not close its databases, which is
what sections 4 and 5 repair.

## 9. What a crash can leave

| The process is killed ... | What is on disk | What opening does |
|---|---|---|
| while a record is being appended | a last record that is cut off | cuts the file at the end of the last whole record |
| between the new record and the marking of the old one in an `UPDATE` | two live records with one row id | the later wins; the other is marked dead |
| in the middle of marking many records dead | some old records dead, some not (a statement is not one write) | the same rule, row by row |
| after writing, before the sync | records that may or may not be on disk | nothing was answered for them, so either is right |
| while a file is being replaced | the old file, and a `.tmp` file | the old file is used; the `.tmp` is overwritten by the next change |
| between a new table file and the catalog | the old catalog, and a file that nothing uses | the old table; the unused file is overwritten by the next change |
| between the catalog and the removal of the old file | the new catalog, and an old file that nothing uses | the new table; the old file stays until it is overwritten |
| while an index file would be saved (or before it) | an index file that does not match | the index is built from the rows |
| while a transaction is made lasting | a `journal`, or none | a journal is written to the tables again; none means the transaction never counted |

`make crash-test` kills a server with SIGKILL twelve times in the middle of writes from several clients and checks the result after
each restart (section 12).

## 10. Decisions

| Question | Decision | Why |
|---|---|---|
| Where the data lives | all of it in memory while a database is open; the files are the durable form | reads need no I/O and no cache; the memory limit makes the size of the data explicit |
| How a row is held in memory | the values of a row of a stored table are one packed block (a type and 8 bytes for each column, and the texts after them); a table that a statement makes keeps its rows as arrays of values | 363 bytes a row became 235 on a table of ten columns, and a scan reads next to nothing that it does not need; the code outside table.c reads a row through `row_get` and `row_vals`, so the layout is table.c's own |
| How an index holds its keys | the key values follow the entry in the same block, and the texts of the keys are kept once in each index (a column whose texts are mostly new is not shared) | an entry with one INT is 40 bytes and not 72, and a million entries with the same few texts cost no text at all |
| How rows are stored | a heap file: records appended, a record killed by clearing one byte, compaction at close | writing is one append; no page structure; recovery is one pass |
| When a statement is answered | after its table file is synced; with group commit, after the sync that the window shares | nothing that was answered can be lost |
| What defines a database | its two text files, `catalog` (the structure, with lists and views) and `contexts`; the table files hold only rows; the index files are a cache | a schema can be copied, read and written by hand, and an index can never be wrong in a way that matters |
| How an index file is trusted | by the size, live rows and dead records of the table file, and its own order | any change to the table makes it stale, so stale files are never used |
| When index files are written | when the database is closed | nothing has to be written while statements run |
| How files are replaced | a temporary file, synced, renamed over the old one | a reader or a crash finds a whole old or a whole new file |
| What a file is called | what the catalog says: the name of the table or index, or another name that a person gives or that the system makes up (16 random characters, no ending; also for the catalog and the contexts) | the name of a file is not the name of a table, so a directory need not say what it holds |
| How a file gets another name | a table: written to the new file, then the catalog, then the old file deleted; an index: only the catalog (and a new file at close) | the same safe order as a change of the columns, so a stop leaves the table whole; an index can be built again |
| How a catalog is hidden | the same lines in a container with a check, not encryption | a reader that parses lines needs no second parser, the check finds damage, and the binary form can be undone without loss; encryption is the disk's work |
| Where the defaults for new databases live | two yes/no settings of `server.conf`, and the form of a database is in its own files | a setting says how a database starts and not what it is; the databases that exist are changed one at a time, by a statement |
| Where a database says who made it | three lines of the catalog (version 3), written when it is made, copied or restored | the catalog is the one file that is the database; a copy of the files must not pass for the original, so its lines are written again; a database from before is NULL and not a guess |
| Where lists and views are kept | in the catalog, not in files of their own | one file to copy and one write for a change that touches a list and a column, so a crash cannot leave them apart |
| The commit point of a schema change | the replacing of the catalog | a crash leaves the old or the new database, and at most a file that nothing uses |
| A statement that changes many rows | not one write; a crash may leave some changed | making it atomic needs a log of every change; a transaction has one when it is wanted |
| A row that has two live records | the later one wins | the only way it can happen is the crash between an update's two writes |
| Corrupt records that are whole | not repaired; the database does not open | guessing at damaged data would hide damage |
| Who may use a directory | one process, by a lock that the operating system releases | no stale locks after a crash |

## 11. Not included

- A write-ahead log or a page cache for single statements, and so a statement that changes many rows is not all or nothing after a
  crash (a transaction is).
- Syncing the directory after a rename.
- Encrypting the files, or checksums on records (a record that is whole but changed is not noticed). The binary form of the catalog is
  not encryption (section 3.4).
- Giving the files another name without writing a table again (a hard link or a rename, which a crash can leave half done).
- Names of files that are chosen for a whole database in another way than 16 random characters.
- Hiding the journal of a transaction that is being committed (`journal`): it is in the directory for the moment of a COMMIT only.
- Databases larger than memory beyond what a table on disk gives: the catalog, the contexts, the lists, the views and the queue are
  in memory (`docs/disk-rowlist.md`, section 1).
- Compaction while the database is open, or by statement; it happens when a database is closed.
- Saving an index file as the data changes.

## 12. Tests

- `test_persistence` (in `tests/test_engine.c`) checks that data survives a shutdown, that many updates leave dead records that the
  shutdown compacts away (the file is more than five times smaller), that a unique index still refuses duplicates after a restart, and
  that index files that do not match the table, or are from an older version, are ignored and rebuilt. `test_database_from_files`
  opens a database that has only its text files, with a catalog that leaves out the keys, and checks the notice about tables without
  files; `test_catalog_holds_lists_and_views` checks that lists and views are in the catalog, that a rename of a list is one write and that a database of the older layout is read and written as one catalog; `tests/test_contexts.c` checks rows, keys and indexes after restarts in contexts, including the old table file of version 1.
- `tests/test_binfmt.c` checks that text goes into the binary form and back as it was (empty, no final newline, lines that only look
  like a word, bytes that are not ASCII), that a file that is cut at any place or changed in any byte is refused, and files in both forms.
  `tests/test_filenames.c` checks `RENAME FILE` for a table and an index (the names that are refused, that a rename of the table or the
  index keeps the file, a restart), `SET FILE NAMES ANONYMOUS` and `NAMED` (the files that are on disk after a close, what is made later,
  a restart, the file that a person named), `SET CATALOG FORMAT` with contexts, lists, views and the level of transactions, a catalog that
  is damaged, a database that is not open, and what a database that is made gets from the settings, also the demo. `tests/test_backup.c`
  backs up and restores such a database and `tests/test_queue.c` runs the queue of one; `tests/test_serve.c` changes the settings.
- `test_database_origin` (in `tests/test_engine.c`) checks the lines that a database gets from a session with a token, a copy without rows, a catalog of version 2 that is written as version 3 without them, and one that has them and keeps them; `test_catalog_holds_lists_and_views` checks that a catalog of version 1, with its files of lists and views, is version 3 after a start in which no database was opened; `tests/test_copy.c` and `tests/test_backup.c` check that a copy and a restored database say what they are.
- `tests/test_diskrows.c` and `tests/test_rowfile.c` test the tables on disk (`docs/disk-rows.md`, section 11).
- `tests/test_index.c` tests the index in memory and its file: random changes against a model, a bulk build and a save and load
  (`test_bulk_and_file`), duplicates, and the order of row ids.
- `tests/test_transactions.c` has a process that dies right after its journal is written, and checks that opening finishes it.
- `make crash-test` (`tests/crash/crash_test.py`) kills a server with SIGKILL at a random moment, twelve times, while six clients
  insert rows, add to counters, and make, fill and drop tables; after each restart every answered row must be there, no row that was
  not sent, every counter between what was answered and that plus the one request each client had on its way, every table readable and
  no locks left. Further runs kill a server that moves rows between contexts with `MOVE`, one that makes contexts, one that moves money
  between accounts in transactions, and servers with I/O threads, group commit and read threads, and one in which the tables that are checked keep their rows on disk.
- The fuzz test (`make test`, `make fuzz`) damages input to the SQL parser and engine and checks that the files still load after a run.
