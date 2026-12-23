# Architecture

ccboard reads the log files Claude Code writes, works out a picture of the session, and
shows it on a board of panes. It never sends anything to Claude Code.

## The pieces

| Piece | Where | What it is |
|---|---|---|
| Core | `crates/core` (`ccboard-core`) | A Rust library: parsing, state, watchers, the archive, the database, exports, the hub. **No network code** |
| Server | `crates/serve` (`ccboard-serve`) | An axum server on `127.0.0.1`: serves the board's page and one WebSocket, checks the token, posts the webhook, runs `tailscale serve` when asked |
| Command | `crates/cli` (`ccboard`) | The command line ([[Command Line]]); `ccboard serve` starts the server |
| Desktop app | `app/src-tauri` | A Tauri 2 shell: starts the same server inside its own process, opens a window on it, adds the tray, the menu and notifications |
| Board | `app/src` | A React page. It is the same page in the app's window and in a browser tab |
| Pane SDK | `sdk/pane-sdk` | A small module a user's own pane talks to the board with ([[Your Own Panes]]) |

There is one transport: a WebSocket from the board to the local server. The desktop app
does not use Tauri's own messaging for the board. So what works in the window works in a
browser, where it is easier to debug.

## From a log line to a pane

```
Claude Code
   │ appends a line
   ▼
~/.claude/projects/<project>/<session-id>.jsonl
   │
   ▼                         crates/core/src/follow/
tailer ── reads from its saved byte offset, splits whole lines
   │
   ▼                         crates/core/src/adapter/claude/
adapter ── one line in, zero or more events out; unknown shapes are counted, not fatal
   │
   ├──► watchers ── may add Finding events          crates/core/src/watch/
   │
   ▼                         crates/core/src/state/
state ── applies events to 15 slices, gives back deltas
   │
   ├──► recorder ── copies raw lines to the archive  crates/core/src/store/archive.rs
   │    indexer ── writes rows to SQLite             crates/core/src/store/index.rs
   ▼                         crates/core/src/protocol/hub.rs
hub ── one follower per session, one queue of frames per client
   │
   ▼                         crates/serve/
server ── drains each queue into that client's WebSocket
   │  frames: events, state, status
   ▼                         app/src/transport/, app/src/store/
board ── applies frames to its store; panes that read those slices redraw
   │
   ▼                         app/src/userPanes/
a user pane ── gets its slices through messages into a sandboxed frame
```

Step by step:

1. **Locator** (`follow/locator.rs`) finds the session for a project folder: a pointer
   file the hook wrote, else a live Claude Code process in that folder, else the newest
   log in the project's log folder.
2. **Tailer** (`follow/tailer.rs`) is woken by a file-system notification, or polls once a
   second when watching fails. It reads from its saved offset to the end and keeps a
   partial last line for the next read. It notices a replaced or truncated file.
3. **Adapter** (`adapter/claude/`) turns each line into events (`model.rs`): `UserPrompt`,
   `AssistantText`, `ToolCall`, `ToolResult`, `Usage` and so on. What it does not
   understand is counted and parsing goes on ([[Log Format]]).
4. **Watchers** (`watch/`) look at each line's events and may add `Finding` events: a
   dangerous command, a secret, an unverified claim, a loop. A finding never holds the
   secret. Your own risk rules come from `rules.toml` in the data folder.
5. **State** (`state/`, one file per slice) applies the events. The slices are `turns`,
   `calls`, `files`, `diffs`, `tests`, `todos`, `cost`, `context`, `questions`,
   `background`, `errors`, `web`, `git`, `timing`, `findings`. Everything a pane shows
   is in a slice; the board computes nothing from raw events.
6. **Follower** (`follow/follower.rs`) ties 2 to 5 together for one session. Each poll
   gives a batch: new events, the deltas to the slices, and Claude's live status, read
   from Claude Code's own status file (or inferred from the log when that is missing).
   It keeps at most 20,000 events or 24 MiB of them for jumps into old turns.
