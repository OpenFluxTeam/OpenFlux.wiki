# Inbounds: SOCKS5, HTTP, TUN

**How the client captures traffic from your apps before it enters the tunnel — a full-device interface on some platforms, a local proxy on others.**

> **Status / Canonical location** — Released, core **v0.15.1**. Code: `tunnel/tunnel.go` + `tun_darwin.go` / `tun_windows.go` (TUN), `socks5/` (SOCKS5), `tunnel/httpproxy.go` (HTTP), `tunnel/packettunnel.go` (iOS), and `netbind/` (keeps the core's own sockets off its tunnel). Selected with `--inbound`. Prose: `core/docs/architecture.md`.

---

## The inbounds

| `--inbound` | Platform | What you get |
|---|---|---|
| `tun` | macOS (default) | A `utun` interface: the client installs bypass routes for its own sockets, then takes the default route — the whole device goes through the tunnel. |
| `tun` | Windows | A **Wintun** adapter (needs Administrator and `wintun.dll` beside the binary). Same full-tunnel behaviour as macOS. |
| `socks5` | non-macOS (default) | A SOCKS5 server on `127.0.0.1:1080`. Point a browser or app at it. UDP-capable apps may use `UDP ASSOCIATE`. |
| (packet tunnel) | iOS | `NEPacketTunnelProvider`, pure L3 forwarding. |
| (VPN service) | Android | The system VPN, with the app itself excluded from its own tunnel. |

`--http-proxy=<addr>` additionally serves a plain HTTP proxy (CONNECT and plain requests) through the same tunnel, alongside SOCKS5.

## Full-tunnel vs proxy

- **TUN / packet tunnel / VPN** are *full-device*: every app's traffic is captured, with no per-app configuration. This is the default on macOS, Windows, iOS, and Android.
- **SOCKS5 / HTTP proxy** are *opt-in per app*: only the apps you point at `127.0.0.1:1080` (or the HTTP proxy address) use the tunnel. This is the default where a full-device interface isn't the norm (Linux and other non-macOS CLI use).

## Keeping the carrier off its own tunnel

The client's **own** connections — to the carrier service, to a `direct` exit — must not loop back into the tunnel it just created, or it would deadlock. Each platform enforces this:

- **Windows:** `netbind/` binds every outbound socket to the interface that currently carries the default route (`IP_UNICAST_IF`).
- **macOS:** the client installs bypass routes for its own sockets before taking the default route; the routes live only as long as the interface.
- **Android:** the app's own UID is excluded from its VPN.
- **iOS:** the extension sandbox keeps the provider's own traffic out.

On Windows the client also routes IPv6 into the adapter and drops it, so programs fall back to IPv4 (the tunnel is IPv4 for UDP today — see [[L3-and-L4-Backends]]).

## UDP note

Most document/WebSocket carriers are reliable and ordered; UDP works over them, but packet loss in the carrier can cause head-of-line blocking — it is not equivalent to a native datagram transport. iOS keeps a TCP fallback for non-DNS UDP unless the app calls `OpenFluxTunSetUDPEnabled(1)` for a known UDP-capable exit (reset to `0` when switching to an older exit).

> **Invariants — do not break**
> - The client's own sockets must **never** loop into its own tunnel — every platform keeps that guarantee (`netbind` / bypass routes / UID-exclude / sandbox). Don't add a path that bypasses it.
> - TUN inbounds take the default route and must restore it on exit; leftover routes strand the machine (`scripts/cleanup-utun.sh` on macOS).
> - SOCKS5/HTTP are per-app opt-in; full-tunnel inbounds are device-wide — don't conflate them in docs or UI.

**See also:** [[Client-and-Exit-Node]] · [[Architecture-Overview]] · [[Tunnel-Modes]] · [[L3-and-L4-Backends]] · [[CLI-Flags]]
