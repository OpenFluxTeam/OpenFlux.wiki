# StreamNet and Fake DNS

**Stream mode still needs to look like a normal full-device tunnel to the OS, even though underneath it carries TCP streams, not IP packets. `StreamNet` is the shim that makes a packet device talk to the [[The-Stream-Mux-Protocol|stream mux]]; fake DNS is how it answers lookups without leaking a single query.**

> **Status / Canonical location** — Core **v0.15.1**. `tunnel/streamnet.go` (`StreamNet`, `StreamDialer`), `tunnel/fakedns.go` (`fakeDNS`). Used by the utun/Wintun clients and the mobile packet APIs in [[Run-without-a-VPS|stream mode]]; `mobile/stream.go` wires the mobile side.

---

## StreamNet: a packet device on top of streams

`StreamNet` is stream mode's full tunnel. The device's IP packets — from a TUN interface, an Android `VpnService`, or an iOS packet tunnel — go into a local **gVisor** stack that **terminates every TCP connection** and opens one [[The-Stream-Mux-Protocol|mux]] stream to the same destination at the exit.

Crucially, `StreamNet` **is a `transport.Transport`**: `Send(pkt)` is a packet from the device, `Receive(cb)` hands back the packets for it. So everything that already carries packets over a transport — the utun/Wintun clients, the mobile packet API — runs on it **unchanged**. Stream mode isn't a separate client; it's a different transport under the same client.

It is deliberately narrow:

- **TCP only, ports 80 and 443** (what the exit allows).
- **QUIC, other UDP, and IPv6 are dropped** — so browsers fall back to TCP over the tunnel instead of sending traffic the exit can't carry.

## Fake DNS: resolve nothing locally

A full tunnel has to answer the device's DNS queries, but stream mode carries **TCP only** — there's nothing to send a UDP DNS query over, and resolving locally would leak the name. So `fakeDNS`:

1. Answers each query itself with an address from **`198.18.0.0/16`** (reserved for benchmarking, never routed on the Internet), and **remembers which name** that fake address stands for.
2. When the device then opens a TCP connection to that fake address, `StreamNet` looks up the name and opens the mux stream to the exit **by name**.
3. The **exit** resolves the name, on its side of the Internet.

The result: **no DNS lookup ever leaves the device**, and the name is resolved where the traffic actually exits — the answer is the one the exit's network gives, which is exactly what you want from a tunnel.

> **Invariants — do not break**
> - `StreamNet` is a `transport.Transport` — keep it drop-in so the existing packet clients need no special-casing.
> - Fake addresses come from `198.18.0.0/16` (never-routed) and map 1:1 to names; the **exit** resolves, never the device.
> - TCP-only, 80/443; QUIC/other-UDP/IPv6 are dropped on purpose so apps fall back to TCP — don't "helpfully" forward them.
> - This path shares stream mode's v0 caveat: wrap it in the core's [[Encryption-and-Context-Rotation|encryption]] for sensitive use.

**See also:** [[The-Stream-Mux-Protocol]] · [[Run-without-a-VPS]] · [[Tunnel-Modes]] · [[Inbounds-SOCKS5-HTTP-TUN]] · [[Routing-and-Geosite]]
