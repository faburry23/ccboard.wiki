# Pane SDK reference

The reference for `@ccboard/pane-sdk` 0.4.0 (`sdk/pane-sdk/src/index.ts`) and for what
the board and the server do with a pane's requests. For a first pane, start with
[[Your Own Panes]].

The SDK is experimental and is not on npm. It is one ES module with no dependencies:
build it (`pnpm -C sdk/pane-sdk install --frozen-lockfile && pnpm -C sdk/pane-sdk build`)
and copy `sdk/pane-sdk/dist/index.js` into your pane's folder (`index.d.ts` too, for
TypeScript).

## Functions

| Function | Signature | Returns | Rejects or fails when |
|---|---|---|---|
| `connect` | `connect(channel?: Channel, options?: { timeout?: number }): Promise<Pane>` | the `Pane`, once the board answered the page's `hello` with `init`. It answers the board's pings from then on | at once, when the page is not inside the board's frame (opened as a file or in a tab). Inside a frame it has no time limit |
| `render` | `render(pane: Pane, views: { tile(el, pane), full(el, pane) }, root: HTMLElement): Rendering` | a function that stops the drawing; it also has `.redraw()` | never. It calls `tile` or `full` by `pane.props.mode` at once and after every change, once per burst of messages, and empties `root` when the mode changes |
| `windowChannel` | `windowChannel(win?: Window): Channel` | the page's own channel to the board (`postMessage` to `parent`). `connect()` uses it by default | never |

Constants: `ASK_MS` = 30,000 (how long a call waits for the board, in ms) and
`EVENTS_MAX` = 5,000 (the events `pane.events` keeps). `options.timeout` replaces
`ASK_MS` for that pane's calls: `connect(undefined, { timeout: 60000 })`.

The class `LimitError` is exported too. A call the board refuses for one of its limits
rejects with one: an `Error` whose `name` is "LimitError", whose `limit` names the call
(`"copy"`, `"history"`, `"query"`, `"settings.get"` or `"settings.set"`) and whose
`message` is the board's sentence. Any other refusal is a plain `Error`.

**Changed in 0.4.0:** `copy` returns a promise (it returned nothing before). A pane keeps
the SDK copy it was installed with; build, copy and install again to take 0.4.0.

## The `Pane` object: data

| Member | Type | What it holds |
|---|---|---|
| `id` | `string` | the pane's id |
| `props` | `Props` | what the board says about the pane now (table below) |
| `slices` | `Record<string, unknown>` | the slices the manifest lists, by name. A slice is `null` until the board has it, and with no session: write `pane.slices.turns?.entries ?? []` |
| `events` | `BoardEvent[]` | the newest 5,000 events, only when the manifest lists `events`; an empty list otherwise. Older turns: `history(turn)` |
| `status` | `Status \| null` | Claude's state: `{state, detail?, since?, doing}`. `state` is `working`, `your_turn`, `needs_approval`, `needs_input` or `not_running` |
| `session` | `SessionInfo \| null` | `{id, path, cwd, project, title, started}`, or `null` with no session |

`Props`:

| Field | Type | Meaning |
|---|---|---|
| `mode` | `"tile" \| "full"` | `tile` while the pane is narrower or lower than the manifest's `tileThreshold` |
| `size` | `{w, h}` | the pane's size in CSS px, title row included |
| `visible` | `boolean` | `false` while a passive pane is hidden. An active pane never sees `false`: it is removed instead |
| `focused`, `zoomed` | `boolean` | the pane is the focused one; it is zoomed |
| `selection` | `Selection \| null` | what is selected on the board, by any pane: `{turn, seq?, call?, file?, src?, origin?, soft?}`. `soft` is set when a scroll, not a click, moved the board's place |
| `filter` | `string` | the text typed in the filter box for this pane |
| `atLatest` | `boolean` | the board shows the latest entries (it is not paused) |

## The `Pane` object: callbacks

Each returns a function that unsubscribes.

