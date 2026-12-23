# Command line

The `ccboard` command reads the same data folder as the desktop app. This page lists every
command with its flags, examples and its exit codes, as the code has them
(`crates/cli/src/`).

To get the command without the desktop app, from a copy of the repository:

```
pnpm -C app install && pnpm -C app build
cargo install --path crates/cli
```

## Rules that hold for every command

- `ccboard --help` lists the commands; `ccboard <command> --help` lists a command's flags
  and ends with examples. `ccboard --version` prints the version. `hook` and `measure`
  are not in the list: they work, and `ccboard hook --help` answers
  ([internal commands](#internal-commands)).
- **A command that fails** prints `ccboard: <the error>` on standard error and exits 1.
  The one exception is `status`, which exits 6 on an error, because its 1 means "your turn".
- **A command that finds nothing** often exits 1 too, with nothing on standard error. The
  table below says which do. A script cannot tell "nothing found" from "failed" by the
  exit code alone: look at standard error.
- A wrong flag or a missing argument is refused by the argument parser (clap) before
  ccboard's own code runs. The exit code is then the parser's, not one from the tables
  here, and for `status` it can look like a state. Try a `status` line by hand before a
  script relies on its exit code.
- **An option's value that the command does not know is an error** that names the ones
  it knows, with exit 1: `stats --format`, `grep --in`, `export --format` and
  `export --only`. For example `unknown kind "foo" (commands, files, prompts, answers,
  notes)`.
- **Where a command asks `[y/N]`** (`init`, `import-ccview`, `config import`,
  `panes install`), `y`, `Y` or `yes` says yes. Anything else says no, an empty line
  included. `--yes` on each skips the question.
- **A data folder written by a newer ccboard is refused.** A command that opens the
  database prints `this data folder was written by a newer ccboard (schema N; this one
  knows M): update ccboard, or point CCBOARD_DIR at another folder` and exits 1, and
  `serve` does not start.
- Two environment variables move the folders: `CCBOARD_DIR` (ccboard's data folder) and
  `CLAUDE_CONFIG_DIR` (Claude Code's folder, `~/.claude` by default). `CCBOARD_DEBUG=1`
  turns the debug log on for one run.

## Exit codes at a glance

| Command | 0 | 1 | Other |
|---|---|---|---|
| `status` | Claude is working | your turn | 2 needs approval, 3 needs input, 4 not running, 5 no session, 6 an error |
| `sessions`, `grep`, `stats`, `history`, `approvals` | rows were printed | nothing found, or an error | |
| `query` | the statement ran (also with no rows) | an error (not read-only, bad SQL, no database yet) | |
| `export` | written | an error (unknown format or stream, no such session) | |
| `clean`, `reindex`, `audit`, `debug` | done | an error | |
| `serve`, `panes dev` | stopped with Ctrl+C or SIGTERM | could not start | |
| `ps` | processes listed | no ccboard process is running | |
| `ps --kill` | always, also when nothing was stopped | an error | |
| `init` | added (also with `--yes`), already there, or you said no | an error (settings file unreadable or not JSON) | |
| `import-ccview` | imported, or you said no | nothing to import, or an error | |
| `config export` | written | an error | |
| `config import` | imported, or nothing to change | you said no, or an error | |
| `panes install`, `panes list`, `panes remove` | done | an error (manifest refused, pane not installed) | |
| `hook` | always | never | |
| `measure` | the table was printed | an error (no process to sample) | |

Known inconsistencies, so they do not surprise you:

- Saying no at a question exits 0 in `init` and `import-ccview` and 1 in `config import`.
  All three print `Nothing changed.`
- `query` with no rows exits 0; `sessions`, `grep`, `stats`, `history` and `approvals`
  with no rows exit 1.
- `ps` with nothing to list exits 1; `ps --kill` with nothing to stop exits 0.

## Which session a command means

`status` takes these three; `export` and `serve` take `--project` only.

| Flag | Meaning |
|---|---|
| `--project DIR` | the session of that project folder (default: the current folder) |
| `--any` | the newest session in any project |
| `--session ID\|PATH` | one session: its id, or the path of its log |

## status

Claude's state in one line, for a status bar or a script. It reads Claude Code's live
status file and the last 64 KB of the log, not the whole log.

| Flag | Meaning |
|---|---|
| `--short` | no elapsed time |
| `--json` | one JSON object: `state`, `detail`, `since`, `doing`, `inferred`, `session`, `path`, `code` |
| `--project`, `--any`, `--session` | which session (above) |

```
$ ccboard status --short
◐ WORKING · $ git push --force origin main

$ ccboard status --any --json
```

The lines it prints: `◐ WORKING 3m05s · <what>`, `✓ YOUR TURN 45s`,
`⚠ NEEDS APPROVAL · <what>`, `⚠ NEEDS INPUT · <detail>`, `▣ DIALOG OPEN`, `○ NOT RUNNING`,
`– no session`. With no session, `--json` prints `{"state":"no_session","code":5}`.

In a shell prompt or script:

```
ccboard status --short; case $? in 1) echo "Claude is done";; 2|3) echo "Claude waits for you";; esac
```

## sessions

Lists archived sessions, newest first: start time, turns, size, `kept`, the first 8
characters of the id, the folder, the title. The last line is the count (`3 sessions`).

| Flag | Meaning |
|---|---|
| `QUERY` | only sessions whose title, folder or id contains this |
| `--limit N` | how many to show (30) |

```
ccboard sessions
ccboard sessions demo --limit 5
```

After an update that reads the logs differently, the first of `sessions`, `grep`,
`stats`, `history`, `approvals` or `export` you run indexes the archived sessions again.
It happens once and can take a while. `reindex` does the same for every session.

## grep

Searches every archived session: commands, changed files, prompts, answers and notes.
Each hit is a line with the session's start, its short id, the turn, where it was found
(`$`, `file`, `you`, `claude`, `notes`) and the text, cut at 160 characters.

| Flag | Meaning |
|---|---|
| `PATTERN` | words, or a regular expression |
| `--project DIR` | only sessions of this folder and below |
| `--in KIND` | where to look; repeat it for several: `commands`, `files`, `prompts`, `answers`, `notes`. Another word is an error that names these five |
| `--since DAYS` | only sessions active in the last DAYS days |
| `-i` | ignore case |
| `--limit N` | most rows shown (50) |

```
ccboard grep pytest
ccboard grep "force" --in commands --since 7 -i
```

## stats

Per day and project: sessions, turns, cost, Claude's working time, your waiting time,
commands (and failures), tests.

| Flag | Meaning |
|---|---|
| `--days N` | sessions active in the last N days (7) |
| `--all` | every project (default: the current folder's) |
| `--project DIR` | this project and below |
| `--format table\|json` | `table` by default. Another word is an error: `unknown format "…" (table, json)` |

```
ccboard stats
ccboard stats --all --days 30 --format json
```

## history

Earlier sessions that changed one file: start, short id, turn, lines added and removed,
the prompt's first 80 characters.

| Flag | Meaning |
|---|---|
| `PATH` | the file |
| `--limit N` | most rows shown (100) |

```
ccboard history /Users/dev/demo/hello.py
ccboard history src/main.rs --limit 10
```

## approvals

The commands you approved by hand at Claude Code's permission prompt, most often first,
and the allow rules to paste into Claude Code's `settings.json`. Only sessions ccboard was
watching are counted. With nothing to show it still prints its heading and an empty
`"allow"` list, and exits 1.

| Flag | Meaning |
|---|---|
| `--days N` | the last N days (7) |

```
ccboard approvals
ccboard approvals --days 30
```

## export

Writes a session as Markdown, HTML, JSON or a review (per changed file, the net diff).
Prints `wrote <file>`.

| Flag | Meaning |
|---|---|
| `SESSION` | a session id, the start of one, or a log path (default: the current folder's session) |
| `--format md\|html\|json\|review` | `md` by default; another word is an error |
| `-o FILE`, `--output FILE` | the file, or `-` for standard output. Default: `ccboard-<UTC time>-<id>.<format>` in the current folder |
| `--only commands\|diffs\|conversation` | one stream only. Another word is an error: `unknown stream "…" (commands, diffs, conversation)` |
| `--full` | do not cut long outputs and diffs |
| `--lines N` | lines kept of a long output (40; at least 1) |
| `--include-thinking` | include thinking that has text |
| `--redact` | replace secrets and anonymise; also writes `<FILE>.redact.txt`, a report of what was replaced |
| `--project DIR` | with no SESSION: that folder's session |

```
ccboard export 11111111 -o -
ccboard export 11111111 --format review -o review.md
```

Two things to know. **Redaction is off unless you pass `--redact`** (exports from the
board redact by default). And with `-o -` and `--redact` the text is redacted but **no
report is written**.

## clean

Removes stale lock files from the archive. With a limit it also removes old archived
sessions. It never removes Claude Code's own logs, a session being recorded, a running
one, one updated in the last 24 hours, one you marked to keep, or your notes and
bookmarks. Beside a running app or `ccboard serve` it prints a note first: that one
applies the retention itself, and a session it is replaying may be removed under it.

| Flag | Meaning |
|---|---|
| `--dry-run` | only list what would be removed |
| `--archive-days N` | also remove archived sessions not updated for N days (0: no limit) |
| `--archive-max-mb M` | also remove the oldest until the archive is under M MB (0: no limit) |

```
ccboard clean --dry-run
ccboard clean --archive-days 30
```

## serve

Serves the board in a browser tab. It prints the address, with the token the page needs:
`http://127.0.0.1:<port>/?token=<token>`. Ctrl+C stops it.

| Flag | Meaning |
|---|---|
| `--port N` | the port (default: a free one) |
| `--tailscale` | also serve on your tailnet through `tailscale serve`; prints a second, `https://` address. It reads this machine's tailnet name from Tailscale before it starts, and stops with an error when Tailscale is not installed or not logged in |
| `--allow LOGIN` | only this Tailscale login may connect; repeat it for several |
| `--allow-host NAME` | also answer requests that name this host: a reverse proxy or a tunnel of your own, a container (`host.docker.internal`). `NAME` counts at any port, `NAME:PORT` at that one only. Repeat it for several |
| `--project DIR` | the project folder the board follows (default: the current folder) |
| `--no-record` | do not archive or index the sessions followed |

```
ccboard serve
ccboard serve --port 8123 --no-record
ccboard serve --port 4000 --allow-host host.docker.internal
```

The server answers only requests that name it: `127.0.0.1`, `localhost` or `[::1]` at
any port, with `--tailscale` this machine's tailnet name, and a host given with
`--allow-host`. A forwarded local port (`ssh -L 9000:127.0.0.1:<port>`) needs no flag.
Open the address it prints. It does not start on a data folder a newer ccboard wrote.

When the app or another `ccboard serve` already runs on the same data folder, that one
owns the folder. This one prints a note, shows the sessions, and records nothing,
applies no retention and deletes no session until the other quits. Then it takes over
by itself. [[Data and Schema]] has the rule.

## reindex

Rebuilds the database's session tables from the archive. No flags. Prints
`indexed N archived sessions`.

```
ccboard reindex
```

## query

Runs one read-only SQL statement on the database and prints a table, then `(N rows)`.
The tables are on [[Data and Schema]]. Limits: 50 rows unless you ask for more, 1,000 at
most; 5 seconds; an answer of 8 MiB at most, counted as the JSON it would be sent as;
one text value is cut at 1 MiB. A statement that builds a value over 16 MiB on the way
fails with SQLite's "string or blob too big". A pane's query is held to more than this
command is: [[Pane SDK Reference]] has its limits.

| Flag | Meaning |
|---|---|
| `SQL` | one `SELECT` (or `WITH … SELECT`) |
| `--limit N` | at most this many rows |
| `--json` | print a JSON list of objects instead of a table |
| `--params a,b` | values for the statement's `?` placeholders, separated by commas. Each is bound as text |

```
ccboard query "SELECT id, turns FROM sessions" --json
ccboard query "SELECT turn, LENGTH(text) - LENGTH(REPLACE(text,'a','')) AS a_count FROM answers WHERE session_id = ? ORDER BY turn" --params 11111111-2222-4333-8444-555555555555
```

A statement that would write is refused (`only read-only statements (SELECT, WITH ...
SELECT) are allowed`) with exit 1.

## ps

The ccboard processes on this machine: pid, how long it has run, memory, what it is,
its folder, its arguments.

| Flag | Meaning |
|---|---|
| `--kill` | stop the listed processes: SIGTERM, up to 5 s for a clean exit, then a hard kill |
| `PIDS…` | with `--kill`: only these. A pid that is not a ccboard process is left alone, and said so |

```
ccboard ps
ccboard ps --kill 4242
```

## init

Shows the hook registration for Claude Code's `settings.json` and asks whether to add it.
This is the only command that writes under Claude Code's folder. `y`, `Y` or `yes` says
yes. `--yes` adds it without asking, for a script.

| Flag | Meaning |
|---|---|
| `--print` | only print the snippet; ask nothing, write nothing |
| `--carry-over` | also register the opt-in carry-over of open to-dos on session start |
| `--yes` | do not ask: add it. Cannot be combined with `--print` |

```
ccboard init --print
ccboard init --carry-over --yes
```

## audit

Prints everything ccboard reads, writes, deletes, listens on and sends, with the real
paths on this machine and the port in use. No flags.

```
ccboard audit
```

## import-ccview

Copies what ccboard's predecessor (`ccview`) kept: archived sessions, notes, bookmarks,
layouts and keys. It asks first; the originals stay. Few people need it.

Before it asks, it says three things when they apply:

- How many of the sessions are older than the days the archive is kept. Those are marked
  to keep, so the retention leaves them.
- That what it would bring in is larger than the archive's size limit. Kept sessions do
  not count toward the limit; of the others, the retention removes the oldest.
- How many logs it skips because their name is not a session's id.

| Flag | Meaning |
|---|---|
| `--yes` | do not ask |

```
ccboard import-ccview
ccboard import-ccview --yes
```

## panes

Your own panes: see [[Your Own Panes]]. `ccboard pane` is a second name for the same
command.

| Subcommand | Flags | What it does |
|---|---|---|
| `panes install FOLDER` | `--yes`: accept what the pane asks for without asking | copies the folder in; asks about the database and each network origin |
| `panes list` | | one line per installed pane: id, version, title, `database: yes\|no`, `network:` |
| `panes remove ID` | | deletes the copy and the pane's settings |
| `panes dev FOLDER` | `--port N`; `--no-open`: print the address, open no browser | serves the pane from its folder and reloads it when a file changes |

```
ccboard panes install examples/panes/letter-count
ccboard panes dev examples/panes/clock --no-open
```

Without a terminal and without `--yes`, `panes install` asks nothing, allows nothing,
installs the pane anyway and exits 0.

## config

Settings and saved layouts as one JSON file.

| Subcommand | Flags | What it does |
|---|---|---|
| `config export FILE` | | writes the file |
| `config import FILE` | `--yes`: do not ask | shows what would change, asks, then merges: settings key by key, layouts by name |

```
ccboard config export ccboard-settings.json
ccboard config import ccboard-settings.json --yes
```

## debug

The debug log, for an app that will not open. It holds ids, times, counts and errors,
never a session's content.

| Subcommand | What it does |
|---|---|
| `debug on` | the debug log is on from the next start of the app or `serve` |
| `debug off` | off from the next start |
| `debug send` | gathers the logs into `ccboard-debug-<time>` on the Desktop (a `.zip` on macOS) and prints its path |

```
ccboard debug on
ccboard debug send
```

## Internal commands

You can run these, but they exist for ccboard itself.

| Command | Shown in `--help` | What it is for |
|---|---|---|
| `hook [--carry-over]` | no | What Claude Code runs on SessionStart, Notification, Stop and SessionEnd, once `init` registered it. Reads JSON on standard input, always exits 0. It prints nothing, except with `--carry-over`, where it prints the previous session's open to-dos on a fresh start |
| `measure [PIDS…] [--find] [--seconds N] [--interval S] [--log FILE]` | no | Samples CPU and memory of processes for the project's performance budgets. `--find` adds every ccboard process and every running Claude Code session; default 60 s, one sample a second; `--log` appends each sample to a CSV file |
| `dump-frames LOG` | no | Prints the frames a board gets for a log, as JSON. The board's tests replay them |
| `follow [--session ID\|PATH] [--project DIR]` | no | Follows one session and prints counts per batch, to measure a quiet follower. Runs until stopped |

```
ccboard measure --find --seconds 60
ccboard measure 4242 --seconds 0.3 --interval 0.1
```
