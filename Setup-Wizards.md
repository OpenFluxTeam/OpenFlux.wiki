# Setup Wizards

**A setup wizard is the short guided page a transport shows so a user can turn one thing they have — a link to a board or document, a room, an account — into a working profile, without hand-editing fields.** It is the friendly front of a transport; under it are two plain mechanisms the script host already provides.

> **Status / Canonical location** — Engine side: `transport/script` in `OpenFluxTeam/OpenFlux` — `settingspage.go` (declarative settings page), `setuppage.go` (run-time setup pages), `params.go`/`manifest.go` (the param model). Client side: `OpenFluxClientShared` → `…/model/SetupPages.kt` + the [[Built-in-Browser]]. Author's guide: the SDK's `07-settings-and-setup-pages.md`. A wizard is the `own = true` face of a [[Transport-Prompts|prompt]].

---

## A wizard is an "own" prompt

Everything on [[Transport-Prompts]] applies: a wizard is a prompt with `own = true` — the transport's **own** page, shown in the [[Built-in-Browser]], which hands its result back by calling `window.openfluxSubmit(...)` itself. OpenFlux scrapes nothing from it. There are two ways a transport produces that page.

## 1. Declarative settings (the common case)

A script declares what it needs from the user in `info().params`, and the core **generates the wizard page for it** (`SettingsPage`, `settingspage.go`) — no HTML to write. Each param carries:

```
key, label, type (text|url|secret|number|boolean|select|textarea),
required, scope, default, description, placeholder, options, min, max,
pattern, group, advanced
```

- The **first** param (unless `scope` says otherwise) is the profile's one input — it becomes `cfg.url` for the transport. The rest are settings and arrive as `cfg.params` (always strings, with declared defaults filled in).
- The profile editor's field and the wizard's field edit the **same saved value**, so an app can offer either or both.
- `NormalizeSettings` is the single definition of a valid value; the generated page mirrors it in JS, so the page validates the same way the core will.
- Apps reach this through `BuildSettings` (CLI `--script-settings`, mobile `ScriptSettings`): it verifies the script against the pinned key first, then returns the page, the resolved params, and defaults as a `SettingsReport`.

This is how most carriers should ask for input: declare the fields, get a consistent wizard for free.

## 2. Setup pages at run time (when a form isn't enough)

When a transport needs more than fields — its own routes, a page that posts back to itself, a real origin for its own `fetch()` calls, or a step that only comes up mid-connection — it raises a setup page:

```js
raise("needsSetup", { html: "<!doctype html>…", reason: "Sign in to continue" })
// or
raise("needsSetup", { url: "http://127.0.0.1:<port>/setup", reason: "…" })
```

- `html` is an **inline** page (≤ 512 KiB); then `url` is empty.
- A `url` must be either an `https` site or an **`http` loopback** address whose port is an `httpserver.listen()` **this transport started and still holds open**. Anything else — another `http` host, a foreign loopback port, `file:`/`javascript:`/`data:`, or `html` together with `url` — is rejected (`checkSetupPayload` throws a `TypeError` into the script).
- `raise("captchaRequired", …)` is the same call for the site-check case; it becomes an `own = false` [[Transport-Prompts|prompt]] (the user passes the site's own check). `needsSetup` is the transport's own page (`own = true`).
- What the page submits is read by `FlattenSubmission` (flat object or `{client:{…}}`; strings, numbers, booleans) and delivered back to the script as `onEvent("cookiesApplied")` / `onEvent("…")`.

See [[Script-Host-API]] for `httpserver.listen`, `raise`/`onEvent`, and the rest of the host surface. For signing a page in — the sign-in window a setup page can open on top of itself — see [[Built-in-Browser]] and [[Sign-in-and-Capture]].

## The submit bridge (shared, identical on every app)

`SetupPages.bridgeScript` defines `window.openfluxSubmit(payload)` and fires an `openflux-ready` event once it exists. The app injects it into an own page **before the page's own scripts run** (`SetupPages.inject` places it after `<head>`/`<html>`/doctype so the page stays in standards mode), and again after load for a page the script serves itself and can't be edited on the way in. The native side wiring differs per app; the JS contract the page sees is the same everywhere.

## Checking a wizard's input (`ADR-003`)

A wizard's `check()` runs against its **own local state** and the transport's pure builders, never a running transport's globals — so validating what the user typed can't disturb a live connection. See [[Decisions|ADR-003]] and [[Wizard-Kit-Reference]].

## Direction: the shared wizard kit (`ADR-007`)

New wizards are built on a **shared, config-driven kit** rather than hand-written per transport, so every carrier's wizard looks and behaves the same and fixes land once (`ADR-007`). This kit is being rolled out across the transports; where a transport still has a hand-written page, moving it onto the kit is welcome. Until a transport is on the kit, the two mechanisms above are what it uses. See [[Wizard-Kit-Reference]].

> **Invariants — do not break**
> - A wizard is an `own = true` prompt: it **returns its own data** via `window.openfluxSubmit`. The app collects nothing from it and never scrapes it.
> - **Prefer declarative settings.** Reach for a run-time setup page only when fields genuinely aren't enough — it's more to maintain and to get right.
> - A setup-page `url` is only an `https` site or **this transport's own live loopback server**. Don't point it anywhere else; the core rejects it.
> - The generated page validates by the **same** rules as the core (`NormalizeSettings`). Don't let a page accept what the core will reject.
> - New wizards go on the shared kit (`ADR-007`); don't hand-roll a one-off page when the kit covers it.

**See also:** [[Transport-Prompts]] · [[Built-in-Browser]] · [[Sign-in-and-Capture]] · [[Script-Host-API]] · [[Write-a-Script-Transport]] · [[Wizard-Kit-Reference]] · [[Native-vs-Script-Transports]]
