# Install (Desktop)

**Install the macOS or Windows app from a release, launch it, and allow the tunnel when you first connect. Taking the whole device through the tunnel needs elevation; a per-app proxy doesn't.**

> **Status / Canonical location** — `OpenFluxTeam/OpenFluxDesktop`, current **v3.10.3** (Kotlin / Compose Multiplatform). Releases carry per-OS builds. The tunnel engine is the Go core ([[Desktop-Build]]).

---

## Install

- **macOS** — download the `.dmg`/`.app` from the releases page and move the app to Applications. On first full-device connect, macOS asks to allow the VPN/utun interface.
- **Windows** — download the installer from the releases page. A full-device tunnel uses a **Wintun** adapter and needs **administrator** (and `wintun.dll` beside the binary, which the installer places). A per-app SOCKS5/HTTP proxy needs no admin.

Verify a download against the release's `SHA256SUMS.txt` if you want to be sure it's the published build.

## First run

- **Add a connection** by pasting an [[Connect-with-a-Link|`openflux://` link]] or a subscription key — see [[Connect-with-a-Link]].
- **Full tunnel vs. proxy** — the desktop app can take the whole device (utun/Wintun, needs elevation) or serve a local SOCKS5/HTTP proxy you point apps at ([[Inbounds-SOCKS5-HTTP-TUN]]).
- **No account required** to connect; an optional account is only for subscriptions.

## Signing in (only for a subscription)

If you use a subscription account, "Войти"/Sign in opens the OpenFlux page (`id.openflux.dev`) in your **system browser** while the app listens on `127.0.0.1` (the first free port of **47621–47625**) and brings you back; the subscription and connection then appear by themselves. A build needs an [[App-Ids-and-Sign-in|app id]] compiled in for sign-in to work — the official releases have one.

## The tray

The desktop app lives in the **tray** (menu-bar/notification area) — connect, disconnect and switch connections without the main window.

> **Invariants — do not break**
> - Install only a **release build**; verify against `SHA256SUMS.txt` if in doubt.
> - A **full-device** tunnel needs elevation (admin on Windows); a **proxy** doesn't — don't tell users admin is always required.
> - Sign-in is **only** for subscriptions; connecting works without an account.

**See also:** [[Connect-with-a-Link]] · [[Inbounds-SOCKS5-HTTP-TUN]] · [[App-Ids-and-Sign-in]] · [[Choosing-a-Connection]] · [[Troubleshooting]] · [[Install-Android]]
