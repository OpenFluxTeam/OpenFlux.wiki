# The Stream-Mux Protocol

**In stream mode there are no IP packets on the wire — there are TCP streams. The stream mux carries many logical TCP connections over one carrier, opening each destination by name at the exit. It's what lets an exit be a tiny PHP program with no inbound port.**

> **Status / Canonical location** — Core **v0.15.1**. Client mux: `transport/phpbox/mux.go` (`Mux`, `Carrier`). PHP exit side: `deploy/phpbox/lib/mux.php`. Related demuxers: `transport/framedemux.go`, `transport/portdemux.go`. Concept doc: `core/docs/phpbox.md`; the deep reference is `deploy/phpbox/README.md`. Used by [[Run-without-a-VPS]] and [[StreamNet-and-Fake-DNS]].

---

## Streams over any carrier

The mux rides on a **`Carrier`** — a bidirectional byte-stream with just `Start`/`Stop`/`Send`/`Receive` (a subset of the [[What-is-a-Carrier|transport]] interface). So the carrier can be any OpenFlux transport as-is, a direct two-channel HTTP link, or a test pipe. The carrier need **not** preserve message boundaries: the mux frames its own messages.

`Mux.Dial` returns a `net.Conn` per logical stream. This is the **client** role; the other end is the PHP exit (`deploy/phpbox`) or a Go stream exit used for interop tests.

## The frame protocol

A small `OPEN` / `OPEN_OK` / `DATA` / `CLOSE` protocol, with `ACK` for flow control:

| Frame | Direction | Meaning |
|---|---|---|
| `OPEN <stream> <host>:<port>` | client → exit | open a new logical stream to a destination (opened **by name** at the exit) |
| `OPEN_OK <stream>` | exit → client | the destination connection is up |
| `DATA <stream> <bytes>` | both | payload for a stream (no message-boundary meaning) |
| `ACK <stream> …` | both | flow-control acknowledgement — bounds how much unacked data a stream may have in flight |
| `CLOSE <stream>` | both | tear the stream down |

Each stream has an id; many run concurrently over the one carrier. Destinations are opened by **name** at the exit (the client never resolves them — see [[StreamNet-and-Fake-DNS]]). The protocol is TCP-only and, at the exit, limited to ports **80 and 443**.

## Keeping the tunnel alive across host limits

The PHP exit runs under hosts that grant a request only a few minutes. **Chain mode** (`&chain=1`, on by default) has a node start its **successor** before its own time limit ends, handing over so the tunnel survives indefinitely across short-lived PHP runs. A heartbeat + lock means a second open (or a pinger) **attaches to the already-running node** instead of starting a duplicate. Full detail lives in `deploy/phpbox/README.md`.

## What it is for (and isn't)

Stream mode suits **reconnect-tolerant, mostly-`:443`** traffic (short HTTPS, messenger protocols). It is **not** a general full-tunnel VPN exit: it's TCP-only, and in v0 the client↔PHP frames carry **no encryption of their own** — the hosting and anything on-path see destinations and traffic shape (the app's own TLS still protects content). Wrap the carrier with the core's [[Encryption-and-Context-Rotation|encryption]] before relying on it for anything sensitive.

> **Invariants — do not break**
> - The mux **frames its own messages** — never assume the carrier preserves boundaries, and never bypass the frame protocol.
> - Destinations are opened **by name at the exit**; the client does not resolve them.
> - `ACK`-based flow control bounds in-flight data per stream — keep it, or a fast stream starves the carrier.
> - v0 stream frames are **unencrypted**; the UI and docs must say so, and sensitive use wraps the core's encryption.
> - Chain-mode handover + the heartbeat/lock are what keep one (and only one) node alive across host limits — don't let a second node start in parallel.

**See also:** [[Run-without-a-VPS]] · [[StreamNet-and-Fake-DNS]] · [[Tunnel-Modes]] · [[What-is-a-Carrier]] · [[Node-Wizard-Protocol]]
