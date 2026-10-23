# Wizard Kit Reference

**The shared library a script transport uses to show a setup wizard, so every carrier's "paste a link → check it → connect" flow looks and behaves the same and the author writes only the part that is specific to their service.** A transport hands the kit its words and one function that walks the link; the kit does the page, the steps, the error wording, and the submit.

> **Status / Canonical location** — `lib/wizard.js` (+ `wizard.html`, carried as `wizard_html.js`) in the standalone `p1neappleXpress/OpenFluxTransports` repo, on `main`. Pulled into a transport at author time with `require("./wizard.js")` and inlined by [[Signing-and-Packaging-flux|scriptbundle]] before signing. It builds on the engine's run-time setup page (`raise("needsSetup", …)`, see [[Setup-Wizards]]) and realises `ADR-007` (one kit, not hand-made pages). Already used by several of the shipped setup/sign-in wizard transports (in the separate transports project).

---

## What the kit gives you

```js
var wizard = require("./wizard.js");
var server = wizard.serve({
  tag: "[BOARDS]",                    // log prefix
  service: "Яндекс Доски",            // the service's name, for wording
  labels: { link: "Ссылка", join: "Вход на доску" },  // step id -> human label
  cfg: { /* wizard.html's config: texts, the site to create on, options */ },
  values: { url: "…" },               // what the transport already has
  reason: "Подключение через Доски",  // dialog title
  check: function (url, rep, body) {  // YOUR function — see below
    rep("link", true, wizard.hostName(url));
    // … walk the link the way the transport does …
    return { title: "…", lines: ["…"], url: url, warn: "" };
  },
  routes: { /* optional extra POST routes: "/api/x": function(body, rep){…} */ },
});
// … later …
server.close();
```

`serve(opts)` starts a loopback [[Script-Host-API|httpserver]], serves the page with your `cfg`/`values` baked in, and `raise("needsSetup", {url, reason})` so the app opens it in the [[Built-in-Browser]]. It routes `POST /api/check` to your `check()` and any `routes` you add. The page submits `{client:{…}, node:{…}}` through `window.openfluxSubmit`; the answer for this side comes back to the transport as `onEvent("cookiesApplied")`.

## The `check(url, rep, body)` contract

Your one job: confirm the link works and describe what you found. It runs on **its own state and your pure builders** — never the running transport's globals (`ADR-003`), so a check can't disturb a live connection.

- `url` — what the person pasted (trimmed); `body` — the full submitted object; `rep(step, ok, note)` — record one step for the log and the page.
- **Resolve** `{title, lines, url, warn}` on success (all optional) — `url` is the normalised link to save.
- **Throw `wizard.StepError(step, message, status, network)`** on a failure you want shown as "the service said no at step X". Any other throw is reported as a script error.

## Helpers (so a check is short and uniform)

| Helper | Use |
|---|---|
| `wizard.send(step, req)` | `http.fetch` where "no connection at all" becomes a `StepError(step, …, 0, true)`. |
| `wizard.openSocket(step, url, headers, opts)` | A WebSocket handle: `send(text)`, `wait(pred, ms)` → first matching message (or `null` on timeout/close), `close()`. Answers Engine.IO pings (`2`→`3`) for you. |
| `wizard.StepError` | The structured step failure above. |
| `wizard.hostName(url)` | The host of an address — never its path or query. |
| `wizard.shape(v, depth)` | The **names** of a JSON answer's keys, N levels deep — never the values. |
| `wizard.parse`, `errText`, `readBody`, `jsonResponse`, `newReport`, `failureAnswer` | Small shared plumbing. |

## The no-secrets rule is built in

A step's note may carry **a status, a host, or the names of a response's keys — never a value, token, or cookie**. `hostName()` and `shape()` exist precisely so a check describes what happened without leaking a secret into the log or the page. This is the same rule as [[Conventions]] and the logging spec, enforced by using the helpers instead of logging raw responses.

## Wording and failure

The kit turns a `StepError` into the page's message for the person: it names the **step** and the service's **status**, says plainly when there was simply no route to the service (`network`), and never repeats what the service actually returned. Give `opts.explain(e)` if a carrier needs its own wording for a specific failure.

> **Invariants — do not break**
> - **`check()` runs on local state and pure builders only** (`ADR-003`) — never reach into a live transport's globals.
> - **Never put a secret in a step note.** Use `hostName`/`shape`; a note is a status, a host, or key names — not values, tokens, or cookies.
> - New link-carrier wizards use this kit (`ADR-007`); don't hand-roll a page the kit already covers.
> - The page returns its data via `window.openfluxSubmit` as `{client, node}`; the transport receives it as `cookiesApplied`. Don't invent a side channel.
> - The kit is author-time `require` → bundled before signing ([[Signing-and-Packaging-flux]]); the runtime never loads it from disk.

**See also:** [[Setup-Wizards]] · [[Transport-Prompts]] · [[Built-in-Browser]] · [[Sign-in-and-Capture]] · [[Write-a-Script-Transport]] · [[Script-Host-API]] · [[Decisions|ADR-003]]
