# Wire and API Versions

**Two independent compatibility numbers decide whether two pieces of OpenFlux can talk: the core's packet-**wire** (how packets are framed and encrypted) and a script transport's **wire**/**api** (its on-carrier format and the host-API generation it needs). Get them wrong and both ends go silent — this page says what each number means and when it must match.**

> **Status / Canonical location** — Core **v0.15.1**. Core wire: `--codec`, the session handshake (`transport/session.go`, `PROTOCOL_NEGOTIATION.md`), `OPENFLUX_EXPERIMENTAL_WIRE_V3`. Script wire/api: the `.flux` `manifest.json` (`transport/script/manifest.go`) + the update index (`transport/script/update*`). Prose: `core/docs/scripted-transports.md`, `sessions.md`.

---

## 1. The core packet wire

- **`--codec` (`batched` | `legacy`)** — the frame format of tunnelled packets. Both ends must use the same codec; `batched` is the default and groups packets, `legacy` is the older one-packet-per-frame form kept for interop.
- **The negotiated session** — with `--negotiate` (and the same secret + codec on both ends), a handshake inside AES-GCM confirms roles, capabilities (IPv4/TCP/UDP/ICMP-error) and the max IPv4 packet size, and enables only the **intersection**. It is strict: a session-configured exit serves session clients only. A classic (pre-session) profile interoperates separately. See [[Subscription-and-Delivery]].
- **`OPENFLUX_EXPERIMENTAL_WIRE_V3`** — opt-in to an experimental packet-wire generation; off by default and not for production peers. Both ends must set it.

The rule is the same everywhere: **same wire ⇒ interoperable; different wire ⇒ both ends must change together.**

## 2. A script transport's `wire` and `api`

Every [[Native-vs-Script-Transports|script transport]] carries a `manifest.json` inside its signed `.flux`. Two of its fields are compatibility generations:

| Field | Meaning |
|---|---|
| `id` | stable identity across versions and mirrors; the package is filed as `<id>.flux` (defaults to the lower-cased `name`). |
| `version` | the release of this transport (semver). Used to decide "strictly newer" on update. |
| **`wire`** | **wire-format generation** (default `1`). Same `wire` on both ends ⇒ they interoperate and an update is safe to roll out one side at a time. A **different** `wire` ⇒ breaking: client and node must update **together**. |
| **`api`** | the **host-API generation** the script needs from the core's script host. The core refuses to run a script whose `api` it doesn't provide. |

These live inside the signed package, so `id`, `version`, `wire`, `api` and the SHA-256 can't disagree with what the package actually is.

## 3. The update index ties them together

An update is distributed as the signed `.flux` plus an index (see [[Transport-Auto-Update]]):

```json
"channels": { "stable": { "version": "1.4.0", "wire": 2, "api": 1,
                          "url": "<id>-1.4.0.flux", "sha256": "…" } }
```

An update is accepted only when: it verifies against the **same author key** (a different key is a new import, not an update), its manifest agrees with the index (`id`, `version`, `wire`, `api`), its hash matches, and it is **strictly newer**. A rejected update leaves the current package untouched; an accepted one keeps the replaced file as `<id>.flux.prev` for [[Transport-Auto-Update|rollback]].

The trust report flags `wireBreak`, `official` and `autoOk`: **`autoOk` (apply silently) is granted only for a same-`wire`, same-author-key update.** A `wire` change is never silent — the apps ask. The apps own all wording; the core emits flags.

> **Invariants — do not break**
> - **Same `wire` = compatible; different `wire` = coordinated update of both ends.** Never ship a `wire` bump as an ordinary point release.
> - `wire`/`api`/`version`/`id`/`sha256` live **inside the signed package** — don't trust an index that disagrees with the package it points to.
> - `autoOk` requires same `wire` **and** same author key. A new author key is a new transport, not an update.
> - The negotiated core session enables the **intersection** of capabilities and never falls back to unencrypted/legacy silently.

**See also:** [[Transport-Auto-Update]] · [[Signing-and-Packaging-flux]] · [[Subscription-and-Delivery]] · [[Native-vs-Script-Transports]] · [[Link-Format-Spec]]
