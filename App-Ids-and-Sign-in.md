# App Ids and Sign-in

**Every app build names itself to the OpenFlux sign-in service with an *app id*. It's an identifier, not a secret — but without one baked in, a build cannot sign in at all. This page covers the id, where it's read from, and how the apps sign a user in.**

> **Status / Canonical location** — Apps layer: `OpenFluxClientShared` (`AppKeys.valid`, the `auth/app/exchange` call with the `X-App-Id` header), `OpenFluxAndroid` and `OpenFluxDesktop` (each reads the id at build time). The **core** is not involved — sign-in is an app concern. Current apps **v3.10.3**. The OpenFlux sign-in service (`id.openflux.dev`) is first-party, not a carrier, so it is named here.

---

## What the app id is

The app id names a build to the OpenFlux service — "which app is this, and is it allowed to use app sign-in." It is an **identifier, not a secret**; it travels as the `X-App-Id` request header. A build with **no** id can run the tunnel but **cannot sign in** (the apps' CI even warns when publishing a build with the id unset).

Format: a short `of<x>_` prefix + 16 characters (e.g. `ofa_…` on one build, `ofd_…`/`ofk_…` on another), validated by `AppKeys.valid`, which trims surrounding whitespace and checks the prefix and length — an empty, too-short, over-long, or space-containing value is rejected (treated as "no id").

## Where the id is read from

Each app resolves its id in this order, first non-blank wins:

1. the JVM/Gradle property **`openflux.appId`** (`-Dopenflux.appId=…`, or at build time `-Popenflux.appId=…`);
2. the environment variable **`OPENFLUX_APP_ID`**;
3. a resource the build wrote in (for a published binary).

In CI the id comes from the `OPENFLUX_APP_ID` secret. On the maintainer's machine the ids live in a `0600` file **outside** any repo — they are not committed. (See [[Keys-and-Secrets]].)

## How a user signs in

- Sign-in happens **on the OpenFlux page** (`id.openflux.dev`) — by email or through Telegram.
- The app opens that page (a **Custom Tab** on Android; the system browser on Desktop, with the app listening on `127.0.0.1` on the first free port of **47621–47625**) and brings the user back; the subscription and the connection then appear by themselves.
- Under the hood the app posts to **`/api/v1/auth/app/exchange`** with the `X-App-Id` header and exchanges the result for a session.
- The older "confirm in the bot" sign-in (3.3.0) is **gone** — the service no longer offers it — but a session created back then keeps working.

## Why it's an id, not a secret

The id only *names* a build; it grants nothing on its own, so shipping it inside an app binary is fine (anyone can read a binary). What must stay private is the user's resulting **session**, which lives in the app's own storage, not in the id. Keep the app-id list out of the public repos anyway — it's operational config, and an unknown id is simply refused by the service.

> **Invariants — do not break**
> - **No app id ⇒ no sign-in.** A build that must sign in sets `openflux.appId`/`OPENFLUX_APP_ID`; don't "work around" a blank id in code.
> - The id is an **identifier**, the session is the **secret**. Don't log sessions; don't treat the id as if it protected anything.
> - Sign-in is an **apps** concern — don't push auth into the core.
> - The sign-in service is first-party (`id.openflux.dev`); this is **not** an exception to [[ADR-010]] (which is about third-party carriers).

**See also:** [[Keys-and-Secrets]] · [[Sign-in-and-Capture]] · [[Environment-Variables]] · [[Install-Android]] · [[Install-Desktop]]
