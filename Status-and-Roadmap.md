# Status and Roadmap

**What is already done, what is in progress, and what is deliberately not being done — so you extend existing work instead of starting it over.** Read this before you pick up a task.

> **Status / Canonical location** — A living snapshot, **as of 2026-10-23**. It is only as true as its last edit; dates and versions go stale. Verify a line against the repos before you rely on it, and update this page when you start or finish work (see *Invariants*).

---

## Components (latest released)

| Component | Released | Notes |
|---|---|---|
| Core / CLI | `v0.15.1` | `node-v1.8.1` runtime. Feature branch `huinya` is ahead: native↔JS unification (`--native-scripts`), a media API for conference carriers, cups JS 1.3.0 — **not merged** (and the cups-1.3.0-ahead copy still owes a reconcile back into the standalone repo, `ADR-002`). |
| Android | `v3.10.3` | Shipped without the 3.9 sign-in-window/wizard work (that is in open PRs, below). |
| Desktop | `v3.10.3` | — |
| Shared client (KMP) | `v3.10.3` | — |
| Transports (standalone) | per carrier | `OpenFluxTransports` `main` consolidated: kit + 12 carriers. One held-back commit = an untested yandex `saveChanges` rewrite (not merged). |

## Integration in flight (open PRs on OpenFluxTeam — 2026-10-23)

The apps' 3.9-era sign-in/wizard work and the phpbox work are being brought onto `main` as PRs so CI validates them. **Nothing below is merged yet.**

| PR | Branch | State |
|---|---|---|
| **core #2** phpbox self-revival + avito `stream` exit | `feature/phpbox-self-revival` | **CLEAN / mergeable, CI green.** Independent of the apps chain. |
| **core #3** captcha→prompt rename, sign-in host API, setup session, node kit, l3 + SCTP/14h-outage fix | `docs/cookie-sign-in` | **Reconciled onto v0.15.1** (main had advanced 21 commits in parallel; overlap in receive/batch/WebRTC-pacing resolved to main's shipped versions, our features kept). **CLEAN / mergeable, 22/22 CI green.** |
| **shared #2** sign-in window + cookie/page capture, prompt rename, placements | `feature/signin-window-cookies` | Open. Merges clean against 3.10.3 main, but the feature isn't in main and the KMP library has **no CI here** — build must be validated before merge. |
| **android #2** VK Teams / MTS Link wizards | `feature/vk-mts-wizards` | Open. Submodule-pin conflicts (points at old core/shared) — realign after core #3 + shared #2 land. |
| **desktop #2** 3.7.0-era app work | `release/3.7.0` | Open, **stale** (main moved +31 to 3.10.3; "signin" already referenced in its changelog). Likely partly superseded — review whether still wanted. |

**Dependency order:** core #3 → shared #2 → android #2 / desktop #2 (the apps pin core+shared submodule commits). phpbox core #2 is independent.

**Open decision:** whether to forward-port the 3.9 sign-in/wizard work onto 3.10.3 at all, and how to validate the KMP app builds (no KMP build/CI available to the maintainer agent).

## This wiki — LIVE

Published at **https://github.com/OpenFluxTeam/OpenFlux/wiki** (~47 pages). The steering spine, the script-transport cluster, the Concepts cluster, the ADR pages (`ADR-001`..`ADR-009`), the Architecture cluster, and the Build/Reference cluster are up. Still to write: per-carrier `Carrier-<id>` pages, the Using (user) and Running-a-Node (operator) categories, and the rest of Reference. Each repo carries a root `AGENTS.md` pointing editors/LLMs at the wiki (branch `docs/wiki-pointer`, pushed, not merged).

## Carriers — wizard & readiness

7 of 12 carriers have a setup wizard; 5 do not. (Full per-carrier detail lives in the [[Carrier-Catalog]].)

| Carrier | Wizard | Notes |
|---|---|---|
| pruffme, boards, bitrix, mtslink | ✅ kit | On the shared wizard kit; tested in Node + goja + signed `.flux`. |
| vkteams, mtslink-webrtc, oneme-webrtc | ✅ hand-made | Own `setup_html.js`; could be ported to the kit later. |
| mailru | ⏳ next | Needs a view-only warning (a read-only link drops the socket on first write). |
| cupsonline | — | May not need one (the exit creates rooms; the client reads them from the link). Canonical JS is **1.3.0 on `huinya`**, not 1.1.0 standalone — see [[Source-of-Truth]] §4. |
| oneme-iceinject | — | Reuses the oneme-webrtc sign-in; live test blocked on expired tokens. |
| yandex, vyandex | ✖ skip | The anonymous editor was removed upstream; would need an account. |

## Decisions (recently settled — see [[Decisions]])

- **`ADR-002` — canonical home of a script transport: RESOLVED (accepted 2026-10-23).** Standalone `OpenFluxTransports` repo; core carries only pinned signed copies. Consequence still open: reconcile the core-ahead cups 1.3.0 (`huinya`) back into the standalone repo.
- **`ADR-009` — script is the default; native is legacy: ACCEPTED (2026-10-23).**

## Still-open decisions

- **Striping vs plain client for phpbox exits.** The app would stripe and not talk to a plain PHP exit; ship a compatible pair. *Open.*
- **DoH in the app and desktop.** `stream` mode is TCP-only, so full-tunnel DNS needs a `:443` resolver. *Backlog.*

## Not being done (on purpose)

- **telemost / avito wizards** — native transports, no script-wizard mechanism.
- **yandex / vyandex wizards** — anonymous editor gone (above).
- **Research / recon / reverse-engineering in the wiki** — stays internal (`ADR-008`).

> **Invariants — do not break**
> - **Look here before starting a task.** Most duplicated work was work already done on a branch you hadn't checked.
> - This page carries an **as-of date**; a line without a recent date is a hint, not a fact — verify against the repos.
> - When you start or finish a piece of work, **update this page in the same change**, or it stops doing its job.
> - A version here is "released" only if it is a tag on the team org; branch/PR work says its branch and PR state.

**See also:** [[Start-Here]] · [[Source-of-Truth]] · [[Carrier-Catalog]] · [[Decisions]] · [[Conventions]]
