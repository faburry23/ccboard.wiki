# Panes

ccboard has 25 built-in panes. Add one with the pane menu: `Ctrl+p`, then **Change pane to…** or add one on a side.

Keys in this page work while the pane has the focus. A few keys work in most list panes:

| Key | What it does |
|---|---|
| `↑` `↓` | Previous or next entry. |
| `Enter` | Opens or closes the entry. A long output or diff opens in part first: see Commands and Diffs below. |
| `/` | Filters the pane. |
| `y` / `Y` | Copies the entry / its longer form. |
| `g` | Shows the entry in the other panes. |

Not every pane has a filter. In a pane without one, `/` opens nothing and the strip says that the pane has no filter. [[Keys]] lists which panes have one.

## What Claude is doing

### Commands
Every command Claude ran: the command, the end of its output, whether it passed (✓) or failed (✗), and how long it took. A `~` marks a harmless non-zero exit. Risky commands are marked ⚠ (caution) or ☠ (danger). Other tools take one line each.
A command is judged by what it runs, not by the words it carries. A commit message or an `echo` that names `rm -rf` is not marked. Neither is a dry run. [[Privacy and Security]] lists the kinds of command the risk rules know.
`Enter` opens a command. An output longer than 1,000 lines opens on its last 1,000, under a line "… N lines above · Enter to show all". `Enter` again shows all of it, and once more closes it. With a filter that has a match further up, the whole output is shown. `Y` still copies all of it.
`x` shows failures only. `Ctrl+o` on a file edit opens the file in your editor.

### Diffs
Every file change as a coloured diff.
`Enter` opens or closes a change. A file of more than 1,000 lines opens on its first 1,000. `Enter` again shows all of it, and once more closes it. With a filter, the change's header says how many matches it has while lines are left out. `Y` still copies all of it.
`v` switches between side by side and unified. `Ctrl+o` opens the file, or a diff of it, in your editor.

### Messages
Your prompts and Claude's answers. A long session opens on its newest part.
`n` shows Claude's progress notes between the answers.
Images in a message are shown as their address and never loaded.

### Turns
One line per turn: the prompt, the time, how many commands and files. Click a turn to select it everywhere. Bookmarked turns have a star. A turn that cost far more than usual is marked ⬆.

### Recap
One card per turn: time, commands, files changed, tests, cost, and anything flagged.

### Timeline
One bar per turn: thinking, time in tools, and the time Claude waited for you. Tool calls that ran side by side count once. No filter.

### Agents
The subagents Claude started: what each was asked, whether it is running, done or failed, how long it took, and the start and end of its report.
Claude Code's log has no cost per agent, so this pane has none.

### Tasks
Background commands, monitors and agents, with their status. Open one to see its last lines of output while it runs.
`d` shows finished ones. `c` clears the finished and failed ones from view.

### Web
Every web fetch and search Claude made, with its address.

## What needs you

### Questions
What Claude waits on you for: an open question with its options, or the permission prompt and what it asks for. Also your last answers.

### Errors
Everything that went wrong or needs a look: failed and denied commands, tool errors, API errors, interruptions, compactions, and findings. A finding is something ccboard noticed: a dangerous command, a secret in the output, a claim of success with nothing to show for it, or Claude going round in circles.
A claim such as "all tests pass" is backed only by a passing test run that started after the last file change. A claim after a later edit is flagged. So is one after a run whose result is not known. A change to a Markdown file after the run does not unback the claim. A change to any other file does. A lint, build or type-check claim needs a command that ran the tool, not one that only names it.
A secret's finding names what it is and where. It never shows the value.
`c` clears what is on screen, so anything that appears later is new. `d` shows the cleared entries again.

### Approvals
The commands you approved by hand in the last 30 days, most frequent first. Each comes with the allow rule to paste into Claude Code's settings so it stops asking.
`y` copies the selected rule. `Y` copies all of them as a `"permissions"` block.
It counts only sessions ccboard was watching, and only while recording is on.

## Progress

### To-dos
Claude's to-do list as it keeps it.
`d` shows finished items. `o` sorts by priority or by number.
This pane is empty unless Claude Code's to-do tools are on. By default only some models have them. **Help → Turn on Claude Code's to-do tools…** turns them on for new sessions. It adds one line to Claude Code's settings and asks first.

### Tests
Test runs found in the commands: passed and failed counts per run, and the names of the failing tests.

A run is a command whose program is a test runner. A command that only names one, such as `cat jest.config.js` or `grep -rn "cargo test" docs/`, is not a run. The runners it knows: cargo, pytest, unittest, jest, vitest, go, a package manager's test script, `make` or `just` with a test target, mocha, rspec, dotnet, maven, gradle, phpunit, deno, swift, ctest, tox, nox and playwright. A launcher in front, such as `npx`, `uv run` or `bundle exec`, is seen through. A run sent to the background is listed when it ends.

