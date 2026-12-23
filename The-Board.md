# The Board

## The strip

The line at the top. It shows:

- Claude's **state**, in one word.
- How long it has been working, and what it is doing.
- The project and the turn number.
- Whether the board is paused.

| State | Meaning |
|---|---|
| **WORKING** | Claude is busy. |
| **YOUR TURN** | Claude finished and waits for your prompt. |
| **NEEDS APPROVAL** | A permission prompt is open in the terminal. |
| **NEEDS INPUT** | Claude asked a question, or another dialog is open in the terminal. |
| **NOT RUNNING** | No session is running. |
| **ENDED** | On a tab or a card: that session is over. You can still read it. |

The menu bar icon has the same colour as the state, so you can tell without opening the window.

When what Claude is doing does not fit, it is cut and ends in "…". The buttons stay.

The strip also says when something is wrong with the board itself:

| The strip adds | Meaning |
|---|---|
| "disconnected · last update … ago" | The board lost its server. It tries again by itself. |
| "refused: open the address the server printed" | The board has no valid token. |
| "this page is from another version of ccboard: reload" | A browser tab was left open while `ccboard serve` was updated. Reload the tab. |
| "no database: …" and a reason | The server runs without its database. Nothing is recorded or saved until that is fixed. |

[[Troubleshooting]] says what to do about each.

## Tabs

Under the strip is a row of tabs.

- **🏠 Home** is first. It shows every session as a card.
- Then one tab per running session, oldest on the left. A tab shows the session's state and project.
- **+** at the end goes to Home.

Click a tab to put that session on the board.

A session gets a tab once you typed its first prompt.

When a session ends, its tab stays and says **ENDED**. Click it to read the conversation. **×** closes it.

**×** on a running session's tab only hides the tab. Home still lists the session, and a click there brings it back.

**⧉** on an ended session copies a resume command: `cd '<folder>' && claude --resume <id>`. Paste it in a terminal. ccboard never runs it.

### Home

`h` opens Home. Press `h` again, or `Escape`, to go back.

Home shows:

- The running sessions, each with its state. A session you have opened on a board also shows its turn and cost.
- The sessions that ended today.
- A search box for older ones.

Click a card to show that session on the board.

While Home is open, the panes behind it take no keys.

## Which session the board shows

When ccboard starts, the window shows the session it showed last, if that one still runs. Otherwise it shows the running session that was active most recently.

Two settings decide what the window does by itself. Each can be **ask**, **switch** or **stay**. Both are **ask** at first.

| Setting | ask | switch | stay |
|---|---|---|---|
| When a new session starts in another folder | The strip offers Switch, Stay, or New window. | The window moves to the new session. | Only a new tab appears. |
| When the session on the board ends while another runs | The strip offers to go to the other session, or stay. | The window moves to the other session. | The ended conversation stays on the board. |

One case ignores these settings. A session that continues the one on the board is followed at once: after `/clear`, or when you start `claude` again in the same folder after `/exit`.

### Pin

**📌** next to the project's name pins the session. The pinned session is the one you want to keep watching.

- Look at another tab, and after a minute with no click, key or scroll, the window goes back to the pinned one. The strip counts down first.
- Click the countdown to go back now, to change the delay, or to turn the return off.
- One tab is pinned at a time. Pinning another moves the pin.
- The delay is in Settings → Back to the pinned tab after.

### Follow the newest

`F` puts the most recently started running session on the board, and unpins.

## Pause and catch up

The board has one place in time.

Scroll up in Messages, or in any list pane, and the whole board **pauses**. The other panes go to the turn you are reading. The strip says "⏸ paused · catching up in 20 s".

To catch up to the present, do any of these:

- Press `f`.
- Press `End`, for the focused pane only.
- Click the "paused" words in the strip.
- Scroll the pane you were reading back to its bottom.

If you do nothing, the board catches up by itself after a while. Settings → Catch up after sets how long. The default is 20 seconds.

Scrolling on down while paused, without reaching the bottom, starts that wait over. The board does not catch up under you while you read.

