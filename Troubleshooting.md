# Troubleshooting

## macOS says "ccboard.app is damaged and can't be opened"

The app is not damaged. It is unsigned, and macOS says this about any unsigned app that was downloaded.

Move it to `/Applications`, then run this in Terminal:

```
xattr -dr com.apple.quarantine /Applications/ccboard.app
```

Open it again. You need this once per download. [[Install]] explains why.

If it still does not open, check that your Mac has Apple silicon: Apple menu → About This Mac. The download does not run on an Intel Mac. Build from source there.

## macOS keeps asking about Desktop, Documents or Downloads

macOS guards those folders per app. ccboard reads the project folder Claude Code works in, so macOS asks once for each of those folders your projects are under.

Because the app is unsigned, every new build is a new app to macOS. It asks again after an update.

Allow it, or change it later in System Settings → Privacy & Security → Files and Folders.

## Windows says the publisher is unknown

That is SmartScreen, and the build is unsigned. Choose **More info**, then **Run anyway**.

## Nothing shows on the board

Work down this list.

1. **Is Claude Code running?** Start `claude` in a project folder.
2. **Did you type a first prompt?** A session shows once it has one.
3. **Look at Home.** Press `h`. If the session has a card there, click it.
4. **Was its tab hidden?** × on a running session's tab hides it. Home brings it back.
5. **Is the strip saying "disconnected" or "no database"?** See [below](#the-strip-says-disconnected-or-refused).
6. **Are you using `ccboard serve`?** It follows the session of the folder you ran it in. Run it in your project folder.
7. **Is `CLAUDE_CONFIG_DIR` set for Claude Code but not for ccboard?** ccboard then looks in the wrong place. This is most likely when the app is opened from the Dock, which does not see your shell's variables.

Installing the hook makes new sessions show at once. Without it, ccboard needs a second or two. See [[Install]].

**One pane stays empty** while others fill: that pane may have nothing to show yet. To-dos is empty unless Claude Code's to-do tools are on. Cost says "No cost data yet" until Claude Code has written a cost to the log.

## The strip shows the wrong state

For example: it says YOUR TURN while Claude works, or WORKING when Claude waits.

ccboard reads the state from a status file Claude Code keeps for each running session. That file is not a documented part of Claude Code. An update to Claude Code can change it, and ccboard is then wrong until it is updated too.

What to try:

- Wait a few seconds. Without the hook, the state can lag.
- Install the hook. It tells ccboard at once when something changed.

If it stays wrong, please report it. Say what the strip showed, what Claude was really doing, and your Claude Code version. Attach the debug logs.

## An entry called "log format" in the Errors pane

Claude Code wrote lines ccboard does not understand, probably after an update. The rest of the board still works.

The entry counts the lines by kind. **shapes** shows what those lines look like: their field names and types, never their values. The copy button next to it copies that, ready to paste into a bug report. Please send it.

## The cost differs from Claude Code's

It can, by a little. See [[FAQ]].

## The board is slow

One cause is known: **the Web page pane.** A page costs what a browser tab costs. A video can push a small machine into memory pressure, and then everything slows. Close the page with ✕, or hide the pane.

What ccboard does about very long sessions:

- Commands and Diffs keep the newest 5,000 entries. A line at the top of the pane says when older ones were dropped.
- Messages opens on the newest part of a long session. Use `[` and `]` to bring an older turn back.

If it is still slow, try fewer panes, and close extra windows. Then please report it with the debug logs: they record the session's size and the app's memory once a minute.

## The strip says "disconnected" or "refused"

The board talks to a small local server inside ccboard.

**"disconnected · last update … ago"**: the board lost the server. It tries again by itself, after 1, 2, 4 and 8 seconds, then every 15 seconds. You do not need to reload.

- In the desktop app: if it does not come back, quit ccboard from the menu bar icon and open it again.
- In a browser tab: check that `ccboard serve`, or the app, is still running.

**"refused: open the address the server printed"**: the board has no valid token. This happens in a browser tab after ccboard restarted, because the token changes at each start. Open the new address:

- From `ccboard serve`: the address it printed.
- From the app: **Help → Open the board in your browser**.

### "disconnected" again and again

The board says "disconnected", reconnects, and says it again, while the app runs.

The server could not follow a session and closed its connections on purpose, so the board does not show old data as live. Your notes, settings and other saved data are safe.

1. Turn on the [debug log](#the-debug-log).
2. Restart ccboard.
3. Make it happen again.
4. Send the log with a report. It has a line "the hub's tick panicked".

## "this page is from another version of ccboard: reload"

A browser tab was left open while `ccboard serve` was updated. Reload the tab. The desktop app's own window never shows this.

## "this data folder was written by a newer ccboard"

The whole message is: "this data folder was written by a newer ccboard (schema N; this one knows M): update ccboard, or point CCBOARD_DIR at another folder".

A newer ccboard wrote the data folder, and this older one would misread it.

- Every `ccboard` command that needs the database says so and stops.
- `ccboard serve` does not start.
- The desktop app runs without a database. The strip says "no database: …" with the reason, and nothing is recorded or saved.

Update ccboard. Or set `CCBOARD_DIR` to another folder to use the older version with separate data.

0.2.0-rc.1 has no such check. Do not go back to it on a data folder a later version has used.

## The strip says "no database: …"

The server could not open its database, and the words after the colon say why. The live board still shows the session. Settings, layouts, notes and the search index are not there, and nothing is recorded.

The usual reason is the one above: a newer ccboard wrote the data folder.

## Old sessions' test results look wrong after an update

A new version can read test runs differently. Recorded sessions keep their old results until they are indexed again.

Run one of these once. It can take a while.

```
ccboard sessions
ccboard reindex
```

`ccboard sessions`, like any command that searches or lists, indexes again only the sessions that need it. `ccboard reindex` rebuilds all of them. The desktop app alone does not do this. [[Install]] says where the `ccboard` command is.

## The Tests pane says "ran; result not known"

ccboard read no summary from the test runner, and the command's exit status is not the runner's own. A pipe hides it, as in `cargo test | tail -5`. So does `;`, `||` or `&` after the runner, as in `cargo test; echo done`. ccboard does not guess.

This can also be said of a run that passed.

Ask Claude to end the line with the runner. Or to start the command with `set -o pipefail` for a pipe, and with `set -e` for `;`.

"ran no test; result not known" means the runner's summary counts no test: every test was filtered out or skipped.

## Notes or a bookmark say "not saved:"

"not saved yet: disconnected" needs nothing from you. What you typed is kept and sent when the board is connected to that session again.

"not saved:" with a reason means the server could not save it. "not saved: no answer" means no answer came within 5 seconds on an open connection. What you typed stays in the Notes editor, and the next keystroke sends it again.

## "git … is too old for the git pane"

The Git pane needs git 2.26 or newer to read a repository safely. Update git. The rest of the board works without it.

## "not deleted: another ccboard owns this data folder"

Two ccboards run on one data folder: the app and `ccboard serve`. The one started first deletes. Delete the session there, or quit it: the other takes over in a couple of seconds.

## Linux: Help → Install hook… is refused from an AppImage

The app says: "An AppImage has no ccboard command that stays after it quits: install the .deb package to use the hook". An AppImage's path changes at each start, so a hook that pointed at it would break. Install the `.deb` package to use the hook. This was not run on Linux.

## A notification did not arrive

- Notifications come from the desktop app only, not from a browser tab.
- None is sent while the board's window is in front.
- Check quiet hours and the Notify switches in Settings.
- On macOS, check System Settings → Notifications → ccboard.

## The debug log

The debug log records what ccboard did: ids, file paths, counts and errors. It does not record what you or Claude wrote.

**Turn it on:**

1. **Help → Debug log (from the next start)**.
2. Answer **Restart now**.
3. Make the problem happen again.
4. **Help → Save debug logs…**. Choose where to save. On macOS you get one zip. On Linux and Windows you get a folder.

**Where it is:** the `debug-logs` folder inside the data folder. On macOS that is `~/Library/Application Support/ccboard/debug-logs`. **Help → Open debug log** opens the current file.

**What is kept:** runs older than 7 days are deleted at each start, and then the oldest until the folder is under 50 MB. Settings → Keep debug logs changes both.

**Turn it off:** untick the same Help item.

### When the app does not open at all

Use the command inside the app, in Terminal:

```
/Applications/ccboard.app/Contents/MacOS/ccboard debug on
open /Applications/ccboard.app
/Applications/ccboard.app/Contents/MacOS/ccboard debug send
```

The last line puts `ccboard-debug-<time>.zip` on your Desktop. Afterwards, `ccboard debug off` turns the log off.

## Report a bug

Open an [issue](https://github.com/faburry23/ccboard/issues). Include:

1. **What you did**, step by step.
2. **What you expected.**
3. **What happened.**
4. **The ccboard version.** ccboard menu → About ccboard. Say which file you downloaded.
5. **Your system and its version**, for example macOS 15.2 on an M2.
6. **Your Claude Code version**: `claude --version`.
7. **A screenshot**, if it is something you can see. Check it for anything private first.
8. **The debug logs**, saved as above, after the problem happened again.

Before you attach the logs: they contain file paths, which show your user name and your project folders' names. If those are private, say so in the issue and do not attach the zip.

Never paste the board's address with its token into an issue.

Linux and Windows reports are especially useful. Those builds have not been run by hand.
