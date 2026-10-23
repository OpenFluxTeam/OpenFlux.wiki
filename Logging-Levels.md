# Logging Levels

**One knob — `-d` / `-dd` / `-ddd` — turns the log from one line per packet up to full hexdumps. Secrets stay out unless you add `--sensitive` on purpose.**

> **Status / Canonical location** — Core, **v0.15.1**. `--debug` and `--sensitive` are expanded by `expandShortFlags` in `core/main.go` before flag parsing. Prose: `core/docs/logging.md`. This is the project's agreed logging spec — match it in every component.

---

## The levels

| Flag | Shows |
|------|-------|
| `-d` (`--debug=1`) | **one line per IPv4 packet**: `-> 52 bytes - UDP 10.10.10.2:53000 -> 8.8.8.8:53 ...` |
| `-dd` (`--debug=2`) | **plus operational logs**: sessions, carriers, handshakes, crypto, control, errors |
| `-ddd` (`--debug=3`) | **plus hexdumps** of packets and ciphertext |
| `--sensitive` (alias `--sensetive`) | **also** key material and, with `-ddd`, plaintext frames — cookie jars, tokens. Off by default. |

`-d`/`-dd`/`-ddd` are shorthand for `--debug=1|2|3`; `-dddd` and beyond clamp to `3`; a bare `--debug` with no value means `1`. Because expansion happens before flag parsing, `-d --role=exit` and `--debug=1 --role=exit` are the same — but a single-dash **long** flag that merely starts with `d` (e.g. `-direct-listen=:9000`) is left alone.

## The same levels in stream mode

The no-VPS PHP exit (`--mode=stream`, see [[Run-without-a-VPS]]) logs the same way, framed around **mux frames** instead of IP packets:

- `-d` — one line per mux frame: `[STREAM] -> 526 bytes - stream 7 DATA`, `OPEN host:443`, `<- ... OPEN_OK`;
- `-dd` — adds the operational lines (streams opening/closing, a busy carrier);
- `-ddd` — hexdumps `DATA` payloads.

On the PHP side, the exit's own status page keeps an `info`/`debug` log on the host; destination hosts are hidden there (`*:443`) unless `&sensitive=1` is set on that page.

## Why `--sensitive` is separate

`-dd`/`-ddd` already cover sessions, handshakes and control traffic in enough detail to debug most problems. `--sensitive` is a deliberate opt-in on top of that, because what it unlocks — encryption key material, and at `-ddd` the plaintext of frames that carry cookie jars and auth tokens — are **secrets, not verbose diagnostics**. Leave it off unless you are specifically debugging a login/cookie exchange or a key-derivation mismatch, and never paste `--sensitive` output anywhere public.

## Cookie persistence (related)

Cookies obtained during a login/prompt solve persist in `--cookie-store` (default `./cookies-<transport>.json`) and are reused after restarts. Under systemd with `ProtectSystem=strict`, point `--cookie-store` at a writable directory, or the exit re-solves the same prompt on every restart. See [[Sign-in-and-Capture]].

> **Invariants — do not break**
> - **Secrets never appear below `--sensitive`.** Keys and token/cookie plaintext are gated behind that explicit flag at `-ddd`; don't leak them into `-dd` or an unguarded log.
> - Destination hosts are masked (`*:443`) on the PHP status log unless `&sensitive=1`; keep that default.
> - `-d/-dd/-ddd` mean exactly packet / +operational / +hexdump across **every** component (CLI, apps, stream mode). Don't redefine a level locally.

**See also:** [[CLI-Flags]] · [[Sign-in-and-Capture]] · [[Run-without-a-VPS]] · [[Benchmarking-and-Measurement]] · [[Environment-Variables]]
