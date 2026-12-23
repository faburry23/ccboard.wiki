# Looking Back

ccboard records the sessions you have had on a board, so you can find, replay and export them later.

**One thing first.** Everything on this page depends on **recording**, which is on by default.

- A session is recorded once it has been on a board while ccboard was running. A session you ran while ccboard was closed is not there. Neither is a running session you never opened: one that only had a tab or a card on Home.
- With recording off, new sessions are not kept, searched or counted.
- Recorded sessions are removed after 90 days, or when they pass 2,000 MB together, oldest first. Change both in Settings. `0` means no limit.

## Sessions

`s` opens the Sessions screen: every recorded session, newest first, with a search box.

| You want to | Do this |
|---|---|
| Watch a session that still runs | It is marked ●. Choose **Follow**. |
| See an old session again | Choose **Replay**. |
| Protect a session from being removed | Right-click the row, or its ⋯ button, then **Keep**. A 🔒 marks it. |
| Protect every session of a project | **Keep this project's sessions**. |
| Resume it in Claude Code | **Copy resume command**, then paste it in a terminal. ccboard never runs it. |
| Delete a session | **Delete…**. It asks first. Its notes and bookmarks stay unless you tick the box. |

Tick several rows to act on all of them. Shift+click ticks a range.

Kept sessions and kept projects do not count toward the size limit. Only the others are removed to get under it.

A session that still runs, or that is on a board, cannot be deleted.

The delete question opens with the focus on Cancel. `Escape` closes the question, not the screen.

When a file of a session cannot be removed, the strip says "not deleted: could not be removed: …" with the file, and the session stays listed.

When another ccboard owns the data folder, the strip says "not deleted: another ccboard owns this data folder: delete it there". [[Troubleshooting]] says what to do.

Deleting removes ccboard's copy only. Claude Code's own log is never touched.

Under the table you see how much disk space the recorded sessions and the index take.

### The day view

At the top of the Sessions screen is a year of squares, one per day. The colour says how much happened: working time, or cost, turns or the test pass rate.

Hover a square for that day's numbers. Click it to list only that day's sessions.

## Search

`S` opens Search. It searches every recorded session.

**What it covers:**

| Kind | What is searched |
|---|---|
| prompts | What you typed. |
| answers | Claude's final answer of each turn. |
| commands | The text of the shell commands Claude ran. |
| files | The paths of the files Claude changed. |
| notes | Your own notes. |

**What it does not cover:**

- The output of commands.
- The content of files and diffs.
- Files Claude only read.
- Claude's progress notes and thinking between answers.
- Calls to tools other than the shell.
- Sessions that were not recorded.

To find text in a command's output, open the session and use the filter (`/`) in the Commands pane.

**How to type a search:**

