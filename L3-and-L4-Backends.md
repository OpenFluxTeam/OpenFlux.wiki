# L3 and L4 Backends

**The two exit-node backends in the core, in detail: `l3` (raw packet forwarding, Linux + root, fastest) and `l4` (a userspace gVisor proxy, any OS, no root). The third mode, `stream`, is the PHP exit and has its own page.**

> **Status / Canonical location** — Released, core **v0.15.1**. Dispatcher: `tunnel/exit.go` (`NewExitNode`); `l4` is `tunnel/proxy_exit.go`, `l3` is `tunnel/l3/`. The user-facing comparison is [[Tunnel-Modes]]; this is the builder-altitude detail. Prose: `core/docs/architecture.md`.

---

## l3 — raw L3 (SNAT/DNAT)

The exit forwards IP packets directly: SNAT/DNAT on raw IPv4 via `SOCK_RAW` + conntrack, **no userspace TCP stack** in the path. Because there's a single end-to-end TCP connection (not a re-dialled one), it's the fastest backend.

- **Requires:** root / `CAP_NET_RAW`. **Linux only.**
- **Kernel RSTs.** The host kernel sees return packets for connections it never opened and emits TCP RSTs that tear the tunnel down. The node must drop its own self-generated RSTs — scoped to a dedicated egress IP is recommended:
  ```
  # assign a dedicated egress IP, run with --local-ip, then:
  sudo iptables -A OUTPUT -p tcp --tcp-flags RST RST -s <egress-ip> -j DROP
  # host-wide fallback (drops ALL outbound RST; makes closed ports look filtered):
  sudo iptables -A OUTPUT -p tcp --tcp-flags RST RST -j DROP
  ```
  Client-originated RSTs are forwarded normally — the rule targets only RSTs the exit kernel generates itself.
- **UDP (IPv4 only).** A kernel-selected source port is reserved per remote endpoint using a real UDP socket and the client's port is restored on return (avoids taking host-app ports and spurious ICMP port-unreachable). At most **256 mappings**; idle expiry **2 min** (15 s for DNS).
- **Fragmentation / ICMP.** IPv4 fragments are reassembled with a 30 s lifetime, 64 incomplete datagrams, 128 fragments/datagram, 4 MiB/direction budget; overlaps and malformed fragments are discarded. Checksum-validated ICMP errors are relayed for live TCP/UDP NAT flows (redirects and echo are not). Egress `EMSGSIZE` produces ICMP fragmentation-needed with the kernel route MTU; non-DF packets may be fragmented. This is **ICMP-based PMTU feedback, not active DPLPMTUD** — ICMP-filtering networks can still black-hole large DF packets, so real-network testing stays necessary.

## l4 — gVisor proxy (alias `proxy`)

A userspace gVisor stack terminates TCP/UDP on the exit, then dials the real server and relays between the two.

- **Requires:** nothing. **Linux, macOS, Windows.**
- **Cost:** TCP is terminated twice (client → gVisor on the exit → real server), so it's slower than `l3`.
- `proxy` is a **deprecated alias** for the same backend; `l4` is the canonical name.

## Choosing

- Linux + root → `l3`.
- Anything without root (macOS, Windows, restricted Linux) → `l4`.
- Windows `l3` via a lightweight QEMU VM is **planned, not built**; the `tunnel/windivert/` package exists but isn't wired to the L3 forwarder yet. Use `l4` on Windows today. A native macOS L3 exit is not implemented.

## Packet size

The negotiated ceiling (`--max-packet-size=1280..65000`, default 65000) caps the complete IPv4 packet and is applied by the gVisor link; the macOS TUN client stays at 1280. The negotiated ceiling is distinct from the real Internet MTU.

> **Invariants — do not break**
> - `l3` is Linux + root only; it is incomplete without dropping the exit kernel's self-generated RSTs.
> - `l4` and `proxy` are the **same** backend; don't resurrect `proxy` as a separate path.
> - l3 UDP limits (256 mappings, IPv4-only, port preservation caveats) are deliberate; don't document l3 UDP as a full datagram transport.
> - PMTU handling is ICMP-feedback-based, not active probing — keep real-network testing in any throughput claim.

**See also:** [[Tunnel-Modes]] · [[Architecture-Overview]] · [[Run-an-Exit]] · [[Inbounds-SOCKS5-HTTP-TUN]] · [[Run-without-a-VPS]]
