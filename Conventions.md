# Conventions

**The rules every change to OpenFlux follows — names, versions, signing, branches, and the few hard lines that must not be crossed.** When you (or an assistant working for you) change the project, these decide *how*, so the result fits the project instead of forking it.

> **Status / Canonical location** — The rulebook of record. A rule here outranks a habit from another project. If a rule and the code disagree, that is a bug to reconcile (see [[Start-Here]]), not a second way of doing things.

---

## Naming

- **Name a thing by what it does, not by what it lacks.** `Bring-Your-Own-Node`, not `Node-without-SSH`. Avoid `without`/`no`/`non-` in page, file, and symbol names — a negative name describes the absence, and the next person can't tell what the thing *is*.
- **One term, one meaning.** Use the word the [Glossary] defines; don't coin a synonym. A new concept gets a Glossary entry before its name spreads through the code.
- **Wiki page names** are `Title-Case-With-Hyphens`; see [[Wiki-Style-Guide]].

## Versioning & releases

- The core repo ships **three independent version lines**: `vX.Y.Z` (core/CLI), `node-vX.Y.Z` (node runtime), `suite-vX.Y.Z` (the bundled transport suite). Apps tag their own `vX.Y.Z`. Script transports are tagged **per carrier**. Bump the line you actually changed.
- **Cut a release branch from the previous release *tag* of that line** — never from `main`, and never from whatever a local worktree happens to be on. Branching off a stale tree silently reverts work that landed after it. This rule has been broken before and cost releases; treat it as load-bearing.
- A bundled transport's version must only ever go **up** in a shipped build. The installer replaces an installed copy only when the bundled one is newer, so a downgrade makes users keep the old code.

## Transports (carriers)

- **Ship a script transport as a signed `.flux`.** The apps and the node installer load transports only as `.flux`; a loose `.js`+`.sig` pair is a development artifact, not a shippable package.
- **Never rebuild a shipped, signed transport from an older or loose copy.** The bundled copy is usually ahead; rebuilding from the loose one downgrades it. Check [[Source-of-Truth]] for which copy is canonical.
- **A script transport's one canonical home is the standalone `OpenFluxTransports` repo** (`ADR-002`); JS transports are kept out of the core, which carries only vendored, pinned, signed copies. Edit a carrier there, never the core-bundled copy; releases pull from it via the sync step.
- A transport's **`wire` and `api` numbers** gate compatibility with peers and the host. Change them only together with a migration path, because older peers read the old numbers.

## Third-party services

- **A carrier must never reveal the project to the service it rides.** Device name, User-Agent, and any client identifier sent to a third-party site present an ordinary browser (e.g. `Chrome`), never the project's name or branding. A service — and its other users — should see normal traffic, not a labelled tool. (This leaked once into a visible session list; don't let it recur.)
- Any app identifier the build needs (`OPENFLUX_APP_ID` / `X-App-Id`) is passed to the build through the environment, never hard-coded into a transport or sent to a carrier. See [[App-Ids-and-Sign-in]].

## Secrets

- **Tokens, keys, credentials, and cookie *values* never appear in source, logs, commit messages, or this wiki.** Not in examples, not "temporarily." The *names* of cookies or keys are fine; their values are not.
- A signing or SSH key is referenced **by path**, never pasted into a command line, a file, or a message. See [[Signing-and-Keys]] and [[Keys-and-Secrets]].
- Logs follow the project's levels; the sensitive level is opt-in and documented in [[Logging-Levels]].

## Branches & contributing

- **Work on a feature branch; the team org is home.** `OpenFluxTeam/*` holds the canonical code; a personal `p1neappleXpress/*` fork is where a branch is pushed before a PR. See [[Source-of-Truth]].
- **Nothing is pushed, merged, or released without the maintainer's explicit go-ahead.** Approval for one step is not approval for the next.
- A PR targets the team org and says *what* changed and *why*; a non-obvious choice also gets an entry in [Decisions]. See [[Contributing-Workflow]] and [[Contributing-and-AI-Assistants]].

## Writing for the wiki

- Every page uses the template in [[Wiki-Style-Guide]]: a plain-language opening line, a **Status / Canonical location** box, the detail, an **Invariants — do not break** box, and **See also** links.
- **Research, reconnaissance, and reverse-engineering notes stay out of this wiki** (`ADR-008`). The wiki documents how to *use and build* OpenFlux, not how any third-party service was analysed.
- **No specific carrier/service name appears in the wiki** (`ADR-010`). Use a generic family ("a document carrier", "a conference carrier") or an OpenFlux-internal type (`direct`, `script`, `mixed`). The carrier catalog and per-carrier docs live in the separate open-source transports project.

> **Invariants — do not break**
> - Release branches are cut from the previous release **tag** of the line; a shipped transport's version only ever rises.
> - A carrier never sends the project's name or branding to a third-party service.
> - Secrets (token/key/credential/cookie **values**) never land in source, logs, commits, or the wiki.
> - No specific carrier/service name appears in the wiki (`ADR-010`); the carrier catalog lives with the transports project.
> - Nothing pushed/merged/released without the maintainer's okay.
> - Name by what a thing does, never by what it lacks.

**See also:** [[Start-Here]] · [[Source-of-Truth]] · [Glossary] · [Decisions] · [[Wiki-Style-Guide]] · [[Signing-and-Keys]]
