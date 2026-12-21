# Sunset Studio, the page

This document describes Sunset Studio as a page: how it is built into the program and served, what the browser is allowed to do with it,
how it talks to the server and keeps a session, how it is laid out and themed, how the shell is made to run in it, and how it is tested.
What its tabs and forms do for a person (the structure of a table, the locks on cells, the editing of rows) is written in `docs/remote.md`, section 9.3; the server side of the pages (the endpoints) is in `docs/remote.md`, section 5; editing the rows of a view is in
`docs/writable-views.md`, and the look is described in the README ([The look](https://github.com/frebeswe/sunset/blob/main/README.md#the-look)). This document is about the page
itself, which is the one client that has no program of its own to run.

## 1. Purpose and scope

Sunset Studio is the part of Sunset that is used in a browser. It has three aims:

- **Nothing to install.** A server has the page in it: `https://host:port/` opens it, and it logs in with a token. A person who can reach the
  server can look at the data, change the structure and edit cells with no client program.
- **A page that cannot be made to do more than it should.** It is served with a policy that lets it run only its own code and talk only to its own
  server, and it is written so that it needs nothing more (section 3).
- **One page that is all that the server serves.** It is one file, with its script and its style in it, and the server has it in memory as a
  string. There is no web server, no other file, and no tool that has to run before the page can be used.

It is not a second implementation of the language: every statement that it runs goes to the server as SQL, and the help, the completion and the
splitting of what is typed are the code of the shell (section 6).

## 2. One file, built into the program

`web/console.html` is a single HTML file. `tools/embed.sh` writes it as a C array (`console_html`, ending in a zero byte so it can be used as text), the
build compiles that into the program, and `src/console.c` hands out the bytes (`console_page`). The server answers a `GET /` with them
and with two headers:

- `Content-Security-Policy`, and
- `Referrer-Policy: no-referrer`.

The page is the same for everyone and is not changed by the server; a program built without it answers `500` and says so. There is nothing to
cache and nothing to version: the page that a server serves is the page that was built with it, so the page and the API it uses always agree.

**The policy** is made once, when the page is first asked for, from the page itself:

```
default-src 'none'; script-src 'sha256-<hash of the script>'; style-src 'sha256-<hash of the style>';
img-src data:; connect-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'
```

`console_csp` finds the text between `<script>` and `</script>` and between `<style>` and `</style>`, which must each occur exactly once, and
puts the SHA-256 of each in the policy. So the page may run **its own one script** and use **its own one style** and nothing else: no script from
another place, no `onclick=` in the markup, no `style=` attribute, no frame, no font or image from anywhere but a `data:` URL, and no request to
any server but its own. A change to the script changes the hash, so the policy follows without being edited.

**The theme** is shared with the other pages. The colours and the fonts are tokens in `web/sunset-theme.css` (a light and a dark set), and the sun is
`web/sunset-sun.svg`. `make theme` copies them into the marked parts of `web/console.html` and of the pages in `docs/`, because the page has to be one file
with one style, and `make theme-check` (part of `make test`) fails if a page is out of date. A page chooses between `auto` (the setting of the
browser, with no attribute), `light` and `dark` (an attribute on the root element), and the one choice is kept in the browser.

## 3. What the page is not allowed to do

The page is written to the same rules as the policy, and a test reads the page and checks them (section 9):

- **It makes no markup from text.** The page never uses `innerHTML`, `outerHTML`, `insertAdjacentHTML` or `document.write`, and never `eval` or `new Function`.
  A value from the database, a name, an error message is put in the page as text (`textContent`, or a node made for it), so a value that is
  `<script>` is shown as the characters and does nothing.
- **It has no address but its own.** The page has no `http://` or `https://`, no `src=`, no `<img>` and no frame; its one link is the icon, a `data:` URL, and the sun is an
  inline picture. All requests go to the server that the page came from.
- **It keeps the token in memory.** The token is typed in a field and held in a variable. It is not written to a cookie or to session storage, and the
  only thing that goes in the local storage of the browser is the choice of theme, read once and written once under one key. When the page is
  closed, or a person logs out, the token is gone; the session ends by itself some time after the page is closed (`docs/remote.md`, section 3).
- **It runs in strict mode** and declares its language and character set.

The policy is the second line: a hole in the page, a value that gets in as markup, still cannot load a script, send the token anywhere or draw
a frame, since the browser refuses.

## 4. Talking to the server

Every request is `fetch` to the same server, with the token as a bearer and, after the login, the session in a header (`call` in the page).

- **Login.** `POST /v1/sessions` with the token gives a session, the context it starts in, whether it may write there, whether it is the administrator (a read-only token, for looking, is one too, and the answer then says `read_only`: Studio shows
  "admin, read only", leaves out the buttons for new tables, views and lists and for editing a definition, and does not edit values; `docs/contexts.md`, section 4.6), the
  database that the token is tied to, and the name and the platform of the computer of the server. The page then **pings** the session every 20 seconds (`/v1/sessions/{id}/ping`),
  so that it stays while the page is open.
- **One request at a time.** A session may have one request in flight, so the page puts every statement in a **chain** of promises, and the next is
  sent when the last has been answered. A statement that the page runs by itself in the background (the locks, every five seconds) is marked quiet:
  it does not disable *Run* and does not refresh the locks again. Where a call to the server is not a statement but uses the session (the
  completion of the Shell), it is put in the same chain.
- **A session that ended** (the server forgot it, or was restarted) is answered with `no_session` to the ping, and the page logs in again, says that the new session has
  none of the locks of the old one, and goes back to the context where the person was, as the shell does (`docs/shell.md`, section 2.1). A connection that is lost is tried again.
- **A transaction** is shown by a header of every answer to a statement (`X-Sunset-Transaction: open`), so the page knows without asking, and shows the bar of the open
  transaction (`docs/transactions.md`, section 6).
- **The Trace window** shows every statement that the page sends, with its parameters, the time, and the answer, except the ones that are quiet. It is
  how a person sees what a click did.
- **Values are parameters.** A value that a person types in a cell or a form goes to the server in `params`, never put in the text of the statement, and is
  checked against the type of the column in the page first. A name that a form puts in a statement is checked in the page (`a-z`, `0-9`, `_`, at most 64) and
  again by the server (`docs/sql-front-end.md`, section 3.3).

## 5. The page

**The layout.** Before the login only the login box is shown. After it comes the **SQL • DDL • DML • MONITORING** frame: the database, the
transactions and the context, and the tabs **Statement**, **Job queue**, **Locks**, **Sessions**, **Backups**, **Log**, **Database info** and **Server settings**. The Statement tab has the groups **Tables**,
**Lists** and **Views** as chips, and the tabs **SQL editor**, **Explain** (the plan of the statement that was run), **Definition** and **DDL info**; after the login Statement and the SQL editor are chosen. Beside it are **palettes**: **Help**, the **Shell** and **Trace**, in
the colours of a terminal, on the right of the page when the window is at least 1 100 px wide (the page leaves room for them), and on top of it
when it is narrower. The header shows the context and the computer of the server (its name and platform; `SHOW INFO` in the SQL editor tells more). What each tab and form does is in `docs/remote.md`, section 9.3 (a copy of a table or of a database, `docs/copy.md`, section 7, is made from the structure of the table and from the Database info tab).

**Results.** An answer is fetched whole (the server limits its size, `docs/remote.md`, section 5.4) and the page draws it **15 rows to a page**, with
First, Previous, Next and Last. The paging is done in the page, from the rows that it has, so turning a page asks for nothing. The other formats (`csv`, `json`, `jsonl`, `yaml`, `xml`) are asked for from the server and shown as the text they are.

**A mistake is shown where it is.** An error that has a place (`position`, `docs/sql-front-end.md`, section 3.4) is shown with the word selected in the SQL editor. A statement that
is wrong in a way that the page knows how to help (a key that is in several contexts) has a button that does it (*Choose a context*).

**Chips and clicks.** A click on a chip writes a `SELECT` of it in the editor, and with *Join on click* ticked the table is joined to the `SELECT` that is
there (`docs/joins.md`, section 6). The columns of an alias are offered in the editor as a statement is typed. Everything that a click does is a statement
that can be read in the editor or in the Trace window; the page keeps no state of its own about the data.

**Forms.** A form (a new table, a new list, a new view, a change of a column, an index) shows the statements that it will run while it is filled in, and runs them in
order when it is sent. The page therefore does nothing that a person could not type: a form is a way to write the SQL, with the names and the types checked. A
statement that makes or drops a database (also `RESTORE`) or a context makes the page read the lists of them again, whichever way it came.

## 6. The shell in the page

The **Shell** is the command line of sunset in a palette. A person gets the prompt of the shell (`sunset(shop*@acme/sales, read)>`), Enter that runs a statement that is complete or goes on
on the next line, Tab that completes, the arrows for what was typed before, `help`, `format` and `set`, and the history of the session of the page. It is **not a second
implementation**: what is typed is cut into statements by the code of the shell in the server (`POST /v1/prompt/split`, which does what `sql_pending_add`
does) and completed by it (`POST /v1/prompt/complete`, with the names that the session sees; a `backend_session` of the engine answers, `docs/shell.md`, section 1),
so the page and the shell never disagree about where a statement ends or what a Tab gives. The statements run in the **session of the page**, so the page and the
Shell are in the same database, context and transaction, and what the page changes of them (a database, a context, a transaction) is written in the Shell as the command that
does it.

The **Help** palette shows the help of the shell (`GET /v1/help`) with a search; it is the same topics and the same words as `help` (`docs/shell.md`, section 5).

## 7. Decisions

| Question | Decision | Why |
|---|---|---|
| How the page is delivered | one HTML file, built into the program and served at `/` | no web server, no other file, and the page always fits the API of the server that serves it |
| One script and one style | in the file, hashed in the policy | the policy allows exactly that code, and a change to the code changes the hash |
| What the browser may load | nothing from outside: `default-src 'none'`, `connect-src 'self'` | a hole in the page cannot send the token anywhere |
| Markup from text | never; text is put in as text | a value from the database cannot be markup |
| The token | in memory only; local storage holds the theme and nothing else | a stolen disk or a shared browser profile holds no token |
| The language | no second copy of it in the page; the help, the splitting and the completion are the server's | the page and the shell can never disagree |
| One request at a time | a chain of promises | a session has one request in flight |
| Paging | 15 rows, in the page, from a whole answer | turning a page costs nothing and the server limits the answer |
| Forms | they write SQL, shown before it is run | the page does nothing a person could not type, and the SQL can be read and kept |
| Values | parameters, checked against the type in the page | no value is ever part of a statement |
| A session that ended | log in again, say that the locks are gone, and enter the context again | the same as the shell, and no cell is edited as if the lock were still there |
| The theme | tokens shared with the other pages, copied in by `make theme`, and checked by the tests | the page has to be one file, and the pages look alike |

## 8. Not included

- **A second page, or a file beside the page.** Everything is in `web/console.html`.
- **Libraries.** The page has no framework, no chart library and no editor component; it is plain script and takes about 270 kB.
- **Offline use, a stored session or "remember me".** The token is typed again after the page is reloaded.
- **Several windows of one session.** A session belongs to one page, and two pages are two sessions.
- **Charts.** A result is a table or text.
- **Editing a join, a union or a grouped answer.** Only a table, or a view that can be written, is edited (`docs/writable-views.md`, section 7).
- **A client for a program.** An application uses the API (`docs/remote.md`, section 5); the page is for people.

## 9. Tests

1. **The rules of the page** (`tests/test_console.c`, part of `make test`). The page has exactly one script and one style; the policy has their hashes
   and nothing else is allowed (`test_policy`); the page has no `style=` attribute and no `onclick`, `onload`, `onerror` or `onsubmit`, no `http://` or
   `https://`, no `src=`, no `<img>` or `<iframe>`, no `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval(` or `new Function`, no
   `sessionStorage` or `document.cookie`, `localStorage` in exactly two places (the theme, under one key), strict mode, and a declared language and character
   set (`test_page_rules`). `test_value_list` checks that the list of values that sunset makes (`NOW`, `GUID`, ...) in the page has every one that the engine has (`docs/values.md`, section 2).
2. **The theme.** `make theme-check`, run by `make test`, fails when the page or a page of `docs/` is out of date with `web/sunset-theme.css`.
3. **The page in a browser.** `make browser-test` (`tests/browser/console_test.py`) starts a real `sunset serve` and drives headless Firefox through
   `geckodriver`, with a small WebDriver client of its own (`tests/browser/webdriver.py`, no Python packages). It runs more than five hundred checks: the login
   and the policy (a script that the policy blocks fails here), tables, lists and views as chips, the tabs and the palettes, the locks and the editing of cells, a new row and a delete, the
   designer of a table, a statement that waits for a lock and is cancelled, the contexts and the breadcrumb, a transaction and its bar, the Shell and its Tab, the
   help and its search, the themes, and a session that is replaced. It is not part of `make test`, because it needs Firefox and `geckodriver`.
4. **The server side.** The endpoints that the page uses are tested with the rest of the API (`tests/test_api.c`, `tests/test_server.c`, `docs/remote.md`, section 12), and the
   fuzz test sends damaged requests to them.
