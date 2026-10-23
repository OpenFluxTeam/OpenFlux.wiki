# Architecture Overview

**The path a packet takes from one of your apps, through the client, across a carrier, to the exit node, and onto the internet — and the map of where each part lives in the code.**

> **Status / Canonical location** — Released, core **v0.15.1** (`OpenFluxTeam/OpenFlux`). Canonical prose: `core/docs/architecture.md` and `core/docs/sessions.md`. This page is the developer-altitude overview; each box links to its own page.

---

## The packet path

```
 apps on your device
        │  (captured by the client inbound: utun / Wintun / SOCKS5 / packet tunnel)
        ▼
   CLIENT  ── terminates TCP locally (gVisor / utun / NEPacketTunnelProvider),
        │     emits raw IP packets into a transport
        ▼
  TRANSPORT (carrier) ── direct · yandex · boards · mailru · cupsonline · oneme · telemost · avito · script…
        │     end-to-end encrypted before it enters the carrier
        ▼
  EXIT NODE ── --mode l3 (raw SNAT/DNAT) | l4 (gVisor proxy) | stream (PHP)
        │
        ▼
     internet
```

The client terminates TCP locally, then sends **raw IP packets** into the transport. In a multi-transport session several transports run at once and traffic fails over between them (see [[Subscription-and-Delivery]]). The mode is chosen on the **exit node** (see [[Tunnel-Modes]]); the same client works against any mode.

## The layers, outside-in

| Layer | What it does | Page |
|---|---|---|
| **Inbound** | Captures the device's traffic (full-tunnel on macOS/Windows/iOS/Android, or SOCKS5/HTTP proxy) | [[Inbounds-SOCKS5-HTTP-TUN]] |
| **Session** | Runs one or more transports, negotiates capabilities, fails over, keeps the link across reconnects | [[Subscription-and-Delivery]] |
| **Encryption** | AES-256-GCM against the shared secret, before any carrier sees a byte | [[Encryption-and-Context-Rotation]] |
| **Transport (carrier)** | Moves the encrypted bytes through an ordinary web service | [[What-is-a-Carrier]] · [[Native-vs-Script-Transports]] |
| **Striping** | Spreads one profile across several same-type carriers for throughput | [[Striping-and-Lanes]] |
| **Exit backend** | Puts the traffic on the internet (`l3`/`l4`/`stream`) | [[L3-and-L4-Backends]] · [[Run-without-a-VPS]] |

## Codecs and framing

Between the raw packets and a carrier sit the codec and framing: `batched.go` (coalescing + zstd) packs many packets into a frame, `framing.go` lays out that frame, `compressor.go` is the legacy per-packet LZ4 codec, and `encrypted.go` wraps the result in AES-256-GCM. `--codec=batched` is the modern path; see [[Wire-and-API-Versions]] for compatibility.

## Where it lives (code map)

- `main.go`, `conf.go`, `transport_spec.go`, `transport_factory.go` — CLI entry, `.conf` parsing, session bootstrap.
- `transport/` — the transport interface, `session.go`, `encrypted.go`, `batched.go`, and one directory per native carrier (`yandex/`, `oneme/`, `cupsonline/`, `mailru/`, `avito/`, `phpbox/`) plus `script/` (the JS engine — see [[Script-Host-API]]).
- `tunnel/` — the client tunnel (`tunnel.go`, gVisor), the iOS packet tunnel, the HTTP proxy, and the exit dispatcher `exit.go` → `proxy_exit.go` (l4) / `l3/` (l3).
- `netbind/` — keeps the core's own sockets off its own tunnel.
- `share/` — `openflux://` links and QR ([[Link-Format-Spec]]).
- `provision/` + `deploy/` — node provisioning and the PHP exit ([[Node-Provisioning]], [[Run-without-a-VPS]]).
- `mobile/`, `ios-app/` — the app bridges (gomobile / iOS C library) and the SwiftUI iOS client.

Full tree: [[Repo-Layout]].

> **Invariants — do not break**
> - The client emits **raw IP packets** into a transport; a transport carries opaque, already-encrypted bytes. Don't move plaintext or app-layer logic into a carrier.
> - `--mode` is an exit-node property; keep clients mode-agnostic.
> - This page is an **overview** — depth belongs on the linked pages. If it starts duplicating them, trim it.

**See also:** [[How-OpenFlux-Works]] · [[Subscription-and-Delivery]] · [[Encryption-and-Context-Rotation]] · [[Striping-and-Lanes]] · [[Tunnel-Modes]] · [[Inbounds-SOCKS5-HTTP-TUN]] · [[Repo-Layout]]
