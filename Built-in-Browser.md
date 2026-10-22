# Built-in Browser

**OpenFlux carries its own small browser inside each app. It is where the user does the few things a carrier sometimes needs a browser for — pass a check a website puts up, complete a transport's own setup page, or sign in to a service — without leaving the app or wiring anything up by hand.** It only ever opens when a [[Transport-Prompts|prompt]] asks for it.

> **Status / Canonical location** — Shared contract and the submit bridge: `OpenFluxClientShared` → `…/model/SetupPages.kt`. Android view: `OpenFluxAndroid` → `…/android/web/WebStack.kt` (system WebView). Desktop view: `OpenFluxDesktop` — KCEF (Chromium Embedded Framework), fetched once on first use. The core decides *what* to show (`transport/script/setuppage.go`, `TransportPrompt.own`); the app only renders it.

---

## What it shows

The browser opens for one of three things, all delivered as a [[Transport-Prompts|prompt]]:

1. **A site's own check** (`own = false`) — a page on the carrier's real website that the **user** clicks through. The app shows the real `https://` site; OpenFlux never solves it for the user.
2. **A transport's own setup / wizard page** (`own = true`) — inline HTML or the transport's own loopback server. This is a [[Setup-Wizards|setup wizard]]; the page returns its own data via `window.openfluxSubmit`.
3. **A node setup wizard** — the same `own`-page rendering used while provisioning a node.

## The submit bridge — own pages only

For an `own` page, the app injects `window.openfluxSubmit(payload)` (from `SetupPages.bridgeScript`) so the page can hand its result straight back, and fires an `openflux-ready` event once the function exists. Placement matters:

- It is injected **before the page's own scripts run** (`SetupPages.inject` puts it right after `<head>`/`<html>`/the doctype, so the page stays in standards mode), and **again after load** for a page the script serves itself (which can't be edited on the way in). The snippet no-ops if it's already there, so injecting twice is safe.
- The bridge is injected **only into the transport's own page** — a site's check, on its real origin, never receives `window.openfluxSubmit`. The app also collects nothing from an own page; the page submits what it chooses.

## The sign-in window (`window.openfluxLogin`)

A transport's own page may need the user to sign in to a service and then use that signed-in session. It calls `window.openfluxLogin` (`SetupPages.LoginRequest`), and the app opens a **sign-in window on top of the page**; the page stays alive underneath and its promise settles when the user returns. The window is deliberately narrow about what it can read:

- It starts from the site with **nothing stored** (`WebPage.forgetSite`), so what it reads is the account the user just signed into, not an old one.
- It reads **only what the page asked for** — one `localStorage` key, or the site's cookies once the site answers as signed-in — and **only while the window is on the site it was opened for**.
- A window asked only for *a page* (not a sign-in) reads nothing of the site but its address (and, on the site it was opened for, the page title). It ends when the address matches the pattern the page gave, or when the person says "this is the page".

What a signed-in session is then used for is [[Sign-in-and-Capture]].

## Routing: local vs through the exit node

A prompt's `remote` flag decides where the browsing goes. `remote = false` browses from the device; `remote = true` means the check belongs to the **exit node** and the browser must reach it **through the exit's address**. A remote check whose address is on loopback is dropped by the client's core (`AcceptRemoteCheck`) — a node can't ask your device to open its own localhost.

## First run

On desktop the browser engine (KCEF) is downloaded once, on first use; while it is fetching, the prompt carries a `progress` string the dialog shows. The download is resumable, so a dropped connection doesn't restart it from zero. Android uses the system WebView, so there is nothing to download.

> **Invariants — do not break**
> - **`window.openfluxSubmit` goes into own pages only.** A site's real origin must never receive the bridge, and the app must never scrape an own page — it waits for the page to submit.
> - **The sign-in window reads only what the page asked for, only on the site it was opened for.** Don't widen what a login window can see.
> - **`remote = true` browses through the exit node's address**, not the device's; a loopback remote check is refused.
> - The browser opens **only** in response to a prompt. It is not a general web browser and must not become one.
> - The page-handling contract lives in **shared** (`SetupPages.kt`) so both apps behave identically; platform code renders, it doesn't redefine the contract.

**See also:** [[Transport-Prompts]] · [[Setup-Wizards]] · [[Sign-in-and-Capture]] · [[Script-Host-API]] · [[Native-vs-Script-Transports]]
