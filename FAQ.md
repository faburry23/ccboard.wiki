# FAQ

## Does ccboard control Claude Code?

No. It reads what Claude Code writes. It never types into a session, never runs `claude`, and never approves anything. You answer Claude in your terminal, as before.

One optional feature hands text to Claude: carrying open to-dos into a new session. It is off unless you say yes when you install the hook. See [[Privacy and Security]].

## Does it send my code anywhere?

No. By default it sends nothing at all. See "What it sends" on [[Privacy and Security]] for the few things that reach the network when you turn them on.

## Do I need the hook?

No. Without it, ccboard finds a new session a second or two later. With it, a new session shows at once, and your notes follow you into the next session. See [[Install]].

## Why does macOS say the app is damaged?

Because it is unsigned and was downloaded. It is not damaged. Run:

```
xattr -dr com.apple.quarantine /Applications/ccboard.app
```

See [[Install]].

## Does it work on an Intel Mac?

Not the download. Build it from source. That has not been tested.

## Does it work on Linux or Windows?

There are builds. Nobody has run them by hand yet. If you try one, please tell us how it went.

## Why does the cost differ from what Claude Code shows?

Because part of ccboard's number is an estimate.

- Claude Code saves its own cost totals into the session log from time to time. ccboard shows that saved total as it is.
- For the messages after the last saved total, ccboard has only token counts. It estimates their cost from the price per token the saved total implies.
- A total that includes an estimate is shown with `≈` in front. The Cost pane, when it is large enough, shows both parts: the amount saved by Claude Code, and the estimate since.
- When Claude Code saves a new total, the estimate is replaced by the real number.

So the two numbers can differ between saves, and agree again after one.

Two more cases:

- **Before the first saved total**, the Cost pane says "No cost data yet", or shows a zero total. ccboard has no price to estimate from.
- **A model Claude Code has not priced yet** adds nothing to the estimate until the next save. Until then the Cost pane shows `+ ?` after the total, and that turn has no cost. It does not show $0.00.

Budgets and the day view add up these same numbers. Treat them as estimates. They are not a bill.

## What is the "≈ N turns to auto-compact" line?

A forecast. ccboard looks at how fast the context grew over the last few turns and guesses how many more fit before Claude Code compacts the conversation by itself. It assumes that happens at about 92 % of the window. That figure is ccboard's assumption, not a number from Claude Code.

## Why does the Tests pane say "ran; result not known"?

Because it does not know. No summary was read from the test runner, and the command's exit status is not the runner's own: a pipe hides it, as in `cargo test | tail -5`, or `;`, `||` or `&` follows the runner, as in `cargo test; echo done`. Such a run is not shown as passed and backs no "tests pass" claim. Starting the command with `set -o pipefail` makes the status count through a pipe, and `set -e` before `;`. See [[Panes]].

## Where is my data?

On macOS, in `~/Library/Application Support/ccboard`. **Help → Open data folder** opens it. [[Install]] lists every place, and how to remove it all.

## How much disk space does it use?

By default, up to 2,000 MB of recorded sessions, kept for 90 days, plus the search index. The Sessions screen shows the current size. Settings changes the limits.

## Can I turn recording off?

Yes: Settings → Recording, or the menu bar icon's menu. The live board still works. You lose what depends on recorded sessions for new sessions: the Sessions screen, search, replay, budgets and the Approvals pane.

## Does deleting a session in ccboard delete it in Claude Code?

No. ccboard deletes only its own copy. And the other way round: when Claude Code removes an old log, ccboard's copy stays until its own limits remove it.

## Why is my To-dos pane empty?

Claude Code keeps a to-do list only when its to-do tools are on, and by default only some models have them. **Help → Turn on Claude Code's to-do tools…** turns them on for new sessions.

## Can I watch two sessions at once?

Yes, three ways:

- Tabs: one per running session. Click to switch.
- One pane on another session: pane menu → **Show another session here…**.
- A second window: **File → New Window**.

See [[The Board]].

## Can I see the board on my phone?

Yes, over Tailscale, with `ccboard serve --tailscale --allow <your login>`. [[Install]] says where the `ccboard` command is. Read the warning on [[Privacy and Security]] first. For alerts only, a webhook is simpler: see [[Notifications]].

## Can I use it without the desktop app?

Yes. `ccboard serve` serves the board to a browser tab. The command is inside the app; you can also build it from source. A browser tab has no system notifications and no menu bar icon. See [[Install]].

## Is the Web page pane meant to play video?

It was meant to. At the moment YouTube does not play in it, and the pane is experimental. Use your browser.

## How do I change a key?

Settings → Keys. See [[Keys]].

## Can I move my settings to another machine?

Yes. Settings → Export… saves your settings and layouts as one file. Import… on the other machine merges it back, after showing what would change.

## How do I update?

ccboard does not update itself and never checks. **Help → Check for updates…** opens the releases page. Download, replace the app, and on macOS run the `xattr` command again. See [[Install]].

After an update, do not go back to 0.2.0-rc.1 on the same data folder. [[What Changed]] says why, and what else to do once.

## How do I check that a download is complete and unchanged?

0.2.0-rc.1 has no checksums. The release workflow now adds a `SHA256SUMS.txt` to each later release. [[Install]] has the commands. The sums are not a signature: they come from the same page as the files.

## The app says 0.2.0, but I downloaded 0.2.0-rc.1. Is that right?

Yes. The app's own version number does not carry the "rc" part.

## Where do I report a problem?

[Open an issue](https://github.com/faburry23/ccboard/issues). [[Troubleshooting]] says what to include.
