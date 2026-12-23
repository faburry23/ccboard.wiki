# ccboard

ccboard is a desktop monitor for Claude Code sessions.
It shows what Claude is doing right now as a board of panes: commands, file changes, messages, to-dos, tests, cost.
A strip at the top says in one word whether Claude is working or waiting for you.
It reads the session logs Claude Code already writes. It does not control Claude Code.
It runs as a desktop app, and the same board can open in a browser tab.

## Who it is for

You use Claude Code in a terminal and want to see more than the terminal shows: several sessions at once, what changed, what failed, what it cost, and when Claude needs you.

## What it does to your machine

Read this before you install.

| | What ccboard does |
|---|---|
| **Reads** | Claude Code's session logs and live status files under `~/.claude`. Your project folder's git state. Your project's files, only while a Files pane is open. |
| **Keeps a copy** | By default it records each session you have had on a board into its own data folder, with a search index. A running session you never opened is not recorded. It keeps them 90 days and up to 2,000 MB, then removes the oldest. Turn it off in Settings → Recording, or change the limits there. |
| **Listens** | On `127.0.0.1` only, on a random port. Every connection needs a random token that changes at each start. It answers only requests addressed to it by its own name. |
| **Sends** | Nothing, unless you do one of three things: set a webhook address, install a pane of your own that you allow to reach the network, or open a site in the Web page pane. |
| **Changes in Claude Code** | Nothing, unless you say yes. The optional hook adds four entries to Claude Code's `settings.json`. The optional to-do tools switch adds one line there. Both show the change and ask first. |
| **Feeds back to Claude** | Nothing, with one exception you turn on yourself: with the hook, you can choose to carry the open to-dos of the previous session into a new one. That text goes into Claude's context. |

It never runs `claude`, never types into a session, and never reads your credentials.
The full list is on [[Privacy and Security]].

## Status

- This is a **pre-release**. The only download so far is 0.2.0-rc.1.
- **This wiki describes the code after 0.2.0-rc.1**, as the next pre-release will have it. Some things here are not in the 0.2.0-rc.1 download. [[What Changed]] lists them.
- **macOS** on Apple silicon is the only system tested by hand.
- The **Linux** and **Windows** builds are made automatically and are **untested**.
- No build is signed. Each system objects the first time. On macOS the message is "ccboard.app is damaged and can't be opened". It is not damaged. [[Install]] has the fix.
- English only.

## Where to go next

| Page | What it answers |
|---|---|
| [[Install]] | Getting it running on macOS, Windows or Linux. Updating. Removing it and its data. |
| [[First Five Minutes]] | What you see when you open it, and the five keys to learn first. |
| [[The Board]] | The strip, the states, tabs, pinning, pausing, layouts, windows. |
| [[Panes]] | Every pane and what it shows. |
| [[Keys]] | Every key, and how to change one. |
| [[Looking Back]] | Past sessions, search, replay, export. |
| [[Notifications]] | What notifies you, quiet hours, sound, the webhook. |
| [[Privacy and Security]] | What is read, written, listened on and sent. |
| [[Troubleshooting]] | When something is wrong, and how to report it. |
| [[FAQ]] | Short answers. |
| [[What Changed]] | What is different since 0.2.0-rc.1, and what to do once after you update. |

## For builders

| Page | What is in it |
|---|---|
| [[Command Line]] | Every `ccboard` command, with examples and exit codes. |
| [[Your Own Panes]] | A short tutorial: write a pane, try it, install it. |
| [[Pane SDK Reference]] | The pane API, the manifest, the limits. |
| [[Architecture]] | The pieces, and a log line's path to a pane. |
| [[Protocol]] | The WebSocket in brief. |
| [[Log Format]] | What ccboard reads from Claude Code's logs. |
| [[Data and Schema]] | The data folder, the archive, the tables. |
| [[Building and Contributing]] | Build from source, the rules, the branch flow. |
| [[Releases]] | How a release is made, and what is not there yet. |
