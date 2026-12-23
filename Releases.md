# Releases

How a release is made, what it contains, and what it does not have yet.

## What a release is

A GitHub release with four packages, built by `.github/workflows/release.yml`, and from
the next release on a `SHA256SUMS.txt` beside them:

| System | Package | Built on |
|---|---|---|
| macOS | `.dmg` | `macos-latest` |
| Linux | `.AppImage` | `ubuntu-22.04` |
| Linux | `.deb` | `ubuntu-22.04` |
| Windows | `.msi` | `windows-latest` |

Each holds the desktop app with the `ccboard` command inside it. The macOS package is
built for the processor of GitHub's `macos-latest` machine only; the workflow builds no
second macOS package for the other processor.

## How it is made

1. The version is set to the same number in three files: `Cargo.toml` (the workspace),
   `app/package.json` and `app/src-tauri/tauri.conf.json`. `make lint` checks that they
   agree (`scripts/check-version.mjs`).
2. `dev` is merged into `main` through a pull request, after CI passed.
3. A tag whose name starts with `v` is pushed:

   ```
   git fetch origin
   git tag v0.2.0-rc.1 origin/main
   git push origin v0.2.0-rc.1
   ```

4. The push starts `release.yml`. First it checks that the tag is the version in those
   three files. A suffix such as `-rc.1` is not compared. A tag that does not match
   stops the release before anything is built.
5. On each of the three systems it installs the board's packages, builds the board,
   builds the `ccboard` command, copies it where Tauri wants it, and runs Tauri's build.
   It builds from scratch, with no cache. The build fails if `Cargo.lock` or
   `pnpm-lock.yaml` would change.
6. The packages are uploaded to a **draft** release named `ccboard <tag>`. A tag with a
   suffix makes the draft a pre-release. Nobody outside the repository sees it until
   the maintainer publishes it by hand.
7. When all three builds have uploaded, a last job downloads the draft's files and adds
   `SHA256SUMS.txt`, the SHA-256 of each. If a build failed, no sums are written.

The tag check, the lock-file check, the pre-release mark and the checksums were added
after `v0.2.0-rc.1` was built. They have not run on a real tag yet.

Things the workflow does **not** do, so they are the maintainer's to get right:

- It does not check that the tag is on `main`. Any pushed `v*` tag builds, from whatever
  commit it names. Tagging `main` is a convention.
- It does not run the tests. CI ran them on the pull request.
- It does not write release notes. `CHANGELOG.md` has a section per release, with
  "Unreleased" above them, and `docs/release-notes/` holds the notes for testers.

## Builds are unsigned

The workflow signs the macOS build only when six Apple secrets are set in the
repository. Without them it builds unsigned: macOS gives the app an ad-hoc signature,
which identifies no developer. The README says the packages are not signed yet.
Windows and Linux packages are not signed either; the workflow has no step for them.

What that means for someone who downloads a package:

- **macOS.** A browser marks what it downloads with a quarantine attribute, and macOS
  refuses to open a quarantined app that no known developer signed. Depending on the
  macOS version the message is that the developer cannot be verified, or that the app
  "is damaged and can't be opened". The app is not damaged. Remove the attribute once,
  after moving the app to `/Applications`:

  ```
  xattr -dr com.apple.quarantine /Applications/ccboard.app
  ```

  The command only removes the mark; it changes nothing in the app. The packages have
  been opened on few machines so far: if the app still does not open after this, please
  report it.
- **Windows.** SmartScreen says the publisher is unknown: More info → Run anyway. The
  installer fetches WebView2 when the machine lacks it.
- **Linux.** `chmod +x ccboard_*.AppImage` and run it, or `sudo apt install
  ./ccboard_*.deb`. It needs WebKitGTK 4.1 and libayatana-appindicator.

You are trusting the build, not a signature. To avoid that, build from source
([[Building and Contributing]]).

## What is not there yet

| Missing | What it means |
|---|---|
| Signing and notarisation (macOS) | the `xattr` step above |
| Signing (Windows) | the SmartScreen warning |
| Checksums for 0.2.0-rc.1 | that release has no `SHA256SUMS.txt`; later ones are set up to carry it ([[Install]] says how to check a download). The sums are not a signature |
| Auto-update | the app has no updater; download the next release |
| A published SDK | `@ccboard/pane-sdk` is not on npm ([[Your Own Panes]]) |
| crates.io | the crates are marked `publish = false`; `cargo install --path crates/cli` from a clone gives the command |

## Version numbers

- The app, the command and the server share one version: `0.2.0` now.
  `ccboard --version` prints it; the server sends it in `welcome` and at `/api/health`.
- The pane SDK has its own: `0.4.0`.
- The database has a schema version (2) and the protocol a version (1). Neither is tied
  to the app's number. An older ccboard refuses a data folder with a newer schema, and
  a board and a server with different protocol versions refuse each other.
- The numbers are `major.minor.patch`. Below 1.0 nothing is promised: a minor version
  may change the command line, the protocol or the SDK.

**`-rc.N`** means release candidate N: a build from `main` that becomes the release if
nothing is wrong with it. `v0.2.0-rc.1` is the first candidate for `0.2.0`, and the only
tag in the repository now. It exists to check the packages on a clean machine (does the `.dmg` open on
a fresh user account) before the final tag.

- A candidate is built from the same files, so the app inside it reports the plain
  version, `0.2.0`. Nothing in the app says "rc".
- The usual practice, which the repository does not write down: if a candidate fails,
  the fix goes through `dev` and a pull request and the next tag is `-rc.2`; when one
  passes, that commit is tagged `v0.2.0`.
