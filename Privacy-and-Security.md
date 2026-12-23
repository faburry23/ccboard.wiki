# Privacy and Security

ccboard watches Claude Code by reading the files Claude Code already writes. This page says what it touches.

This page describes the code after 0.2.0-rc.1. Several protections here are **not in the 0.2.0-rc.1 download**: the check of a request's name, the data folder made for your user only, the webhook that follows no redirect, the wider Files pane rules, the git safeguards and the wider redaction. [[What Changed]] has the list.

To see the same list with the real paths on your machine, run `ccboard audit`. The command is inside the app:

```
/Applications/ccboard.app/Contents/MacOS/ccboard audit
```

## In short

| | |
|---|---|
| **Reads** | Claude Code's session logs and status files. Your project's git state. Your project's files, only while a Files pane is open. |
| **Writes** | Its own data folder. Claude Code's `settings.json`, only when you say yes. |
| **Deletes** | Its own old copies of sessions. Never Claude Code's logs. |
| **Listens** | On `127.0.0.1`, behind a token, and only for requests that name it. |
| **Sends** | Nothing by default. |
| **Never** | Runs `claude`, types into a session, or reads your credentials. |

## What it reads

- **Claude Code's session logs**, under `~/.claude/projects`. They hold everything you and Claude wrote, and every command and output.
- **Large tool outputs** Claude Code saved next to the logs.
- **Claude Code's live status files**, under `~/.claude/sessions`. They say whether a session is busy or waiting.
- **Claude Code's `settings.json`**: only to see whether the hook is installed, and whether the to-do tools are on.
- **Your project folder, through git**: `git status` and `git log`, read-only, for the branch, the changed files and the last commits. A repository's own git config cannot make ccboard run a program: for these commands its content filters, hooks, pager, external diff, text converters, signature checker and file-system monitor are turned off. A partial clone's missing objects are not fetched. A submodule's uncommitted changes are not looked for. What git may still run: the filters in your own global or system config, such as git-lfs. With a git older than 2.26 ccboard cannot read the repository's config: it then runs neither `status` nor `log` there, and the Git pane says "git 2.25 is too old for the git pane (2.26 needed)". With git 2.26 to 2.30, a repository's own content filters are not turned off.
- **Your project's files**, only while a Files pane is open: the list of files, and the text of the file you select, up to 512 KB.
- **A background task's output file**, while you look at that task, and while recording is on.

If `CLAUDE_CONFIG_DIR` is set, ccboard reads there in place of `~/.claude`.

### What the Files pane refuses to read

- Any file outside the session's folder, also through a link.
- Anything under Claude Code's folder or ccboard's data folder, and `~/.claude.json`.
- A hidden file of your home folder, such as `~/.netrc`, `~/.npmrc` and `~/.zsh_history`.
- Anything in a hidden folder of your home folder, such as `~/.ssh`, `~/.aws` and `~/.config`.
- Anything in an application data folder of your home folder. On macOS, under `~/Library`: `Application Support`, `Keychains`, `Cookies`, `Mail`, `Messages`, `Containers` and `Group Containers`. On Windows: `~/AppData`, except its temp folder.

The last three hold wherever the session was started, also when it runs inside such a folder. A session started in `~/.config/nvim` previews nothing. The names are listed. In place of the text the pane says "a hidden file or folder of your home folder: not read" or "an application data folder of your home folder: not read". On macOS and Linux these folders are recognised by what they are, not only by their path. So a second path to the same folder, such as `/System/Volumes/Data/…` on macOS, is refused too. The Windows rule has not been run on a real Windows machine.

A project's own hidden files, such as `.env`, **are** shown. If your `.env` holds secrets, they appear in the Files pane when you click that file.

### What it never reads

- `~/.claude/.credentials*`.
- Any keychain.
- Any environment variable ending in `_API_KEY`.

## What it writes

**Its own data folder.** On macOS: `~/Library/Application Support/ccboard`. [[Install]] lists the other systems.

| In the data folder | What it is |
|---|---|
| `archive/` | A copy of each session you had on a board, while recording is on. |
| `ccboard.sqlite` | Your settings, layouts, notes and bookmarks, and the search index. |
| `rules.toml` | Your own risk rules, if you made any. |
| `panes/` | Panes you installed. |
| `diffs/` | Diff files made when you open a diff in your editor. |
| `debug-logs/` | Only while the debug log is on. |
| `sessions/`, `wake`, `server.json`, `owner.lock` | Small files the hook and the server use. No session content. [[Data and Schema]] says what `owner.lock` is for. |

**The copies are not encrypted.** They hold everything the session logs hold, including any secret that appeared in a command or its output. They are as private as your user account on this machine.

**For your user only.** When ccboard makes its data folder, it makes it readable by your user only (mode 0700 on macOS and Linux), and `server.json` too (0600). A data folder that was already there keeps the permissions it has. If an earlier version made yours on Linux, run `chmod 700` on it once. `ccboard audit` prints its path.