| Call | Called with | When |
|---|---|---|
| `onProps(cb)` | the new `Props` | any prop changed |
| `onSlice(name, cb)` | the slice's new value, whole, or `null` | that slice changed |
| `onEvents(cb)` | the new events only | events arrived (the manifest must list `events`) |
| `onStatus(cb)` | the new `Status` or `null` | Claude's state changed (the manifest must list `status`) |
| `onChange(cb)` | nothing | after any of the above |

## The `Pane` object: calls

| Call | Signature | Returns | Rejects when |
|---|---|---|---|
| `select` | `select(sel: {turn, seq?, call?, file?}): void` | nothing. Selects in every pane | never. A `turn` that is not a whole number from 0 drops the call without a word; a `call` or `file` over 4,096 characters is left out; past fifty in one second a call is left out |
| `copy` | `copy(text: string): Promise<void>` | resolves when the board took the text and asked the clipboard to take it. The pane is not told whether the clipboard did; the board shows "not copied" to the user when it refused | with a `LimitError` for a text over 1,048,576 characters or a fourth copy in one second; with a plain `Error` when the pane is not the one the user is in ("copy is taken only from the focused pane (click in the pane first)"); no answer after 30 s. On a board from 0.2.0-rc.1 it rejects after 30 s although the text was copied |
| `found` | `found({index, total} \| null): void` | nothing. Sets the filter box's counter: `index` -1 reads "3 matches", an index from 0 reads "1 of 3", `null` removes it | never. Past fifty in one second a call is left out |
| `history` | `history(turn: number): Promise<BoardEvent[]>` | that turn's events. An empty list for a turn without events, and also when the server did not answer in 10 s | a fifth request is open at once (a `LimitError`); no answer from the board after 30 s |
| `query` | `query(sql: string, params?: (string \| number)[], limit?: number): Promise<{columns: string[], rows: unknown[][]}>` | the rows | the pane was not allowed the database; the statement fails or is not read-only; it runs past 5 s or its answer past 8 MiB (see Limits); a fifth query is open at once (a `LimitError`); the server already runs eight pane queries, or four of this pane ("busy"); no answer after 30 s |
| `settings.get` | `settings.get<T>(key: string): Promise<T \| undefined>` | the value, or `undefined` for a key never set | a twenty-first `get` or `all` in one second; no answer after 30 s |
| `settings.all` | `settings.all(): Promise<Record<string, unknown>>` | all of the pane's settings | the same |
| `settings.set` | `settings.set(key: string, value: unknown): Promise<void>` | nothing | `key` is not text; the value is not something JSON can hold; the settings would pass 64 KB; an eleventh call in one second; no answer after 30 s |

## Limits

The board counts per frame. A frame the board makes anew (a reload, an active pane shown
again) starts from zero.

| What | Limit | What happens past it |
|---|---|---|
| `history` requests open at once | 4 | rejected: "too many history requests at once (4 at most)" |
| `query` requests open at once | 4 (one unanswered for 30 s no longer counts) | rejected: "too many queries at once (4 at most)" |
| `copy` | 3 in one second; 1,048,576 characters each; only from the pane the user is in | rejected: "too many copy in one second (3 at most)", "copy takes 1,048,576 characters at most", "copy is taken only from the focused pane (click in the pane first)" |
| `settings.get` and `settings.all` | 20 in one second, together | rejected: "too many settings.get in one second (20 at most)" |
| `settings.set` | 10 in one second | rejected: "too many settings.set in one second (10 at most)" |
| `select`, `found` | 50 in one second, each | a further one is left out, without a word |
| `hello` | 2 in one second | a third gets no answer. The SDK sends one |
| Errors sent to one frame | 20 in one second | a call refused after those gets no answer, and rejects after the SDK's 30 s |
| Pane queries running on the server | 8, over every pane and window; 4 of one pane (its id): two leaves or two windows of your pane share those four | rejected: "busy: too many queries are running, ask again in a moment" |
| Any call's wait for the board | 30 s (`ASK_MS`) | rejected: "no answer from the board after 30 s" |
| Rows of a query | 50 when `limit` is left out; 1,000 at most | the answer stops there, without a word |
| Time of a query | 5 s | rejected: "the query was stopped after 5 seconds" |
| Size of a query's answer | 8 MiB, counted as the JSON it is sent as | rejected: "the answer is larger than 8 MB: ask for fewer rows or shorter values" |
| A value a statement builds or reads | 1 MiB | rejected with SQLite's "string or blob too big". A stored text over 1 MiB cannot be read from a pane at all, `substr(…)` or `length(…)` of it neither; the other columns of its row can |
| The statement's text | 8 KiB | rejected: "statement too long" |
| The statement's program | 680 steps, as `EXPLAIN` lists them | rejected: "the statement does too much for one statement of a pane: ask for fewer columns or calls in one statement" |
| Columns of an answer | 64 | rejected: "too many columns in result set" |
| `LIKE` and `GLOB` in a statement | 10 in all; a pattern of 100 bytes | rejected: "a pane's statement may hold 10 LIKE and GLOB at most", "LIKE or GLOB pattern too complex" |
| A pane's settings | 64 KB as JSON, for all keys together | rejected: "a pane's settings hold 64 KB at most" |
| Events kept | 5,000 | the oldest go |
| Silence | a ping every 5 s; no message from the page for more than 10 s | the frame shows "failed · reload" |

