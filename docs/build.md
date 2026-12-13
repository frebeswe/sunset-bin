# The build, the platform layer and the demo database

This document describes how Sunset is built and kept portable: the one `Makefile`, its modes and the checks that `make test` and the other
targets run, the Windows build, the platform layer that hides the differences between operating systems, the Mbed TLS library that is
kept in the source tree, the build information, what is built into the program (the page of Sunset Studio and the demo database), and how
the program is installed. It ends with the decisions, what was left out and how the build is tested. The commands themselves are in the README
([Building and running](https://github.com/frebeswe/sunset/blob/main/README.md#building-and-running)); this is about why they are what they are.

## 1. Purpose and scope

Sunset is one program in portable C. The build has five aims:

- **One program, one file.** The result is a single executable that needs nothing else on the computer: no library to install, no files to put
  next to it. That is also what makes it easy to copy to a server and to replace.
- **The same source for Linux and Windows.** A 64-bit Windows program is cross-compiled from Linux from the same files, and the differences between the two
  systems are in one place (section 4).
- **A build that finds mistakes.** The default build has the sanitizers on and all the warnings of the compiler, and there are targets for static analysis, for a
  memory check, for races between threads, and for killing the server in the middle of a write.
- **Nothing to install to build.** Only `gcc` and `make` are needed; the tools for the extra checks are needed only to run those targets, and the TLS library is part
  of the source.
- **It says what it is.** The program knows its version, the commit it was built from and the system it was built for, and shows them.

## 2. The Makefile

One `Makefile` builds everything, for two systems (`OS=native` or `OS=windows`) and four modes (`MODE=`):

| Mode | Flags | For |
|---|---|---|
| `debug` (the default on Linux) | `-O0 -g3`, AddressSanitizer and UBSan, `-fno-sanitize-recover` | everyday work and `make test`: an error stops the program where it happens |
| `release` (the default on Windows) | `-O2 -DNDEBUG` | the program that is used and measured |
| `valgrind` | `-O0 -g3`, no sanitizers | `make memcheck` (a sanitizer and valgrind cannot be combined) |
| `tsan` | `-O1 -g3 -fsanitize=thread` | `make MODE=tsan test`: races between threads; Mbed TLS is built with it too |

The code is C17 and is compiled with `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wstrict-prototypes -Wmissing-prototypes -Wformat=2`. Everything goes to
`build/<mode>` (with `-windows` after it for Windows), so the modes and the systems never mix and none has to be cleaned before another is built. The files of
`src/` are compiled into objects, and the objects, without `main.o`, are what every test links with, so a test uses the real code and not a copy.

**What `make test` does.** It checks that the theme in the pages is up to date (`docs/studio.md`, section 2), builds and runs every program in `tests/` (about forty), and then
runs the tests that start a server again: with two I/O threads, with two reader threads and with both (`docs/io-threads.md`, section 11, and
`docs/parallel-readers.md`), so that the one code path of the server is tried with and without threads. It ends with `All tests OK`.

**The other targets** each check one thing that `make test` does not:

| Target | What it checks |
|---|---|
| `make lint` | `cppcheck` over `src`, `tests` and `bench`, with an error for any finding |
| `make format-check` | the code is as `clang-format` writes it (`make format` writes it) |
| `make memcheck` | the tests under valgrind, with a short fuzz run |
| `make MODE=tsan test` | races between threads |
| `make fuzz` | the fuzz tests with more iterations and several seeds |
| `make crash-test` | kills the server with `SIGKILL` in the middle of writes and checks what was answered (Linux; also with I/O threads, reader threads and group commit; `docs/storage.md`, section 12) |
| `make client-test` | the Python client of `clients/` against a real server: statements and parameters, transactions, locks, the session that runs out, a server that is restarted, TLS (`docs/clients.md`, section 9) |
| `make client-bench` | what it costs to read 1 000 000 rows into NumPy arrays: rows as JSON, columns as bytes and SQLite (`docs/clients.md`, section 6; needs numpy) |
| `make browser-test` | Sunset Studio in headless Firefox (`docs/studio.md`, section 9) |
| `make bench`, `bench-threads`, `bench-contexts`, `bench-scale`, `bench-scan`, `bench-change`, `bench-archive` | speed (release build): the server with ten clients, a TLS handshake and a hand-over between threads, 1 000 contexts, a table that grows, the division of a scan, the search of an `UPDATE` and a `DELETE`, and what an archive costs |
| `make test-windows` | the read threads on Windows, through PowerShell (section 3) |

The measurements in the other documents are made with these targets, and say which.

## 3. Windows

`make OS=windows` (or `make windows`) cross-compiles a 64-bit `sunset.exe` with MinGW-w64, in `release` mode (a sanitizer is not available there, so `debug` is no more
useful). It is **one file**: statically linked, with `-lws2_32 -lbcrypt -lpsapi`, no DLL and no MinGW needed to run it, and a manifest in its resources (`windows/sunset.manifest`)
that makes Windows use UTF-8 for the arguments, the paths and the environment, so that the program is the same on both systems about text. Every target accepts `OS=windows`,
and WSL runs the `.exe` files of the tests directly, so `make OS=windows test` is a real test of the Windows build.

`make windows` also **copies** the program to `C:\sunset` (`WIN_DEST`). A running `sunset.exe` cannot be overwritten but can be renamed, so the build renames it to
`sunset-old-<n>.exe`, which goes on running, and puts the new file in its place; the old files are deleted by a later build when they are no longer in use. `make install-windows`
also puts the folder in the `PATH` of the Windows user, with `windows/add-to-path.ps1` (the user only, no administrator rights, nothing else changed, and nothing done if it is
already there). `windows/test-read-threads.ps1` is the Windows test of the server with read threads: a server in a temporary folder, four clients with long reads, one with
reads by key and a writer at the same time, and a check that every answer is one that a server that ran one statement at a time could have given. It needs only PowerShell.

Windows and WSL are two systems with two data directories (`%USERPROFILE%\.sunset` and `~/.sunset`), and the lock of a data directory is not reliable across the two, so a
Windows shell does not open the directory of WSL: it connects to a server (`docs/remote.md`, section 9.2).

## 4. The platform layer

Everything that differs between operating systems is behind **one header**, `src/platform.h`, with the functions named `plat_...`. `src/platform_posix.c` (Linux, macOS and BSD)
and `src/platform_windows.c` (64-bit Windows) each implement them, both are compiled everywhere, and the one that does not fit the target is empty. The rest of the program is
plain C with **no `#ifdef` for the platform**, and calls `plat_sync` and never `fsync`, `plat_lock_acquire` and never `fcntl`. The interface is kept small: a function is added only when the
standard library cannot do the job. It has:

- **Files and directories:** a sync that forces the data to disk, truncation, a seek and a tell with 64-bit offsets (files may be larger than 2 GB), the replacing of a file by a rename
  (`plat_replace_file`, which is what makes every file of Sunset change atomically, `docs/storage.md`, section 6.2), making directories and temporary directories, the kind of a path, and
  making a file private to its owner.
- **Locking:** an exclusive lock on a file for as long as the process lives, and a way to tell that another process has it. On POSIX it is an `fcntl` lock, and on Windows the file is opened
  so that nobody else can open it. Both end by themselves when the process ends, also if it is killed, so a crash leaves no lock behind (`docs/storage.md`, section 8).
- **Time:** a clock that never goes backwards for measuring, one for dates (the wall clock, in microseconds since 1970), and a `gmtime` that can be called from several threads.
- **Randomness:** random bytes from the operating system, which tokens and the values of `docs/values.md` are made from.
- **The network:** non-blocking TCP sockets (listen, accept, connect, read, write), a `poll`, and the start of the network library on Windows; on POSIX that call also makes a
  write to a closed connection an error and not a signal.
- **Threads:** a thread, a mutex, a condition and a way to wake a thread that waits in `poll`, which the I/O threads and the read threads are made of (`docs/io-threads.md`).
- **The processor:** the number of cores, pinning the process to some of them, the priority, and the memory that the process uses.
- **The terminal:** whether the standard input and output are terminals, raw input one byte at a time, the width, the handler that is called when the process is asked to stop,
  and the setting of the console so that UTF-8 and colour codes work (`docs/shell.md`).

A new system is a new file with the same functions. Only Linux and Windows are built and tested; the POSIX file is written for macOS and the BSDs too.

## 5. The TLS library

TLS comes from **Mbed TLS** 3.6, whose source is in `third_party/mbedtls` (the `include/` and `library/` of the release, its licence, a `VERSION` file that says which release it is and
how to update it, and one file of ours, `sunset_config.h`, that turns on only what Sunset uses: TLS 1.2 and 1.3, the certificates, a thread-safe library with pthread locks, and
little else). `make` builds it by itself the first time in each mode, into one static library, **always with `-O2` and without the sanitizers** (the big-number code is far too slow
unoptimised, and the library is not ours to sanitise); in `tsan` mode it is built with the thread sanitizer too, since it is used from several threads. `make USE_SYSTEM_MBEDTLS=1`
links the library of the operating system instead, which is not tested. The version is shown by `sunset --version`, because **a security fix of the library is not taken by itself**:
the person who keeps Sunset watches the advisories of Mbed TLS and updates the directory by hand, runs `make test` and `make OS=windows test`, and changes `VERSION`.
How TLS is used is in `docs/remote.md`, section 7, and the threads in `docs/io-threads.md`, section 6.

## 6. What is built into the program

Two things are files in the source tree that are compiled into the program as byte arrays, with `tools/embed.sh` (which needs only `od` and `awk`):

- **The page of Sunset Studio** (`web/console.html`, `docs/studio.md`, section 2), as `console_html`.
- **The demo database** (`examples/demo/` and `examples/demo-data.sql`): the catalog (with the lists and the views) and the contexts of a database, and the SQL that fills it, are the three arrays of
  `src/demo.c`. `CREATE DATABASE name FROM DEMO` writes the two files into a new database and runs the SQL on it (the whole statement is refused and the database removed if a row cannot be put in),
  and `sunset --demo` is the same for the name `demo`. Because the demo is the files that a database is made of, it is also an example of them: the same files are what a person copies to move a
  schema (`docs/storage.md`, section 3). The demo is built from the files of `examples/`, and two tests keep them working (section 10).

**Build information** is made at every `make` by `tools/buildinfo.sh`: the git commit that the build is based on, with `-dirty` added if the working tree has changes that are not committed
(`unknown` outside a git checkout, for example in a source archive), and the **time of the most recently changed file** in the repository (tracked files and untracked files that are not
ignored, never the build output). It writes `build/<mode>/buildinfo.h`, and only when its text has changed, so nothing is rebuilt for nothing. `sunset --version`, the banner, `version` and
`GET /v1/health` show it, with the version (`SUNSET_VERSION` in `src/sunset.h`) and the system the program was built for (`Platform: Linux`).

## 7. Installing

`make install` builds `release` and puts the program in `~/.local/bin` (`PREFIX=` changes it; `DESTDIR=` is for packages); `make uninstall` removes it. For Windows see section 3. The server is
run as a service by a unit file: `packaging/systemd/sunset.service` is an example, with the commands to install it, to read the token and to turn TLS on, and its comments are the instructions
(`docs/remote.md`, section 5.5 for the settings). The program makes nothing outside its data directory: it needs no installation step and no root, and it is replaced by copying a file.

Development is on the branch `dev`, and `main` is updated at a release.

### 7.1 A repository of programs

`make publish-bin` fills a directory (`BIN_DEST`, `../sunset-bin` as the default) with what someone needs to run Sunset without
building it: `linux/sunset` and `windows/sunset.exe` (release builds of both, whatever `OS` and `MODE` say, and without the copy to
`WIN_DEST`), `docs/` (the documents, with their links to the rest of the source made to point to the source repository), a README
for people who download (`packaging/bin/README.md`), `VERSION` (the version, the build and the glibc that the Linux program needs),
`SHA256SUMS`, and the licences: `LICENSE` (the GNU Affero General Public License, version 3 or any later version, which Sunset is under),
`LICENSE-mbedtls`, since Mbed TLS is built into the programs, and `LICENSE-mingw-w64`, since `sunset.exe` is linked statically with the MinGW-w64 runtime,
whose licence asks that its notices come with the program in binary form (the file is the one of the runtime's own repository, `packaging/bin/LICENSE-mingw-w64`).
The Linux program is linked dynamically with the system's C library, which is not shipped. The work is done by `tools/publish-bin.sh`.

- The script **refuses a working tree with changes that are not committed** (`ALLOW_DIRTY=1` overrides): the programs would say
  `-dirty`, and could not be built again from the repository. The commit in `VERSION` is then the source of the programs, which is
  what the licence asks to be possible to get.
- It **needs the address of the source** (the remote `origin`, or `SOURCE_URL`), for the same reason, and `SOURCE_BRANCH` (`main`)
  says which branch the links use.
- **A notice in every source file.** `make license-check` (also part of `make lint`) goes through the C sources and headers,
  the scripts, the resource file and the `Makefile`, and names each one that does not begin with the notice. A new file
  is given the notice when it is made. The program shows the same notice itself: `sunset --version`, the banner and the
  command `version` of the shell, and Sunset Studio (the field `license` of `GET /v1/health`).
- It changes only what it makes, and it does not commit or push: the directory is a repository of its own, and publishing it is
  not something a build decides.
- **A zip per system for a release.** `make release-zips` (`tools/release-zips.sh`) makes `sunset-VERSION-linux-x86_64.zip` and
  `sunset-VERSION-windows-x86_64.zip` from that directory, each with its program at the top, its own README (`packaging/bin/README-zip.md`, made for the system: the commands are `./sunset` or
  `sunset.exe`, and the documents are said to be in the repository of programs), `VERSION` and the licences that the program needs (Windows has the one of the MinGW-w64 runtime too), and
  the checksums of the two in `SHA256SUMS`; the zip of Linux keeps the permission to run. The files go to `build/release-zips`, not
  into the repository of programs, and nothing is uploaded: a release is made on GitHub by whoever owns the repository.

`make release-all` does the two in one command, `make publish-bin` and then `make release-zips`, and says what is left for a person: to commit and
push the repository of programs, and to make the release on GitHub with the zips (and a tag, `v` and the version and the build, as the zips
are named). It needs a committed tree, as `make publish-bin` does, and it commits, pushes and uploads nothing.

### 7.2 The test server on Malta

`make install-malta` (`tools/install-malta.sh`) builds the release program for this machine and installs it on the test server on Malta, where the
programs are kept as `/srv/sunset/releases/VERSION-BUILD`, `current` points to the one that runs, the data is in `data` and the program
runs as the user service `sunset` of the account that owns the directory. The script copies the program (and checks its `sha256`), stops
the service, keeps a copy of the data in `backup` (the five last are kept), points `current` to the new program, starts the service, and asks
the server for its version (`GET /v1/health`, `docs/remote.md`). If the server does not answer with the build that was made, or anything fails after the
service is stopped, `current` is pointed back to the old program, the new one is removed and the service is started again, and the script
fails. That way back was tried with a program that does not run (`MALTA_EXE`, a program to install instead of building one): the service was
back on the old build, with its data, a few seconds after the new program failed to answer. The tree need not be committed: a build with changes is
named `-dirty`, which is what a test server is for. `MALTA_HOST` (an alias of `~/.ssh/config`, `malta-automan`), `MALTA_DIR` (`/srv/sunset`) and
`MALTA_URL` (the address of the server as the server itself sees it, `https://127.0.0.1:8443`) say where.

### 7.3 Every server at once

When the core changes, every program that runs as a server has to be replaced. `make upgrade-all` (`tools/upgrade-all.sh`) builds the release
program and asks each server which build it runs: the user service on this computer (`sunset-bitvavo.service`, `GET /v1/health` on
`127.0.0.1:48080`), the test server on Malta and the server of the PAPER runtime on Malta (both through `ssh`, since the second listens only
on the loopback of Malta). It shows a table, and any other `sunset serve` on this computer, with the build that its process runs
(`/proc/PID/exe`, so a program that was replaced on disk while it ran is shown with the old build). That is all that happens without
`YES=1`.

`make upgrade-all YES=1` upgrades the servers that run another build, in the order local, test server, PAPER server, and stops at the first
failure:

- **local**: the program in `~/.local/bin` is replaced (the old one kept as `sunset.prev`), the unit is restarted, and the old program is put
  back if the server does not answer with the new build;
- **test server**: `tools/install-malta.sh` (section 7.2);
- **PAPER server**: the program is copied and checked, the unit is stopped, and the units that require it stop with it (the trading
  agents, the collector and the dashboard: systemd stops what requires a unit that stops). The program is replaced, the old one kept as `bin/sunset.prev`, the
  unit and the units that ran are started, and the build is asked for. If it does not answer as the new build, the old program is put back.
  `PAPER_BACKUP=1` also keeps a copy of the data in `backups/` while the runtime is stopped.

The programs of this computer are in the table too, because they are what a person types:

- **shell**: the program in `~/.local/bin`. The upgrade of the local server replaces it, so it lags only if it was installed by hand or the
  server is not run from it; then it is replaced by a rename (the same way).
- **windows**: `sunset.exe` in `WIN_DEST` (default `/mnt/c/sunset`, the Windows installation directory; `WIN_DEST=` leaves it out). Its build is
  read by running it through WSL. It is built and copied by `make OS=windows MODE=release`, which also deals with one that runs: that one is
  renamed to `sunset-old-N.exe` and keeps running, so a shell that was open has to be closed and started again to get the new one.
  If the file is still the old build afterwards, the run says so (`make windows STOP=1` stops the running ones first).

`ONLY="paper"` (or `ONLY="local prod shell windows"`) limits what is upgraded, and `UPGRADE_EXE` is a program to put in instead of building one, to try the way back
with a program that does not run. Both ways back were tried on throw-away services (a server and a unit that requires it, on this computer and
on Malta) with such a program: the old program was back, answering, and the unit that requires the server was running again. The same run
on the real servers has not been made yet.

Other servers of this computer (a person's own, started by hand) are shown and never restarted. A tree with changes that are not committed
is not put into any server without `ALLOW_DIRTY=1`: what runs in production has to be a commit that can be built again.

## 8. Decisions

| Question | Decision | Why |
|---|---|---|
| What the build needs | `gcc` and `make` | a build that needs nothing else is the one that gets built |
| Libraries | none installed; Mbed TLS is in the tree, and `-lm` and the system's own | one file to copy, and the same on both systems |
| Linking | static on Windows | the program must run on a computer with nothing else on it |
| Linking on Linux | dynamic against the system's glibc, and the oldest one that the code allows (2.34: Debian 12, Ubuntu 22.04, RHEL 9) | a static build against musl builds, passes every test and is as fast with one thread, but the allocator of musl serialises the threads: with 16 read threads `COUNT(*) WHERE val LIKE '%9'` takes 398 ms instead of 8.4 ms, and the whole of `make bench-scan` took 131 s instead of 68 s, so the parallel readers of `docs/parallel-readers.md` would be given up |
| Newer glibc symbols | a file with `_GNU_SOURCE` does not call `sscanf` or `strtoull` | glibc 2.38 turns them into `__isoc23_...`, which older systems lack; one `sscanf` made the program need 2.38 instead of 2.34 (`VERSION` in the repository of programs says what the build needs) |
| The default build | debug with the address and undefined-behaviour sanitizers | a mistake stops at the line where it happens; `release` is for what is used and measured |
| Warnings | all that are useful, and `-Wconversion` | the types of Sunset are exact, and so should the arithmetic be |
| Platform code | behind one header, one file for each system, no `#ifdef` outside them | a reader sees the difference between the systems in one place |
| Windows | cross-compiled from Linux, tested through WSL | the same source and the same tests, with no second build system |
| The TLS library | Mbed TLS 3.6 in the tree, with a small configuration, updated by hand | no installation, and the same library on both systems; the cost is that the updates are ours |
| The library and the sanitizers | built with `-O2` and no sanitizers (thread sanitizer in `tsan`) | it would be too slow otherwise, and it is not ours to sanitise |
| Build information | the commit, `-dirty`, and the time of the newest file | the commit alone does not say whether the tree was changed |
| The page and the demo | compiled in as arrays by a script that needs only `od` and `awk` | one file, and no generator to install |
| Which tests run where | `make test` everywhere; browser, crash and benchmark on request | the ones that need Firefox, `SIGKILL` or a quiet machine cannot be run by everyone |
| Upgrading the servers | one command that looks first and changes only with `YES=1`; servers that are somebody's own are shown, never restarted; a build with uncommitted changes needs `ALLOW_DIRTY=1` | the PAPER server is a live runtime, and what restarts it is a decision, not a side effect |
| Install | a copy of one file, with no step that needs root | a program that can be put anywhere and replaced by copying |
| Programs for download | `make publish-bin` fills a separate directory; it refuses a tree that is not committed, and does not commit or push | the programs must be buildable from the commit they name, and what is published is the owner's decision |
| Licence | the GNU Affero General Public License, version 3 or any later version, in `LICENSE`, with a notice at the top of every source file, shipped with the programs together with that of Mbed TLS | a program that runs as a server asks for the source to follow it; Mbed TLS may be used under Apache-2.0, which allows that |

## 9. Not included

- **A package** (`.deb`, `.rpm`, an installer for Windows) and a build for other systems than Linux and Windows. The program is one file and an example unit.
- **A configure step**, `cmake` or another build system. The `Makefile` is the build.
- **Continuous integration in the repository.** The checks are the targets of section 2, run by the person who changes the code.
- **A 32-bit build, and a Windows build older than Windows 10 (version 1903).**
- **Dynamic linking to a TLS library that is tested.** `USE_SYSTEM_MBEDTLS=1` exists and is not tested.
- **Sanitizers and valgrind for Windows.** Those are for the Linux build.
- **Updating the TLS library by itself.**

## 10. Tests

1. **`make test`** runs the tests of every part, with the sanitizers, and again with threads (section 2). `make OS=windows test` runs them as `.exe` files through WSL.
2. **The platform layer** is tested where it is used: `tests/test_net.c` (sockets, listening and connecting, a poll, the wake of a thread), `tests/test_threads.c` and
   `tests/test_cpu.c` (threads, mutexes, conditions, the cores), and the lock, the files and the clocks through `tests/test_engine.c` and `tests/test_server.c`.
3. **TLS.** `tests/test_tls.c` runs a server and a client of our own over real sockets (in TLS 1.3 and in 1.2, also with a certificate from the client), and
   `make bench-threads` measures the handshake.
4. **The version, the build information and the legal notice.** `tests/test_version.c` (also that the notice can be put in a JSON text as it is) and
   `tests/test_api.c` (`/v1/health` has it); `make license-check` for the notices of the source files.
5. **The built-in files.** `tests/test_console.c` for the page (`docs/studio.md`, section 9). For the demo, `test_demo_database` in `tests/test_engine.c` opens the files of
   `examples/demo/` and runs `examples/demo-data.sql` on them, and `test_demo_built_in` checks that `CREATE DATABASE ... FROM DEMO` makes the database that the files make by hand (the same tables, lists,
   views, contexts, indexes, keys and rows), also under another name and without rows, that a database that is there is not touched and that a client may not make one;
   `tests/test_help.c` has `help demo`.
6. **The other checks of section 2**, each for its own kind of mistake: `make lint`, `make format-check`, `make memcheck`, `make MODE=tsan test`, `make fuzz`, `make crash-test`,
   `make browser-test` and `make test-windows`.