Notifications, the strip's state and the menu bar icon stay live while you read.

A filter in a pane does not pause the board. Only that pane holds still, and it says so in its bottom corner.

## Selection

Click an entry and every pane goes to its part of it: the command, its diff, the turn, the message.

| Key | What it does |
|---|---|
| `[` and `]` | Move the selection one turn back or forward. |
| `↑` and `↓` | Move one entry at a time in the focused pane. |
| `g` | Shows the focused pane's entry in the other panes. It is the keyboard's click. |

## Panes on the board

- `Alt+←` `Alt+→` `Alt+↑` `Alt+↓` move the focus from pane to pane. On a Mac, Alt is Option.
- Drag a divider to resize. `Ctrl+Alt+arrow` does the same by 5 %.
- `Ctrl+p`, or a right-click on a pane's title, opens the **pane menu**: add a pane, change what a pane shows, move it, close it, zoom, layouts, keys.
- `Ctrl+w` closes the focused pane.
- While the pane menu is open, the panes behind it take no keys. Only `Escape` and `Ctrl+p` act. The keyboard's focus goes into the menu, and returns where it was when the menu closes.

Splitting, closing or moving a pane leaves the other panes as they were: their open entries, their scroll position, a loaded web page, a running game, a pane of your own. A filter, the focus and the zoom stay with their pane. Layouts saved by an earlier version load as before.

A small pane that shows a state, such as Cost or Git, shows a short summary. Make it bigger and it shows more. When something is left out, the pane's title ends with "…".

### Two sessions side by side

In the pane menu, **Show another session here…** puts another session in that one pane. It can be a running session, or a recorded one replayed from its start. The rest of the board stays on the main session. **Back to the main session** undoes it.

## Zoom

`z` zooms the focused pane to fill the board. `z` again brings every pane back. A double-click on a pane's title does the same.

While zoomed, `Alt+→` and `Alt+↓` zoom the next pane, `Alt+←` and `Alt+↑` the previous one.

**Text size.** In the desktop app, `Cmd +` and `Cmd -` scale the whole board, and `Cmd 0` resets it. Settings has "Text size" too, and a compact density.

## Layouts

The layout you leave comes back next time.

The pane menu's **Load layout…** lists the presets and the layouts you saved.

- Presets: one, two, four, eight, ten, twelve, default.
- **Reset layout** goes back to the default.
- **Save layout as…** keeps the current one under a name. A name already taken asks before it replaces.
- In the desktop app, the View menu has the presets too.

## Windows

Desktop app only.

- **File → New Window**, `Cmd+N`, opens another window on the board. Each window has its own layout and its own pinned session.
- Closing the last window hides it. The app keeps running in the menu bar.
- Click the menu bar icon to open the board again. A right-click opens a small menu: the newest session's state, Open board, Sessions…, Recording, Launch at login, Quit.

## Copy and bookmarks

| Key | What it does |
|---|---|
| `y` | Copies the selected entry. |
| `Y` | Copies its output or diff. |
| `Ctrl+y` | Copies the whole board as plain text, 40 lines at most, ready to paste in a chat. |
| `b` | Bookmarks the selected turn with a label. |
| `B` | Jumps to the next bookmark. |

The strip says "copied…" once the clipboard took the text, and "not copied" when it refused. A browser refuses when its window is not in front.

The strip says "bookmarked" once the server has answered. While the board is disconnected it says "not saved yet: disconnected". The bookmark is kept and sent when the board is connected to that session again.

If the server could not save the bookmark, the strip says "… · not saved:" and why. With no answer within 5 seconds it says "… · not saved: no answer". After a bookmark the server could not save, the turn's star stays drawn: that is a known fault.

## Settings

`,` opens the settings: theme, density, fonts, text size, what the window does by itself, notifications, the webhook, recording and how long sessions are kept, budgets, your editor, and the keys.

Settings → Export… saves your settings and layouts as one file. Import… brings them back on another machine.