The rejections for `copy`'s first two limits, `history`, `query` open at once,
`settings.get` and `settings.set` are `LimitError`s. The copy from a pane the user is
not in, and "busy", are plain errors.

About `query`:

- One statement, `SELECT` or `WITH … SELECT`. It is run as
  `SELECT * FROM (<yours>) LIMIT n`, so no `PRAGMA` and no `--` comment at its end.
- **Every parameter is bound as text**, numbers too. `WHERE turn = ?` still matches a
  number column. Against an expression it does not: write `CAST(? AS INTEGER)`.
- A blob comes back as the text `"<n bytes>"`.
- `instr`, `replace`, `trim`, `ltrim` and `rtrim` are ccboard's own in a pane's query.
  They answer as SQLite's do, without the minutes SQLite's take over long texts. They
  take no real number ("instr takes no real number in a pane's query: CAST it AS TEXT")
  and no text that is not UTF-8 ("replace takes only UTF-8 text in a pane's query").
- Expressions nest 100 deep at most, and there is no `ATTACH`.
- The 5 seconds are asked between the steps of SQLite's program, not inside one function
  call. The limits above bound a call; they do not stop one.
- `ccboard query`, the user's own command, has none of the statement limits and builds
  values up to 16 MiB ([[Command Line]]).
- The tables are on [[Data and Schema]]. Session tables have rows only for sessions that
  were recorded.

## The manifest

`manifest.json`, in the pane's folder. Only `id` and `title` must be there.

| Field | Value | Default |
|---|---|---|
| `id` | lowercase letters, digits and `-`, 1 to 40 characters; not a built-in pane's id | required |
| `title` | the name in the title row and the pane menu; not empty | required |
| `kind` | `passive` or `active`. A passive pane stays loaded and is told `visible: false` while hidden. An active pane's frame is removed while it is hidden and loaded from the start when it shows again | `passive` |
| `slices` | the data to receive: slice names (below), plus `events` and `status` | none |
| `version` | free text, shown by `panes install` and `panes list` | empty |
| `entry` | the page to load, a path inside the folder | `index.html` |
| `tileThreshold` | `{"w": 300, "h": 160}`, CSS px: below either, `mode` is `tile` | never `tile` |
| `timeline` | `false`: the pane shows one current state, so a selection elsewhere never pauses the board for it | a reading pane |
| `permissions.query` | `true`: ask to read the database | `false` |
| `permissions.network` | origins the page may `fetch`: `https://host` or `http://host`, with `:port` when needed | none |

`panes install` and `panes dev` refuse the folder, before anything is asked or copied,
with a line starting `manifest.json:`. They refuse:

