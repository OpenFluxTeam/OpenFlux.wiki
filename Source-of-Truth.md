# Source of Truth

**Where the real, current version of every part of OpenFlux lives — the one copy you edit, and the one a release is cut from.** When two copies disagree, this page decides which one is right.

> **Status / Canonical location** — The canonical home of all code is the **`OpenFluxTeam`** GitHub organization. Each developer keeps a personal fork under **`p1neappleXpress`** (the `origin` remote on local checkouts); the fork is a staging area, never the source of truth. A change is canonical only once it is on the team organization's repository.

---

## 1. The repositories

Five repositories make up OpenFlux. Each team repo has two remotes on a local clone: `team` → `OpenFluxTeam/…` (the home), `origin` → `p1neappleXpress/…` (a personal fork).

| Repo (team home) | Holds | Personal fork (`origin`) |
|---|---|---|
| `OpenFluxTeam/OpenFlux` | **Core** (Go): the tunnel, native transports, the script host (goja), the CLI, the link format, the exit/node | `p1neappleXpress/OpenFlux` |
| `OpenFluxTeam/OpenFluxAndroid` | **Android app** (Kotlin) + its `shared` submodule | `p1neappleXpress/OpenFluxAndroid` |
| `OpenFluxTeam/OpenFluxDesktop` | **Desktop app** (mac/Windows) + its `shared` submodule | `p1neappleXpress/OpenFluxDesktop` |
| `OpenFluxTeam/OpenFluxClientShared` | **Shared client** (Kotlin Multiplatform): setup pages, link parsing, model used by every app | `p1neappleXpress/OpenFluxClientShared` |
| `p1neappleXpress/OpenFluxTransports` | **Standalone script transports** (`.js` → signed `.flux`), one directory per carrier | *(no team mirror yet — see §4)* |

The **iOS app** lives inside the core repo under `ios-app/` (it binds the same Go core through a C API), not in a separate repository. (Confirmed: `core/ios-app/` holds `OpenFlux`, `OpenFluxTunnel`, the export config and distribution notes.)

## 2. Versioning — the release lines

The core repo ships **three independent version lines**, tagged separately:

- **`vX.Y.Z`** — the core/CLI (latest released: **v0.15.1**).
- **`node-vX.Y.Z`** — the node installer/runtime (latest: **node-v1.8.1**).
- **`suite-vX.Y.Z`** — the bundled transport suite the apps carry (versioned on the transports repo; the apps at 3.10.x carry the current one).

The apps tag their own `vX.Y.Z` (**Android v3.10.3**, **Desktop v3.10.3**, **ClientShared v3.10.3**). Standalone transports are tagged **per carrier**: `mailru-v1.1.2`, `pruffme-v1.x`, etc. *(Versions as of 2026-10-23.)*

> A release branch is always cut from the **previous release tag of that line**, never from `main` or a stale worktree. This is the single most-broken rule in the project's history — see [Conventions] and the release-base decision in [Decisions].

## 3. Where each kind of work is canonical

| If you are changing… | Edit here | Not here |
|---|---|---|
| The tunnel, a **native** transport, the script host, the CLI, the link format | `OpenFlux` (core), on a feature branch off the latest `vX.Y.Z` tag | any `core-*` worktree left on an old `release/*` branch |
| A **script** transport's logic (a carrier) | the standalone `OpenFluxTransports` repo (§4, [[ADR-002]]) | directly in `core/transport/script/js/` (off-canon) |
| Android UI / platform glue | `OpenFluxAndroid` | the `shared` submodule (shared logic goes in ClientShared) |
| Anything shared by all apps (setup pages, link parsing, model) | `OpenFluxClientShared`, then bump the submodule in each app | a single app's copy |

## 4. The home of script transports — RESOLVED (`ADR-002`, 2026-10-23)

**Script (JS) transports live in the standalone `p1neappleXpress/OpenFluxTransports` repo. That is their one canonical home; the core does not own their source.** The direction is to keep JS transports *out* of the core — the core carries only vendored, pinned, signed copies that a sync step pulls from the standalone repo, never a second place to edit them.

Why: the two-home setup had already drifted — **`cupsonline.js` reached 1.3.0 bundled in core (branch `huinya`) while the standalone repo was still 1.1.0.** One home ends the drift.

Consequences:
- **Edit a carrier only in the standalone repo.** A change made directly in `core/transport/script/js/<id>` is off-canon.
- **Reconcile the core-ahead copies back.** Where core got ahead (cups 1.3.0 on `huinya`), that work must be brought INTO the standalone repo so the canonical home is actually the newest — until then the standalone copy is behind and must be caught up before it is canonical for that carrier.
- **Releases take the standalone copy** (pinned + signed) via the sync/promotion step; apps update on sync.

See [[ADR-002]] for the full record.

## 5. Local checkout topology (so you don't edit a worktree by mistake)

On the maintainer's machine, `~/xai/desktop-tun/` holds many checkouts of the same few repos as **git worktrees** — they share one `.git` and one stash stack. They are working copies, **not** separate sources of truth. Current map:

| Directory | Repo | Shares its `.git` with |
|---|---|---|
| `OpenFluxTransports/` | transports | *(the main clone)* |
| `OpenFluxTransports-mtsvk/` | transports | **worktree of** `OpenFluxTransports/` |
| `core-team/` | core | worktree of `~/xai/compat-audit/core` |
| `android-team/` | Android | worktree of `desktop-tun/android` |
| `desktop-team/` | Desktop | worktree of `desktop-tun/desktop` |
| `shared-team/` | ClientShared | worktree of the `shared` submodule under `desktop-tun/desktop` |

(The many other `core-*`, `android-*`, `desktop-*` directories are older release/feature worktrees — treat any of them as disposable working copies, and confirm the branch before you commit.)

> **Invariants — do not break**
> - **`OpenFluxTeam/*` is home.** Work is not done until it is on the team org. A personal fork or a local worktree is never cited as "where it lives."
> - **One component, one canonical home.** The script-transport home (§4) must be settled and recorded before new transport work; until then, check both copies.
> - **Cut release branches from the previous release tag of that line** (`vX.Y.Z`, `node-vX`, `suite-vX`), never from `main` or whatever a worktree happens to be on.
> - **Never rebuild a shipped, signed transport from an older/loose copy** — it silently downgrades what users run.
> - This page is only useful while it is **true**. If the repos, remotes, or canonical choices change, update this page in the same change.

**See also:** [[Start-Here]] · [Conventions] · [[Native-vs-Script-Transports]] · [[Build-and-Releases]] · [[Status-and-Roadmap]]
