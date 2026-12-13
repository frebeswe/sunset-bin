# Encryption of the data at rest

This document looks at encrypting the files of a database: what is on disk and would be protected, how the files could be
encrypted without breaking what the engine and `BACKUP` rely on, what it would cost in time and space (measured), how the key
could be handled, and what is left open. It is an investigation: nothing described here is built, and the questions in section 9
are not decided. The files that would be encrypted are described in `docs/storage.md`, the backup in `docs/backup.md`, the
journal in `docs/transactions.md`, and the file names and the binary catalog that were made with this in mind in
`docs/storage.md`, section 3.4.

## 1. Purpose and scope

A database is held in memory while it is open and the files are what survives (`docs/storage.md`, section 1). Encryption at rest
would make those files unreadable to anyone who has the files but not the key: a disk that is taken, a copy of the data directory,
a backup that has been moved to another computer.

What it does **not** protect, whatever is chosen:

- The memory of the running server. The key and the rows are in RAM while a database is open. Anyone who can read the memory of the
  process, its swap file or a core dump has both. A server that is running on a computer that is taken over is not protected by
  encrypted files.
- The connection. That is TLS already (`docs/remote.md`).
- Statements and results that a client keeps, such as the history of the shell (`history` in the data directory holds the SQL
  text that was typed, with its values).

What it can leak even when every file is encrypted (section 4.4): the size of each file, the number of rows, the length of each
row, which rows are deleted, and when files change.

## 2. What is on disk

A directory of a database and the data directory (`docs/storage.md`, section 2):

| File | Holds | Would be encrypted |
|---|---|---|
| `<table>.tbl` (or an anonymous name) | every row | yes |
| `<index>.idx` | the values of the keys of an index (a cache) | yes, or not written (the index is built from the rows when the database is opened) |
| `catalog`, `contexts` | the names of tables, columns, indexes, the defaults, the views and the lists | yes: the binary form is already a container with a length and a check (`docs/storage.md`, section 3.4) |
| `journal` | the rows of a COMMIT that is being made lasting (only until it is done, or after a crash) | yes |
| a backup | the same files as the database | follows from the files; nothing extra is made |
| `history` (the shell) | the SQL that was typed | not covered here |
| `token`, `tokens`, `clients`, `tls/` | the administrator token, the hashes of context tokens, the key of the server certificate | not covered here: they are the secrets of the server, and a key file that lies beside them protects nothing |

The anonymous file names and the binary catalog (`SET FILE NAMES ANONYMOUS`, `SET CATALOG FORMAT BINARY`) were made so that a
directory does not say which file is a table or an index, which is what a later encryption needs: after it the directory of a
database is a set of files with random names and no readable content.

## 3. The ideas that make it simple

Three properties of the storage keep the work small:

- **Every row is held in memory.** Only the loading when a database is opened, the appends of statements, and the writes at close
  touch the files. A `SELECT` never does. So encryption costs time at opening and at writing, and nothing at all for queries.
- **A table file is a log that is appended to.** A record is never rewritten, except for the one byte that marks it dead, and the
  file is only rewritten as a whole when it is compacted at close (section 4 of `docs/storage.md`).
- **An index file is a cache.** It can be thrown away, so it may be encrypted as a whole when it is saved and loaded, or not saved.

## 4. The table file

### 4.1 One authenticated frame for each record

The record keeps its first five bytes as they are and its payload is replaced by a sealed payload:

```
record:   u8 live (1) / dead (0)       in the clear, as now
          u32 length                    in the clear: the length of what follows
          nonce (12 bytes)
          ciphertext (the payload of section 4 of docs/storage.md, as long as it was)
          tag (16 bytes)
```

- **What this keeps.** Appending is still one write at the end, marking a record dead is still one byte written in place, a record
  is still found by its offset (which each row remembers), and a torn last record is still seen by its length and cut off. A backup
  that copies a table file while the server runs (`docs/backup.md`, section 3) copies bytes that are as valid as before, and it
  does not need the key.
- **What it costs in size.** 28 bytes a record (nonce and tag). On the test table below (about 130 bytes a row) that is about 20 %
  more disk. It does not change the memory that the rows take.
- **The live byte is not authenticated.** It is the one byte that changes in place, so it cannot be inside a tag that was made
  when the record was written. Someone who can write the file could make a deleted row live again or the other way. The record
  itself cannot be changed without the tag failing. Binding the mark to the record would need a second structure (a signed list of
  deleted rows), which changes how a backup is made; it is left out (section 8).
- **The header carries the key check.** The file begins with `SNTB`, a version, a flag that says it is sealed, the id of the key
  and a short value that is made with the key, so a wrong key is told apart from a damaged file (section 6).
- **A record that fails its tag** is not repaired: the file is corrupt, as for a record that is whole and wrong (`docs/storage.md`,
  section 4). It is told apart from a torn last record by its length, as now.

### 4.2 The nonce

