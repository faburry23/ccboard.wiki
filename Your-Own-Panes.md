# Your own panes

A user pane is a folder with a `manifest.json` and a web page. ccboard copies the folder
in and runs the page in a sandboxed frame on the board. The page gets the session's data
through messages. It cannot reach the board's page, its storage or its token.

**This is experimental.** The pane SDK is version 0.4.0 and is not on npm: you build it
from a copy of the repository. The interface may change between versions. A pane keeps
the SDK copy it was installed with: to take a newer SDK, build it, copy it into the
pane's folder and install the pane again.
[[Pane SDK Reference]] has every call, the limits, and what does not work in a pane.

## 1. Get the SDK, the command and a folder (needs Node 22, pnpm 9, Rust)

```
git clone https://github.com/faburry23/ccboard
cd ccboard
pnpm -C sdk/pane-sdk install --frozen-lockfile
pnpm -C sdk/pane-sdk build
pnpm -C app install && pnpm -C app build
cargo install --path crates/cli
mkdir letter-count
cp sdk/pane-sdk/dist/index.js letter-count/pane-sdk.js
```

Lines 3 and 4 build the SDK (`sdk/pane-sdk/dist/index.js`); lines 5 and 6 build the
`ccboard` command. A pane loads scripts only from the ccboard server, so the SDK is
copied into the pane's folder.

## 2. Write the three files

They are the tested example `examples/panes/letter-count`: it counts Claude's "a"s.
First `letter-count/manifest.json`: what the pane is and what data it wants.

```json
{
  "id": "letter-count",
  "title": "Letter count",
  "kind": "passive",
  "slices": ["events"],
  "version": "1.0.0",
  "tileThreshold": { "w": 300, "h": 160 },
  "permissions": { "query": false, "network": [] }
}
```

`letter-count/index.html`: the page. It paints its own background.

```html
<!doctype html>
<meta charset="utf-8" />
<style>
  body { font: 13px system-ui, sans-serif; color: #c9d1d9; background: #0e1116; margin: 8px; }
  .row { display: flex; align-items: center; gap: 6px; cursor: pointer; }
  .bar { height: 10px; background: #39c5cf; }
  .total { font-size: 22px; font-weight: 600; }
</style>
<div id="root">waiting for the board…</div>
<script type="module" src="main.js"></script>
```

`letter-count/main.js`: `tile` draws the pane when it is small, `full` when it is large.

```js
// Letter count: how many times Claude wrote the letter "a", per turn.
import { connect, render } from "./pane-sdk.js";

const LETTER = "a";

/** How many LETTERs a text has. */
const count = (text) =>
  (String(text ?? "").toLowerCase().match(new RegExp(LETTER, "g")) ?? []).length;

/** [turn, letters] for every turn Claude answered in, oldest first. */
export function perTurn(events) {
  const turns = new Map();
  for (const e of events)
    if (e.kind === "AssistantText")
      turns.set(e.turn, (turns.get(e.turn) ?? 0) + count(e.text));
  return [...turns.entries()].sort((a, b) => a[0] - b[0]);
}

/** Small: the total. */
function tile(el, pane) {
  const total = perTurn(pane.events).reduce((n, [, c]) => n + c, 0);
  el.innerHTML = `<div class="total"></div>`;
  el.firstChild.textContent = `${total} × "${LETTER}"`;
}

/** Large: one bar per turn; a click selects that turn on the whole board. */
function full(el, pane) {
  const rows = perTurn(pane.events);
  const max = Math.max(1, ...rows.map(([, c]) => c));
  el.replaceChildren(
    ...rows.map(([turn, c]) => {
      const row = document.createElement("div");
      row.className = "row";
      row.onclick = () => pane.select({ turn });
      const bar = document.createElement("span");
      bar.className = "bar";
      bar.style.width = `${(70 * c) / max}%`;
      row.append(`turn ${turn}`, bar, `${c}`);
      return row;
    }),
  );
}

/** Connect to the board and draw; `channel` is for tests. */
export async function start(root, channel) {
  const pane = await connect(channel);
  return render(pane, { tile, full }, root);
}

if (typeof document !== "undefined" && document.getElementById("root"))
  start(document.getElementById("root"));
```

## 3. Run it while you write it

```
ccboard panes dev ./letter-count
```

- The board opens in your browser with your pane alone. Save a file and the pane reloads.
  Ctrl+C stops it. `--no-open` only prints the address (on Windows nothing opens either
  way); `--port 8123` picks the port.
- It shows the session of the folder you run it in. Run it where Claude Code has a
  session, or the pane gets no events.
- It is a real server on your real data: it records the session like `ccboard serve`,
  and allows everything the manifest asks for without a question. Errors show in the
  browser's console, not in ccboard.

## 4. Install, list, remove

```
ccboard panes install ./letter-count
ccboard panes list
ccboard panes remove letter-count
```

- **Install** copies the folder into ccboard's data folder (hidden files, `node_modules`
  and symbolic links are left out; 20 MB at most). A pane that asks for the database or
  for network origins gets one question each, and only what you accept is allowed. It
  prints `installed letter-count 1.0.0 (Letter count) · database: no · network: none`.
- **An open board does not notice an install**: reload it, then `Ctrl+p` → Change pane
  to… → Letter count.
- **Update**: install the folder again; every question is asked again. **Remove**
  deletes the copy and the pane's saved settings.
- **The board limits what a pane may ask**, so a pane cannot flood it: so many calls a
  second, so many open at once. A call past a limit rejects with a `LimitError`. Since
  SDK 0.4.0 `pane.copy(text)` returns a promise: catch it, or a refused copy is an
  unhandled rejection. A pane's query has limits of its own: no value over 1 MiB, 64
  columns, a statement of 8 KiB, ten `LIKE` or `GLOB`, and four of one pane's queries
  running at once. The table is in [[Pane SDK Reference]].
- More examples in `examples/panes/`: `letter-count-sql` (SQL), `clock` (an active
  pane), `plot` (slices and a saved setting). `make examples` gives each its SDK copy.
