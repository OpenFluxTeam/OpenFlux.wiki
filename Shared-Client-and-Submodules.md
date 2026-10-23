# Shared Client and Submodules

**Everything the apps have in common — setup pages, link parsing, the connection model — lives once in `OpenFluxClientShared`, a Kotlin Multiplatform library. Android and Desktop consume it as a git submodule. Edit it once; bump the submodule in each app. Never fork it per app.**

> **Status / Canonical location** — `OpenFluxTeam/OpenFluxClientShared` (KMP), current **v3.10.3**. Consumed as the `shared` git submodule by `OpenFluxAndroid` and `OpenFluxDesktop`. Canonical-home rules: [[Source-of-Truth]]. iOS does **not** use this submodule — it binds the Go core's C API instead (see [[iOS-App-and-C-API]]).

---

## What lives in the shared library

`OpenFluxClientShared` holds the app logic that must be identical on every platform:

- **Setup pages** — the `window.openfluxSubmit` bridge, `inject`, the `openflux-ready` event, the `LoginRequest` sign-in window ([[Setup-Wizards]], [[Sign-in-and-Capture]]).
- **Link parsing / model** — the app-side view of [[Link-Format-Spec|links]], connection state, and the [[Transport-Prompts|prompt]] model (`ConnectionState`, `TransportPrompt`, `openPrompt`/`submitPrompt`/`dismissPrompt`).
- **The app↔core service surface** the UI binds to, so Android and Desktop render the same states from the same source.

Platform UI (Compose screens, Android system glue, Desktop windowing) stays in the **app** repos; shared *logic* stays in the shared repo. If two apps would otherwise copy the same non-UI code, it belongs in `shared`.

## How the submodule works

```bash
# clone an app with its shared submodule
git clone --recurse-submodules git@github.com:OpenFluxTeam/OpenFluxAndroid.git

# after editing OpenFluxClientShared and pushing it, bump the pin in each app
cd OpenFluxAndroid/shared && git pull && cd ..
git add shared && git commit -m "bump shared to <sha>"
```

- The app records an **exact commit** of `shared`. A build uses whatever commit the submodule is pinned to — not "latest."
- A change to shared reaches an app only when that app's submodule pin is **bumped**. Two apps can briefly pin different shared commits; a coordinated change bumps both.
- A PR that bumps `shared` must point at a commit that is **on the shared repo's canonical branch** — never a local-only commit, or the app won't build for anyone else.

## The ordering trap

Because the apps pin shared by commit, a cross-cutting change lands in a fixed order: **shared first** (merge + note the new commit), **then** each app's submodule bump. A desktop/Android PR that pins a shared commit which isn't merged yet will fail for everyone but its author. This is the single most common app-build breakage — see [[Contributing-Workflow]].

> **Invariants — do not break**
> - **One home for shared logic.** Don't copy shared code into an app; put it in `OpenFluxClientShared` and bump the submodule.
> - A submodule pin is an **exact, pushed** commit on the canonical branch — never a local-only SHA.
> - **Shared merges before the app bump.** Land shared, then pin it.
> - iOS is **not** a consumer of this submodule; shared logic it needs comes through the [[iOS-App-and-C-API|C API]], and divergence between the two is a bug to reconcile, not a fork to keep.

**See also:** [[Repo-Layout]] · [[Source-of-Truth]] · [[Desktop-Build]] · [[Android-Build-Chain]] · [[Contributing-Workflow]] · [[Setup-Wizards]]
