# Repo Layout

**What lives inside each OpenFlux repository, and where in the tree — so you find the right file instead of grepping blind or recreating one that already exists.**

> **Status / Canonical location** — Structural map, core **v0.15.1**. For *which* repo/branch is canonical and the fork/worktree topology, see [[Source-of-Truth]] (this page is the file-tree complement, not a second ownership map). In-core tree: `core/docs/architecture.md`.

---

## The five repositories

| Repo | Language | Holds |
|---|---|---|
| `OpenFlux` (core) | Go | the tunnel, native transports, the script host (goja), the CLI, the link format, the exit/node, and the iOS app under `ios-app/` |
| `OpenFluxClientShared` | Kotlin Multiplatform | setup pages, link parsing, the model every app shares |
| `OpenFluxAndroid` | Kotlin | the Android app (+ `shared` submodule) |
| `OpenFluxDesktop` | Kotlin/Compose | the Desktop app for macOS/Windows/Linux (+ `shared` submodule) |
| `OpenFluxTransports` | JavaScript | standalone script transports, one directory per carrier → signed `.flux` |

Canonical home is `OpenFluxTeam/*`; see [[Source-of-Truth]]. The iOS app is **inside** the core (`ios-app/`), not a separate repo.

## Inside the core (`OpenFlux`)

```
main.go                      CLI entry (client / exit / benches)
conf.go                      .conf parser
transport_spec.go            --transports parsing, session bootstrap
transport_factory.go         builds a transport from its type
share_cli.go                 --share / --parse-link / --make-link
script_cli.go                --inspect-script
node_wizard*.go              --node-wizard JSON-over-stdio protocol

transport/                   the carriers and the session layer
  transport.go               the Transport interface
  session.go                 negotiated multi-transport session
  encrypted.go               AES-256-GCM wrapper
  batched.go / framing.go    coalescing codec + wire framing
  compressor.go              legacy per-packet LZ4 codec
  cookies*.go                cookie exchange and persistence
  control/ manager/ ipc/     control envelope · per-session state · app↔core IPC
  registry/                  type registry + striping groups (group.go)
  yandex/ oneme/ cupsonline/ mailru/ avito/   native carriers
  phpbox/                    client side of the no-VPS PHP exit
  script/                    the JS/goja script host — see Script-Host-API
    cmd/scriptsign|scripttest|scriptbundle    dev tools
    js/                      vendored, pinned, signed .flux copies (outputs — see ADR-002)

tunnel/                      client tunnel + exit backends
  tunnel.go endpoint.go      gVisor client tunnel / virtual NIC
  packettunnel.go            iOS packet tunnel
  httpproxy.go               HTTP proxy over a tunnel stack
  exit.go                    NewExitNode dispatcher (l3 / l4)
  proxy_exit.go              l4 exit (gVisor + net.Dial)
  l3/                        l3 exit: SNAT/DNAT, conntrack, fragmentation, ICMP
  windivert/                 Windows backend (present, not wired to l3 yet)

netbind/                     keeps the core's own sockets off its tunnel
socks5/                      SOCKS5 server (client fallback)
share/                       openflux:// links and QR
provision/                   SSH node-provisioning backend
  phphost/                   no-VPS deployment over FTP
deploy/
  node-install.sh            the VDS installer the SSH wizard runs (hash-pinned)
  phpbox/                    the no-VPS PHP exit's PHP sources
network/ utils/              checksums/packet parsing · logging
ios-app/                     SwiftUI iOS client (XcodeGen)
mobile/                      app bridge: gomobile (Android) + iOS C library
```

A script transport's **source** does not live here — only vendored, pinned, signed copies in `transport/script/js/` (outputs of the sync step). Edit carriers in `OpenFluxTransports` ([[ADR-002]]).

## Inside the apps and shared

- `OpenFluxClientShared` — the KMP code the apps build on (`model/`, setup pages, link parsing). An app pins it as a `shared` submodule ([[Shared-Client-and-Submodules]]).
- `OpenFluxAndroid` / `OpenFluxDesktop` — platform UI + glue; shared logic belongs in ClientShared, not duplicated per app.
- `OpenFluxTransports` — one directory per carrier, the wizard kit under `lib/`, built into signed `.flux` ([[Signing-and-Packaging-flux]]).

> **Invariants — do not break**
> - `transport/script/js/` holds **outputs** (pinned, signed) — never hand-edit them; edit carriers in `OpenFluxTransports` ([[ADR-002]]).
> - Shared app logic lives in `OpenFluxClientShared`, not copied into each app repo.
> - This map is only useful while **true** — update it in the same change that moves things.

**See also:** [[Source-of-Truth]] · [[Architecture-Overview]] · [[Shared-Client-and-Submodules]] · [[ADR-002]] · [[Script-Host-API]] · [[Signing-and-Packaging-flux]]
