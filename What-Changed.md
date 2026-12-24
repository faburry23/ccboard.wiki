# What changed since 0.2.0-rc.1

0.2.0-rc.1 is the only download so far. The code has moved on since, and this wiki describes the newer code. This page lists what is different, for when you update or build from source.

The full list is the "Unreleased" section of the repository's [CHANGELOG.md](https://github.com/faburry23/ccboard/blob/main/CHANGELOG.md).

## Do this once after you update

| Do this | Why |
|---|---|
| Do not go back to 0.2.0-rc.1 on the same data folder. | A later version refuses a data folder that a newer one wrote. 0.2.0-rc.1 has no such check and would run on it. |
| Run `ccboard sessions` or `ccboard reindex`. It can take a while. | Recorded sessions keep their old test results until they are indexed again. |
| On Linux: `chmod 700` your data folder. | ccboard now makes the folder for your user only, but leaves one that is already there as it is. `ccboard audit` prints its path. |
| If a reverse proxy, a tunnel or a container stands in front of `ccboard serve`: start it with `--allow-host NAME`. | The server now answers only requests that name it. `NAME` is the name the browser asks for. This machine's own names (`127.0.0.1`, `localhost`) and a forwarded port need nothing. |
| If a pane of your own calls `pane.copy()`: catch its result (`pane.copy(text).catch(() => {})`), then build, copy and install the pane again. | In SDK 0.4.0 `copy` returns a promise, and it can reject. |

[[Install]] says where the `ccboard` command is.

## Safer

- A repository's own git config can no longer make ccboard run a program.
- The server answers only requests addressed to it by name. A web page on another name that points at your machine gets nothing. `ccboard serve --allow-host NAME` adds a name, for a proxy, a tunnel or a container.
- The webhook's post follows no redirect.
- The Files pane never shows a file from a hidden folder or an application data folder of your home folder, wherever the session runs and whichever path leads there (`/System/Volumes/Data/…` on macOS).
- New data folders are made for your user only.
- Redacted exports catch many more forms of a secret: passwords given to a flag, keys in headers, settings lines, addresses' parameters, cookies, `.netrc` and `.npmrc` credentials, GitLab, Slack app and DigitalOcean tokens. Redaction is still best-effort.
- A pane of your own can no longer flood the board or the clipboard. Its queries are limited in size and in number, and one pane runs four at once at most.

Details: [[Privacy and Security]].

## Tests pane and claims

- A run that ended in an error, a test file that failed to load, and a run sent to the background are no longer shown as passed.
- A command that only names a test runner is no longer a run.
- Thirteen more runners are seen: make and just, mocha, rspec, dotnet, maven, gradle, phpunit, deno, swift, ctest, tox, nox, playwright.
- When a pipe hides the runner's exit status (`cargo test | tail -5`), the run reads "ran; result not known", not passed. The same goes for a run followed by `;`, `||` or `&` (`cargo test; echo done`). Only a runner that ends the line, or that only `&&` follows, speaks by its exit status.
- Output that says the build broke (`error: could not compile`) is a failed run, whatever the status says.
- A run whose summary counts no test reads "ran no test; result not known".
- Runs are seen inside `$( )`, in containers, over `ssh`, and behind wrappers such as `caffeinate` and `time`.
- "All tests pass" after a later edit is flagged. A change to a Markdown file does not count as an edit here. A lint or build claim needs a command that ran the tool.

Details: [[Panes]].

## The board

