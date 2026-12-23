# First Five Minutes

You have ccboard installed ([[Install]]). This page gets you from an empty window to a board you can read.

## 1. Start Claude Code

Open a terminal, go to a project, and run `claude`. Type a first prompt.

A session appears in ccboard once it has a first prompt. A `claude` that sits at an empty prompt does not show yet.

## 2. Open ccboard

Open the app. If its window is closed, click its icon in the menu bar.

Within a second or two the board shows your session. If it stays empty, see [[Troubleshooting]].

## 3. What you see

**The strip** is the line at the top. It says Claude's state in one word:

| The strip says | It means |
|---|---|
| **WORKING** | Claude is busy. The strip also says for how long and what it is doing. |
| **YOUR TURN** | Claude finished. It waits for your next prompt. |
| **NEEDS APPROVAL** | Claude wants to run something and waits for your yes or no. |
| **NEEDS INPUT** | Claude asked you a question, or a dialog is open in the terminal. |
| **NOT RUNNING** | No session is running. |

You answer in the terminal, as always. ccboard only shows.

**The tabs** are the row under the strip. **🏠 Home** is first, then one tab per running session.

**Home** shows every session as a card: the running ones with their state, turn and cost, and the ones that ended today. Click a card to put that session on the board.

**The board** is everything below: a grid of panes. Each pane shows one thing, for example the commands Claude ran, the file changes, or the cost. The pane with a ring around it has the focus. Click a pane to focus it.

## 4. Five keys to learn first

| Key | What it does |
|---|---|
| `?` | Opens the help. |
| `h` | Opens Home. Press it again, or `Escape`, to go back. |
| `Ctrl+p` | Opens the pane menu: add a pane, change what one shows, move it, close it, load a layout. |
| `z` | Zooms the focused pane to fill the board. Press it again to go back. |
| `/` | Filters the focused pane. Type a word; `Escape` clears it. |

`Ctrl` is the Control key, on a Mac too. It is not Command.

While you type in a box, letters type. `Escape` always leaves the box. [[Keys]] has the rest.

## 5. Try this

1. Click a command in the Commands pane. The other panes move to the same moment: its diff, its turn, its message.
2. Scroll up in Messages. The strip says "⏸ paused". The whole board now shows the turn you are reading.
3. Press `f` to catch up to the present.
4. Press `Ctrl+p` and add a pane you do not have yet. [[Panes]] lists them all.

## Getting help in the app

Press `?`. The help screen has a filter box at the top: type a word and only the matching parts stay.

In the desktop app the **Help** menu also has **ccboard Help** and **Keys**.

## Next

- [[The Board]] for tabs, pinning, pausing, layouts and windows.
- [[Panes]] for what each pane shows.
- [[Keys]] for every key.
