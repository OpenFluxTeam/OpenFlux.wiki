# iOS App and C API

**The iOS app talks to the Go core through a flat C function surface — the `OpenFlux*` calls exported by the C archive. This is the complete control surface for the SwiftUI app and its packet-tunnel extension: start/stop, configure, pump packets, parse links, handle prompts, and drive the no-VPS node.**

> **Status / Canonical location** — Core **v0.15.1**. Exports in `core/mobile/` (built `-buildmode=c-archive` by [[iOS-Build|`build_ios.sh`]]); the SwiftUI client is `core/ios-app/`. Every returned C string is owned by the caller and freed with `OpenFluxFreeString`.

---

## Lifecycle

| Function | Role |
|---|---|
| `OpenFluxStartClient` / `OpenFluxStartSession` | start a SOCKS/proxy client (classic / negotiated [[Subscription-and-Delivery|session]]) |
| `OpenFluxStartPacketTunnel` / `OpenFluxStartSessionPacketTunnel` | start the `NEPacketTunnelProvider` L3 path (classic / session) |
| `OpenFluxStartStreamClient` / `OpenFluxStartStreamPacketTunnel` | start the [[Run-without-a-VPS|stream-mode]] client (proxy / packet tunnel) |
| `OpenFluxStop` / `OpenFluxStopPacketTunnel` | stop |

## Status & stats

`OpenFluxIsConnected`, `OpenFluxIsRunning`, `OpenFluxPacketTunnelConnected`, `OpenFluxActiveTransport` (the carrier currently carrying traffic), `OpenFluxMode`, `OpenFluxStatsJSON` (counters as JSON), `OpenFluxReadLog`.

## Configuration

`OpenFluxSetEncryption`, `OpenFluxSetCodec`, `OpenFluxSetDebug` / `OpenFluxSetDebugLevel` ([[Logging-Levels]]), `OpenFluxSetCookieStore`, `OpenFluxSetInitialCookies`, `OpenFluxSetDoTResolver` (the DoT resolver the extension proxies DNS through), `OpenFluxSetGeositeDirect` (the [[Routing-and-Geosite|geosite "direct" set]]), `OpenFluxSetTunnelUDP` (enable UDP for a known-capable exit; reset when downgrading).

## Packet I/O

`OpenFluxTunReadPacket` / `OpenFluxTunWritePacket` move IP packets between the OS extension and the core; `OpenFluxDrainDirectIPs` hands the Swift provider the IPs a geosite-direct domain resolved to, for `excludedRoutes` ([[Routing-and-Geosite]]).

## Links

`OpenFluxShareEncode` / `OpenFluxShareDecode` are the iOS way into the one [[Link-Format-Spec|`share`]] parser — iOS makes and reads links with the **same** core code as every other client, never a Swift reimplementation.

## Prompts (legacy-named `*Captcha*`)

The [[Transport-Prompts|prompt]] bridge keeps its original C names: `OpenFluxCaptchaPending` / `OpenFluxCaptchaReason` / `OpenFluxApplyCaptchaCookies` / `OpenFluxOfferCaptchaCookies` / `OpenFluxCancelCaptcha`, plus `OpenFluxRemoteCaptchaPending` / `OpenFluxRemoteCaptchaProxy` for a prompt raised by the remote end. (The concept is now the general [[Transport-Prompts|TransportPrompt]]; the C symbols predate the rename and aren't changed lightly.)

## No-VPS node

`OpenFluxPhpCall` / `OpenFluxPhpCancel` / `OpenFluxPhpProgress` drive the [[Node-Wizard-Protocol|`php.*` provisioning]] from iOS — the same `phphost.Call` dispatcher behind the desktop wizard and the Android bridge.

## Memory & string ownership

Go-allocated C strings returned across the boundary are the **caller's** to free with **`OpenFluxFreeString`**. Forgetting it leaks; freeing twice crashes. This is the one rule every call that returns a string shares.

> **Invariants — do not break**
> - **Caller frees** every returned C string with `OpenFluxFreeString` — exactly once.
> - Links go through `OpenFluxShareEncode`/`Decode` (the core parser), never a Swift reimplementation.
> - The `*Captcha*` C names are the **prompt** bridge; don't rename them casually (the ABI is consumed by Swift) and don't add a second prompt path.
> - UDP via `OpenFluxSetTunnelUDP` is per-exit and reset on downgrade; keep the TCP-fallback default.

**See also:** [[iOS-Build]] · [[Shared-Client-and-Submodules]] · [[Routing-and-Geosite]] · [[Link-Format-Spec]] · [[Transport-Prompts]] · [[Node-Wizard-Protocol]]
