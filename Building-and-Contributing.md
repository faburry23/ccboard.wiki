# Building and contributing

How to build ccboard from source, what the tree holds, and the rules a pull request must
keep. The stack is fixed: a Rust core, a Tauri 2 shell, a React board, one WebSocket.
Proposals to change it are not taken.

## What you need

| Tool | Version | Notes |
|---|---|---|
| Rust | stable, with `rustfmt` and `clippy` (`rust-toolchain.toml` asks for them); developed on 1.100 | through rustup |
| `cargo-deny` | current | `make lint` runs it |
| Node | 22 (22.22 or newer: the board's test environment needs it) | CI uses 22 |
| pnpm | 9 | through corepack |
| GNU make | any | on Windows, CI installs it with `choco install make` |
| macOS | Xcode command line tools | |
| Linux | `libwebkit2gtk-4.1-dev`, `libayatana-appindicator3-dev`, `librsvg2-dev` | what CI installs on Ubuntu |

The Tauri command line is a project dependency: use `pnpm -C app tauri …`, not a global
install.

First time:

```
git clone https://github.com/faburry23/ccboard
cd ccboard
pnpm -C app install
pnpm -C sdk/pane-sdk install
```

## The commands

Run them from the repository's root.

| Command | What it does |
|---|---|
| `make dev` | the desktop app in development mode (`pnpm -C app tauri dev`) |
| `make test` | every test: the Rust workspace, the board, the SDK. Prints one line per test binary or file and names what failed; the full output is in `target/test.log` |
| `make test-verbose` | the same tests with their whole output |
| `make lint` | `cargo fmt --check`, `cargo clippy -D warnings`, `cargo deny` (the core's network ban, licences), the two checks for network code in the core, the board's and the SDK's lint, a check of the links in the documents, and a check that the three files that carry the version agree |
| `make fmt` | formats the Rust and the board's code |
| `make build` | the release build: the board, the `ccboard` command, then the app with the command inside it. On macOS it makes the `.app` only; packages are the release workflow's job |
| `make examples` | builds the pane SDK and copies it into each folder under `examples/panes/` |
| `make bench` | the opt-in speed tests, in release mode |
| `make clean` | `cargo clean` and removes the board's build and packages |

`make lint && make test` must both exit 0 before a commit.

If you move the repository to another folder, run `cargo clean` and
`pnpm -C app install`: builds hold absolute paths, and tests fail with "No such file or
directory" otherwise.

The command alone, without the app:

```
pnpm -C app install && pnpm -C app build
cargo install --path crates/cli
```

The board is built first because the server embeds it when it is compiled.

## The layout

| Path | What |
|---|---|
| `crates/core` | `ccboard-core`, the library: `adapter/`, `follow/`, `state/`, `watch/`, `store/`, `export/`, `protocol/`. No network code |
| `crates/serve` | `ccboard-serve`: the axum server, the token, Tailscale, the webhook |
| `crates/cli` | the `ccboard` command, one file per command |
| `app/src-tauri` | the desktop app |
| `app/src` | the board: `store/`, `transport/`, `layout/`, `shell/`, `panes/<name>/` (one folder per pane), `userPanes/`, `lib/` |
| `sdk/pane-sdk` | the SDK for user panes |
| `examples/panes` | four example user panes |
| `tests/fixtures` | made-up session logs, and the frames made from them |
| `docs` | the reference documents and the working notes (below) |
| `.github/workflows` | `ci.yml`, `bench.yml`, `release.yml` |

[[Architecture]] says how the parts fit.

## Rules that get a pull request refused

1. **No network code in the core.** `crates/core` must not depend on an HTTP or
   WebSocket library, nor use `std::net`. `cargo deny`, a `cargo tree` check and a grep
   enforce it in `make lint` and in CI. Network code belongs in `crates/serve`.
2. **Read-only toward Claude Code.** Nothing sends input to Claude, runs `claude`, reads
   credentials, or writes under `~/.claude`. The one exception is `ccboard init` (and the
   app's hook items), which change `settings.json` after the user says yes. Git commands
   in the code are read-only.
3. **Never real logs.** No test and no tool opens anything under `~/.claude/projects`,
   `~/.claude/sessions` or ccboard's data folder. They hold secrets. Use
   `tests/fixtures/`. The one exception is the opt-in `real_logs` test, which prints
   counts only.
4. **No fixed sleeps in tests.** Wait on a condition, with a timeout.
5. **A test never depends on the clock or on a file's modification time.** Set every time
   explicitly: pass a `now`, set the mtime yourself. Copying a fixture keeps its old
   mtime on macOS, and a test that read it as "recent" passed for a day and then failed
   for good.
6. **No new dependency** without a line in `docs/DECISIONS.md` saying why. `cargo deny
   check licenses` also fails on a licence outside the list in `deny.toml`.
7. **Tests come with the change**, in the same commit.
8. **Documents follow the code.** A change the user sees also changes `docs/help/` (the
   in-app help) and `CHANGELOG.md`. A change to behaviour `docs/SPEC.md` describes
   changes it. Some documents are generated and checked by tests: `docs/SCHEMA.md` (the
   database), the tables of `docs/SECURITY.md`, the frame list of `docs/PROTOCOL.md`.

## How tests are written here

| Kind | Where | How |
|---|---|---|
| Core | `crates/core/tests/*.rs` and unit tests in the modules | feed a fixture log to the adapter, the follower or the hub and check events, slices and frames |
| Command line | `crates/cli/tests/cli.rs` | runs the real binary with `CCBOARD_DIR` and `CLAUDE_CONFIG_DIR` pointed at a scratch folder, and checks output and exit codes |
| Board | `app/src/**/*.test.ts(x)`, vitest | renders panes from `tests/fixtures/frames/*.json`, the frames the server sends for a fixture log |
| SDK | `sdk/pane-sdk/test/`, vitest | runs the SDK, the tutorial's pane and the example panes against a fake board |
| Contract | `crates/core/tests/contract.rs`, `app/src/contract.test.ts` | pin the names and numbers that the Rust code, the board, the SDK and `docs/USER_PANES.md` each write down to each other: frame types, slices, error and close codes, settings keys, the pane messages and limits. After changing one of those, run both |
| Speed | `make bench` | opt-in and ignored by `make test`, so the normal tests never depend on timing |

- Fixtures are made up. When Claude Code writes a new shape, describe it in
  `docs/LOG_FORMAT.md` (keys and types, never content) and add a made-up line to a
  fixture.
- The frame fixtures are generated: `ccboard dump-frames <log>` prints them, and a test
  fails when they are stale.
- A built-in pane has a test that renders its tile and its full view from a fixture.

## Branches and pull requests

- Work happens on `dev`. `main` changes only through a pull request from `dev`.
- CI (`ci.yml`) runs on pull requests to `main`, on Linux, macOS and Windows: `make lint`
  and `make test`, plus `cargo deny check advisories` on Linux. A push to a branch alone
  starts nothing. A change to documents alone starts nothing either (except `docs/help/`).
- A newer push to an open pull request cancels the run before it.
- `bench.yml` runs the speed tests on macOS when the adapter, the follower, the state or
  the watchers change.
- Merges keep each commit (a merge commit, not a squash). The maintainer merges.
- Commits are small: one change, its tests and its documents together.

## The files that will confuse you

The repository holds the project's working notes next to its reference documents. The
notes are written for the maintainer and for the AI coding sessions that did much of the
work. They are full of step numbers and short references to each other. You do not need
them to contribute.

| File | What it is | Read it? |
|---|---|---|
| `CLAUDE.md` | instructions for Claude Code sessions working in the repository. Its "rules that are never broken" are the rules above | useful for the rules |
| `TODO.md` | what is open, in order, with checkboxes | only to see what is planned |
| `docs/plans/*.md` | the detail of open work: plans, hand-over notes, the maintainer's backlog | no |
| `docs/archive/*.md` | finished plans and reviews, kept as history | no |
| `docs/DECISIONS.md` | why something was chosen; one line per decision, never rewritten | when you wonder why |
| `docs/FEATURES.md` | per feature: the code, the tests that prove it, what the tests do not reach | before changing a feature |
| `docs/SPEC.md` | how the product works | yes, sections 4 to 9 |
| `docs/LOG_FORMAT.md`, `SCHEMA.md`, `PROTOCOL.md`, `SECURITY.md`, `EXPORT.md`, `PANES.md`, `USER_PANES.md`, `MEASURE.md` | reference | as needed |

Code comments name these notes too: a review's finding, a numbered note, a section of
"PLAN". They point into `docs/archive/`, `docs/plans/` and `docs/SPEC.md`; `CLAUDE.md`
has the table that resolves the old names.

## Before you start

The repository has no CONTRIBUTING file and no issue templates. It has been one
maintainer's project so far, and its process documents assume that. Open an issue
before a large change. Changes that fit the rules above without a discussion: a fixture
and an adapter fix for a log shape ccboard counts as unknown ([[Log Format]]), a new
example pane, a correction to a document.
