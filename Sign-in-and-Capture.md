# Sign-in and Capture

**Some carriers need the user signed in to the service before the tunnel can ride it. The built-in browser can open a sign-in window on top of a transport's own page, let the person sign in, and hand the page back exactly the one piece of the session the transport asked for — a storage key, the site's cookies, or just the address the person landed on — and nothing more.** The transport then connects as that signed-in user.

> **Status / Canonical location** — The browser-side API is `window.openfluxLogin(spec)` and the `LoginRequest` model in `OpenFluxClientShared` → `…/model/SetupPages.kt`, rendered by the [[Built-in-Browser]] (`WebStack.kt` on Android). Captured values return to the transport through the generic cookie/data path (`ApplyCookies` → `onEvent("cookiesApplied")`, `transport/script`). **In flight** on the shared `feature/signin-window-cookies` branch; already used by the sign-in wizard transports on OpenFluxTransports `main` (oneme-webrtc, vkteams, mtslink-webrtc).

---

## The shape

A transport's own page (a [[Setup-Wizards|setup wizard]]) calls:

```js
var captured = await window.openfluxLogin({ url, title, capture: { … } });
```

The app opens `url` (an `https` site) **on top of** the wizard page; the page stays alive underneath and the promise settles when the person returns. The window **starts with that site's storage and cookies forgotten**, so what it captures is the account the person signs into now — not a stale one — and it reads **only** what `capture` names, **only** on the site it was opened for, and only for the page's own bridge.

## The three capture modes

| `capture` | What the window does | Hands back |
|---|---|---|
| `{ localStorage: "key" }` | Person signs in; the app reads that **one** `localStorage` key of the site. | the key's value |
| `{ cookies: true, signedIn: { fetch: "/path" } }` | The window waits until a same-origin `GET /path` (with the window's cookies) answers **200 + JSON** — the site's own "you're signed in" signal — then captures the session. | the Cookie header the origin gets, HttpOnly cookies included |
| `{ page: { match, hint } }` | Person does something on the site (makes a call, creates a room); the window ends when the **address matches** `match` (`hint` is shown; a "this is the page" button is the manual way out). | the matched address |

- Use **`localStorage`** for a service that keeps its sign-in there (MAX/OneMe does).
- Use **`cookies`** for a service that signs in with cookies; `signedIn.fetch` is how the window knows the sign-in finished. Because this hands over the whole session (HttpOnly included), ask for it **only for the site the transport actually talks to**.
- Use **`page`** when there's nothing to capture but *which* resource the person picked — only the address (and the title, while on the opened site) is read, never page content.

## How the captured value reaches the transport

The wizard page submits what it captured through `window.openfluxSubmit({...})` (scoped `{client, node}` — see [[Setup-Wizards]]). For a cookie session, the app writes those cookies into the transport's shared jar and fires `onEvent("cookiesApplied")`; the script reacts (usually: tear down and reopen its socket as the signed-in user). A storage key or an address comes back as ordinary submitted values the transport reads in `open(cfg)` or `onEvent`.

For a cookie that was obtained on one subdomain but is needed on a sibling (e.g. a sign-in on one host, the data socket on another), set `info().scopeCookiesToParentDomain` so `ApplyCookies` scopes to the parent domain. See [[Script-Host-API]] (Cookies).

## This is not the same as a site's check

A site's own check (`own = false`, the ex-captcha) is a different [[Transport-Prompts|prompt]]: the user clicks through the site's page and OpenFlux reads nothing structured from it. Sign-in capture happens **inside a transport's own page** (`own = true`), which asks for a named piece of the session and submits it itself.

> **Invariants — do not break**
> - Capture **only what the page named**, **only** on the site the window was opened for. Don't widen a login window's reach; don't read page content for a `page` capture.
> - The window **forgets the site first**, so it captures the session the person just created, not an old one.
> - A full cookie session (HttpOnly included) is powerful — a page requests it only for the site the transport itself uses.
> - Captured data returns the page's own way (`openfluxSubmit` / `cookiesApplied`); the app never scrapes the sign-in window.
> - Cross-subdomain cookies need `scopeCookiesToParentDomain`; don't hand-widen cookie Domain in the script.

**See also:** [[Built-in-Browser]] · [[Setup-Wizards]] · [[Wizard-Kit-Reference]] · [[Transport-Prompts]] · [[Script-Host-API]] · [[Write-a-Script-Transport]]
