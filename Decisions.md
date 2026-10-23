# Decisions

**The choices that shaped OpenFlux, each with the reason behind it — so a change builds on a decision instead of quietly undoing it.** If something in the project looks wrong or redundant, check here first: it may be deliberate.

> **Status / Canonical location** — The decision log of record (ADRs — Architecture Decision Records). Each ADR is short: the context, the decision, and the consequences. A decision is changed by writing a *new* ADR that supersedes the old one, never by editing history.

---

## Why this exists

Most duplicated or reverted work came from someone meeting a deliberate choice, assuming it was an oversight, and "fixing" it — re-deriving a design that already existed, or undoing a constraint that was there on purpose. An ADR makes the reason visible so the next person (or an assistant) extends the choice. When you make a non-obvious call, add one.

## The log

| ADR | Decision | Status |
|---|---|---|
| **[[ADR-001]]** release base | A release branch is cut from the previous release **tag** of that line, never `main` or a worktree. | Accepted — see [Conventions] |
| **[[ADR-002]]** script-transport home | JS/script transports live in the **standalone `OpenFluxTransports` repo**; the core does not own their source, only vendored signed copies. | **Accepted 2026-10-23** |
| **[[ADR-003]]** carrier check on local state | A setup wizard's `check()` runs on its own local state and the transport's pure builders, never the running transport's globals, so a check can't disturb a live transport. | Accepted — see [[Wizard-Kit-Reference]] |
| **[[ADR-004]]** side channel, not primary stream | A carrier rides the service's dedicated side channel, not a primary edit/model stream the service reconciles against its own model. | Accepted (generic principle) |
| **[[ADR-005]]** no project name to services | A carrier never sends the project's name/branding to the third-party service; it presents an ordinary browser. | Accepted — see [Conventions] |
| **[[ADR-006]]** transports ship as `.flux` | The apps and node installer load transports only as signed `.flux` packages. | Accepted — see [[Native-vs-Script-Transports]] |
| **[[ADR-007]]** wizard kit over hand-made pages | New setup wizards are built on the shared config-driven kit, not hand-written per transport. | Accepted — see [[Setup-Wizards]] |
| **[[ADR-008]]** research stays out of the wiki | Reconnaissance / reverse-engineering / filtering notes are not published in the wiki; it documents using and building OpenFlux only. | Accepted — see [Conventions] |
| **[[ADR-009]]** script is the default; native is legacy | New carriers are written as **script** transports. Native (Go, in-core) transports are **legacy**, to be migrated to script over time; no new native carriers except where the script host genuinely can't do the job yet. | **Accepted 2026-10-23** — see below |
| **[[ADR-010]]** carriers aren't named in the wiki | The wiki documents the core + the generic carrier mechanism; specific services and the carrier catalog live in the separate open-source transports project. | **Accepted 2026-10-23** |

*(Full ADR pages are filled in over time; `ADR-002` below is the model.)*

---

## ADR-002 — The home of script transports *(the full record also lives at [[ADR-002]])*

**Context.** A script (JS) transport existed in two places: the standalone `p1neappleXpress/OpenFluxTransports` repo (per-carrier tags, where wizard work happens) and bundled inside the core at `transport/script/js/`. The two drifted — a carrier's bundled-in-core copy reached a newer version than its standalone copy — so edits risked landing on the copy nobody shipped.

**Decision.** Script transports live in the **standalone repo**; that is their single canonical home. **JS transports are kept out of the core** — the core carries only vendored, pinned, signed copies, pulled by a sync step, never a second place to edit them.

**Consequences.**
- Edit a carrier **only** in the standalone repo; a change made directly in `core/transport/script/js/<id>` is off-canon.
- Where the core copy got ahead of the standalone one, that work must be **reconciled back into the standalone repo** before that carrier's standalone copy can be called canonical — until then it is behind.
- Releases take the standalone copy (pinned + signed) through the sync/promotion step; apps update on sync.

**Status.** Accepted 2026-10-23.

---

## ADR-009 — Script is the default; native is legacy

**Context.** A carrier can be a **native** transport (Go, compiled into the core) or a **script** transport (JavaScript, shipped as a signed `.flux`). Native changes only ship with a whole core release and re-link into every app; a script carrier can be shipped, updated, and rolled back on its own (see [[Transport-Auto-Update]]), is signed and sandboxed at the door, and is already kept out of the core by [[ADR-002]]. The script host's API is now broad enough (HTTP, WebSocket, UDP, its own loopback server, codecs, a native PoW primitive, bounded concurrency) to carry real carriers — the shipped script transports are ports of existing native carriers and are the engine's own test bed.

**Decision.** **New carriers are written as script transports.** Native transports are **legacy**: they are migrated to script over time, and no *new* native carrier is added unless the script host genuinely cannot do the job yet (today the one such case is real-time WebRTC/SFU media).

**Consequences.**
- Start a new carrier in the standalone [[Source-of-Truth|OpenFluxTransports]] repo as a script transport. Don't add a case to the core registry for a new native carrier.
- The native/script split in [[Native-vs-Script-Transports]] is read with this direction in mind: "both" means the script copy is where new work goes; a native-only carrier is a migration candidate.
- When a native and a script copy of the same carrier exist, the **script copy is the one that moves forward**; keep them wire-compatible until the native one is retired ([[Interop-Testing]]).
- This does not delete working native transports — they keep running until their script replacement is proven. It changes where *new* effort goes.

**Status.** Accepted 2026-10-23. Strengthens [[ADR-002]] (script source stays out of core) with a direction (script is now the default kind).

> **Invariants — do not break**
> - A decision is reversed only by a new ADR that supersedes it — never by silently editing code against it or rewriting an ADR.
> - A non-obvious change ships with its ADR (or an entry here).

**See also:** [[Start-Here]] · [Conventions] · [[Source-of-Truth]] · [[Native-vs-Script-Transports]]