| What | The message |
|---|---|
| no `manifest.json`, or not valid JSON | the file error or the JSON error |
| an `id` with other characters, empty, or over 40 | `id "…": use lowercase letters, digits and -` |
| a built-in pane's id (`commands`, `questions`, `diffs`, `turns`, `todos`, `recap`, `errors`, `tests`, `cost`, `web`, `tasks`, `git`, `timeline`, `context`, `system`, `notes`, `files`, `history`, `messages`, `page`, `runner`, `snake`, `plot`, `approvals`, `agents`) | `id "cost" is a built-in pane's id: choose another` |
| an empty `title` | `title is empty` |
| a `kind` that is neither word | `kind "…" is not passive or active` |
| an `entry` that is absolute, has `..`, a `\`, a part starting with `.`, or is not a file in the folder | `entry "…" is not a file in the folder` |
| a name in `slices` that is not a slice (`session` and `system` among them) | `slices: "turn" is not a slice; the slices are turns, calls, …` |
| a `tileThreshold` that is not an object with two numbers | `tileThreshold …: write {"w": 300, "h": 200}, two numbers in CSS px` |
| a network origin with a path, or of another shape | `network origin "…": write https://host or http://host, with :port when it needs one, and no path` |
| a folder over 20 MB (install only; hidden files, `node_modules` and links are not counted or copied) | `the folder holds more than 20 MB` |

`version` and `timeline` are not checked. An installed pane whose manifest no longer
passes these checks is not listed and not shown.

## Permissions

A pane asks in its manifest; the user answers at install (`y`, `Y` or `yes`), once per
permission. `panes install --yes` and `panes dev` allow everything asked for. Without a
terminal and without `--yes`, nothing is allowed.

| Permission | What it reaches |
|---|---|
| none | The session shown in the pane's place on the board: its id, title, folder and log path, Claude's state, the board's selection, the filter text, any listed slice, and any turn's events through `history` |
| `permissions.query` (the database) | **All of ccboard's database**, read-only: every recorded session of every project (prompts, answers, commands and the first and last lines of their output, files, tests, findings), your notes and bookmarks, the commands you approved, the saved layouts, and the settings table (ccboard's own settings, the webhook address among them, and every pane's settings) |
| `permissions.network` | `fetch` to exactly the accepted origins. The request goes with `Origin: null`, so that server must allow any origin |

**`slices` is not a permission.** It is the list of what the board sends. Whatever it
lists, a pane can read its session: `history(turn)` works for every pane.

## What does not work in a pane

- **Keys after a click inside the pane.** The board listens for keys on its own page.
  After a click inside your pane the frame has the keyboard: `Ctrl+p`, `/`, `Escape` and
  the rest do nothing until the user clicks the pane's title row or another pane. The
  click does not focus the pane either (`props.focused` does not change).
- **`status` is as it was at the start** unless the manifest lists `status`. Every pane
  gets Claude's state once, in `init`; only a pane that lists it hears changes.
- **`session` is as it was at the start**, always. A title that changes later is not
  seen. When the board puts another session in the pane's place, the page is loaded
  again and starts over; only the pane's settings survive.
- **`fetch` to the pane's own files** (`fetch("./data.json")`), `XMLHttpRequest`,
  `WebSocket`: refused. Put data in a script and import it.
- **Cookies, `localStorage`, `sessionStorage`, IndexedDB**: the page has no origin to
  keep them under. Use `pane.settings`.
- **Scripts, styles and fonts from other sites; `eval`; WebAssembly**: refused. Copy a
  library into your folder.
- **`alert`, `confirm`, `prompt`, `window.open`, downloads, forms that submit, frames
  inside the pane, `<audio>`, `<video>`**: refused by the sandbox or the policy.
- **The board's theme.** The pane is not told the colours. It sets its own.
- **Navigation.** If the frame loads another page, the board stops talking to it and
  shows "failed · reload".

The page is served with this policy (`connect-src` lists the accepted origins when there
are some), in a frame with `sandbox="allow-scripts"`:

```
default-src 'none'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';
img-src 'self' data:; font-src 'self'; connect-src 'none'; form-action 'none';
base-uri 'none'; frame-ancestors 'self'; sandbox allow-scripts
```

## The slices

