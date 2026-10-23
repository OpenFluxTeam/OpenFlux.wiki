# Nightly Channels

**Alongside tagged releases there is a nightly channel in every repo: automatic prereleases cut from a `nightly` branch, so testers (and the app nightlies) always have a current build to point at. A nightly is disposable — it carries no self-update and is garbage-collected.**

> **Status / Canonical location** — Core **v0.15.1**. `.github/workflows/nightly.yml` in the core; `nightly.yml` also exists in the app repos (all repos have a nightly channel). Prose: `core/docs/building-and-releases.md`.

---

## What a core nightly is

A **GitHub prerelease** tagged `nightly-<date>-<commit>`, cross-compiled the same way as a tagged [[Build-and-Releases|release]] (Linux amd64/arm/arm64, Windows 386/amd64/arm64, macOS amd64/arm64), **plus** the three script dev tools (`scriptsign`, `scripttest`, `scriptbundle`) for every OS. It exists so the Android/Desktop nightlies — and anyone testing by hand — have a current CLI to point at or to pin a submodule to.

A nightly **carries no update mechanism of its own**: it's a snapshot, not a tracked channel like `node-v*`. You pin to a specific nightly on purpose; it won't move under you.

## When it builds

`nightly.yml` publishes:

- on a **push to the `nightly` branch** — the normal way to cut a test build;
- **nightly via cron**, if that branch has a commit with no build yet;
- **manually**, via "Run workflow".

Only **one build per commit** is ever published (checked against existing release tags), so re-running doesn't duplicate.

## Garbage collection

Only the **newest 7** nightly releases (and their tags) are kept — older ones are deleted automatically after each publish. Don't treat a nightly as durable: if you need a build to stay, it belongs on a real tag, not a nightly.

## The three channels, side by side

| Channel | Tag | What it is | Self-updates? |
|---|---|---|---|
| CLI release | `vX.Y.Z` | the client/exit binaries + `SHA256SUMS.txt`, notes from `CHANGELOG.md` | no |
| Exit-node release | `node-vX.Y.Z` | the Linux exit-only core (`-tags exitnode`), **SHA-pinned** in `node-install.sh` | tracked by the node update timer |
| **Nightly** | `nightly-<date>-<commit>` | a disposable prerelease snapshot + dev tools | no |

See [[Versioning-and-Release-Lines]] for how the three version lines relate.

> **Invariants — do not break**
> - A nightly is **disposable** — no self-update, only the newest 7 survive. Anything that must persist goes on a real tag.
> - **One build per commit**; the `nightly` branch is the cut point.
> - A nightly ships the **dev tools** (`scriptsign`/`scripttest`/`scriptbundle`) on purpose — that's the supported way to get them prebuilt.
> - Don't point a *user* release at a nightly; nightlies are for testing and for pinning submodules during development.

**See also:** [[Build-and-Releases]] · [[Versioning-and-Release-Lines]] · [[Transport-Testing]] · [[Signing-and-Packaging-flux]] · [[Contributing-Workflow]]
