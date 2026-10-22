# Carrier Catalog

**Every carrier OpenFlux can ride, in one table: what it is, whether it's native or script, whether the released core bundles it, and where its one canonical source lives.** Check here before you start a carrier — if it exists, extend it; don't start a second copy.

> **Status / Canonical location** — The native side is `transport/registry/registry.go` (`var Types`) in `OpenFluxTeam/OpenFlux` (**v0.14.5**); the bundled script side is `transport/script/js/` (signed `.flux`). Script **source** is the standalone `p1neappleXpress/OpenFluxTransports` repo (`ADR-002`). The live deployment/wizard state is tracked in [[Status-and-Roadmap]], not here — this page is the *map of what exists*. Direction is script-first (`ADR-009`); see [[Native-vs-Script-Transports]].

---

## The carriers

| id | What it rides | Kind | In core v0.14.5 | Canonical source |
|---|---|:--:|:--:|---|
| `direct` | A plain socket straight to the exit node — the fast path, no disguise. | native | ✅ registry | core `transport/registry` |
| `yandex` | A Yandex collaborative document (the default carrier). | both | ✅ native + `yandex.js` | standalone `transports/yandex` |
| `vyandex` | A Yandex document carrier tuned for throughput (Volga). | both | ✅ native + `vyandex.js` | standalone `transports/vyandex` |
| `boards` | A Yandex collaborative whiteboard. | both | ✅ native + `boards.js` | standalone `transports/boards` |
| `telemost` | A Yandex Telemost conference's media stream. | native | ✅ native (`transport/yandex`) | core `transport/yandex` |
| `mailru` | A Mail.ru collaborative document (rides its editor chat, `ADR-004`). | both | ✅ native + `mailru.js` | standalone `transports/mailru` |
| `cupsonline` | cups.online rooms. | both | ✅ native + `cupsonline.js` | standalone `transports/cupsonline` |
| `avito` | Avito. | native | ✅ native | core `transport/avito` |
| `oneme` | MAX / OneMe messenger, over its WebRTC data path. | both | ✅ native + `oneme-webrtc.js`, `oneme-iceinject.js` | standalone `transports/oneme-webrtc`, `…/oneme-iceinject` |
| `bitrix` | Bitrix24. | script | — (standalone) | standalone `transports/bitrix` |
| `pruffme` | Pruffme webinars. | script | — (standalone) | standalone `transports/pruffme` |
| `mtslink` | MTS Link conferencing. | script | — (standalone) | standalone `transports/mtslink` |

**Kind**: *native* = Go in the core; *script* = JavaScript `.flux`; *both* = a native and a script implementation of the same carrier exist, and per `ADR-009` the **script** copy is where new work goes.

**In core v0.14.5**: whether the released core ships it — a native constructor in the registry, and/or a signed script in `transport/script/js/`. A `—` means the carrier lives in the standalone repo and is imported/added rather than bundled with that core build. What the **apps** bundle is the separately-versioned suite (`suite-vX`, see [[Versioning-and-Release-Lines]]); the live per-app matrix is in [[Status-and-Roadmap]].

## Reading a carrier's own page

Each carrier gets a `Carrier-<id>` page with the same shape: what it is, how to get a link for it, its [[Setup-Wizards|setup wizard]], rough limits and status, and known issues — usage-level only. Those pages are filled in over time; this table is the index to them.

## Adding a carrier

New carriers are **script** transports (`ADR-009`) and start in the standalone repo. Before writing one, check this table and [[Status-and-Roadmap]] so you extend what's there instead of re-deriving it. Then see [[Write-a-Script-Transport]], [[Setup-Wizards]], and [[Signing-and-Packaging-flux]].

> **Invariants — do not break**
> - **One carrier, one canonical source** (the right-hand column). Don't start a parallel copy; extend the canonical one.
> - This table is the **map**; the authority for native types is the registry and for script source the standalone repo. If they disagree with this page, fix the page.
> - Descriptions here stay **usage-level and neutral** — what a carrier rides, not how any service was analysed. Reverse-engineering notes don't go in the wiki (`ADR-008`).
> - "both" carriers: keep the native and script copies wire-compatible until the native one is retired ([[Interop-Testing]]); new work goes on the script copy.

**See also:** [[Native-vs-Script-Transports]] · [[Setup-Wizards]] · [[Status-and-Roadmap]] · [[Write-a-Script-Transport]] · [[Striping-and-Lanes]] · [[Glossary]]
