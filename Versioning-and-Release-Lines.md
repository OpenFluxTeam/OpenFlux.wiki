# Versioning and Release Lines

**OpenFlux is several things that version independently: the core, each app, the bundled transport suite, and the node runtime. Knowing which line a version belongs to is how you read a bug report or pin a dependency correctly.**

> **Status / Canonical location** — Current released heads: **core v0.15.1**, **node-v1.8.1**, **Android 3.10.3**, **Desktop 3.10.3** (as of 2026-10-23). The lines are defined by the tag prefixes below and the workflows in [[Build-and-Releases]]. Release *base* discipline: [[ADR-001]].

---

## The lines

| Line | Tag | What it versions | Published by |
|---|---|---|---|
| **core** | `vX.Y.Z` | the Go tunnel + CLI (client & exit) | `release.yml` |
| **node** | `node-vX.Y.Z` | the Linux exit-only core the installer tracks | `node-release.yml` |
| **app** (Android) | `X.Y.Z` | the Android app | the app repo |
| **app** (Desktop) | `X.Y.Z` | the Desktop app | the app repo |
| **suite** | `suite-vX.Y.Z` | the bundled transport set the apps carry | the transports repo |
| **nightly** | `nightly-<date>-<commit>` | a prerelease build to point at | `nightly.yml` |

These move at different speeds. A core fix is a `vX.Y.Z`; an app shipping that fix is a separate app `X.Y.Z` that pins the core commit; the node runtime is its own `node-vX.Y.Z`. An app release note that says "core 0.15.1 / node-v1.8.1" is naming the lines it bundles.

## How an app pins the core/shared it carries

The apps include the core and the shared client as **submodules**. An app version pins exact commits of each (see [[Shared-Client-and-Submodules]]). This is why an app PR that changes behaviour also moves a submodule pointer, and why two app PRs can pin *different* core/shared commits — reconciling those pins is part of merging them (see [[Source-of-Truth]]).

## Wire and API compatibility ≠ version number

Whether two builds interoperate is governed by the **wire** and **API** generations, not the version string. The negotiated session enables only the intersection of what both peers support, and a script transport's manifest declares the `wire`/`api` it needs (it can ask for a newer app). Compatibility detail: [[Wire-and-API-Versions]]; script side: [[Transport-Auto-Update]].

## Reading a version in the wild

- A **node** that misbehaves → its `node-vX.Y.Z` (the installer pins and tracks this line, [[Node-Install-Script]]).
- A **carrier** that misbehaves → its script transport's own version in the `.flux` manifest (independent of the app), or the native carrier's core version.
- An **app** bug → the app `X.Y.Z` *and* the `core`/`node`/`suite` it bundles; name all of them.

## The base rule (why a version can "go backwards")

A release is cut from the **previous release tag** of its line, never `main` or a worktree ([[ADR-001]]). A release cut from the wrong base silently drops fixes that lived only on the tag and looks like a downgrade. Before tagging, confirm the previous tag is an ancestor of the release head.

> **Invariants — do not break**
> - Each line (`vX`, `node-vX`, app `X`, `suite-vX`) versions **independently**; never collapse them into one number or assume they move together.
> - An app pins exact core/shared submodule commits; a behaviour change moves the pin. Don't merge an app change that leaves a stale pin.
> - Interop is decided by wire/API generations, not the version string.
> - Cut a release from the previous release **tag** ([[ADR-001]]).

**See also:** [[Build-and-Releases]] · [[ADR-001]] · [[Wire-and-API-Versions]] · [[Shared-Client-and-Submodules]] · [[Source-of-Truth]] · [[Transport-Auto-Update]] · [[Nightly-Channels]]
