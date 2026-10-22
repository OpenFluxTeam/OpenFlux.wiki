# Run without a VPS

**Run an exit node as a small PHP program on ordinary shared web hosting — no server to rent, no root, no long-running process.** This is OpenFlux's `stream` mode (historically "phpbox", now *OpenFlux-over-PHP*).

> **Status / Canonical location** — Core, `--mode=stream`. Exit code: `deploy/phpbox/` (the bundle, `lib/`, and one `…exit.php` per carrier). Client side: `transport/phpbox`. Provisioned from the app's node wizard or by uploading the bundle over FTP. Branch note: the live-tested path is plain (un-striped) cups/avito carriers — see *Invariants*.

---

## Why a PHP exit exists

A normal exit node needs a machine you control that runs a process and listens. Free/shared PHP hosting gives none of that: no shell, no daemon, no open port, and a hard per-request time cap. OpenFlux-over-PHP fits an exit into exactly what such hosting *does* allow — a PHP script answered over HTTPS — so a person with nothing but a free hosting account can still run their own exit.

## How it works (the stream mux)

PHP can't be a packet stack, so `stream` mode is a **circuit-level TCP mux**, not the L3/L4 packet tunnel:

- The client speaks a small framed protocol — `OPEN host:port` / `DATA` / `CLOSE` / `OPEN_OK` / `OPEN_ERR` — over two half-duplex HTTP channels (a long-poll GET that streams replies down, short POSTs that push data up), because PHP buffers the request body but streams the response.
- The exit script dials each destination with `fsockopen`, pumps bytes between it and the carrier, and never holds a socket across generations.
- It rides a **carrier** (not direct HTTP) so it works from a restricted client: the chain is `client → carrier room (cups.online / Mail.ru / avito / …) → PHP exit → internet`. The client and exit rendezvous inside the carrier; the client never contacts the host directly.

Because it is a TCP circuit mux, `stream` mode carries TCP only (mostly `:443`). In full-tunnel mode the client resolves names over TCP (DoH); SOCKS with `socks5h` lets the exit resolve.

## Generations and the per-request cap

The host kills the serving request at a CPU/wall cap (~60s CPU, ~140s wall on the reference host). The node survives by **handing over to a successor before it dies**: a running generation uses `fsockopen` to open its own URL, which starts the next generation, overlaps briefly, then drains and exits. Each hop is a **generation**; a healthy host self-sustains this way indefinitely with a single initial start.

## Self-revival through a screenshot service

> **The improvement this page exists to document.** On the strictest free hosts, the node can't even re-request itself: every page is gated by a JS/AES anti-bot that a plain `fsockopen`, curl, or cron cannot execute. When the self-spawn keeps failing, the node asks a **screenshot service** to revive it.

The mechanism:

1. A screenshot service renders a URL in a **real headless browser**. That browser *executes the host's anti-bot* — the thing curl/cron can't — and lands on the URL.
2. The node points one at its **own kick URL** (`?k=…&url=…&a=kick`). The service's browser passes the anti-bot, reaches `a=kick`, and that **starts the next generation** from the outside.
3. The node does this itself: after **3 consecutive self-spawn failures** the serving loop calls `fireRevive()`, which fires `a=revive` as a **separate, rate-limited request** (so the serving loop never blocks ~30s on the screenshot call). `a=revive` runs `PhpboxReviver::kick()` against the node's own kick URL.

So the exit keeps itself alive across generations **with no reachable client** — it works even when the only client is a phone on plain mobile data that can't reach the host at all.

- **Code:** `deploy/phpbox/lib/reviver.php` (`PhpboxReviver`, ported from the `enterno_shot.py` automator) + the `a=kick` / `a=revive` / `fireRevive()` wiring in `deploy/phpbox/lib/node.php`. Committed on `feature/striped-transport` (`69ebeef`).
- **Services:** pluggable list (`PhpboxReviver::SERVICES`); the first port is enterno.io, which self-bootstraps its CSRF token and consent, so nothing is hard-coded.
- **Proven:** phone (mobile data, over ADB) → cups.online → PHP exit on InfinityFree → open internet, the node self-reviving across generations unattended.

> **Invariants — do not break**
> - On a healthy host, `fsockopen` self-spawn alone sustains the node; the screenshot reviver is the **recovery path**, not the primary one. Keep call volume to a third-party service **reasonable** — it fires only after repeated self-spawn failure, rate-limited.
> - `fireRevive()` runs in its **own request**, never inside the serving loop (a screenshot call blocks ~30s).
> - The reviver points only at the node's **own** kick URL. It is a node reviving itself, for an account its operator controls.
> - `stream` mode is **TCP-only**. Don't assume UDP/QUIC works through it; full-tunnel needs DoH.
> - Ship the compatible pair: the deployed PHP exit and the shipped client must agree on striping. Today both are **plain** (un-striped) — see [[Source-of-Truth]] §4 before changing either.

**See also:** [[Exit-Node-Basics]] · [[Nodes-and-Channels]] · [[Carrier-cupsonline]] · [[Carrier-avito]] · [[Tunnel-Modes]] · [[Keys-and-Secrets]]