A run is also seen when its output is captured (`OUT=$(cargo test)`), in a container (`docker compose exec app pytest`), over `ssh`, and behind `caffeinate`, `time`, `nix develop -c`, `mise exec` and `direnv exec`. `mvn -DskipTests` and `gradle -x test` are no test run.

A run counts as passed when its summary says so. With no summary, it counts as passed only when the command's exit status is the runner's own: the runner ends the line, or only `&&` follows it.

| The pane says | It means |
|---|---|
| "5 passed 3 failed" | The runner's own summary was read. |
| "stopped: exit 101 · 5 passed before it stopped" | The command ended in an error after it printed good counts. |
| "passed (no counts read)" or "failed (exit 1)" | No summary was read. The run is listed by its exit status. |
| "ran; result not known (exit status hidden)" | No summary was read, and the exit status is not the runner's: a pipe, `;`, `\|\|` or `&` follows the runner, as in `cargo test \| tail -5` or `cargo test; echo done`, or it stands inside `if` or `!`. |
| "ran no test; result not known" | The summary counts no test: every test was filtered out or skipped. |

Output that says the build broke (`error: could not compile`, with cargo or make) is a failed run, whatever the command's status says.

A run whose result is not known backs no "tests pass" claim, and it is dim in the trend. Start the command with `set -o pipefail` to make the runner's status count through a pipe, and with `set -e` to make it count before `;`.

The line at the top, the trend and the counter in the title describe the last run, whatever its kind.

## Cost and context

### Cost
The total cost, tokens per model, how full the context is with a forecast of turns left before Claude Code compacts it, API and wall time, lines added and removed.
A total with `≈` in front is partly an estimate. [[FAQ]] explains why it can differ from Claude Code's own number.
`+ ?` after the total means some tokens are of a model Claude Code has not priced yet. They are added when Claude Code next saves a total. Such a turn shows no cost, not $0.00.

### Plot
One value per turn, as a chart: tokens, cost, duration or context use.

### Context
The model, the mode, the MCP servers, the skills used and the memory files loaded.

### System
CPU and memory of the whole machine, and of Claude Code's own processes.

## Your project

### Files
The project's files, marked with what Claude read and changed. Click a file to read it.
`t` shows touched files only. `v` switches between the file and its changes. `h` lists its versions in this session.
`y` copies the file as `@path`, ready to paste into a prompt.
It reads files inside the session's folder only. It never shows the text of a hidden file or folder of your home folder, such as `~/.ssh` or `~/.config`, nor of an application data folder there. The name is listed, and the pane says why the text is not read. This holds whichever path leads to the folder: on macOS and Linux a folder is known by what it is, so `/System/Volumes/Data/Users/…` is your home folder too. [[Privacy and Security]] has the whole list.

### History
The earlier sessions that changed the file selected in the Files pane. No filter.

### Git
The branch, the uncommitted files, and the commits made during this session. Read-only: ccboard never runs a git command that changes anything.
A submodule's own uncommitted changes are not listed.
With a git older than 2.26 the pane shows nothing but a line that says so: "git 2.25 is too old for the git pane (2.26 needed)".

## Yours

### Notes
Your own notes for the session, kept with it. Bookmarks are listed here too.
`Ctrl+n` starts a new timestamped entry. Settings → Keys can change that key.
The top of the editor says "saving…" from your last keystroke until the server has answered, then "saved". With no connection it says "not saved yet: disconnected". What you typed is kept, also when you leave the editor, and is sent when the board is connected to that session again.
If the server could not save the notes, the top says "not saved:" and why. If no answer comes within 5 seconds on an open connection, it says "not saved: no answer". Either way what you typed stays in the editor, and the next keystroke sends it again. After "no answer", so does a connection that comes back.
In the editor, `Escape` is the only key that leaves. Every other key is the editor's.

## Extras

### Web page
A web page inside the board: type an address in its bar.
**Experimental.** Video is known not to work reliably: YouTube does not play in it at the moment. A page costs what a browser tab costs, and a heavy page can slow the whole board. Close it with ✕ if that happens.
The page never sees your session. This is one of the few places where ccboard reaches the internet: it loads the address you type.

### Runner
A small game for while Claude works. It runs only while the pane is focused or zoomed, and stops when Claude needs you. It is a game. It tells you nothing about your session.

### Snake
The same, as a snake.

## Open in your editor

Settings → Open in editor picks your editor: VS Code, Cursor, Zed, a JetBrains IDE, or a custom address. Then `Ctrl+o` on a file, a change or a file edit opens it at the right line.

JetBrains IDEs need JetBrains Toolbox, and the project open under the same folder name.

## Your own panes

You can write a pane: a folder with a `manifest.json` and an `index.html`. `ccboard panes install <folder>` installs it; [[Install]] says where the `ccboard` command is. It runs in a sandbox and asks for permissions at install. Read [[Privacy and Security]] before you install one you did not write.

[[Your Own Panes]] is the tutorial. [[Pane SDK Reference]] has every call and limit.
