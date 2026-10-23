# Run an Exit

**The hands-on page: run an exit node from the CLI, pick a backend, attach carriers, and print a link for clients. For provisioning a fresh VDS from the app without touching SSH yourself, see [[Node-Provisioning]].**

> **Status / Canonical location** — Core **v0.15.1**, `--role=exit`. Flags: [[CLI-Flags]]. Backends: [[L3-and-L4-Backends]]. This mirrors `core/docs/links.md`'s exit example and `architecture.md`.

---

## Minimal l4 exit (any OS, no root)

```bash
./openflux --role=exit --mode=l4 --negotiate \
    --transport=<carrier-id> --url="<carrier target>" \
    --encryption-key-file=secret.txt
```

`l4` terminates TCP in a userspace gVisor stack and dials the real server — it needs no privileges and runs on Linux, macOS or Windows.

## Faster l3 exit (Linux + root)

```bash
sudo ./openflux --role=exit --mode=l3 --negotiate \
    --transport=<carrier-id> --url="<carrier target>" \
    --encryption-key-file=secret.txt --local-ip=<egress-ip>
```

`l3` is a single end-to-end TCP connection (no double termination), so it's faster — but it's Linux-only and the kernel will emit RSTs for connections it didn't open. **Drop them** or the tunnel tears down:

```bash
# scoped to a dedicated egress IP (recommended)
sudo iptables -A OUTPUT -p tcp --tcp-flags RST RST -s <egress-ip> -j DROP
```

See [[Server-Recipes]] for the host-wide fallback and a systemd unit.

## Several carriers at once (a session)

Give the exit a priority-ordered set, highest first; traffic fails over down the list:

```bash
./openflux --role=exit --mode=l4 --negotiate \
    --transports=direct:100,<carrier-id>:50 --direct-listen=0.0.0.0:8445 \
    --encryption-key-file=secret.txt --url="<carrier target>"
```

How the session negotiates and fails over is [[Subscription-and-Delivery]]; running N of one carrier as lanes is [[Striping-and-Lanes]].

## Print a link for clients

Add `--share` and the exit prints an `openflux://` link + QR that sets a client up in one scan:

```bash
./openflux --role=exit --mode=l3 --negotiate \
    --transports=direct:100,<carrier-id>:50 --direct-listen=0.0.0.0:8445 \
    --encryption-key-file=secret.txt --url="<carrier target>" \
    --share --share-host=<exit-public-ip>
```

`--share-host` is the address clients dial for `direct` (default: the first public IPv4). Full detail: [[Make-Links-and-QR]].

## Keep it running

In production the exit runs under systemd, with the cookie store on a writable path and the auto-updater enabled — that's what [[Node-Install-Script]] and [[Node-Updates-and-Hot-Swap]] set up. Watch its health per [[Logging-and-Monitoring]].

> **Invariants — do not break**
> - `--negotiate` on the exit serves **session** clients only; a classic exit is a separate, explicit choice ([[Subscription-and-Delivery]]).
> - `l3` requires the **RST drop rule**; without it connections die ([[Server-Recipes]]).
> - The key file (and any `--share` link) is **secret** — never log it, never commit it ([[Keys-and-Secrets]]).
> - Carrier **ids/targets** come from the transports project ([[ADR-010]]); only `direct` is spelled out here.

**See also:** [[Exit-Node-Basics]] · [[Node-Provisioning]] · [[Make-Links-and-QR]] · [[L3-and-L4-Backends]] · [[Server-Recipes]] · [[CLI-Flags]]
