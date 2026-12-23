# Install

Downloads are on the [releases page](https://github.com/faburry23/ccboard/releases).

| System | File | Tested |
|---|---|---|
| macOS, Apple silicon | `.dmg` | Yes, by hand |
| macOS, Intel | none: [build from source](#build-from-source) | No |
| Windows | `.msi` | No |
| Linux | `.AppImage` or `.deb` | No |

No build is signed. Each system objects the first time you open it. The steps below say what to do.

## Check a download

0.2.0-rc.1 has no checksums. Releases after it are set up to carry `SHA256SUMS.txt`, the SHA-256 of every file in the release.

Download `SHA256SUMS.txt` from the same release, put it beside the file, and run:

| System | Command |
|---|---|
| macOS | `shasum -a 256 --ignore-missing -c SHA256SUMS.txt` |
| Linux | `sha256sum --ignore-missing -c SHA256SUMS.txt` |
| Windows PowerShell | `Get-FileHash <file> -Algorithm SHA256`, then compare with the file's line in `SHA256SUMS.txt` |

`OK` means the file is complete and unchanged since it was built. The sums are not a signature: they come from the same page as the files.

## macOS

**Read this first.**

- The build is **unsigned** and for **Apple silicon only** (M1 or later). It does not run on an Intel Mac.
- When you open it, macOS says: **"ccboard.app is damaged and can't be opened. You should move it to the Trash."**
- The app is not damaged. macOS says this about any unsigned app that was downloaded.

The fix:

1. Open the `.dmg` and drag `ccboard.app` to `/Applications`.
2. Open Terminal and run:
   ```
   xattr -dr com.apple.quarantine /Applications/ccboard.app
   ```
3. Open ccboard from Applications.

You do this once per download. A new version you download needs it again.

**Why this happens.** Your browser marks every download as "quarantined". For a quarantined app, macOS wants a signature from a paid Apple developer account. ccboard does not have one yet. The command removes the quarantine mark from the app, and nothing else.

**After it opens:**

- ccboard lives in the menu bar, at the top right. Closing its window does not quit it. Click the icon to bring the window back.
- macOS may ask whether ccboard may read your Desktop, Documents or Downloads folder. It asks because your projects are there: ccboard reads the project folder to show its files and git state. Because the app is unsigned, macOS may ask again after each update.
- macOS asks once whether ccboard may send notifications.

## Windows

Untested: nobody has run this build by hand yet.

1. Download the `.msi` and run it.
2. SmartScreen says the publisher is unknown. Choose **More info**, then **Run anyway**.
3. The installer downloads Microsoft's WebView2 if your machine does not have it.

## Linux

Untested: nobody has run these builds by hand yet.

**AppImage:**

```
chmod +x ccboard_*.AppImage
./ccboard_*.AppImage
```

**Debian or Ubuntu package:**

```
sudo apt install ./ccboard_*.deb
```

ccboard needs WebKitGTK 4.1 and libayatana-appindicator. The `.deb` installs them. With the AppImage, install them yourself if the app does not start.

## Build from source

These steps are for macOS. They are the only ones that have been run.

You need the Xcode command line tools, Rust, Node 22 and pnpm 9:

```
xcode-select --install
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
corepack enable && corepack prepare pnpm@9 --activate
```

Get Node 22 from [nodejs.org](https://nodejs.org), or with `nvm install 22`.

Then build. The first build takes several minutes.

```
git clone https://github.com/faburry23/ccboard
cd ccboard
pnpm -C app install
make build
cp -R target/release/bundle/macos/ccboard.app /Applications/
open /Applications/ccboard.app
```

An app you built yourself is not quarantined, so macOS does not call it damaged.

### The board without the desktop app

The `ccboard` command can serve the board to a browser tab:

```
pnpm -C app install && pnpm -C app build
cargo install --path crates/cli
ccboard serve
```

Run `ccboard serve` in your project folder and open the address it prints. It follows that folder's session. A browser tab shows no system notifications.

## The `ccboard` command

Some pages of this wiki use a `ccboard` command in a terminal. The desktop app carries it inside.

On macOS it is here:

```
/Applications/ccboard.app/Contents/MacOS/ccboard
```

So `ccboard audit` in this wiki means:

```
/Applications/ccboard.app/Contents/MacOS/ccboard audit
```

On Linux and Windows the command is installed with the app. Where exactly has not been checked.

If you built from source, `cargo install --path crates/cli` puts `ccboard` on your path.

`ccboard --help` lists every command.

## The hook (optional)

ccboard works without it. The hook does two things:

- A new session shows on the board at once. Without it, ccboard finds the session a second or two later.
- It lets you carry the open to-dos of one session into the next. This is off unless you say yes to it.

To install it: **Help → Install hook…** in the desktop app. It shows the change it will make to Claude Code's `settings.json` and asks. Then it asks about the to-dos. **Help → Remove hook…** takes it out.

Install it from `/Applications`, not from Downloads or a build folder. The hook points at the app, and it breaks if the app moves.

On Linux, the app run from an AppImage refuses to install the hook: an AppImage's path changes at each start. Install the `.deb` package to use the hook. This was not run on Linux.

From a terminal, `ccboard init` does the same. Use one or the other, not both. `ccboard init --yes` adds the hook without asking, for a script.

## Updating

ccboard never checks for updates by itself. **Help → Check for updates…** opens the releases page in your browser.

1. Quit ccboard from its menu bar icon.
2. Download the new build and replace the old app.
3. On macOS, run the `xattr` command again.

Your settings, layouts, recorded sessions and the hook stay as they were.

After you update from 0.2.0-rc.1:

- **Do not go back to 0.2.0-rc.1 on the same data folder.** A newer ccboard can change the database. Later versions refuse a data folder that a newer one wrote, and say so. 0.2.0-rc.1 has no such check and would run on it.
- **Index your recorded sessions again, once.** They keep their old test results until then. Run `ccboard sessions` or `ccboard reindex`. It can take a while.
- **On Linux, close your data folder to other users, once**: `chmod 700 ~/.local/share/ccboard`. ccboard now makes the folder for your user only, but leaves one that is already there as it is. `ccboard audit` prints the real path.
- **If a reverse proxy, a tunnel or a container stands in front of `ccboard serve`**, start it with `--allow-host NAME`, the name the browser asks for. This machine's own names (`127.0.0.1`, `localhost`) and a forwarded port need nothing.
- **If a pane of your own calls `pane.copy()`**, catch its result: `pane.copy(text).catch(() => {})`. It returns a promise since SDK 0.4.0. Then build, copy and install the pane again.

If you built from source:

```
git pull
pnpm -C app install
make build
rm -rf /Applications/ccboard.app
cp -R target/release/bundle/macos/ccboard.app /Applications/
```

## Removing ccboard and its data

Do these in order. The first step matters: if you delete the app first, Claude Code keeps trying to run a hook that is gone.

1. **Undo what ccboard added to Claude Code.** In the app:
   - **Help → Remove hook…**, if you installed the hook.
   - **Help → Turn off Claude Code's to-do tools…**, if you turned them on.
2. **Turn off "Launch at login"** in Settings, if you turned it on.
3. **Quit** from the menu bar icon.
4. **Delete the app.**
5. **Delete the data.**

| System | What | Where |
|---|---|---|
| macOS | The app | `/Applications/ccboard.app` |
| macOS | Recorded sessions, database, settings, notes, your panes, debug logs | `~/Library/Application Support/ccboard` |
| macOS | Window position and size | `~/Library/Application Support/com.felipeburry.ccboard` |
| macOS | The web view's cache | `~/Library/WebKit/com.felipeburry.ccboard` |
| macOS | Launch at login, only if it was on | `~/Library/LaunchAgents/ccboard.plist` |
| Linux | Data folder | `~/.local/share/ccboard`, or `$XDG_DATA_HOME/ccboard` when that is set |
| Windows | Data folder | `%APPDATA%\ccboard\data` |

The Linux and Windows paths come from the code and have not been checked on a real machine. On any system, `ccboard audit` prints the real paths, and **Help → Open data folder** opens the data folder.

ccboard never deletes Claude Code's own logs, and removing ccboard does not touch them.

### If you already deleted the app

Open `~/.claude/settings.json` in an editor and remove by hand:

- Under `hooks`, the entries in `SessionStart`, `Notification`, `Stop` and `SessionEnd` whose command ends in `ccboard hook` or `ccboard hook --carry-over`. Leave your other hooks.
- Under `env`, the line `"CLAUDE_CODE_ENABLE_TODO_TOOLS": "1"`, if ccboard added it.