7. **Recorder and indexer** (`store/`), while recording is on: the raw lines are appended
   to the archive, and rows are written to SQLite ([[Data and Schema]]).
8. **Hub** (`protocol/hub.rs`) holds one follower per followed session, shared by every
   subscription that wants it. It turns batches into frames and puts them on a queue per
   client. A client 1,000 frames behind is dropped and reconnects.
9. **Server** (`crates/serve`) sends each queue down its WebSocket and feeds the client's
   frames to the hub ([[Protocol]]).
10. **Board**: `app/src/transport/` holds the WebSocket client with reconnect;
    `app/src/store/apply.ts` applies each frame to a Zustand store, one part per
    subscription. A pane (`app/src/panes/<name>/`) reads only the slices its manifest
    lists, through the store's hooks. No pane touches the transport.
11. **User panes** (`app/src/userPanes/`): the board forwards the listed slices, events
    and props to the pane's frame with `postMessage`, and answers its requests.

**Replay.** A follower that starts on a log with content reads all of it first and marks
those batches as replay. The same path plays back an archived session.

## Threads

The hub is one loop on one thread. It ticks when a watched folder changes, and at least
once a second, and it decides what to send under one lock. Anything slow is handed to a
worker thread so the lock is not held, and the worker wakes the hub when it is done.

A tick that fails ends alone: the loop carries on, and notes, settings and other saved
data keep working. After five failed ticks in a row the hub drops its clients, so a
board says "disconnected" and does not show stale data as live. A loop that hangs,
rather than fails, is not noticed.
These are the workers the server and the hub start, as read in `crates/serve/src/lib.rs`
and `crates/core/src/protocol/` (the desktop app starts more of its own for the tray
and the menus):

| Thread | Started | Does |
|---|---|---|
| hub | once | the loop above |
| server runtime | once, 2 workers | the tokio runtime that serves HTTP and the WebSockets |
| `ccboard-follow` | when a new session is found | watches its folders and reads its log up to the end (slow for a big one) |
| `ccboard-record` | when a session's archive must be taken over | brings the archive's copy up to date |
| `ccboard-git` | per read | runs the read-only `git` commands for the `git` slice, with everything a repository's git config could make git run turned off |
| `ccboard-history` | per request | reads one old turn's events from the log |
| `ccboard-query` | per request, eight at once at most, four of one pane | runs one pane's SQL query; one more is answered "busy" |
| `ccboard-vacuum` | after archived sessions are deleted | compacts the database |
| unnamed | per webhook post or test | posts to the webhook address (`crates/serve`) |

A slow client never stalls the others: the hub only queues, the server sends.

## The archive and the index

- The **archive** is a byte copy of each followed log under the data folder, with a small
  `meta.json` beside it. It is the source of truth.
- The **index** is one SQLite file with full-text search. `ccboard reindex` rebuilds its
  session tables from the archive. Each session's rows record the indexer version that
  wrote them, so rows from an older indexer are rebuilt by themselves.
- The database records its schema version. An older ccboard refuses a data folder a
  newer one wrote.
- Your notes, bookmarks, layouts and settings are in the same file and are not rebuilt.

Both are described on [[Data and Schema]].

## The hook

`ccboard hook` is the one thing Claude Code runs for ccboard, when you registered it. It
writes small files under ccboard's data folder: which log a new session uses, a wake
file so the board refreshes at once, and a mark when a session ends. Without the hook
ccboard still works: the locator falls back to Claude Code's own session files and to
the newest log in the project's folder.

## Where to read more

In the repository:
[docs/SPEC.md](https://github.com/faburry23/ccboard/blob/main/docs/SPEC.md) (sections 5
to 9 are the design),
[docs/PANES.md](https://github.com/faburry23/ccboard/blob/main/docs/PANES.md) (writing a
built-in pane),
[docs/SECURITY.md](https://github.com/faburry23/ccboard/blob/main/docs/SECURITY.md)
(every path read and written).
