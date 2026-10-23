# CLI Flags

**The flat lookup table for every `openflux` flag. For how an invocation is shaped and which flags go together, read [[CLI-Reference]] first.**

> **Status / Canonical location** — Core, **v0.15.1**, `core/main.go` + `core/docs/cli-reference.md`. `./openflux -h` prints the same list grouped with examples. Where a flag's value is a **carrier id** or a carrier's own flag, the id and that flag are documented by the carrier in the transports project, not here ([[ADR-010]]).

---

## Core flags

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--role` | `-r` | `client` | `client` \| `exit` \| `bench-send` \| `bench-sink` |
| `--inbound` | `-i` | *(platform)* | `tun` (macOS/Windows via Wintun) \| `socks5` |
| `--transport` | `-t` | *(a bundled document carrier)* | `direct` \| `script` \| *a carrier id from the transports project* |
| `--mode` | `-m` | `l3` | exit: `l3` \| `l4`; client: `stream` (no-VPS exit, with a document carrier + `--inbound=tun` — see [[Run-without-a-VPS]]) |
| `--codec` | `-c` | `batched` | `batched` \| `legacy` |
| `--url` | `-u` | `http://#` | the carrier target (e.g. a document/room URL) |
| `--socks5` | `-s` | `:1080` | SOCKS5 listen address |
| `--http-proxy` | | | also serve an HTTP proxy (CONNECT + plain) on this address |
| `--local-ip` | `-l` | *(auto)* | egress IP for `l3` SNAT / RST filter |
| `--debug` | `-d`,`-dd`,`-ddd` | `0` | `1` one line per packet; `2` + operational logs; `3` + hexdumps — see [[Logging-Levels]] |
| `--sensitive` | | `false` | also log key material and, with `-ddd`, plaintext frames (cookies, tokens) |
| `--encryption-key-file` | | | AES-256-GCM shared-secret file |
| `--session-context` | | *(derived)* | KDF context; default `--url`, else the top-priority transport URL, else `http://#` |
| `--negotiate` | | `false` | run an authenticated session (both peers must set it) |
| `--max-packet-size` | | `65000` | largest IPv4 packet in a session (`1280..65000`) |
| `--transports` | | | session transports with priorities, e.g. `direct:100,<id>:50` |
| `--config` | | | `.conf` file; explicit flags override it |
| `--cookie-store` | | `./cookies-<transport>.json` | cookie jar file |
| `--ipc-socket` | | | Unix socket for the app (prompt requests, cookies) — see [[Transport-Manager-and-Control]] |

## `direct` transport

| Flag | Description |
|------|-------------|
| `--direct-dial` | exit address the client dials (client side) |
| `--direct-listen` | listen address (exit side) |

## Script transports

| Flag | Description |
|------|-------------|
| `--script-path` | path to `<name>.flux` or `<name>.js` (a bare `.js` needs `<name>.js.sig` beside it); also used with `--transport=script` |
| `--script-pubkey` | author's ed25519 public key (hex) |
| `--script-name` | carrier name (default: the name the script's own `info()` reports) |

## Per-carrier flags *(pattern)*

A carrier that needs a target URL, a saved login, or account credentials exposes its own flags, named after its id:

- `--<id>-url` — that carrier's document/room URL inside a session (one per carrier type in use);
- `--<id>-cookies-file` — a Netscape `cookies.txt` with a login, for carriers that need one;
- `--<id>-token` / `--<id>-uid` — account credentials for a carrier whose access belongs to one account.

The exact id and which of these a carrier takes are documented with that carrier in the transports project.

## Links & sharing

| Flag | Description |
|------|-------------|
| `--share` | exit: print an `openflux://` link and QR for clients ([[Links-and-QR]]) |
| `--share-host` | exit: the address clients dial for `direct` in that link (default: first public IPv4) |
| `--parse-link <link\|->` | read a link → `{"config","context"}` or `{"error","code","param"}` JSON |
| `--make-link <json\|->` | build a link for a share config → `{"link","config","context"}` or the error |

## Standalone entry points

| Flag | Description |
|------|-------------|
| `--node-wizard` | **sole** argument: run the JSON-over-stdio provisioning protocol ([[Node-Wizard-Protocol]]) |
| `--inspect-script` | **first** argument, then `--data=<path> [--sig=<path>] [--pubkey=<hex>]`: verify + read a script transport, print a JSON trust report |

## Benchmark

| Flag | Description |
|------|-------------|
| `--bench-bytes` | MB to push (`--role=bench-send`) |
| `--bench-compressible` | use a compressible payload — off by default; real tests use **incompressible** data ([[Benchmarking-and-Measurement]]) |

## Deprecated (one release, auto-mapped)

`--client`, `--exit-node`, `--tun`, `--socks5-mode`, `--legacy`, `--bench-send`, `--bench-sink`.

> **Invariants — do not break**
> - This table is the CLI's surface; keep it equal to `./openflux -h`. If a flag changes, change both.
> - **No carrier id or carrier-specific flag is spelled out here** — only the built-in `direct`/`script` and the `--<id>-*` *pattern*. The ids belong to the transports project ([[ADR-010]]).
> - `--sensitive` output contains secrets; the table says so and so must every example.

**See also:** [[CLI-Reference]] · [[Logging-Levels]] · [[Link-Format-Spec]] · [[Environment-Variables]] · [[App-Ids-and-Sign-in]]
