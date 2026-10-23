# CLI Reference

**The `openflux` binary is one program that plays several roles — a client, an exit node, a benchmark endpoint — and also hosts a few standalone tools (link maker/parser, script inspector, node wizard). This page explains how an invocation is shaped; [[CLI-Flags]] is the flat flag table.**

> **Status / Canonical location** — Core, **v0.15.1**. The flags live in `core/main.go` (`expandShortFlags`, flag parsing, the standalone entry points). Prose sources in-repo: `core/docs/cli-reference.md`, `cli` story pages (`transports.md`, `sessions.md`, `links.md`, `logging.md`, `node-provisioning.md`, `scripted-transports.md`). `./openflux -h` prints the same table, grouped and with inline examples.

---

## The one binary, several roles

`--role` (`-r`) picks what the process is:

| Role | What it does |
|---|---|
| `client` *(default)* | Runs the tunnel on this machine: opens an inbound (TUN or SOCKS5), reaches the exit over one or more carriers. |
| `exit` | The far end: receives the tunnelled traffic and sends it to the internet. Needs a backend `--mode` (`l3` or `l4`). |
| `bench-send` / `bench-sink` | A measurement pair that pushes/absorbs bytes through a carrier — see [[Benchmarking-and-Measurement]]. |

A client and an exit that are meant to talk must agree on the carrier(s), the encryption key/context, and — if used — the session settings. A [[Links-and-QR|link]] carries all of that in one string.

## The three invocation shapes

1. **A normal run** — a `client` or `exit` with its inbound, mode, transport(s), key and URLs. This is everything in the [[CLI-Flags]] table.
2. **A standalone entry point** — checked *before* normal flag parsing, and mutually exclusive with a normal run:
   - `--node-wizard` — must be the **only** argument; speaks the JSON-over-stdio provisioning protocol instead of starting a tunnel ([[Node-Wizard-Protocol]]).
   - `--inspect-script` — must be the **first** argument, followed by its own `--data`/`--sig`/`--pubkey`; verifies and reads a downloaded [[Native-vs-Script-Transports|script transport]] and prints a JSON trust report.
   - `--parse-link` / `--make-link` — read or build an [[Link-Format-Spec|`openflux://` link]] as JSON (`-` = stdin).
   None of the normal flags apply in these invocations.
3. **A tunnel without a server** — a `client` with `--mode=stream` and a document carrier reaches an exit that runs as PHP on ordinary hosting, with no VPS at the far end ([[Run-without-a-VPS]]).

## The dials you set on a normal run

- **`--inbound` (`-i`)** — where local traffic enters: `tun` (whole-device, macOS/Windows) or `socks5` (per-app). See [[Inbounds-SOCKS5-HTTP-TUN]]. `--http-proxy` adds an HTTP/CONNECT proxy alongside.
- **`--mode` (`-m`)** — on an exit, the backend: `l3` (raw sockets, Linux+root) or `l4` (userspace, any OS); on a client, `stream` for the no-VPS path. See [[Tunnel-Modes]] and [[L3-and-L4-Backends]].
- **`--transport` (`-t`)** — which [[What-is-a-Carrier|carrier]] to ride. `direct` (a plain host:port link to the exit) and `script` (run a `.flux`/`.js` transport, with `--script-path`) are built in; every other id is a carrier provided by the transports project, which documents the id and its own `--<id>-*` flags. One `--transport`, or several at once with [[Subscription-and-Delivery|`--transports`]] and priorities.
- **`--codec` (`-c`)** — the on-the-wire framing: `batched` (default) or `legacy`. See [[Wire-and-API-Versions]].
- **`--encryption-key-file` / `--session-context`** — the shared AES-256-GCM secret and the KDF context that binds both ends. See [[Encryption-and-Context-Rotation]].
- **`--negotiate` / `--transports` / `--max-packet-size`** — the authenticated multi-transport [[Subscription-and-Delivery|session]].

## Deprecated flags

`--client`, `--exit-node`, `--tun`, `--socks5-mode`, `--legacy`, `--bench-send`, `--bench-sink` are kept for one release and mapped automatically to the new flags. Don't write new docs or scripts against them.

> **Invariants — do not break**
> - `--node-wizard` is the **only** argument when used; `--inspect-script` is the **first**. They are standalone entry points, not modifiers of a normal run.
> - A client and exit interoperate only when carriers, key/context and session settings all agree — the binary does not guess.
> - Carrier **ids** (the `--transport` values) are the transports project's to name and document; this page lists only the built-in `direct` and `script`. (See [[ADR-010]].)

**See also:** [[CLI-Flags]] · [[Logging-Levels]] · [[Link-Format-Spec]] · [[Environment-Variables]] · [[Tunnel-Modes]] · [[Subscription-and-Delivery]]
