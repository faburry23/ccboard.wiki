# Protocol

The board and the server talk in JSON frames over one WebSocket. The desktop app and a
browser tab use the same one. This page is the short version. The full list of frames,
with every field, is in the repository:
[docs/PROTOCOL.md](https://github.com/faburry23/ccboard/blob/main/docs/PROTOCOL.md). A
test checks that it names every frame type in `crates/core/src/protocol/frames.rs`.

The protocol is ccboard's own, between its board and its server. It is version 1 and has
no stability promise: a client of your own may break with a new release. To script
ccboard, the [[Command Line]] is the safer way.

## Connecting

The server listens on `127.0.0.1`, on a random free port unless `--port` names one.
`ccboard serve` prints the address with the token: `http://127.0.0.1:<port>/?token=<token>`.
The token is random and new at every start.

1. Connect to `ws://127.0.0.1:<port>/ws` and send the first frame:

   ```json
   {"type":"hello","v":1,"token":"<token>","client":"board"}
   ```

2. The server answers `welcome`, with its version, process id and start time:

   ```json
   {"type":"welcome","v":1,"server":{"version":"0.2.0","pid":4242,"started":"2026-12-03T10:00:00.000Z"}}
   ```

   A wrong token closes the socket with code **4403**. A right token with a `v` that is
   not the server's protocol version, or with none, closes it with **4426**. No `hello`
   within 10 s closes it with **4408**. After 4403 and 4426 the board does not
   reconnect.

   `v` is the protocol version, 1 today, the same number in `hello` and `welcome`. Each
   side checks the other's. A board that gets a `welcome` with another version applies
   no frame, closes, and says "this page is from another version of ccboard: reload".
   The desktop app bundles both sides, so the case is a browser tab left open across an
   update of `ccboard serve`.

3. Subscribe to a session:

   ```json
   {"type":"subscribe","sub":"main","project":null,"history":"all"}
   ```

   `sub` is a name you choose; every frame about this subscription carries it.
   `project: null` means the session of the server's own folder; a path means that
   project; `"any": true` means the newest running session anywhere.

4. The server sends, in order: `session` (which session, or `none` when there is none),
   `snapshot` frames with the history, a `state` frame per slice, then live frames.

5. Send `ping` every 20 s. The server closes a connection that was silent for 60 s. The
   board reconnects after 1, 2, 4, 8, then 15 s.

6. When the server's update loop keeps failing (5 times in a row), it sends every client
   an `error` with code `tick_failing` and closes. Until the loop succeeds again, a new
   socket is closed (1013) after `hello`, with no `welcome`. The board reconnects with
   the same waits and says "disconnected" meanwhile.

Requests whose `Origin` does not match their `Host` are refused.

Every request, the WebSocket's upgrade included, must name the server in its one `Host`:
`127.0.0.1`, `localhost` or `[::1]` at any port (so a forwarded port works: `ssh -L
9000:127.0.0.1:<port>`), behind `tailscale serve` this machine's tailnet name, or a host
given with `ccboard serve --allow-host` (`NAME` at any port, `NAME:PORT` at that one
only). Any other is answered 403. `X-Forwarded-Host` makes an `Origin` the board's own
only when it is the tailnet name or an allowed host.

## History, events and slices

- **Events** are the facts read from the log, each with `kind`, `turn` and `seq` (its
  log line). The first `snapshot` holds the newest 2,000 events, in chunks of about
  1 MB (`more: true` until the last). The last chunk's `before` says how many older
  events were left out.
- **`history`** brings one older turn's events back, as `events` frames with
  `history: true`.
- **Slices** are the derived state: `turns`, `calls`, `files`, `diffs`, `tests`,
  `todos`, `cost`, `context`, `questions`, `background`, `errors`, `web`, `git`,
  `timing`, `findings`. A `state` frame carries one of:

  | Field | Meaning |
  |---|---|
  | `snapshot` | the whole slice |
  | `delta` | one change |
  | `deltas` | the slice's changes of one tick, in order |

  A change is `{"op":"upsert","key":"…","value":{…}}`, `{"op":"remove","key":"…"}` or
  `{"op":"set","value":{…}}` (the whole slice replaced). The key is a call id, a path, a
  turn number, a task id or an entry's number, depending on the slice.
- The `cost` slice sends no `set`. Each of Claude's messages sends an `upsert` keyed by
  its turn number (that turn's entry of `per_turn`) and an `upsert` keyed `totals` (every
  other field). Any other change sends `totals` alone.
- `calls`, `diffs`, `findings` and `errors` keep their newest 5,000 entries; `dropped`
  counts the rest.
- Unknown frame types and unknown fields are ignored by both sides. The board also
  ignores a slice or a delta `op` it does not know, with one warning each.

## The main frames

Client to server:

| Type | Main fields | Meaning |
|---|---|---|
| `hello` | `v`, `token`, `client` | the first frame; `v` must be the server's protocol version |
| `subscribe` | `sub`, `project?`, `session?`, `any?`, `history?` | follow a session |
| `unsubscribe` | `sub` | stop |
| `select` | `sub`, `turn`, `call?`, `file?`, `seq?`, `src?` | the user selected something; sent on to the other clients of that session |
| `history` | `sub`, `turn` | the events of one turn |
| `state_get` | `sub`, `slice` | the whole of one slice again |
| `sessions` | `query?`, `day?` | the archived sessions |
| `search` | `query?`, `kind?`, `limit?` | full-text search |
| `replay` | `session`, `speed?`, `paused?` | play an archived session back |
| `export` | `session`, `format`, `redact?`, `full?`, `turn?` | an export as text |
| `notes_get`, `notes_set`, `marks_get`, `marks_set` | `sub`, …; the two `_set` also `req?` | notes and bookmarks. The answer goes to the asking client only; the board says "saved" or "bookmarked" when it comes back, and "not saved:" with the message at an `error` ([Request ids](#request-ids)) |
| `settings_get`, `settings_put` | `values?`; `settings_put` also `req?` | settings |
| `panes` | | the installed user panes |
| `query` | `pane`, `sql`, `params?`, `limit?` | read-only SQL for a user pane that was allowed the database. Eight run at once, over every client, and four of one pane id at most: one more is answered at once with the error "busy: too many queries are running, ask again in a moment" |
| `ping` | | every 20 s |

Server to client:

| Type | Main fields | Meaning |
|---|---|---|
| `welcome` | `v`, `server` | the answer to `hello` |
| `session` | `sub`, `session`, `meta`, `switched` | which session; after `switched: true` the board resets its panes |
| `none` | `sub`, `project`, `recent` | no session yet |
| `snapshot` | `sub`, `events`, `more`, `tail_seq`, `before?` | history, in chunks |
| `events` | `sub`, `events`, `replay`, `history`, `more?`, `turn?` | new events, or a `history` answer |
| `state` | `sub`, `slice`, `snapshot?`, `delta?`, `deltas?` | a slice, or its changes |
| `status` | `sub`, `state`, `detail`, `since`, `doing` | Claude's state: on change, and every 5 s |
| `select` | `sub`, `turn`, `call`, `file`, `seq`, `src`, `origin` | a selection made in another client |
| `live` | `sessions` | every Claude Code session running now; right after `welcome` and on change |
| `recorder` | `sub`, `on`, `stopped?` | whether this server records the session; `stopped` says why not, for one when another ccboard owns the data folder |
| `skipped` | `sub`, `counts`, `shapes` | log lines the adapter did not understand: counts and shapes, never values |
| `error` | `code`, `message`, `sub?`, `req?` | something was refused; the connection stays open |
| `pong` | | the answer to `ping` |

The full document has about forty rows for each direction. The rest cover files and diffs,
layouts, statistics, the day view, approvals, replay control, background task output,
risk rules, the webhook test.

## Request ids

Some requests may carry `req`, any short string the client chooses: `replay`,
`rules_init`, `file_diff`, `sessions`, `sessions_keep`, `sessions_keep_project`,
`sessions_delete` and `export`. It comes back unchanged
on the answer and on every `error` the request causes, so a client can tell whose answer
arrived. An `error` for a request that gave no `req` has none.

The requests that save may carry one too: `notes_set`, `marks_set`, `layout_put`,
`layout_delete` and `settings_put`. One that does is answered exactly once, to the
asking client: its usual answer (`notes`, `marks`, `layout`, `layouts`, `settings`) with
the same `req` when it was saved, or an `error` with it when it was not:

| `code` | When |
|---|---|
| `no_session` | the subscription of a `notes_set` or `marks_set` follows no session |
| `wrong_session` | it follows another session than the request's `session` |
| `unknown_rule`, `too_big` | a `settings_put` was refused |
| `write_failed` | the database refused the write: nothing was saved. The reason is in the debug log, not in the message |
| `read_failed` | it was saved, and the answer could not be read back |
| `no_store` | there is no database |

Without `req` these requests are answered as before: the usual answer without one, and
no answer at all when the subscription follows no session or the write failed. Adding
the field did not change the protocol version: a side that does not know it ignores it.

The board sends a `req` with `notes_set` and `marks_set`. It says "saved" or
"bookmarked" at the answer, "not saved:" and the message at an `error`, and "not saved:
no answer" after 5 s without either.

## HTTP

| Path | Token | What |
|---|---|---|
| `GET /` and the board's files | the page takes it from the address | the board |
| `GET /api/health` | none | the version |
| `GET /api/export/<id>?format=&redact=&full=&turn=` | `Authorization: Bearer <token>` | an export; redaction is on unless `redact=0` |
| `GET /panes/<id>/…` | none | an installed pane's own files, never session data |