A nonce must never be used twice with the same key for different texts, and it is the one thing here that is easy to get wrong.

- **It cannot come from the offset.** When a torn last record is cut off, the next record is written at the same offset with other
  content. The same nonce with two texts reveals both.
- **Chosen: a random nonce for each record,** stored with the record, under a key that is made for that file (section 6.1) so that
  the number of records that share a key is the number of records of one file. For 12 random bytes the chance of a repeat stays far
  below any limit for a table of billions of records. A counter in the header would be 8 bytes instead of 12 and would need to be
  made lasting before the record it numbers; the random nonce needs nothing of the kind.
- **A file that is written again** (compaction at close, `ADD COLUMN`, a table moved to another file) gets a new file key and so a
  new set of nonces.

### 4.3 Algorithm

AES-256-GCM and ChaCha20-Poly1305 are both in the build (`third_party/mbedtls/sunset_config.h`, `MBEDTLS_GCM_C`,
`MBEDTLS_CHACHAPOLY_C`), as is HKDF (`MBEDTLS_HKDF_C`). No new library is needed.

- ChaCha20-Poly1305 was faster in the library as built here (section 5), and does not depend on AES instructions in the
  processor.
- AES-256-GCM is what every hardware accelerator and every other tool offers.
- The header names the algorithm, so a database can use either, and the choice can change when a database is encrypted again.

### 4.4 What is left in the clear

The length and the live byte of each record, and the size of each file. So the number of rows, how large each is, and which are
deleted can be read, and so can the time of the last change of each file. Padding the payload to a multiple of a block hides part
of the length and costs space; it is not part of the first form (section 8).

## 5. What it costs

Measured on the computer where Sunset is developed (a WSL2 machine, x86-64 with AES-NI and PCLMUL, one run each, so the figures
are of the size and not exact). The program is `build/release/sunset` with the Mbed TLS that is in the tree.

**The library, one record at a time, 512 MB of data:**

| Record | AES-256-GCM | ChaCha20-Poly1305 |
|---|---|---|
| 100 bytes | 285 MB/s (0.35 µs a record) | 290 MB/s (0.35 µs) |
| 1 000 bytes | 374 MB/s (2.7 µs) | 495 MB/s (2.0 µs) |
| 65 536 bytes | 384 MB/s | 539 MB/s |

Mbed TLS uses the AES instructions one block at a time and does not overlap them, so these are several times lower than what a
library with a pipelined loop reaches. It is still enough for this.

**The table that it was compared with:** one million rows, columns `INT PRIMARY KEY, TEXT, TEXT, REAL, INT, CHAR(10), DATE` and an
index on the first text column. The table file is 130 MB, the index files 29 and 33 MB, and the rows and indexes take 301 MB of
memory.

| What | Now | Added by encryption (estimated from the speed above) |
|---|---|---|
| Open the database (reads the table file and the two index files) | 0.5 s | about 0.5 s more, one thread: roughly twice the time |
| Insert the million rows (1 000 statements of 1 000 rows, synced) | 11.2 s | about 0.35 s (3 %) |
| One `INSERT` of one row | a synced write, milliseconds | about 0.35 µs |
| Close (compaction and the saving of indexes) | a fraction of a second | up to 0.2 s for these indexes |
| `SELECT`, `UPDATE` that does not write, locks | | nothing |
| `BACKUP`, `RESTORE` | | nothing: files are copied as they are |

- **Opening is the one thing that is felt.** The records of a file are independent, so decrypting can be divided among the
  threads that already read in parallel (`docs/parallel-readers.md`); that is not measured. A server that is opened once and kept
  running pays it once.
- **Not saving the index files** removes 62 MB of decrypting here, and costs the sort that an index file was there to avoid
  (`docs/storage.md`, section 5: 2.5 s against 5.2 s on 5 million rows); so they are better encrypted than left out.
- **Disk:** about 20 % more for the test table, from the 28 bytes a record; less for wide rows, more for narrow ones.

## 6. Keys

### 6.1 Two levels

- **The data key** of a database is 32 random bytes made when encryption is turned on. A key for each file is made from it with
  HKDF (the data key, a random salt in the header of the file and the kind of file as the context), so no two files share a key and
  a file that is written again gets a new one.
- **The master key** wraps the data keys. It is kept in a small file in the database directory (the wrapped data key, the id of the
  master key, the algorithm). Changing the master key writes that file again and nothing else. Changing the data key writes every
  file of the database again, as `SET FILE NAMES` does (section 3.4 of `docs/storage.md`): a statement that is refused while a
  transaction is open or a session holds a lock, and that waits for a backup.

### 6.2 Where the master key comes from

This is the hard decision, and the one that decides what the encryption is worth:

