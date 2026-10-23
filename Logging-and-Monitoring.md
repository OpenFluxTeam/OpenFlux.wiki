# Logging and Monitoring

**How to see what a node is doing and catch trouble early — without leaking secrets. The levels are the same `-d`/`-dd`/`-ddd` as everywhere; the thing to watch is whether the peer is actually *heard*, not just whether a carrier is attached.**

> **Status / Canonical location** — Core **v0.15.1**. Levels: [[Logging-Levels]]. Node runs under systemd (journal) or, for the no-VPS exit, the browser status page. Health signals come from `TransportStats` ([[Backpressure]]) and the "working = peer heard" rule ([[Recovery]]).

---

## Reading a node's logs

- Under **systemd**, the node logs to the journal: `journalctl -u 'openflux-node*' -f` follows all channels; each [[Nodes-and-Channels|channel]] is its own unit.
- **Levels:** `-dd` is the useful operational level for a node (sessions, carriers, handshakes, control, errors) without per-packet noise; `-d` adds a line per packet; `-ddd` adds hexdumps. Keep **`--sensitive` off** on a node — it unlocks key material and token/cookie plaintext, which must never land in a server log ([[Logging-Levels]]).
- The **no-VPS PHP exit** has its own status page: live state (running / run number / time left / streams / bytes), a debug log, Start/Stop, and a link box. Destinations are masked (`*:443`) there unless `&sensitive=1` ([[Run-without-a-VPS]]).

## What to watch

| Signal | Healthy | Trouble |
|---|---|---|
| **Carrier "working"** | the peer is heard (quiet ones are pinged) | attached but silent → a [[Recovery|stall]] |
| **queue-wait / inner-retry** (in `TransportStats`, reported with TCP retransmits once per 30 s) | near zero | rising with flat throughput → the carrier is throttling/flapping ([[Backpressure]]) |
| **Reconnect rate** | occasional | constant reconnits with no data → stale-auth stall; the detector should force a refresh |
| **Channel up** | stays up across an update | down after `update` → the node updater rolls back ([[Node-Updates-and-Hot-Swap]]) |

The golden rule from [[Recovery]]: a carrier that is **attached but not heard** is the dangerous state — monitoring exists mainly to catch that, because no connection-level error reveals it.

## Cookie store under a hardened unit

A node that solves a login/prompt persists cookies in `--cookie-store`. Under systemd with `ProtectSystem=strict`, point it at a **writable** directory or the node re-solves the same prompt on every restart ([[Keys-and-Secrets]], [[Sign-in-and-Capture]]).

## Measuring, not guessing

To claim a throughput, measure **delivered** bytes on **incompressible** data, client and exit on **different machines** — never a sender-side or loopback number ([[Benchmarking-and-Measurement]]).

> **Invariants — do not break**
> - **`--sensitive` stays off on a node.** Keys and token/cookie plaintext never belong in a server log; the PHP page masks destinations unless explicitly unmasked.
> - Monitor **"peer heard,"** not just "attached" — the silent stall is the failure that matters.
> - Backpressure counters report at the **30 s tick**, not per packet — don't add per-packet logging to "monitor" harder.
> - A quoted speed is **delivered / incompressible / client≠exit**, or it isn't quoted.

**See also:** [[Logging-Levels]] · [[Recovery]] · [[Backpressure]] · [[Benchmarking-and-Measurement]] · [[Keys-and-Secrets]] · [[Server-Recipes]]
