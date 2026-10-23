# Contributing Workflow

**How a change actually lands in OpenFlux: branch from the right base, keep the repos' canonical homes straight, respect the ordering between shared and the apps, pass CI, and don't undo a recorded decision. This is the practical checklist; [[Contributing-and-AI-Assistants]] is why the wiki steers you first.**

> **Status / Canonical location** — The rules below are enforced by [[Conventions]], the [[Decisions]] log, and CI. Canonical repos and remotes: [[Source-of-Truth]]. Read [[Start-Here]] → [[Source-of-Truth]] → [[Conventions]] before a first change.

---

## Before you write anything

1. **Read the wiki first, not the code.** The whole point of this wiki is to stop contributors (and their LLMs) re-inventing what already exists or undoing a deliberate choice. Start-Here → Source-of-Truth → Conventions → the [[Decisions]] touching your area.
2. **Find the canonical home.** Core logic → the core repo; a carrier's script → the standalone transports project ([[ADR-002]]); shared app logic → `OpenFluxClientShared`; platform UI → the app repo. Editing the wrong copy is the commonest wasted change ([[Source-of-Truth]]).

## Branch & base

- **Feature work goes on a feature branch**, never straight on `main`.
- **Cut a release branch from the previous release *tag* of that line** (`vX.Y.Z`, `node-vX`, `suite-vX`) — never from `main` or a stale worktree. This is the single most-broken rule in the project's history ([[ADR-001]], [[Versioning-and-Release-Lines]]).
- `team` → `OpenFluxTeam/…` is home; `origin` → your personal fork is a **staging area**, never cited as "where it lives." A change is canonical only once it's on the team org.

## The shared-before-app ordering

A cross-cutting app change lands in a fixed order ([[Shared-Client-and-Submodules]]):

1. merge the change in **`OpenFluxClientShared`**, note the new commit;
2. **then** bump the `shared` submodule pin in each app PR.

An app PR that pins a shared commit which isn't merged yet builds only for its author. Core → shared → Android/Desktop is the usual sequence; the no-VPS/PHP work is independent.

## Land it

- **Open a PR to `OpenFluxTeam`.** CI must be green: `go test ./... (±-race)`, `go vet`, the cross-build matrix, the isolated `l3` test ([[Interop-Testing]]). For a carrier, green CI is **not** proof — a live [[Benchmarking-and-Measurement|200-through-the-tunnel, client≠exit]] run is.
- **A carrier ships as a signed `.flux`** ([[ADR-006]], [[Signing-and-Packaging-flux]]); a `wire` change is a coordinated break, not a point release ([[Wire-and-API-Versions]]).
- **Don't rebuild a shipped signed transport from an older/loose copy** — it silently downgrades what users run ([[Source-of-Truth]]).

## Lines you don't cross

- **No new native carriers** — script is the default, native is legacy ([[ADR-009]]).
- **No specific carrier/service name in the wiki** — carriers live in the transports project ([[ADR-010]]).
- **No project name in a `deviceName`/User-Agent** sent to a third-party service — use a neutral one ([[Conventions]]).
- **Research/recon/reverse-engineering stays out of the public wiki** ([[ADR-008]]).
- **Never log tokens, cookies, or keys**; secrets gate behind `--sensitive` ([[Logging-Levels]]).

## Record the why

If your change settles something future contributors could innocently undo — a trade-off, a deliberate constraint — add or update a [[Decisions|decision (ADR)]] and the relevant page's **Invariants** box in the *same* change. A wiki page is only useful while it's true; update it alongside the code.

> **Invariants — do not break**
> - Wiki **before** code; canonical home **before** editing; previous **tag** before a release branch.
> - **Shared merges before the app bump**; submodule pins are pushed commits on the canonical branch.
> - **Green CI ≠ proven carrier** — live end-to-end proof for anything touching a carrier.
> - Keep the "lines you don't cross" above; they are recorded decisions, not preferences.

**See also:** [[Contributing-and-AI-Assistants]] · [[Start-Here]] · [[Source-of-Truth]] · [[Conventions]] · [[Decisions]] · [[Shared-Client-and-Submodules]] · [[Build-and-Releases]]