- Plain words match whole words only. `zebr` does not find "zebras".
- A search with any of `. ^ $ * + ? { } [ ] \ | ( )` is read as a regular expression, when it is a valid one. So `zebr.*` finds "zebras", and `main.rs` also finds "mainXrs".
- Text that is no valid regular expression, or that repeats a repetition, such as `C++`, is searched as typed.
- To search for one of those characters as itself, put `\` before it: `main\.rs`.
- Pick a kind to search only that kind.

`Enter` or a click on a hit opens that session as a replay, at the hit's turn. `y` copies the hit's line. **more** shows the next fifty.

**Your past prompts.** Choose the kind "prompts" and type nothing. You get your newest prompts from every session, ready to copy.

## Replay

A replay shows a recorded session on the board again, as if it were happening.

Start one from Sessions, from a search hit, or from Home. It opens as a tab marked ▶. Your live session's tab is one click away.

The replay bar:

| Button | Key | What it does |
|---|---|---|
| ⏮ | | Start again |
| ⏸ ▶ | `Space` | Pause and resume |
| ⏭ | `.` | To the next turn |
| ⏩ | `>` | To the end |
| speed menu | | Change the speed |
| turn field | | Type a later turn and press `Enter` |
| back to live | | Return to the live session |

A replay only goes forward. To see an earlier turn, start it again.

After `Enter` in the turn field, the keyboard is the board's again, so `Space` pauses.

A click on a session's tab leaves the replay for that session. That is also true for the tab of the session being replayed.

A replay at full speed waits at its first turn, paused. Step through it, or press `Space` to show the rest at once.

## Export

`e` opens Export. It saves the session on the board as a file.

- **Formats:** Markdown, HTML, JSON, or a review. The review says how each test run ended, in the Tests pane's words: "tests: failed" when the output shows the build broke, "tests: result not known (no test ran)" when the summary counts no test, "tests: result not known (exit status hidden)" when no summary was read and the exit status is not the runner's.
- **Only turn N:** with a turn selected, tick this to export just that turn.
- **Full outputs:** off by default. Without it, long command outputs are shortened.
- **Redact secrets:** on by default.

The desktop app asks where to save. A browser tab downloads the file.

### Redaction: read this before you share an export

Redaction replaces things that look like secrets, and your home folder, user name, machine name and e-mail addresses. The home folder and the user name are also taken out of a Windows path, however it is spelled. That was not run on Windows.

It looks for known shapes:

- API keys and tokens of common services, among them Slack webhook addresses, npm tokens, Azure storage keys, and GitLab, Slack app and DigitalOcean tokens.
- Private keys.
- A password inside an address, and a secret in an address's parameter.
- A secret given to a command's flag: `curl -u`, `curl --proxy-user`, `--db-password`, `--auth-token`, `--passphrase`, `--secret-access-key`, `mysql -p…`, `mongosh -p`, `redis-cli -a`, `sshpass -p`, `docker login -p`.
- A password after a JSON body in a `curl` or `mysql` command.
- A key or token sent in a header, such as `Authorization`, `api-key` or `PRIVATE-TOKEN`.
- A `Cookie:` header's whole value, and a `Set-Cookie:`'s first value.
- `.netrc` and `.npmrc` credentials.
- A settings line such as `NAME=value` or `password: value`, among them `DB_PASS=` and `MYSQL_PWD=`.
- `name=value` inside a line, when the name ends in password, passwd, secret, token or api_key and the value looks like a secret.
- A Kubernetes or compose `name:` and `value:` pair.
- What stands under a name that says secret, like `password`, `secret`, `token` or `api_key`, in JSON too: text with blanks, a number, a list.
- Long random-looking strings.

A name that counts tokens is not a secret's name: `MAX_TOKENS=4096` and `token_type` are left alone. A value under a name about a secret, such as `…_FILE`, `…_ENV` or `…_VERSION`, is replaced only when it looks like a secret itself. A path and a version stay.

**It is best-effort.** It finds patterns. It does not understand your session.

- It is known to miss a password written in a sentence, a flag's bare value with no digit in it (`--token abcdefgh`), and a secret with no label at all.
- A secret with no recognizable shape stays.
- Things that are private but not secrets stay: project names, customer names, file paths, internal addresses, the code itself.

**Read an export before you share it.** Search it for the names and values you would not want public.

### From the command line

[[Install]] says where the `ccboard` command is.

```
ccboard export --redact
```

**`ccboard export` does not redact unless you add `--redact`.** This is the opposite of the board, where redaction is on by default.

With `--redact` it also writes a report next to the export, `<file>.redact.txt`, that says what kinds of things were replaced. The report never contains the secrets.

`ccboard export --help` lists the other options.

## Notes and bookmarks

- `b` bookmarks the selected turn with a label. `B` jumps to the next bookmark.
- The Notes pane keeps your notes with the session.

Both are kept when old sessions are removed.

Notes and bookmarks you make while the board is disconnected are not lost. The board says "not saved yet: disconnected", keeps them, and sends them when it is connected to that session again. It says "saved" or "bookmarked" only once the server has answered.

When the server could not save them, the board says "not saved:" and why. With no answer within 5 seconds it says "not saved: no answer". What you typed stays in the Notes editor, and the next keystroke sends it again.

If you installed the hook, your notes follow you into the next session after `/clear` or a fresh start in the same folder.
