# Tunnel Modes

**The mode decides how an exit node puts your traffic onto the open internet — chosen once, on the node, not on your device.** There are three: `l3`, `l4`, and `stream`.

> **Status / Canonical location** — Released. The two core backends (`l3`, `l4`) are in `OpenFluxTeam/OpenFlux` (core **v0.15.1**), dispatched by `tunnel/exit.go`; `stream` is the no-VPS PHP exit (`deploy/phpbox/`, client side `transport/phpbox/`). A client works against **any** mode unchanged — the mode is a property of the exit node. Canonical reference: `core/docs/architecture.md`.

---

## The one rule first

`--mode` is set on the **exit node** when it starts. The **client never chooses a mode** and never needs to know which one a node runs — the same profile and the same [[Links-and-QR|link]] work against an `l3`, an `l4`, or a `stream` exit. If you are only connecting a device, you can ignore this page; it matters when you **run a node** (see [[Run-an-Exit]]).

## The three modes

| Mode | How traffic leaves | Needs | Platforms | Speed |
|---|---|---|---|---|
| **l3** | Raw packet forwarding — SNAT/DNAT on raw IPv4 (`SOCK_RAW` + conntrack), no userspace TCP stack. A full network-layer tunnel. | root / `CAP_NET_RAW` | **Linux only** | Fastest — one end-to-end TCP connection |
| **l4** (alias `proxy`) | A gVisor userspace network stack terminates the connection on the exit and re-dials the real server. | nothing | Linux, macOS, Windows | Slower — TCP is terminated twice |
| **stream** | The exit is a small **PHP program on ordinary web hosting** — there is no server to rent. | a PHP host | anywhere PHP runs | Carrier-bound; see [[Run-without-a-VPS]] |

### l3 — raw packet forwarding
The exit forwards IP packets directly with SNAT/DNAT and connection tracking. Because there is no second TCP stack in the path, it is the fastest backend, but it needs raw-socket privileges and is **Linux-only** today.

One operational detail: in `l3` the host kernel sees return packets for connections it never opened and emits TCP RSTs that would tear the tunnel down. The node must drop those — scoped to a dedicated egress IP is the recommended form:

```
# assign a dedicated egress IP, run with --local-ip, then:
sudo iptables -A OUTPUT -p tcp --tcp-flags RST RST -s <egress-ip> -j DROP
```

Client-originated RSTs are forwarded normally; the rule targets only RSTs the exit kernel generates itself. Full detail in [[L3-and-L4-Backends]].

### l4 — gVisor proxy
The exit runs a userspace gVisor stack: it accepts the client's connection, then opens a fresh connection to the real destination and relays between the two. No special privileges, works on every OS — at the cost of terminating TCP twice (client → gVisor on the exit → real server). `proxy` is a **deprecated alias**; `l4` is the canonical name.

### stream — the no-VPS exit
`stream` is for people who don't want to rent a server. The exit is a PHP script uploaded to ordinary shared hosting; the client talks to it over the same carrier machinery. Throughput is bound by the hosting and the carrier, and the deployment has its own lifecycle (generations, handover, self-revival). This mode has a page of its own: [[Run-without-a-VPS]].

## Choosing a mode (for a node operator)

- **Linux box with root →** `l3` (fastest).
- **Any host without root (macOS, Windows, a restricted Linux) →** `l4`.
- **No server at all →** `stream` on PHP hosting.
- Windows `l3` is planned via a lightweight VM but **not wired yet**; use `l4` there today.

## What this is *not*

The mode is **not** the carrier. The carrier (board, document, call, chat — see [[What-is-a-Carrier]]) is how bytes travel between client and exit; the mode is what the exit does with them **after** they arrive. A single node runs one mode but can offer many carriers.

> **Invariants — do not break**
> - **`--mode` is an exit-node property.** Never add a client-side mode switch or imply the client picks `l3`/`l4`/`stream`; the same client must work against any of them.
> - `l4` and `proxy` select the **same** backend; `l4` is the name going forward. Don't reintroduce `proxy` as a separate thing.
> - `l3` requires the exit kernel's self-generated RSTs to be dropped; don't document `l3` without that step.
> - `stream` is a real third mode (the PHP exit), not a variant of `l4` — keep it distinct.

**See also:** [[How-OpenFlux-Works]] · [[Client-and-Exit-Node]] · [[L3-and-L4-Backends]] · [[Run-an-Exit]] · [[Run-without-a-VPS]] · [[Inbounds-SOCKS5-HTTP-TUN]]
