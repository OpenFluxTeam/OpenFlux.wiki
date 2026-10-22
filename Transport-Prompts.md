# Transport Prompts

**A prompt is a transport asking the user to do one thing in a browser before the connection can continue — either pass a check that the carrier's own website puts up, or complete the transport's own setup / sign-in page.** It is a single concept with two faces; the app shows it, the user resolves it, and the result goes back to the transport.

> **Status / Canonical location** — The model is `TransportPrompt` in `OpenFluxClientShared` → `…/model/ConnectionState.kt`; the client API is `…/service/Services.kt` (`prompt`, `openPrompt()`, `submitPrompt()`, `dismissPrompt()`); the driver is `…/core/CoreConnectionService.kt`; the browser UI is `…/shell/Overlays.kt`, and own-page HTML + the bridge come from `…/model/SetupPages.kt`. The core raises the request over its control channel (`transport/control`). Shared is canonical — both apps vendor it.

---

## There is no separate "captcha" concept — a prompt covers it

Earlier the project had a standalone *captcha* idea. It was retired: a site's check is now just **one kind of prompt** (`own = false`). Don't reintroduce "captcha" as its own state or term — it is a prompt, and that is the word used everywhere. See [[Glossary]].

## The two kinds, by `own`

| | `own = false` — a **site's own check** | `own = true` — the **transport's own page** |
|---|---|---|
| What it is | A check the carrier's real website shows (the kind of thing a person clicks through on that site). | A page the transport itself serves: its [[Setup-Wizards|setup wizard]] or a sign-in/login step. |
| Who resolves it | **The user**, by hand, in the built-in browser. OpenFlux never solves a site's check for the user. | The user fills the transport's page; the page hands its own data back. |
| Where it loads | A real `https://` `url` on the carrier's site. | Inline `html` (then `url` is `""`), **or** a `url` on the transport's own loopback server. |
| How the result returns | OpenFlux detects the site let the browser through and continues. | The page calls `window.openfluxSubmit(...)` itself; OpenFlux collects nothing from the page. |

A setup wizard is simply the `own = true` prompt. See [[Setup-Wizards]] and [[Sign-in-and-Capture]].

## The `TransportPrompt` fields

From `ConnectionState.kt`:

| Field | Meaning |
|---|---|
| `url` | The page to open (`https://…` for a site check; a loopback URL for an own page; `""` when `html` is used). |
| `reason` | Short human text for why this is being asked — shown in the dialog. |
| `remote` | The check belongs to the **exit node**: the browser must reach it **through the exit's address**, not directly. |
| `html` | A transport's own page delivered inline instead of by URL. Non-null ⇒ an own page. |
| `own` | The page is the transport's own (inline `html` or its own server), not a site's check. Defaults to `html != null`. |
| `transport` | Which transport asked — used for the dialog title. |
| `error` | Last error to show in the dialog, if any. |
| `busy` | A submit/retry is in flight. |
| `progress` | First-run built-in-browser download progress, if it is still being fetched. |

## The lifecycle

1. **Raised.** A transport (native, or a script transport via the [[Script-Host-API]]) needs a check or a sign-in. The core sends the request up its control channel; `CoreConnectionService` turns it into a `TransportPrompt` and publishes it on `Services.prompt` (a `StateFlow<TransportPrompt?>`).
2. **Shown.** The app observes `prompt` and presents it (`Overlays.kt`): a dialog explaining `reason`, with the [[Built-in-Browser]] to open the page. `openPrompt()` opens the browser on it.
3. **Resolved.**
   - *Site check (`own=false`):* the user completes the site's check; when the site lets the browser through, OpenFlux continues. `remote=true` means that browsing is routed through the exit node.
   - *Own page (`own=true`):* the user finishes the transport's page and it calls `window.openfluxSubmit(data)` — the page returns its own result.
   - `submitPrompt()` confirms/commits; `dismissPrompt()` cancels. `busy` guards the in-flight submit.
4. **Cleared.** `prompt` goes back to `null` and the connection proceeds.

## The browser bridge (own pages only)

For an `own=true` page the built-in browser injects `window.openfluxSubmit` **before the page's own scripts run**, so the page can return data as soon as it is ready. The bridge is injected **only into the transport's own page** — it is **not** present on a site's check (a different origin never sees `window.openfluxSubmit`). The own page collects and submits its own data; OpenFlux does not scrape the page. The injection and HTML come from `SetupPages.kt`; see [[Built-in-Browser]] for the mechanics and [[Sign-in-and-Capture]] for capturing a signed-in session.

> **Invariants — do not break**
> - **Captcha is not a separate concept.** A site's check is a prompt with `own=false`. Don't add a parallel captcha state, flag, or term.
> - **OpenFlux never auto-solves a site's own check.** The user resolves it, by hand, in the built-in browser. Automating a third-party site's check is out of scope.
> - **An own page returns its data itself** via `window.openfluxSubmit`; nothing is scraped out of it. The bridge is injected **only** into the transport's own page, never into a site's origin.
> - `remote=true` means the browsing for that prompt goes **through the exit node's address**, not the device's — don't silently make it direct.
> - The model lives in **shared** (`ConnectionState.kt` / `Services.kt`). Platform apps consume it; they don't define their own prompt shape.

**See also:** [[Setup-Wizards]] · [[Built-in-Browser]] · [[Sign-in-and-Capture]] · [[Script-Host-API]] · [[Glossary]] · [[Native-vs-Script-Transports]]
