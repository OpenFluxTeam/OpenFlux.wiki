# Native vs Script Transports

**A carrier can be built two ways: compiled into the core in Go (a *native* transport) or written in JavaScript and loaded as a signed package (a *script* transport). Both plug into the same tunnel and behave the same to a user — the difference is how they are built, shipped, and where their source lives.**

> **Status / Canonical location** — Concept + mechanism, released core **v0.15.1**. The dispatch table is `transport/registry/registry.go` (`var Types`) in `OpenFluxTeam/OpenFlux`. Script-transport **source** lives in the separate open-source transports project ([[ADR-002]]); the core carries only pinned, signed copies. **This page does not list which services are carriers** — that catalog lives with the transports project ([[ADR-010]]).

> **Direction ([[ADR-009]], 2026-10-23): script is the default; native is legacy.** New carriers are written as **script** transports. The native transports that still ship are legacy — migrated to script over time, with no new native carriers except where the script host genuinely can't do the job yet (today: real-time WebRTC/SFU media).

---

## The two kinds

- **Native transport** — Go code inside the core (`transport/<name>/`). Ships as part of the core binary; updates when the core is released.
- **Script transport** — a JavaScript carrier run by the core's embedded script host (goja), shipped as a signed **`.flux`** package (`<id>.js` + signature + manifest). It can be updated and added without rebuilding the core — see [[Transport-Auto-Update]] and [[Script-Host-API]].

To a user they are identical: same links, same profiles, same behaviour. The kind only matters to a builder.

## How the core chooses (the registry)

Every profile names a transport **type**. The core's registry (`var Types`) maps that type string to a constructor:

- A set of **built-in native carrier types** each map to a native constructor in `transport/<name>/`. (The registry is the authority for which exist; this wiki doesn't enumerate them — see [[ADR-010]].)
- **`direct`** is the native **non-disguise** carrier — a plain socket, the fastest path. Not a third-party service.
- **`script`** is not a carrier itself: it is the **host** that loads a `.flux` and runs a script transport. A script carrier reaches a profile through this type (plus its package id/params).
- **`mixed`** is not a transport; it marks a [[Striping-and-Lanes|striped group]] of several carriers in one profile.

See [[Transport-Manager-and-Control]] for how a built transport is driven once constructed.

## Native, script, or both

A carrier is **native**, **script**, or **both** (same behaviour, two implementations). Which carriers exist, and which kind each is, is tracked in the **transports project**, not here ([[ADR-010]]). What matters on this page is the rule for the "both" case and for new work:

- For a carrier that exists **both** ways, the **script** copy is where new work goes ([[ADR-009]]); keep the two wire-compatible until the native one is retired ([[Interop-Testing]]).
- A **native-only** carrier is a migration candidate — a script replacement is written when the host API can express it.
- The one shape still native-only at the transport level is **real-time WebRTC/SFU media**; its DataChannel path is reachable from script (see [[Script-Host-API]], [[WebRTC-Media-Carriers]]).

## Where you edit a script carrier ([[ADR-002]])

**Script transports have one canonical home: the separate open-source transports project.** The core does not own their source — it carries vendored, pinned, signed copies that a sync step pulls in. So:

- **Edit a carrier in the transports project**, never in `core/transport/script/js/<id>`.
- Where the core copy got *ahead* of the standalone one, that work must be **reconciled back** before it is canonical again.
- A release takes the standalone copy, pins and signs it, and the apps pick it up on sync.

See [[Source-of-Truth]] and the full record in [[ADR-002]].

## Choosing native or script for a new carrier

**Default to script** ([[ADR-009]]). Script wins on everything that has cost the project time: it ships and updates without a core release ([[Transport-Auto-Update]]), it is signed and sandboxed at the door, its source has one home ([[Source-of-Truth]]), and the host API is broad enough for real carriers (HTTP, WebSocket, UDP, a loopback server, codecs, a native proof-of-work primitive, bounded concurrency — see [[Script-Host-API]]).

Pick **native** only when the carrier needs something the script host genuinely can't do yet — today, real-time WebRTC/SFU media. "It's easier in Go" is not a reason; "the host API can't express it" is. If you hit such a gap, note it so the host API can grow instead of spawning another native transport.

See [[Write-a-Script-Transport]] and the [[Wizard-Kit-Reference]] to build a script carrier; [[WebRTC-Media-Carriers]] for native (media) carriers that still drive a scripted helper.

> **Invariants — do not break**
> - **New carriers are script, not native** ([[ADR-009]]). Don't add a new native carrier unless the script host truly can't express it; grow the host API instead.
> - **The registry (`var Types`) is the authority** for which types exist and what backs them. This page describes the *mechanism*, not the list.
> - **This wiki does not name specific carrier services** ([[ADR-010]]); the catalog lives with the transports project.
> - **One home for script source — the transports project** ([[ADR-002]]). Never fork a carrier into a second editable copy, and never rebuild a shipped signed `.flux` from an older/loose copy (it silently **downgrades** what users run — [[Signing-and-Packaging-flux]]).
> - Native and script of the *same* carrier must stay wire-compatible until the native one is retired ([[Interop-Testing]]).

**See also:** [[How-OpenFlux-Works]] · [[What-is-a-Carrier]] · [[Write-a-Script-Transport]] · [[Script-Host-API]] · [[Source-of-Truth]] · [[Transport-Auto-Update]] · [[ADR-010]]
