# Client and Exit Node

**Every OpenFlux connection has exactly two ends: the device you use (the client) and the server that puts your traffic on the internet (the exit node). Everything else is the pipe between them.**

> **Status / Canonical location** — Released. Both ends are the same binary (`OpenFluxTeam/OpenFlux`, core **v0.15.1**) run in different roles: `--role=client` (the default, and what the apps embed) and `--role=exit`. Client platform glue lives in `tunnel/` and `netbind/`; the exit dispatcher is `tunnel/exit.go`. Terms are pinned in [[Glossary]].

---

## The two ends

```
   your device                     the pipe                      a server you or a
   = the CLIENT                = a CARRIER                        friend runs = the EXIT NODE
   apps' traffic   ───────▶   (board/doc/call/chat)   ───────▶   traffic leaves here  ───▶  internet
                   ◀───────    carries bytes both ways  ◀───────
```

A **client never reaches the internet on its own** — it reaches it *through* an exit node. The exit node is where traffic actually leaves the tunnel.

> «exit», «node», and «exit node» are the **same end**, not two hops. "exit" is the CLI role; "node" is that end seen as something you deploy and manage; **node = channel** (one provisioned exit), and one server can run several. See [[Nodes-and-Channels]].

## The client

The client takes traffic from your ordinary apps and feeds it into a carrier. How it captures that traffic depends on the platform — the **inbound**:

| Platform | Inbound | What it does |
|---|---|---|
| macOS | `--inbound=tun` (default) | A `utun` interface; it installs bypass routes for its own sockets, then takes the default route — a full-device tunnel. |
| Windows | `--inbound=tun` | A Wintun adapter (needs Administrator + `wintun.dll` beside the binary); same full-tunnel behaviour. |
| Linux / others | `--inbound=socks5` (default) | A SOCKS5 server on `127.0.0.1:1080`; point a browser or app at it. `--http-proxy=<addr>` adds a plain HTTP/CONNECT proxy through the same tunnel. |
| iOS | packet tunnel | `NEPacketTunnelProvider`, pure L3 forwarding. |
| Android | VPN service | The system VPN, with the app itself excluded from its own tunnel. |

**Keeping the carrier off its own tunnel.** The client's *own* connections — to the carrier service, to a direct exit — must not loop back into the tunnel it just created. Each platform has a mechanism for this: `netbind/` binds every outbound socket to the real default-route interface on Windows (`IP_UNICAST_IF`); macOS installs bypass routes; Android excludes its own UID; iOS relies on the extension sandbox. See [[Inbounds-SOCKS5-HTTP-TUN]].

## The exit node

The exit node runs the same binary with `--role=exit` and a backend chosen with `--mode` (see [[Tunnel-Modes]]). It reads the bytes back out of the carrier, sends them to wherever they were addressed, and returns the replies the same way. What it needs from the host depends on the mode: `l3` needs root on Linux; `l4` needs nothing; `stream` needs only PHP hosting.

Running one is its own topic — see [[Exit-Node-Basics]] and [[Run-an-Exit]].

## Why "same binary, two roles" matters

There is **one** codebase for both ends. A client built from a given core version speaks the same wire as an exit from a compatible version; compatibility is governed by the wire/API versions, not by which role the binary plays. This is why a profile [[Links-and-QR|link]] carries the exit's address and secret but says nothing about the exit's mode — the client doesn't need to.

> **Invariants — do not break**
> - The path is **client ↔ exit node**. Never model «exit» and «node» as two separate network hops.
> - A client **must not** reach the internet except through an exit node; the direct-to-internet path is the exit's job alone.
> - The client's connections to the carrier must never loop into its own tunnel — every platform keeps that guarantee through `netbind`/route-bypass/UID-exclude/sandbox. Don't add a code path that bypasses it.
> - One binary, two roles. Don't fork client-only or exit-only builds that could drift in wire format.

**See also:** [[How-OpenFlux-Works]] · [[Glossary]] · [[Tunnel-Modes]] · [[Nodes-and-Channels]] · [[Exit-Node-Basics]] · [[Inbounds-SOCKS5-HTTP-TUN]] · [[What-is-a-Carrier]]
