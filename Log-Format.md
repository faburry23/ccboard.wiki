# Log format

ccboard reads the session logs Claude Code writes. It never writes to them. This page
says briefly what it reads and what happens to a line it does not know. The full
description, with every shape, is in the repository:
[docs/LOG_FORMAT.md](https://github.com/faburry23/ccboard/blob/main/docs/LOG_FORMAT.md).

**The format is not a stable interface.** Claude Code does not document it and may change
it in any release. The description was first checked against Claude Code 2.1.281 and has
been corrected from real logs since. ccboard is built to keep working when a line is new
to it.

## The files

| Path | What |
|---|---|
| `~/.claude/projects/<encoded-folder>/<session-id>.jsonl` | the session log: one JSON object per line, appended as the session runs |
| `~/.claude/projects/<encoded-folder>/<session-id>/tool-results/*.txt` | large tool outputs, which the log holds only a preview of |
| `~/.claude/sessions/<pid>.json` | one per running Claude Code process: its session, folder and state (`busy`, `idle`, `waiting`) |

- `<encoded-folder>` is the project path with every character other than letters, digits
  and `-` turned into `-`. It cannot be turned back. The real path is the `cwd` field
  inside the log's lines.
- With `CLAUDE_CONFIG_DIR` set, ccboard reads under that folder instead of `~/.claude`.
- A resumed session appends to the same file. `/clear` starts a new session id and a new
  file. A compaction appends to the same file; the old history stays in it.

## What ccboard reads from a line

Every line has a `type`. The adapter (`crates/core/src/adapter/claude/`) makes events
from these:

| Line | What is read | Event |
|---|---|---|
| every line | `sessionId`, `cwd`, `version`, `gitBranch`, the title, `timestamp` | the session's meta |
| `assistant` | `message.content` (one block per line: text, thinking, or a tool call), `stop_reason`, `model`, `usage` | `AssistantText`, `Thinking`, `ToolCall`, `Usage` |
| `user`, with a tool result | `tool_use_id`, `content`, `is_error`, `toolUseResult` | `ToolResult`; also `TodoUpdate`, `BackgroundStart` or `BackgroundEvent` when the call implies one |
| `user`, with text | the text, `isMeta`, `isCompactSummary` | `UserPrompt`, or a `Notice` for a slash command, a meta line or a summary |
| `attachment` | a queued prompt, the to-do carry-over, the model, skills, MCP servers, agents, instruction files, the environment | `UserPrompt`, `TodoUpdate`, `ContextInfo` |
| `mode`, `permission-mode` | the mode | `ContextInfo` |
| `cost-state` | total cost, lines added and removed, usage per model, durations | `CostState` |
| `system` | `compact_boundary`, `local_command`, `turn_duration` | `Compaction`, `Notice` |

Things worth knowing:

- One API message is split over several lines, one content block each.
- A `user` line is not always a prompt: tool results, slash commands, meta text and
  compaction summaries are `user` lines too. A turn starts at each real prompt, a
  prompt typed while Claude works included.
- Most thinking blocks are empty in the log. Only those with text can be shown.
- A tool run by the API itself (a `server_tool_use` block) is kept by name only, never
  its input or result.
- A Bash result with `backgroundTaskId` says nothing about how the command ended: it
  was sent to the background and has not ended. Its end comes later, as a task
  notification. So a test run sent to the background is not read as passed.
- A line from a subagent (`isSidechain: true`) is labelled as such. That path is tested
  with made-up lines only: the logs surveyed had none.

Other line types (`file-history-snapshot`, `queue-operation`, `last-prompt` and the like)
are bookkeeping and are ignored.

## Lines it does not know

The adapter never stops at a line. What it does not understand is counted by kind and
parsing goes on:

| Kind | Meaning |
|---|---|
| `line:<type>` | an unknown line type that carries a message |
| `block:<type>` | an unknown content block |
| `attachment:queued_command` | a queued prompt of an unknown shape |
| `orphan-result` | a result for a call never seen |
| `second-result` | a second result for one call that is neither an error nor an interruption |
| `bad-json` | a line that is not JSON |
| `adapter-error` | the adapter failed on the line; the line is skipped |

For each kind it keeps up to three shapes: the keys and their JSON types, never a value.

One case is repaired, not counted. A line that is refused only for half an emoji in a
string (a lone surrogate escape, such as `"\ud83d"` without its low half) is not
`bad-json`: the adapter replaces each lone escape with `\ufffd` and reads the line once
more. This is tested with made-up lines only; it was not seen in a real log.

What you see: the errors pane shows one "⚠ log format" entry with the total and the most
frequent kinds, and the context pane shows a line. Nothing is lost from the archive:
recording copies the raw lines, so a later version of ccboard can read them again
(`ccboard reindex`).

If that entry shows up after a Claude Code update, the format moved. An issue with the
kinds and shapes (they hold no content) is what a fix needs.

## How it is tested

- The fixtures under `tests/fixtures/*.jsonl` are made up and scrubbed. Every test uses
  them; no test reads a real log.
- One opt-in test parses the real logs on the developer's machine and fails when any
  line is skipped. It prints counts only, never content:

  ```
  CCBOARD_REAL_LOGS=1 cargo test -p ccboard-core --test real_logs
  ```