| Source | Starts by itself | What it protects against | Cost |
|---|---|---|---|
| A key file outside the data directory, readable only by its owner (`key-file` in `server.conf`) | yes | a disk, a copy or a backup that is taken without the file | the key is as safe as that file; a copy of the whole computer has both |
| A passphrase asked for when the server starts (the key is made from it with PBKDF2, which needs `MBEDTLS_PKCS5_C` in `sunset_config.h`) | no | everything but the running memory | a server that is restarted waits for a person; the user service and the Windows logon task of the README cannot start it |
| The operating system's: DPAPI (the key opens only for that Windows user), `systemd-creds` or a TPM | yes | a copy of the files to another computer or another user | specific to each platform; more to build and to test |

A key from the environment (`SUNSET_KEY`) is the same as the first row in a worse place (it is seen in the process list on some
systems) and is not proposed.

The shell that opens a data directory itself (`--local`, or no server) has to have the key as well; a shell that connects to a
server never needs it.

### 6.3 Losing the key

A lost key is lost data: there is no way back and nothing to repair. The master key must therefore be kept somewhere else than the
only copy of the data, and the statements that turn encryption on, off or change the key say so. A backup of an encrypted database
is useless without its key, which is the point and the risk.

## 7. Statements and settings

Everything here follows the pattern of `SET FILE NAMES` and `SET CATALOG FORMAT`:

- `ALTER DATABASE d SET ENCRYPTION ON [ALGORITHM name]` writes every file of the database as sealed files and the key file;
  `... OFF` writes plain files again; `ALTER DATABASE d SET ENCRYPTION KEY ...` changes the master key (the data key only when
  asked). Each is done one file at a time, every file safe by itself (a new file written and synced, the catalog or the key file
  replaced, the old file deleted), so a stop half way leaves a database whose files are in both forms and that opens; the same
  statement goes on.
- `SHOW DATABASES`/`SHOW STORAGE` say whether a database is encrypted and with what algorithm, never with what key.
- A setting in `server.conf` (`encrypt-new-databases`, yes or no, no by default) and the key source (`key-file`), changed with
  `SET SERVER` like the settings of section 3.4 of `docs/storage.md`.
- A database that is encrypted is opened only if a key is given for it; without one it is listed, says why it is closed, and
  nothing else about it is shown.
- A program from before encryption stops at a sealed file by its header (the version), as it does for any new kind of line
  (`docs/storage.md`, section 3.1), and cannot damage it.

## 8. Not included

- **Encrypting the memory** (swap, core dumps). Cheap steps exist and are separate from this: turning core dumps off for the server
  and locking its memory. They protect the running server, not the files.
- **Authenticating the live byte,** and so hiding which rows are deleted (section 4.1, 4.4).
- **Hiding the length of a row** by padding (section 4.4).
- **A key for each context.** Rows of all contexts share files, so one key for a context would mean separate files for it, which is
  not what contexts are (`docs/contexts.md`).
- **Encrypting the `history` of the shell and the secrets of the server** (`token`, `tls/`). They are small and should be decided
  with the way the key is kept (section 6.2).
- **A key kept by a service outside the machine** (a key management service). The master key would be fetched at start, in
  place of a file; the rest is unchanged.

## 9. Open questions

Nothing here is decided. The answers change the work:

1. **What is it against?** A disk or a backup that is taken (a key file is enough), or also a computer that is taken over (it is
   not, whatever is built, as long as the server runs with the key in memory).
2. **Where does the master key come from** (section 6.2)? The way that the servers are started now, without a person, leaves the
   key file or the operating system's store.
3. **Which algorithm** is the default (section 4.3)? ChaCha20-Poly1305 is the faster one here; AES-256-GCM is the one that is
   expected.
4. **May the length of each row, and which rows are deleted, be seen** (section 4.4)? If not, padding and a changed way of marking
   deleted rows are needed, and the cost is larger.
5. **Should the `history` and the secrets of the server be covered** (section 8)?
6. **Is it per database or for the whole directory?** The text above is per database, so that databases can differ, and a
   directory with a mix is allowed.
7. **Does the open time matter?** If a large database must open in the time that it does now, the decrypting has to be divided
   among threads, which is more work and is not measured.

## 10. How it would be tested

- A table written and read back, sealed with each algorithm, with rows of every type and a text that is longer than a block.
- Records that are torn, cut at every byte and then appended to: the nonce of the new record differs from every earlier one in the
  file (no repeated nonce, tested on the file), and the rows that were whole are all read.
- A record with one changed byte (the length, the nonce, the ciphertext, the tag) is refused with the name of the file and the
  offset; a changed live byte is accepted (section 4.1) and is noted as such in the test.
- A wrong key and a missing key: told apart from a damaged file, and the database is not opened.
- The crash tests of `tests/crash` with encryption on: killed in the middle of an `INSERT`, an `UPDATE`, a `COMMIT`, compaction
  and `SET ENCRYPTION ON/OFF`, and opened again with every row that was answered.
- `BACKUP` of a running encrypted database while it is written to, and `RESTORE` with the key and without.
- Turning encryption on and off on a database that holds every kind of file, and a stop half way, then the same statement again.
- The measurements of section 5 repeated, with the opening divided among threads if that is built.
