# Native vs Script Transports

**A carrier can be built two ways: compiled into the core in Go (a *native* transport) or written in JavaScript and loaded as a signed package (a *script* transport). Both plug into the same tunnel and behave the same to a user — the difference is how they are built, shipped, and where their source lives.** This page says which carriers are which, how the core picks one, and which copy you edit.

> **Status / Canonical location** — Matches released core **v0.14.5**. The dispatch table is `transport/registry/registry.go` (`var Types`) in `OpenFluxTeam/OpenFlux`. Script-transport **source** is canonically the standalone `p1neappleXpress/OpenFluxTransports` repo (`ADR-002`); the core carries only pinned, signed copies. When this page and the registry disagree, the registry is right — fix this page.

> **Direction (`ADR-009`, 2026-10-23): script is the default; native is legacy.** New carriers are written as **script** transports. The native transports here still run and ship, but they are legacy — migrated to script over time, with no new native carriers except where the script host genuinely can't do the job yet (today: real-time media, `telemost`). Read the matrix below with that in mind: "both" means the **script** copy is where new work goes; native-only is a migration candidate. See [[Decisions|ADR-009]].

---

## The two kinds

- **Native transport** — Go code inside the core (`transport/<name>/`). Ships as part of the core binary; updates when the core is released.
- **Script transport** — a JavaScript carrier run by the core's embedded script host (goja), shipped as a signed **`.flux`** package (`<id>.js` + signature + manifest). It can be updated and added without rebuilding the core — see [[Transport-Auto-Update]] and [[Script-Host-API]].

To a user they are identical: same links, same profiles, same behaviour. The kind only matters to a builder.

## How the core chooses (the registry)

Every profile names a transport **type**. The core's registry maps that type string to a constructor. The released set of types (`v0.14.5`):

```
yandex (default) · vyandex · boards · telemost · mailru · cupsonline · avito · oneme · direct · script
```

- Most types map straight to a **native** constructor (e.g. `avito` → the `avito` package).
- The `yandex` package backs four types: `yandex` (Yandex Docs, the default), `vyandex` (Volga), `boards` (Boards), and `telemost` (Telemost).
- `direct` is the native **non-disguise** carrier — a plain socket, the fastest path.
- `script` is not a carrier itself: it is the **host** that loads a `.flux` and runs a script transport. A script carrier reaches a profile through this type (plus its package id/params).
- `mixed` is not a transport; it marks a [[Striping-and-Lanes|striped group]] of several carriers in one profile.

See [[Transport-Manager-and-Control]] for how a built transport is driven once constructed.

## Which carrier is native, script, or both

A carrier is **native**, **script**, or **both** (same behaviour, two implementations). The current map:

| Carrier (id) | Native (core Go) | Script (`.flux`) | Notes |
|---|:---:|:---:|---|
| `yandex` — Yandex Docs | ✅ `transport/yandex` | ✅ `yandex.js` | Default type. |
| `vyandex` — Yandex Volga | ✅ `transport/yandex` | ✅ `vyandex.js` | |
| `boards` — Yandex Boards | ✅ `transport/yandex` | ✅ `boards.js` | |
| `telemost` — Yandex Telemost | ✅ `transport/yandex` | — | Native only (WebRTC/SFU media). |
| `mailru` — Mail.ru Docs | ✅ `transport/mailru` | ✅ `mailru.js` | |
| `cupsonline` | ✅ `transport/cupsonline` | ✅ `cupsonline.js` | |
| `avito` | ✅ `transport/avito` | — | Native only. |
| `oneme` — MAX / OneMe | ✅ `transport/oneme` | ✅ `oneme-webrtc.js`, `oneme-iceinject.js` | WebRTC path is script. |
| `bitrix` (Bitrix24) | — | ✅ standalone `bitrix` | Script only. |
| `pruffme` | — | ✅ standalone `pruffme` | Script only. |
| `mtslink` | — | ✅ standalone `mtslink` | Script only. |

The script packages the released core bundles live in `transport/script/js/` as signed `.js` + `.sig`; their editable source is in `OpenFluxTransports/transports/<id>/`. (A native `bitrix24` exists on an older core branch but is **not** in the released line — the shipped Bitrix carrier is the script one. That kind of drift is exactly why one home matters; see below.)

## Where you edit a script carrier (ADR-002)

**Script transports have one canonical home: the standalone `OpenFluxTransports` repo.** The core does not own their source — it carries vendored, pinned, signed copies that a sync step pulls in. So:

- **Edit a carrier in the standalone repo**, never in `core/transport/script/js/<id>`.
- Where the core copy got *ahead* of the standalone one (it has happened — `cupsonline` reached 1.3.0 bundled in core while standalone was 1.1.0), that work must be **reconciled back into the standalone repo** before it is canonical again.
- A release takes the standalone copy, pins and signs it, and the apps pick it up on sync.

See [[Source-of-Truth]] §4 and the full record in [[Decisions|ADR-002]].

## Choosing native or script for a new carrier

**Default to script.** A new carrier is a script transport unless it provably can't be — that is the direction (`ADR-009`). Script wins on everything that has cost the project time: it ships and updates without a core release ([[Transport-Auto-Update]]), it is signed and sandboxed at the door, its source has one home ([[Source-of-Truth]]), and the host API is broad enough for real carriers (HTTP, WebSocket, UDP, a loopback server, codecs, a native proof-of-work primitive, bounded concurrency — see [[Script-Host-API]]).

Pick **native** only when the carrier needs something the script host genuinely can't do yet — today that is real-time WebRTC/SFU media (`telemost`). "It's easier in Go" is not a reason; "the host API can't express it" is. If you hit such a gap, note it so the host API can grow instead of spawning another native transport.

See [[Write-a-Script-Transport]] and the [[Wizard-Kit-Reference]] to build a script carrier; [[Native-Scripts]] for native carriers that still drive a scripted helper.

> **Invariants — do not break**
> - **New carriers are script, not native** (`ADR-009`). Don't add a new native carrier (a new `case` + Go package) unless the script host truly can't express it; grow the host API instead.
> - **The registry (`var Types`) is the authority** for which types exist and what backs them. Update this page from the code, not the other way round.
> - **One home for script source — the standalone repo** (`ADR-002`). Never fork a carrier into a second editable copy.
> - **Never rebuild a shipped, signed `.flux` from an older or loose copy.** The bundled copy is usually ahead; rebuilding from the loose one silently **downgrades** what users run. See [[Signing-and-Packaging-flux]].
> - Native and script of the *same* carrier must stay behaviour-compatible on the wire — a client on one and an exit on the other must interoperate. See [[Interop-Testing]].

**See also:** [[How-OpenFlux-Works]] · [[What-is-a-Carrier]] · [[Carrier-Catalog]] · [[Write-a-Script-Transport]] · [[Script-Host-API]] · [[Source-of-Truth]] · [[Transport-Auto-Update]]