With no home folder, on macOS and Linux, the data folder would be in the temp folder. If that folder is already there as a link, or belongs to another user, ccboard uses no data folder, saves nothing and says so. Set `CCBOARD_DIR` then.

**How long, how big.** 90 days and 2,000 MB by default. Past either, the oldest go first. A session you marked **Keep** is never removed, and kept sessions do not count toward the size limit. Settings changes the limits or turns recording off. Turning recording off keeps what is already there; delete sessions in the Sessions screen.

**Claude Code's `settings.json`**, in two cases, both after showing the change and asking:

- **The hook**: four entries under `hooks`, for `SessionStart`, `Notification`, `Stop` and `SessionEnd`. Each runs `ccboard hook`.
- **The to-do tools**: one line under `env`, `"CLAUDE_CODE_ENABLE_TODO_TOOLS": "1"`.

Your other settings and hooks stay as they are. The Help menu takes both out again.

**A few files outside the data folder**, on macOS:

- The window's position: `~/Library/Application Support/com.felipeburry.ccboard`.
- The web view's cache: `~/Library/WebKit/com.felipeburry.ccboard`.
- `~/Library/LaunchAgents/ccboard.plist`, only while "Launch at login" is on.
- A file you ask for: an export, a settings export, a zip of debug logs.

## What the hook does

The hook is optional. Claude Code runs it when a session starts, stops, notifies or ends.

- It writes small marker files in ccboard's data folder so the board updates at once.
- It copies your ccboard notes from the previous session to the new one.
- It prints nothing to Claude, with one exception below.

### The one thing that reaches Claude

When you install the hook, ccboard asks whether to carry over to-dos. If you say yes, then on a fresh start or after `/clear`, the hook reads the previous session's log and prints its **open to-dos**. Claude Code adds that text to Claude's context.

This is the only thing ccboard ever hands to Claude. It is off unless you say yes. Remove the hook and install it again to change your answer.

## What it listens on

A local server on `127.0.0.1`, on a random free port. The board, in the app's window or in a browser tab, connects to it.

- It is not reachable from other machines.
- Every connection must present a **token**.
- Requests from a web page on another site are refused.
- A request must name the server: `127.0.0.1`, `localhost` or `[::1]`, at any port. So a forwarded port works: `ssh -L 9000:127.0.0.1:<port>`. A web page on another name that points at your machine (DNS rebinding) gets nothing.
- `ccboard serve --allow-host NAME` adds a name the server answers to: a reverse proxy or a tunnel of your own, a container. `NAME` counts at any port, `NAME:PORT` at that one only.
- The headers a proxy adds are not trusted for this. `X-Forwarded-Host` is believed only when it is one of the added names: the tailnet name or an allowed host.

### The token

- It is random, 64 hex characters, and made new each time ccboard starts.
- The app's own window gets it automatically.
- It is taken out of the address bar as soon as the page loads.
- **Settings → Copy the board's address with its token** and **Help → Open the board in your browser** give you an address that contains it.

**Anyone with that address, on this machine, can read your sessions until ccboard next starts.** Do not paste it in a chat, an issue or a screenshot.

The token gives full control of ccboard's own data, not only reading. Whoever has it can read your sessions, export them, delete recorded ones and change the settings, the webhook address among them.

Two things are served without a token: the version number, and the files of panes you installed. Nothing from a session is served without it. The record of what you allowed a pane at install is never served.

## What it sends

By default, nothing. ccboard does not check for updates, send statistics or load anything from the internet. Links open in your browser only when you click them. Images in messages are shown as their address and not loaded.

It reaches the network only when you do one of these:

| You do this | What goes out |
|---|---|
| Set a **webhook** address | The state, the turn number and the session's id for each notification event. Never content. The post goes to the address you set and no other: a redirect is not followed. See [[Notifications]]. |
| Install **a pane of your own** that asks for network addresses, and accept | Whatever that pane sends, to the addresses you accepted. |
| Open a site in the **Web page pane** | A normal web request to that site. The site never sees your session. |
| Run `ccboard serve --tailscale` | The board, to your own tailnet. See below. |
| Click **Help → Check for updates…** | Your browser opens the releases page. |

## Other devices and `--tailscale`