- Notes and bookmarks made while disconnected are kept and sent later. "saved" and "bookmarked" are said only once the server has answered.
- When the server cannot save a note or a bookmark, the board says "not saved:" and why. With no answer in 5 seconds it says "not saved: no answer".
- Two ccboards on one data folder (the app and `ccboard serve`): the first started records, cleans up, deletes and posts to the webhook. The other shows the sessions and takes over when the first quits.
- A long diff opens on its first 1,000 lines, a long output on its last 1,000. `Enter` again shows all.
- Screens and the pane menu take the keyboard focus and give it back. The board tells a screen reader the focused pane, the selected entry, notices and connection loss. Nothing was heard in a screen reader yet.
- A long session opens much faster.
- One very long pipeline in a Bash command no longer ends the app.
- `Escape` always leaves a text field. In the notes editor, every other key is the editor's.
- While an input method composes (Japanese, Chinese, Korean), `Escape` and `Enter` are the input method's.
- Shift with a letter does the capital's action with CapsLock on, on every system. A character typed with AltGr is that character (not run on Windows).
- A key's "default" button undoes a swap. Saved keys that clash are named, not used silently.
- A paused board no longer catches up while you read on downward.
- Splitting, closing or moving a pane no longer resets the other panes.
- The strip says when the server has no database, and why. A browser tab left open across an update says "reload".
- A fault in the server's update loop no longer freezes the board.
- 22 more risk rules, and far fewer harmless commands marked. Publishing is a caution: marked, never notified.
- The Cost pane shows `+ ?` for tokens of a model Claude Code has not priced yet.
- The Git pane says when git is too old for it (older than 2.26). It was empty before.
- Keyboard focus, field edges and disabled controls are easier to see.

Details: [[The Board]], [[Keys]], [[Troubleshooting]].

## Command line and releases

- `ccboard init --yes` adds the hook without asking.
- `ccboard serve --allow-host NAME` also answers requests that name that host.
- `ccboard clean --archive-days` no longer removes the archive of a running session.
- Every command's `--help` ends with examples.
- Every `[y/N]` question takes `y`, `Y` or `yes`.
- An unknown value for an option is an error that names the known ones.
- `ccboard --help` no longer lists `hook` and `measure`. Both still work.
- The release workflow adds `SHA256SUMS.txt` to each release from now on.

Details: [[Command Line]], [[Releases]].

## Your own panes

- The pane SDK is 0.4.0. `pane.copy()` now returns a promise, and can reject.
- A call refused for one of the board's limits rejects with a `LimitError`.
- A test run's `ok` is `null` when its result is not known.
- A pane's query builds or reads no value over 1 MiB, and has 64 columns, a statement of 8 KiB and ten `LIKE` or `GLOB` at most. A stored text longer than 1 MiB cannot be read from a pane any more. It was cut at 1 MiB before.
- One pane runs four of the eight pane queries at most.

Details: [[Pane SDK Reference]].

## Known issues

- The Linux and Windows packages are built automatically. Nobody has run them.
- The Files pane's rule for Windows's `AppData`, and the server's name check behind Tailscale, were not run on the real thing. Neither were this round's fixes for those systems: AltGr, no console window for git on Windows, Windows paths in the risk rules and in anonymized exports, the AppImage's refusal.
- Linux: Help → Install hook… from an AppImage is refused. Use the `.deb` package for the hook. On a desktop with no tray host, a closed window may have no way back.
- Windows: whether the hook's command runs when ccboard is installed in a folder with a blank in its name is not known.
- Screen readers: nothing was heard in one yet. A notice that comes while Settings or another screen is open may not be read out.
- Two ccboards on one data folder: a session open only in the second one's board is neither recorded nor posted to the webhook while the first runs. The second cannot delete sessions.
- Git older than 2.26: the Git pane shows only "git … is too old for the git pane". With git 2.26 to 2.30, a repository's own content filters are not turned off.
- A project in a hidden folder of your home folder, such as `~/.dotfiles`, previews no file.
- Redaction still misses a password written in a sentence, a flag's value with no digit in it, and a secret with no label.
- Tests pane: with no summary read, a run followed by `;` or `||` reads "result not known" also when it passed. Start the command with `set -e`, or end the line with the runner.
- Long entries are capped in the Commands and Diffs panes only. The History pane, a slash command's output and a long prompt are still drawn whole.
- Claims: some wordings are not read as a claim, such as "The linter is happy".
- Bookmarks: after one the server could not save, the turn's star stays drawn.
- A server whose update loop hangs, rather than fails, is not noticed. Five failed updates in a row disconnect every board, whichever session failed.
- A very long session opens much faster now, but the board itself was not measured with one. It may still be slow.
- The desktop app alone does not index recorded sessions again after an update. Use the command above.
- A pane built with SDK 0.4.0 on a 0.2.0-rc.1 board: `copy()` rejects after 30 seconds although the text was copied.
- After a click inside a pane of your own, the board's keys do not reach the board until you click its title or another pane.
- English only.
