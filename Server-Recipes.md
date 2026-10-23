# Server Recipes

**Copy-paste recipes for the things a real exit host needs: dropping the kernel's spurious RSTs for `l3`, a scoped egress IP, a hardened systemd unit with a writable cookie path, and the auto-update timer. Lifted from the installer and `architecture.md` so they match what ships.**

> **Status / Canonical location** — Core **v0.15.1**. The canonical versions live in `deploy/node-install.sh` (what the installer writes) and `core/docs/architecture.md` (the RST rules). Prefer running the [[Node-Install-Script|installer]] over hand-rolling these — the recipes are for a box you manage directly ([[Bring-Your-Own-Node]]).

---

## 1. `l3` kernel-RST drop (required for `l3`)

In `l3` mode the kernel sees return packets for connections it never opened and emits RSTs that tear the tunnel down. Drop them:

```bash
# Scoped (recommended): a dedicated egress IP, run with --local-ip, drop only its RSTs
sudo iptables -A OUTPUT -p tcp --tcp-flags RST RST -s <egress-ip> -j DROP

# Host-wide fallback: drops ALL outbound RST (makes closed ports look filtered)
sudo iptables -A OUTPUT -p tcp --tcp-flags RST RST -j DROP
```

Client-originated RSTs are forwarded normally; this rule only targets RSTs the **exit's own kernel** generates. Pair the scoped rule with `--local-ip=<egress-ip>` so the exit's SNAT and the drop rule agree.

## 2. A hardened systemd unit

```ini
[Unit]
Description=OpenFlux exit node (channel %i)
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/openflux --config=/etc/openflux-node/%i.conf
# l3 also needs CAP_NET_RAW (or run as root); l4 needs neither
AmbientCapabilities=CAP_NET_RAW
Restart=on-failure
ProtectSystem=strict
# the cookie store MUST be writable, or the node re-solves logins each restart
ReadWritePaths=/var/lib/openflux-node
NoNewPrivileges=yes

[Install]
WantedBy=multi-user.target
```

This is the shape `node-install.sh` writes per [[Nodes-and-Channels|channel]] (one templated instance, `%i` = channel). The `ReadWritePaths` line is the one people forget — under `ProtectSystem=strict` the [[Keys-and-Secrets|cookie store]] needs an explicitly writable directory.

## 3. The auto-update timer

```ini
# openflux-node-update.timer — move the node to the newest node-v* every 6h
[Timer]
OnUnitActiveSec=6h
Persistent=true

[Install]
WantedBy=timers.target
```

The paired service runs `node-install.sh update`, which verifies against the release's own hashes and **rolls back on a failed channel** ([[Node-Updates-and-Hot-Swap]]). Point it at your own releases with `repo=owner/name` in `/etc/openflux-node/update.conf`.

## 4. Choosing the backend

- **Linux + root** → `l3` (faster; add recipe 1).
- **No root, or non-Linux** → `l4` (works everywhere, no special rules).
- **Windows `l3`** → intended via a lightweight QEMU VM; **not built yet** — use `l4` as the working fallback ([[L3-and-L4-Backends]]).
- **No server at all** → the [[Run-without-a-VPS|PHP exit]], no systemd and no root.

> **Invariants — do not break**
> - `l3` without the **RST drop rule** tears connections down — it's mandatory, not optional.
> - On a shared box, **scope** the RST drop to a dedicated egress IP so you don't drop the host's own RSTs.
> - Under `ProtectSystem=strict`, the **cookie store path is writable** (`ReadWritePaths`), or logins re-solve every restart.
> - These recipes mirror `node-install.sh`/`architecture.md` — if the installer changes, update them in the same change (a recipe is only useful while it's true).

**See also:** [[Node-Install-Script]] · [[Run-an-Exit]] · [[L3-and-L4-Backends]] · [[Node-Updates-and-Hot-Swap]] · [[Keys-and-Secrets]] · [[Bring-Your-Own-Node]]
