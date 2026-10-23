# Design Docs Archive

**The dated design records behind the shipped features live in `core/docs/plans/`. They explain *why* a thing is built the way it is. They are history, not current truth — when a plan and a wiki page disagree, the wiki page (and the code) win.**

> **Status / Canonical location** — `core/docs/plans/` in the core repo, each file a `YYYY-MM-DD-<topic>[-design].md`. The paired `-design.md` / plain file is the design write-up and its task breakdown. This wiki page is a **topic index** into that archive — it deliberately doesn't reproduce the filenames, several of which are named after specific carriers ([[ADR-010]]).

---

## How to use the archive

- Read a plan to understand a **decision's reasoning** — the trade-offs that were weighed, the alternatives rejected. That context is why a feature looks the way it does.
- Do **not** treat a plan as the current spec. Features moved on after their plans were written; the authoritative description is the matching wiki page plus the code. A [[Decisions|decision (ADR)]] records the parts a plan settled that must not be silently undone.

## Topics covered by the archive

| Design topic | What it informed | Current page |
|---|---|---|
| **Negotiated multi-transport sessions** | the authenticated handshake, roles/capabilities, failover between carriers | [[Subscription-and-Delivery]] |
| **Transport recovery** | how a carrier that stalls or drops is detected and its data re-sent | [[Recovery]] |
| **Transport backpressure** | not overrunning a slow carrier; flow control end to end | [[Backpressure]] |
| **Native → script parity** | the audit and plan to express native carriers as script transports | [[Native-vs-Script-Transports]] · [[ADR-009]] |
| **Auto-node subscription** | a client subscribing to an exit that publishes its own carrier set | [[Per-User-and-Auto-Nodes]] |
| **Per-user nodes** | provisioning a node (channel) per user, keys and placement | [[Per-User-and-Auto-Nodes]] · [[Node-Provisioning]] |

## Current docs vs. plans

Alongside `plans/`, the core `docs/` holds **living** documents that the wiki is built from — `architecture.md`, `sessions.md`, `scripted-transports.md`, `node-provisioning.md`, `phpbox.md`, `cli-reference.md`, `logging.md`, `links.md`, `transports.md`, and the Russian `CONNECT.ru.md` / `subscriptions.ru.md`. Those are kept current; the `plans/` entries are frozen at their date. The wiki supersedes both for a plain-language and steering view — see [[Source-of-Truth]].

> **Invariants — do not break**
> - A plan is **history**. Don't cite `plans/<file>` as the current behaviour; cite the wiki page or the code.
> - When you change a feature, update its **wiki page** (and ADR if the change touches a recorded decision) — not the old plan.
> - Don't copy carrier-named plan filenames into the wiki; index by topic ([[ADR-010]]).

**See also:** [[Decisions]] · [[Source-of-Truth]] · [[Architecture-Overview]] · [[Subscription-and-Delivery]] · [[Recovery]] · [[Backpressure]]
