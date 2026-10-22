# Contributing (people and AI assistants)

**How to change OpenFlux without re-doing work that already exists or diverging from how the project is built — whether you are a person or an AI assistant working on someone's behalf.** Read this before your first change.

> **Status / Canonical location** — The contribution contract of record. It applies equally to a human contributor and to an AI assistant someone points at the repos.

---

## Read first (the four pages)

Before adding, changing, or rebuilding anything:

1. **[[Source-of-Truth]]** — which repo and branch owns the thing you're about to touch. Edit the canonical copy, not a stale fork or a local worktree.
2. **[Conventions]** — the rules (names, versions, signing, the hard lines).
3. **[[Status-and-Roadmap]]** — whether the work already exists or is in progress somewhere.
4. **[Decisions]** — why things are as they are, so you don't undo a deliberate choice.

## Why this page exists

This project lost time to the same work being done twice and to good changes landing on a copy nobody ships. The cause was almost always starting from the code alone: the code shows *what is*, not *what is canonical* or *why*. The wiki fills that gap — so the rule is simple: **the wiki is the source of truth; when it and your inference from the code disagree, follow the wiki** (and report the mismatch as a bug to reconcile).

## For an AI assistant pointed at this project

An assistant reads the code and starts building — which is exactly how work gets re-derived. So:

- **This wiki outranks what you infer from the code.** Read the four pages above before proposing changes.
- **Do not re-derive.** If a carrier, a wizard, or a mechanism exists (check [[Status-and-Roadmap]] and the [[Carrier-Catalog]]), extend it; don't write a parallel one.
- **Do not rebuild a shipped, signed transport from an older or loose copy** — it downgrades what users run (see [[Source-of-Truth]], `ADR-002`).
- **Stay on the canonical copy.** JS transports are edited in the standalone `OpenFluxTransports` repo, never in the core's bundled copy (`ADR-002`).
- **Keep the framing neutral and research out of the wiki** (see [Conventions], `ADR-008`).
- **Nothing is pushed, merged, or released without the maintainer's explicit okay.**

## The pointer that makes this work

A repo opened in an editor or an assistant won't read a wiki on its own. Each repo therefore carries a root **`AGENTS.md`** (and/or `CONTRIBUTING.md`) that sends the reader here first:

```markdown
# Contributing to this repo

The project **wiki** is the source of truth for how OpenFlux is built and how we
want it built. Before changing anything — by hand or with an AI assistant — read:

- Start-Here, Source-of-Truth, Conventions, Status-and-Roadmap, Decisions
  → https://github.com/OpenFluxTeam/OpenFlux/wiki

When the wiki and your inference from the code disagree, follow the wiki and
report the mismatch. Don't re-derive what exists; don't push/merge/release
without the maintainer's okay.
```

Keep that file present and current in every repo (core, apps, shared, transports).

## Making a change

1. Branch from the right base (the previous release tag of the line — [Conventions]).
2. Make the change on the canonical copy; keep both language versions of any wiki page in sync.
3. If the choice is non-obvious, add an ADR in [Decisions].
4. Update [[Status-and-Roadmap]] in the same change.
5. Open a PR to the team org describing *what* and *why*. Wait for the maintainer.

> **Invariants — do not break**
> - The wiki is the source of truth; follow it over code inference, and reconcile any mismatch.
> - Don't re-derive or fork existing work; don't rebuild a shipped transport from a loose copy.
> - Every repo keeps a root `AGENTS.md`/`CONTRIBUTING.md` pointing here.
> - Nothing pushed/merged/released without the maintainer's okay.

**See also:** [[Start-Here]] · [[Source-of-Truth]] · [Conventions] · [[Status-and-Roadmap]] · [Decisions] · [[Wiki-Style-Guide]]
