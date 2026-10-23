# Status and Roadmap

**What is already done, what is in progress, and what is deliberately not being done — so you extend existing work instead of starting it over.** Read this before you pick up a task.

> **Status / Canonical location** — A living snapshot, **as of 2026-10-23**. It is only as true as its last edit; dates and versions go stale. Verify a line against the repos before you rely on it, and update this page when you start or finish work (see *Invariants*). Per-carrier status is **not** tracked here — it lives with the transports project ([[ADR-010]]).

---

## Components (latest released)

| Component | Released | Notes |
|---|---|---|
| Core / CLI | `v0.15.1` | `node-v1.8.1` runtime. A feature branch is ahead with native↔JS unification (`--native-scripts`) and a media API for conference carriers — **not merged**. A bundled carrier's JS copy also got ahead of its standalone source and still owes a reconcile back ([[ADR-002]]). |
| Android | `v3.10.3` | Shipped without the 3.9 sign-in-window/wizard work (that is in open PRs, below). |
| Desktop | `v3.10.3` | — |
| Shared client (KMP) | `v3.10.3` | — |
| Transports | separate project | `OpenFluxTransports` `main` consolidated: the wizard kit + the current carriers. One held-back commit = an untested carrier rewrite (not merged). Per-carrier state is tracked there, not here. |

## Integration in flight (open PRs on OpenFluxTeam — 2026-10-23)

The apps' 3.9-era sign-in/wizard work and the no-VPS (`stream`) work are being brought onto `main` as PRs so CI validates them. **Nothing below is merged yet.**

| PR | State |
|---|---|
| **core #2** — no-VPS node self-revival + a carrier `stream` exit | **CLEAN / mergeable, CI green.** Independent of the apps chain. |
| **core #3** — prompt rename (ex-captcha), sign-in host API, setup session, node kit, l3 + SCTP/14h-outage fix | **Reconciled onto v0.15.1** (main had advanced 21 commits in parallel; overlap in receive/batch/WebRTC-pacing resolved to main's shipped versions, our features kept). **CLEAN / mergeable, 22/22 CI green.** |
| **shared #2** — sign-in window + cookie/page capture, prompt rename, placements | Open. Merges clean against 3.10.3 main, but the feature isn't in main and the KMP library has **no CI here** — build must be validated before merge. |
| **android #2** — carrier setup wizards | Open. Submodule-pin conflicts (points at old core/shared) — realign after core #3 + shared #2 land. |
| **desktop #2** — 3.7.0-era app work | Open, **stale** (main moved +31 to 3.10.3; sign-in already referenced in its changelog). Likely partly superseded — review whether still wanted. |

**Dependency order:** core #3 → shared #2 → android #2 / desktop #2 (the apps pin core+shared submodule commits). The no-VPS core #2 is independent.

**Open decision:** whether to forward-port the 3.9 sign-in/wizard work onto 3.10.3 at all, and how to validate the KMP app builds (no KMP build/CI available to the maintainer agent).

## This wiki — LIVE

Published at **https://github.com/OpenFluxTeam/OpenFlux/wiki** (~47 pages). The steering spine, the script/extension mechanism cluster, the Concepts cluster, the ADR pages (`ADR-001`..`ADR-010`), the Architecture cluster, and the Build/Reference cluster are up. **Carriers are no longer named in the wiki** ([[ADR-010]]) — the per-carrier catalog moved to the transports project. Still to write: the Using (user) and Running-a-Node (operator) categories, and the rest of Reference. Each repo carries a root `AGENTS.md` pointing editors/LLMs at the wiki (branch `docs/wiki-pointer`, pushed, not merged).

## Decisions (recently settled — see [[Decisions]])

- **[[ADR-002]]** — script transports live in the standalone transports project; core carries only pinned signed copies. *Accepted 2026-10-23.* Open consequence: reconcile the core-ahead carrier copy back into the standalone repo.
- **[[ADR-009]]** — script is the default kind of carrier; native is legacy. *Accepted 2026-10-23.*
- **[[ADR-010]]** — carriers are not named in the wiki; the catalog lives with the transports project. *Accepted 2026-10-23.*

## Still-open decisions

- **Striping vs plain client for no-VPS exits.** The app would stripe and not talk to a plain PHP exit; ship a compatible pair. *Open.*
- **DoH in the app and desktop.** `stream` mode is TCP-only, so full-tunnel DNS needs a `:443` resolver. *Backlog.*

## Not being done (on purpose)

- **Setup wizards for the real-time-media / certain native carriers** — no script-wizard mechanism for that shape yet.
- **Research / recon / reverse-engineering in the wiki** — stays internal ([[ADR-008]]).
- **Naming specific carrier services in the wiki** — the catalog lives with the transports project ([[ADR-010]]).

> **Invariants — do not break**
> - **Look here before starting a task.** Most duplicated work was work already done on a branch you hadn't checked.
> - This page carries an **as-of date**; a line without a recent date is a hint, not a fact — verify against the repos.
> - When you start or finish a piece of work, **update this page in the same change**, or it stops doing its job.
> - **No specific carrier/service names here** ([[ADR-010]]); per-carrier status lives with the transports project.

**See also:** [[Start-Here]] · [[Source-of-Truth]] · [[Decisions]] · [[Conventions]] · [[Native-vs-Script-Transports]]
