# Wiki Style Guide

**How to write a page here so it serves a first-time reader at the top and an exhaustive builder (or an AI assistant) below — in one page.** Follow this for every page, new or edited.

> **Status / Canonical location** — The house style of record for this wiki. A page that doesn't follow it is a page to fix.

---

## The template

Every page is:

```
# <Page Title>

<One plain-language sentence: what this is, for someone who has never seen it.>

> **Status / Canonical location** — version(s), the repo and branch that own this,
> and whether it is released, in progress, or blocked.

## <Detail — the full depth: how it works, every flag/field, worked examples>

> **Invariants — do not break**
> - <what must stay true; the reasons a reviewer would reject a change>

**See also:** [[Related-Page]] · [[Related-Page]]
```

- **The opening line** is for the ordinary user: plain words, no jargon, no project-internal terms. If they read only this line, they understand what the page is about.
- **The Status / Canonical location box** is for the builder: the facts an assistant needs to act — versions, the owning repo and branch, released vs in-progress. State them; don't make the reader infer.
- **The detail** goes as deep as the topic has: every flag, field, and edge, with examples. "Reflect every detail of the project" lives here.
- **The Invariants — do not break box** is the steering core: the things that must stay true. This is what stops a contributor (or a model) from "improving" something into a regression.
- **See also** cross-links siblings at other altitudes (a concept page → its how-to → its spec).

## Naming

- **Name a page by what it does, not by what it lacks** — `Bring-Your-Own-Node`, not `Node-without-SSH`. No `without`/`no`/`non-` in titles.
- Titles are `Title-Case-With-Hyphens` (that is the GitHub wiki page name and the link target).
- Use the term the [Glossary] defines; don't invent a synonym.

## Altitude and layering

A topic may appear at up to three altitudes, each its own page, cross-linked — this is deliberate, not duplication:
- **concept** (what/why, for anyone) → **how-to** (do it, for a user/operator) → **spec/reference** (every detail, for a builder).
- Example: [[Links-and-QR]] (concept) → [[Make-Links-and-QR]] (how-to) → [[Link-Format-Spec]] (spec).
Don't repeat the same altitude on two pages; link instead.

## Language

- Steering pages and developer pages: **English** (the code is in English, and it steers assistants most reliably).
- User- and operator-facing pages and the landing pages (`Home`, `Start-Here`): **English + Russian**.
- Keep both language versions saying the same thing; if one changes, change the other.

## Tone and scope

- Describe OpenFlux as the **neutral networking tool it is** — a tunnel that carries traffic over ordinary web services. Don't frame it around any authority, blocking, or circumvention. (This is a hard rule, not a style preference — see [Conventions].)
- **Research, reconnaissance, and reverse-engineering stay out** (`ADR-008`). Document how to *use and build*, not how a third-party service was analysed.
- **Never name a specific carrier service** (`ADR-010`). Use a generic family ("a document carrier", "a conference carrier") or an OpenFlux-internal type (`direct`, `script`, `mixed`). The carrier catalog lives in the separate transports project, not here.
- No secrets in examples, ever — names of keys/cookies are fine, values are not.

> **Invariants — do not break**
> - Every page carries the opening line, the Status box, and the Invariants box.
> - Neutral framing and "no research in the wiki" are non-negotiable (see [Conventions]).
> - No specific carrier/service name in the wiki (`ADR-010`); the catalog lives with the transports project.
> - Name by what a thing does; never `without`/`no`/`non-` in a title.

**See also:** [[Start-Here]] · [Conventions] · [Glossary] · [[Contributing-and-AI-Assistants]]
