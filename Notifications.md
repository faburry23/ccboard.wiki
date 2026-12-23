# Notifications

The desktop app sends a system notification when Claude needs you. The board in a browser tab does not.

## What notifies

| Notification | When | On by default |
|---|---|---|
| Claude needs your approval | A permission prompt is open. | Yes |
| Claude asks a question | A question is open. | Yes |
| Claude finished | It is your turn. | Yes |
| A dangerous command | ccboard saw a command its risk rules call dangerous. | Yes |
| A secret in the log | Something that looks like a secret appeared. | Yes |
| Background task finished | A command Claude left running ended or failed. | Yes |
| Context nearly full | The context passed 85 % of its window. Claude Code compacts it by itself at about 92 %. | Yes |
| Budget passed | Today's or this week's spend passed your limit. | Yes, but no limit is set |
| Claude is waiting for you | It has been your turn for longer than the minutes you chose. | No |

Three rules apply to all of them:

- **None while the board's window is in front.** You are already looking.
- **They never carry content.** A notification says the state and which pane to look at. No command, no file name, no text from the session.
- **The title ends with the project folder's name**, so you can tell two sessions apart. The name only, never the path.

Click a notification to bring the board forward.

**Not every risky command notifies.** Each risk rule is either a danger (☠) or a caution (⚠), and each has its own notify switch in Settings → Advanced. Publishing, such as `npm publish` or `cargo publish`, is a caution: it is marked in the panes and never notified.

macOS asks once whether ccboard may notify. If you said no, change it in System Settings → Notifications.

## Turn them on or off

`,` opens Settings. Under **Notify** there is one switch per kind.

"Remind me after Claude waited" sets the minutes for the waiting reminder. `0` means never.

## Sound

Settings → **Notification sound** is one choice for every kind:

- **default**: your system's own notification sound.
- **none**: silent.

## Quiet hours

Settings → **Quiet hours**: a "from" and a "to" time, in your local time. The window may cross midnight, for example 23:00 to 07:00.

- During quiet hours, notifications are held.
- **A dangerous command or a secret always goes through.**
- When quiet hours end, you get one summary per session: "While you were away: 2 turns finished, 1 question".

Leave either time empty for no quiet hours.

## Budget

Settings → **Daily budget** and **Weekly budget**, in US dollars. `0` means none.

- ccboard adds up the cost of every recorded session: today's, and this week's from Monday.
- When the sum passes a limit, you get one "Budget passed" notification. Not again that day, or that week.
- The amounts are estimates. See [[FAQ]] on cost.
- It needs recording on. With recording off, nothing is added up.

A budget only tells you. It never stops Claude.

## The webhook

A webhook sends the same events to an address you choose, for example to get them on your phone.

Settings → **Webhook URL**: an `https://` or `http://` address. Leave it empty for none. Any other address is not saved, and the line under the field says "not saved: a webhook address starts with http:// or https://".

ccboard posts JSON like this:

```json
{"event": "approval", "session": "<session id>", "turn": 14, "state": "needs_approval", "kind": null}
```

`event` is one of `approval`, `question`, `finished`, `finding`, `task`, `idle`, `compaction`, `budget`.

**Send a test** posts a test message to the address in the box and says how it went: "sent (200)" when it arrived, another status when the address refused it, or the error.

Know these before you set one:

- **This is ccboard sending data off your machine.** It sends the state and the session's id. It never sends content from the session.
- **The webhook ignores the Notify switches and quiet hours.** It gets every event, also while the window is in front. Those settings are for system notifications only.
- A slow or failing address loses its messages. ccboard does not retry.
- **It follows no redirect.** If the address answers with a redirect, the place it points to gets nothing. Send a test then says "sent (302)". Put the final address in the box.
- The address is stored in ccboard's settings. A pane of your own with the database permission can read it.

**The app and `ccboard serve` side by side.** Both read the same settings, so both know the webhook. The one you started first owns the data folder, and only it posts to the webhook. So the webhook gets each event once. The app still shows its system notifications; `ccboard serve` shows none. When the first quits, the other takes over within a couple of seconds. A session open only in the second one's board is neither recorded nor posted while the first runs. `ccboard serve --no-record` never owns the folder: beside an owner it posts nothing, alone it posts as before.

### To your phone with ntfy

1. Install the ntfy app and subscribe to a topic. Pick a name nobody would guess: anyone who knows it can read it.
2. Put `https://ntfy.sh/<your topic>` in Webhook URL.
3. Press **Send a test**. Your phone shows the JSON as the message.

ntfy.sh is someone else's service. Your events pass through it.

## On another device

You can open the board itself on a phone or another computer over Tailscale. It shows the same strip and states. [[Privacy and Security]] says how, and what the risk is.