You can open the board from your phone or another computer over [Tailscale](https://tailscale.com). You need Tailscale installed and logged in on this machine, and HTTPS turned on for your tailnet.

```
/Applications/ccboard.app/Contents/MacOS/ccboard serve --tailscale --allow you@example.com
```

It prints an address with the token. Open that address on the other device. It runs until you press `Ctrl+C`.

**Always add `--allow` with your own Tailscale login.**

| | Who can open the board |
|---|---|
| With `--allow you@example.com` | Only that login, and only with the address and its token. |
| Without `--allow` | **Any login on your tailnet** that has the address and its token. |

Without `--allow`, the token in the address is the only thing between your sessions and everyone else on the tailnet. On a tailnet you share with colleagues or family, that is every one of them who sees the address. Your sessions contain your code, your commands and their output.

`--allow` can be repeated for several logins.

Open the exact address it prints. Over the tailnet, the server answers only under this machine's tailnet name, which `ccboard serve` reads from Tailscale before it starts. If Tailscale is not installed or not logged in, it stops with an error. This check is new and has not been run against a real tailnet yet: if the printed address is refused, please report it.

This path is untested on Linux and Windows.

## Your own panes

A pane you install runs in a sandbox. It cannot read the board, its storage, or the token. The board also limits how often a pane may ask it for things, so a pane cannot flood the board. A pane can write to your clipboard only while you are in it, three times a second at most.

| A pane can | When |
|---|---|
| Read the session shown where the pane is | **Always.** Every pane, whatever its manifest says. |
| Reach network addresses | Only the ones its manifest lists and you accepted at install. |
| Read the database | Only if it asks and you accept at install. |

### What the database permission reaches

All of it, read-only:

- **Every recorded session**, not only the one on screen: prompts, answers, commands, file paths.
- **Your notes and bookmarks.**
- **Your settings, including the webhook address.** If your webhook address contains a secret, as an ntfy topic does, the pane can read it.

A pane with both the database and a network address can send any of that to that address. Give both only to a pane you wrote or read.

One answer is limited to 1,000 rows and 8 MiB. A pane's statement builds or reads no value over 1 MiB. It has at most 64 columns, 8 KiB of text, 680 steps of SQLite's program, and ten `LIKE` or `GLOB`, each with a pattern of 100 bytes at most. A query may run for 5 seconds.

Eight pane queries run at once, over every pane and window, and four of one pane at most. One more is answered "busy: too many queries are running, ask again in a moment". So a pane that keeps its queries running leaves the other panes theirs.

These limit the size of one question and how many run together. They do not limit how many questions a pane asks over time. `ccboard query`, your own command, has a higher limit: see [[Command Line]].

`ccboard panes dev` allows whatever the pane asks for without a question. Use it only on panes you are writing.

## Secrets and risky commands

ccboard watches the log and marks:

- **Risky commands**, by a set of risk rules you can see and change in Settings → Advanced.
- **Secrets** in commands and output. The finding names the kind and the place, never the value. It uses the same rules as the redaction of an export.

The risk rules come in families:

| Family | Examples |
|---|---|
| Deleting | `rm -r`, `find -delete`, `rsync --delete` |
| Git | a forced push, a rewritten history, a remote branch deleted, `--no-verify` |
| Secrets leaving the machine | a secret uploaded |
| Databases | wipes |
| Containers and clusters | docker and kubectl deletes |
| Infrastructure and cloud | destroys and deletes |
| Publishing | `npm publish`, `cargo publish` |
| Disks and the system | disk erases, shutdowns, system configuration |

- Other rules catch a download run by a shell unread (`curl … | bash`, `bash <(curl …)`, a download decoded into a shell) and changes outside the project.
- Each rule is a **danger** (☠) or a **caution** (⚠). Settings → Advanced can change a rule's level, turn it off, or stop it from notifying.
- **Publishing is a caution.** It is marked ⚠ and never notified.
- A command is judged by what it runs, not by the words it carries. A commit message or an `echo` that names `rm -rf`, a dry run (`--dry-run`) and a question are not flagged.
- `--help` or `--version` clears a command only before `--`, and never for `rm`: `rm -rf ~ --help` is flagged.
- Text between single quotes runs nothing. Backticks and `$( )` between double quotes do.
- What `find -exec` runs, what a shell reads from a here-string or from `echo` or `printf`, and a download piped into `( … )` are judged as commands.
- A path written `C:/…`, `C:\…` or `/c/…` is read as one folder when compared with the project. That was not run on Windows.
- Of one Bash command, the first 10,000 simple commands are read, and each looks 64 commands back along a pipe. What lies beyond is not judged, and the debug log says so.
- Your own rules go in `rules.toml` in the data folder. Settings → Advanced → **Edit rules…** creates and opens it.

These are warnings after the fact. ccboard cannot stop a command. They are pattern-based and will miss things.

## Exports

Exports from the board redact secrets by default. `ccboard export` on the command line redacts only with `--redact`. Redaction is best-effort: read an export before you share it. See [[Looking Back]].

## Debug logs

Off unless you turn them on. They hold ids, file paths, counts and error messages. They do not hold what you or Claude wrote.

File paths show your user name and your project folders' names. Check that before you attach them to a public issue.

## Unsigned builds

The builds are not signed. Your system cannot confirm who made them or that they were not changed on the way. Download only from the project's [releases page](https://github.com/faburry23/ccboard/releases). If that is not enough for you, build it from source, as [[Install]] describes.