List slices arrive as `{entries: [...]}` with their other fields beside `entries`; the
others as one object. A slice is sent again, whole, whenever it changes. `calls`,
`diffs`, `errors` and `findings` keep their newest 5,000 entries and say in `dropped` how
many older ones went.

| Slice | Shape | One entry is | Main fields |
|---|---|---|---|
| `turns` | list | a turn | `turn`, `prompt`, `preview`, `start`, `end`, `duration_ms`, `commands`, `failed`, `edits`, `tools`, `errors`, `running`, `files`, `tests`, `tests_ok`, `questions`, `flags`, `output_tokens`, `cost_usd` |
| `calls` | list | a tool call | `id`, `turn`, `seq`, `ts`, `name`, `summary`, `command`, `status`, `duration_ms`, `exit_code`, `output_head`, `output_tail`, `output_lines`, `output_bytes`, `sidechain`, `risk` |
| `files` | list | a file the session touched | `path`, `reads`, `edits`, `by_command`, `created`, `last_seq`, `last_turn`, `versions` |
| `diffs` | list | a call that changed files | `call_id`, `tool`, `turn`, `seq`, `running`, `failed`, `user_modified`, `more_files`, `files` (each with `path`, `kind`, `hunks`, `added`, `removed`) |
| `tests` | list | a test run | `call_id`, `turn`, `seq`, `command`, `framework`, `passed`, `failed`, `skipped`, `errors`, `failing`, `ok`, `exit_code` |
| `background` | list | a background task | `task_id`, `kind`, `label`, `command`, `status`, `started`, `ended`, `summary`, `exit_code` |
| `errors` | list | something that needed the user | `id`, `kind`, `turn`, `seq`, `title`, `detail`, `call_id` |
| `web` | list | a fetch or a search | `call_id`, `tool`, `turn`, `seq`, `target`, `host`, `status`, `code`, `bytes`, `hits` |
| `timing` | list | a turn | `turn`, `start_ms`, `end_ms`, `by_kind`, `waiting_ms` |
| `findings` | list | something a watcher noticed | `id`, `turn`, `seq`, `finding_kind`, `level`, `text`, `detail`, `call_id` |
| `todos` | object | | `items` (each `subject`, `status`, …), `source`, `carried`, `done`, `turn` |
| `cost` | object | | `total_usd`, `saved`, `since_saved`, `unpriced_tokens`, `context`, `window`, `context_share`, `turns_to_compact`, `per_turn` |
| `context` | object | | `model`, `model_id`, `mode`, `permission`, `mcp`, `agents`, `skills`, `skills_used`, `instructions`, `environment`, `secrets` |
| `questions` | object | | `open`, `answered`, `risks` |
| `git` | object | | `ok`, `error`, `branch`, `ahead`, `behind`, `dirty`, `dirty_count`, `commits` |

Three fields to read with care:

- A test run's `ok` is `true` when it passed, `false` when it failed, and `null` when
  nobody knows: no summary was read, and the command's exit status is not the runner's
  own (a pipe, `;`, `||` or `&` after it, or `if` or `!` around it); or the summary
  counts no test. A turn's `tests_ok` is `null` the same way. Do not treat `null` as
  passed.
- A test run's `exit_code` is the command's exit status, when the log gives one.
- The cost slice's `unpriced_tokens` counts tokens of models Claude Code has not priced
  yet. They are in neither `since_saved` nor `total_usd`. The field is absent when 0.

Two more names are asked for the same way: `events` (the event stream) and `status`.
An event has `kind`, `turn`, `seq`, `ts`, `sidechain`, `uuid`, and the fields of its
kind: `UserPrompt`, `AssistantText`, `Thinking`, `ToolCall`, `ToolResult`, `TodoUpdate`,
`BackgroundStart`, `BackgroundEvent`, `Usage`, `CostState`, `ContextInfo`, `Notice`,
`Compaction`, `Finding`.

Every field of every slice, with its meaning, is in the repository's
[docs/USER_PANES.md](https://github.com/faburry23/ccboard/blob/main/docs/USER_PANES.md#the-slices-and-their-fields),
which also lists the messages under the SDK for a pane written without it.
