# Keys

These are the defaults. The same table, with any key you changed, is in the app: press `?` and open **Keys**.

**How to read a key**

- `Ctrl` is the Control key, on a Mac too. It is not Command.
- `Alt` is Option on a Mac.
- `Cmd` is Command.
- A capital letter means Shift: `F` is Shift+f.
- While you type in a box, letters type. [While you type](#while-you-type) says which keys still act.
- With CapsLock on, a letter key does what it does without it. Hold Shift for the capital's action: `F` follows the newest session. This is the same on macOS, Windows and Linux.
- If a character needs Option on your keyboard, press it the way you type it. A Spanish Mac types `[` with Option, and that works. The same goes for a character typed with AltGr on Windows and Linux. That was not run on Windows.
- While an input method is composing (Japanese, Chinese, Korean), every key is the input method's, `Escape` and `Enter` included. The board acts on the next key after the composition ends.

## Anywhere on the board

| Key | What it does |
|---|---|
| `?` | Help |
| `h` | Home: every session |
| `,` | Settings |
| `s` | Sessions |
| `S` | Search every recorded session |
| `e` | Export |
| `z` | Zoom the focused pane, and back |
| `/` | Filter box in the focused pane |
| `f` | Catch up: every paused pane back to the latest |
| `F` | Follow the newest session, and unpin |
| `[` | Move the selection one turn back |
| `]` | Move the selection one turn forward |
| `y` | Copy the entry |
| `Y` | Copy its output or diff |
| `Ctrl+y` | Copy the board as text |
| `b` | Bookmark the selected turn |
| `B` | Select the next bookmark |
| `Ctrl+p` | Pane menu: add, change, move, close, zoom, layouts |
| `Ctrl+w` | Close the focused pane |

## Moving between panes

These cannot be changed.

| Key | What it does |
|---|---|
| `Alt+←` `Alt+→` `Alt+↑` `Alt+↓` | Focus the pane on that side |
| `Ctrl+Alt+←` | Shrink the focused pane sideways by 5 % |
| `Ctrl+Alt+→` | Widen it by 5 % |
| `Ctrl+Alt+↑` | Shrink it in height by 5 % |
| `Ctrl+Alt+↓` | Make it taller by 5 % |
| `Escape` | Leave zoom, clear a filter, close a dialog |
| `End` | The focused pane catches up. `f` does every pane. |

## On an entry in a pane

| Key | What it does |
|---|---|
| `↓` | Select the next entry. Fixed. |
| `↑` | Select the previous entry. Fixed. |
| click | Select the entry. Fixed. |
| `Enter` | Open or close the entry. A long output or diff opens in part first, and `Enter` again shows all of it: see [[Panes]]. |
| `g` | Show the selected entry in the other panes |
| `Ctrl+o` | Open the file in your editor. In Diffs and Files it offers the diff too. |

## In one pane only

| Key | Pane | What it does |
|---|---|---|
| `x` | Commands, Tasks | Only failures |
| `v` | Diffs | Side by side, or unified |
| `n` | Messages | Show progress notes |
| `d` | To-dos, Tasks, Errors | Show finished or cleared items |
| `c` | Errors, Tasks | Clear: hide what is shown now, as seen |
| `o` | To-dos | Sort by priority or by number |
| `t` | Files | Touched files only |
| `v` | Files | The file, or its changes |
| `h` | Files | The file's versions. In a focused Files pane, `h` does this and not Home. |
| `Ctrl+n` | Notes | New timestamped entry. It works inside the editor too. |
| `Ctrl+g` | Commands, Diffs, Messages, Errors, Turns | Next match of the filter |
| `Ctrl+Shift+g` | Commands, Diffs, Messages, Errors, Turns | Previous match of the filter |

## In the filter box

| Key | What it does |
|---|---|
| `Enter` | Next match |
| `Shift+Enter` | Previous match |
| `Escape` | Clear the filter |

Stepping through matches works in Commands, Diffs, Messages, Errors and Turns.

Tasks, To-dos, Files, Recap, Web and Tests have a filter that only counts the matches.

The other panes have no filter: Questions, Cost, Git, Timeline, Context, System, Notes, History, Web page, the games, Plot, Approvals and Agents. There, `/` opens nothing and the strip says that the pane has no filter.

## While you type

In a one-line field, such as a filter box, a search box or the replay bar's turn field:

- Letters type.
- `Escape` always leaves the field, and then does what `Escape` does.
- `Alt` with an arrow still moves the focus.
- The board's `Ctrl` keys still act: `Ctrl+p`, `Ctrl+w`, `Ctrl+y` and the resize keys. `Ctrl+a`, `Ctrl+c`, `Ctrl+v`, `Ctrl+x` and `Ctrl+z` stay the field's.

In the Notes editor:

- `Escape` is the only key that leaves. Every other key is the editor's.
- The new-entry key still adds an entry, as long as it is a key with `Ctrl`. A plain key would be typed.

## During a replay

| Key | What it does |
|---|---|
| `Space` | Pause or resume |
| `.` | To the next turn |
| `>` | To the end |

After `Enter` in the replay bar's turn field, the keyboard is the board's again: `Space` pauses.

## In the Search screen

| Key | What it does |
|---|---|
| `↑` `↓` | Move between hits |
| `Enter` | Open the hit as a replay |
| `y` | Copy the hit's line |

## Desktop app only

| Key | What it does |
|---|---|
| `Cmd+N` | New window. `Ctrl+N` on Linux and Windows. |
| `Cmd +` / `Cmd -` | Text size up or down. `Ctrl` works too. |
| `Cmd 0` | Reset the text size |

## While a screen is open

While Settings, Sessions, Export, Help or Search is open, the keys belong to that screen. Only `Escape` and the keys that open a screen still work.

## Keyboard focus and screen readers

When a screen or the pane menu opens, the keyboard's focus goes into it. `Tab` stays inside it. When it closes, the focus returns where it was.

The delete question in Sessions opens with the focus on Cancel. `Escape` closes the question only, not the screen.

For a screen reader:

- The board says which pane the keys now go to ("Turns pane") and the line now selected, after a key or a click of yours.
- It says each notice.
- It says "disconnected" once when the connection is lost, and "connected again" once when it is back.
- New entries arriving are not read out.
- Settings' controls, the key buttons, the tests trend and the plot have names.

None of this was heard in a screen reader yet. A notice that comes while Settings or another screen is open may not be read out.

## Change a key

1. Press `,` for Settings and go to **Keys**.
2. Click the key next to an action.
3. Press the new key.

ccboard refuses a key that would clash with another, and says why.

The **default** button next to a key puts that action back on its own key. If another action had taken that key, it goes back to its default too, and a line names it. So a swap can be undone.

Saved or imported keys that clash are not used. A line says which action is not on its saved key and why, until you change a key or press "all to defaults".

Some keys cannot be given to an action: the arrows, `Escape`, `Tab`, `Home`, `End`, `PageUp`, `PageDown`, `Ctrl+c`, `Ctrl+q`, `Cmd+q` and `Cmd+w`.

Only the keys you changed are saved. They travel with Settings → Export….
