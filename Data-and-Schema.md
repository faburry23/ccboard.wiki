# Data and schema

Everything ccboard keeps is in one folder on your machine. `ccboard audit` prints the
real paths.

## The data folder

| System | Path |
|---|---|
| macOS | `~/Library/Application Support/ccboard` |
| Linux, Windows | the platform's data directory for `ccboard` |
| any | `$CCBOARD_DIR`, when that is set |

| Inside it | What | Written when |
|---|---|---|
| `ccboard.sqlite` (and SQLite's `-wal` and `-shm` files) | the database: settings, layouts, notes, bookmarks, approvals, and the index of recorded sessions | while the app or `ccboard serve` runs; also by commands that search or list |
| `archive/<session-id>.jsonl` | a copy of the session's log | while recording is on |
| `archive/<session-id>.meta.json` | the session's id, folder, title, times, turns, sizes | after each copy |
| `archive/<session-id>/tool-results/` | copies of large tool outputs | while recording is on |
| `archive/<session-id>/tasks/` | copies of background tasks' output files | while recording is on |
| `archive/<session-id>.lock` | an empty file one process holds, so only one records a session | while recording is on |
| `archive/<session-id>.keep` | an empty file: the retention never removes this session | when you keep a session |
| `sessions/<session-id>.json` | the hook's pointer: which log a running session uses | by the hook |
| `sessions/<session-id>.ended` | the hook's mark that a session ended | by the hook |
| `wake` | touched so the board refreshes at once | by the hook |
| `panes/<id>/` | an installed user pane, with `ccboard-install.json` (what you allowed) | `ccboard panes install` |
| `rules.toml` | your own risk rules | only if you create it |
| `diffs/` | a file's diff over a turn or a session, for your editor | when you ask for one on the board |
| `server.json` | the running server's port and process id | while a server runs |
| `owner.lock` | an empty file. The first long-running ccboard on the folder holds it locked while it runs | when the app, `ccboard serve` or `ccboard panes dev` starts; never removed |
| `debug-log.on`, `debug-logs/`, `debug-runs/` | the debug log | only while the debug log is on |

When ccboard makes the data folder, it makes it for your user only (mode 0700 on macOS
and Linux), and `server.json` too (0600). A folder that is already there keeps the mode
it has: on Linux, `chmod 700` it once.

Recording is on unless you turn it off (the Recording setting, or `ccboard serve
--no-record`). With recording off, nothing is archived or indexed; settings, notes and
layouts still work.

## Two ccboards on one data folder

The app, `ccboard serve` and `ccboard panes dev` can run side by side on one data folder.
The first one started holds `owner.lock` and is the owner.

- Only the owner records sessions, applies the retention, deletes sessions and posts to
  the webhook.
- Any other one only follows and shows sessions. It still saves notes, bookmarks,
  settings and layouts. `ccboard serve` says so when it starts: "note: another ccboard
  owns this data folder …". A delete asked there is refused: "another ccboard owns this
  data folder: delete it there".
- When the owner quits, another one takes over by itself within a couple of seconds.
- A session open only on the board of one that is not the owner is not recorded while
  the owner runs.
- `ccboard serve --no-record` never becomes the owner.

## The archive

- A byte copy of each followed session's log. It is ccboard's own copy: Claude Code's
  logs are never changed or deleted.
- It is the source of truth for the index. `ccboard reindex` rebuilds the session tables
  from it.
- It is not encrypted and it holds what the sessions held: prompts, commands, outputs,
  and any secret that appeared in them.

## Retention

While recording is on, old archived sessions are removed about two minutes after the app
or `ccboard serve` starts, and then once an hour. `ccboard clean --archive-days N
--archive-max-mb M` does the same by hand.

| Rule | Default |
|---|---|
| sessions not updated for this many days go | 90 (0: no limit) |
| then the oldest go until the archive is under this size | 2,000 MB (0: no limit) |

Never removed: a session updated in the last 24 hours, one being recorded, one you marked
to keep, one in a folder you keep, and your notes and bookmarks (they stay when their
session goes). The index rows of a removed session go with it.

Kept sessions and kept folders do not count toward the size limit: only the others are
measured against it and removed.

## The database

One SQLite file, schema version 2. Migrations run forward only.

The database records its schema version. A ccboard that finds a version above its own
refuses the folder: a command says "this data folder was written by a newer ccboard
(schema N; this one knows M): update ccboard, or point CCBOARD_DIR at another folder"
and exits 1, `ccboard serve` does not start, and the app runs without a database and
records nothing. 0.2.0-rc.1 has no such check.

You can read it with [`ccboard query`](Command-Line#query), and a user pane that was
allowed the database can read it with `pane.query` ([[Pane SDK Reference]]). Both are
read-only and reach every table below.

**Rebuilt from the archive** by `ccboard reindex`:

| Table | One row per | Columns |
|---|---|---|
| `sessions` | archived session | `id`, `project`, `title`, `claude_version`, `git_branch`, `started`, `last_update`, `size`, `turns`, `cost`, `archive`, `indexer` |
| `turns` | turn | `session_id`, `turn`, `prompt` (first 500 characters), `started`, `duration_ms`, `commands`, `failed`, `edits`, `tools`, `errors`, `tests_ok`, `tests_failed`, `output_tokens`, `cost` |
| `prompts` | prompt, in full | `session_id`, `turn`, `seq`, `text` |
| `answers` | final answer Claude wrote | `session_id`, `turn`, `seq`, `text` |
| `calls` | tool call | `session_id`, `id`, `turn`, `seq`, `tool`, `summary`, `command`, `status`, `duration_ms`, `exit_code`, `output_head`, `output_tail` |
| `files` | file a session read or changed | `session_id`, `path`, `reads`, `edits`, `by_command`, `created`, `last_turn` |
| `file_versions` | change to a file | `session_id`, `path`, `turn`, `seq`, `call_id`, `kind`, `added`, `removed`, `user_modified` |
| `tests` | test run | `session_id`, `call_id`, `turn`, `seq`, `framework`, `command`, `passed`, `failed`, `skipped`, `errors`, `ok`, `failing` |
| `findings` | thing a watcher noticed | `session_id`, `turn`, `seq`, `kind`, `level`, `text`, `detail`, `call_id` |
| `fts_prompts`, `fts_answers`, `fts_commands`, `fts_paths` | searchable text (FTS5) | `text`, `session_id`, `turn`, `seq` |

**Yours**, never rebuilt:

| Table | One row per | Columns |
|---|---|---|
| `notes` | session with notes | `session_id`, `text`, `updated` |
| `bookmarks` | bookmark | `session_id`, `turn`, `line`, `label`, `time` |
| `layouts` | saved layout | `name`, `tree` (JSON), `updated` |
| `settings` | setting you changed | `key`, `value` (JSON). A user pane's settings are the key `pane:<id>` |
| `approvals` | command you approved by hand | `time`, `project`, `command` |
| `fts_notes` | searchable notes (FTS5) | `text`, `session_id`, `turn`, `seq` |
| `schema_version` | migration applied | `version` |

Notes:

- Times are ISO 8601 text in UTC (`started`, `last_update`) or seconds since 1970
  (`updated`, `time`).
- `calls.output_head` and `output_tail` hold the first 3 and last 5 lines of the output,
  each cut at 1,000 characters. The whole output is in the archive, not the database.
- `calls.status` is `running`, `stale`, `ok`, `error`, `note`, `denied` or `interrupted`.
- The session tables have rows only for sessions that were recorded.
- `sessions.indexer` is the version of the indexer that wrote the session's rows. Rows
  from an older indexer are rebuilt from the archive the next time a command that
  searches or lists runs (`sessions`, `grep`, `stats`, `history`, `approvals`, `export`), or by
  `ccboard reindex`. Until then an archived session keeps its old test results. The
  desktop app alone does not rebuild them.
- `tests.ok` is empty (NULL) when a run's result is not known: no summary was read and
  the runner's exit status was hidden. `turns.tests_ok` is empty then too, and also when
  no test ran in the turn: `IS NULL` does not mean "no tests".
- `settings` holds ccboard's own settings too, the webhook address among them. A pane
  with the database permission can read it.

Two queries to start from:

```
ccboard query "SELECT id, turns FROM sessions" --json
ccboard query "SELECT turn, LENGTH(text) - LENGTH(REPLACE(text,'a','')) AS a_count FROM answers WHERE session_id = ? ORDER BY turn" --params <session-id>
```

Every column with its meaning is in the repository's
[docs/SCHEMA.md](https://github.com/faburry23/ccboard/blob/main/docs/SCHEMA.md), which is
generated from the code; a test fails when it is out of date.
