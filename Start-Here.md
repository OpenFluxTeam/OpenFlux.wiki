# Start Here

**OpenFlux carries your network traffic inside ordinary web services, so a device stays connected when a direct connection doesn't get through.** This wiki is the project's single source of truth: what exists, how it is built, and how we want it built. Read this page first.

> **This page is the contract.** If you are about to add, change, or rebuild anything in OpenFlux — by hand or with an AI assistant — you follow what the wiki says here over what you would infer from the code alone. The code shows *what is*; the wiki says *what is canonical and why*.

---

## Pick your path

| You want to… | Start at | Then |
|---|---|---|
| **Use OpenFlux** (connect a device) | [[Install-Android]] / [[Install-Desktop]] / [[Install-iOS]] | [[Connect-with-a-Link]] → [Troubleshooting] |
| **Run a node** (host an exit for yourself or others) | [[Exit-Node-Basics]] | [[Run-an-Exit]] → [[Make-Links-and-QR]] |
| **Build on OpenFlux** (change code, write a carrier) | **the four pages below**, in order | [[Repo-Layout]] → [[Architecture-Overview]] |

## If you are contributing (person or AI assistant): read these four first

1. **[[Source-of-Truth]]** — which repository and branch owns each piece. Read it **before you create or rebuild anything**, so you change the canonical copy and not a stale fork.
2. **[Conventions]** — naming, versioning, signing, branches, commits, and the hard rules (e.g. a service never sees the project's name; packages ship as `.flux`).
3. **[[Status-and-Roadmap]]** — what is already done, in progress, or blocked. **Check this before starting work** — most duplicated work was work already done somewhere you hadn't looked.
4. **[Decisions]** — why things are the way they are. If something looks wrong, it may be deliberate; find the decision before you "fix" it.

## The anti-duplication contract

This project has lost time to the same work being done twice and to good changes landing on a copy that nobody ships. Four rules keep that from happening:

- **One source, one home.** Every component has exactly one canonical location (see [[Source-of-Truth]]). You edit that one. You do not start a parallel copy because it's closer to hand.
- **Look before you build.** Search [[Status-and-Roadmap]] first, and the carrier catalog in the transports project (carriers aren't documented in this wiki — [[Decisions|ADR-010]]; the model is core + wiki in git, transports as a separate open-source project). If it exists, extend it; don't re-derive it.
- **Never rebuild a shipped transport from an older tree.** The bundled, signed transports are usually ahead of any loose copy. Rebuilding from the loose copy is a **downgrade** — see [[Source-of-Truth]] and [[Native-vs-Script-Transports]].
- **Write the decision down.** A non-obvious choice goes in [Decisions] with its reason, so the next person (or model) extends it instead of undoing it.

---

## How every page is written (template)

Keep each page usable by a first-time reader at the top and exhaustive for a builder below. Use this skeleton:

```
# <Page title>

<One plain-language sentence: what this is, for someone who has never seen it.>

> **Status / Canonical location** — version(s), the repo and branch that own this,
> and whether it is released, in progress, or blocked.

## <Detail sections — the full depth: how it works, every flag/field, examples>

> **Invariants — do not break**
> - <things that must stay true; the reasons a reviewer would reject a change>

**See also:** [related-page] · [related-page]
```

The **plain-language line** serves the ordinary user; the **Status box** and **Invariants box** are what steer a contributor or an AI assistant — they state the facts and the limits explicitly, so work builds on them instead of guessing.

> **Invariants — do not break**
> - This wiki outranks inference from the code when they disagree. If the code and the wiki have genuinely diverged, that is a bug to report and reconcile — not a licence to pick either one silently.
> - Every new page uses the template above, including the Invariants box.
> - Research, reconnaissance, and reverse-engineering notes do **not** belong in this wiki (see [Conventions]). This wiki documents how to *use and build* OpenFlux, not how any third-party service was analysed.

**See also:** [[Source-of-Truth]] · [Conventions] · [[Status-and-Roadmap]] · [Glossary]
