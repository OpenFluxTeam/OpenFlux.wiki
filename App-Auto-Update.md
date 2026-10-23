# App Auto-Update

**The apps check their own project's GitHub releases for a newer build, verify it against the release's `SHA256SUMS`, and install it only when you agree. Updating the app is separate from a node updating itself and from a carrier hot-swap.**

> **Status / Canonical location** — `OpenFluxAndroid` / `OpenFluxDesktop`, current **v3.10.3**. Updates come from each app's GitHub releases, checked against the release's `SHA256SUMS.txt`; Android APKs are signed with one release key. (App distribution on iOS is Apple's — see below.)

---

## How app updates work

- The app checks its **releases page** for a newer version.
- A candidate is **verified against that release's `SHA256SUMS.txt`** before anything installs — a build whose hash doesn't match is refused.
- It installs **only when you agree** — updates aren't silent.
- **Android** APKs are signed with a single release key, so an update must be the genuine next build, not a swapped file.
- **iOS** updates come through the **App Store / TestFlight** (Apple's distribution), not this in-app flow.

## Three different "updates" — don't confuse them

| What updates | Mechanism | Who triggers |
|---|---|---|
| **The app** (this page) | GitHub release + `SHA256SUMS`, on your agreement | you |
| **An exit node's core** | the node updater / timer, verify-and-rollback | the node operator ([[Node-Updates-and-Hot-Swap]]) |
| **A carrier** | signed `.flux` hot-swap at the same `wire` | the node, live ([[Transport-Auto-Update]]) |

Updating your app does **not** update someone else's exit, and a node updating itself does **not** change your app. They're independent.

## Verifying by hand

Every release lists `SHA256SUMS.txt`; you can compare a downloaded build's SHA-256 yourself. The in-app updater does this check automatically — the manual step is only if you downloaded a build directly ([[Install-Android]], [[Install-Desktop]]).

> **Invariants — do not break**
> - An update is **hash-verified against the release** and installed **only on agreement** — never silent, never unverified.
> - Android updates are **release-key signed**; don't accept an APK that isn't.
> - App update, node update, and carrier hot-swap are **separate** — keep them distinct in any explanation.

**See also:** [[Install-Android]] · [[Install-Desktop]] · [[Node-Updates-and-Hot-Swap]] · [[Transport-Auto-Update]] · [[Nightly-Channels]] · [[Build-and-Releases]]
