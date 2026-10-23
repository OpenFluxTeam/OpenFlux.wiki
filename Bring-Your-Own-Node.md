# Bring Your Own Node

**You don't need the app's SSH wizard or a fresh VDS. If you already have a box that can reach the internet — a home server, an existing VPS, a container — you can run the exit binary on it directly and hand out its link. This page is the manual path.**

> **Status / Canonical location** — Core **v0.15.1**, `--role=exit`. The exit-only binary is the `-tags exitnode` build ([[Build-and-Releases]]); the same one `node-vX.Y.Z` releases publish. (This page was renamed from "Node-without-SSH" — a page is named by what it *does*, not what it lacks.)

---

## When to bring your own

The [[Node-Provisioning|SSH wizard]] is the easy path for a *fresh* VDS. Bring-your-own suits a machine you **already manage**:

- a home server or NAS behind your own router;
- an existing VPS running other things;
- a container or sandbox where you install the binary yourself.

You take on what the wizard would otherwise do: put the binary there, run it as a service, drop the `l3` RST rule if you use `l3`, and keep it updated.

## Steps

1. **Get the exit binary.** Download the `node-vX.Y.Z` release (or cross-build `-tags exitnode`, Linux amd64/arm64/arm — [[Build-and-Releases]]). Verify it against the release `SHA256SUMS`.
2. **Make a key.** A random secret in a file (`secret.txt`); this is the shared encryption key both ends use ([[Keys-and-Secrets]]).
3. **Run it** — the [[Run-an-Exit|`--role=exit`]] command for your backend. On Linux with root, `l3` + the RST drop rule ([[Server-Recipes]]); otherwise `l4`.
4. **Expose what the carriers need.** A `direct` carrier needs its listen port reachable (`--direct-listen`, `--share-host`). A carrier that rides a web service needs no inbound port at all — which is the whole point when your box can't accept inbound connections.
5. **Print the link** with `--share` and give it to your users ([[Make-Links-and-QR]]).
6. **Keep it alive** — a systemd unit and the update timer ([[Node-Install-Script]], [[Node-Updates-and-Hot-Swap]]), or your own supervisor.

## If the box can't accept inbound connections

Then skip `direct` and use a carrier that rides a web service (the client and node meet *inside* that service), or run the [[Run-without-a-VPS|no-VPS PHP exit]] on hosting you have. Either way nothing has to dial *in* to your box.

## Point it at your own releases

The updater can track a repository other than the default — set `repo=owner/name` in `/etc/openflux-node/update.conf` ([[Node-Updates-and-Hot-Swap]]) so your node follows your own `node-v*` releases.

> **Invariants — do not break**
> - Run the **real exit binary** (a verified `node-v*` release or a clean `-tags exitnode` build) — never an unverified copy.
> - On `l3`, the **RST drop rule** is mandatory; on a shared box, scope it to a dedicated egress IP so you don't drop the host's own RSTs ([[Server-Recipes]]).
> - The key and any `--share` link are **secret** ([[Keys-and-Secrets]]).
> - If you can't accept inbound, use a **web-service carrier or the PHP exit** — don't expose a port you can't protect.

**See also:** [[Exit-Node-Basics]] · [[Run-an-Exit]] · [[Node-Provisioning]] · [[Run-without-a-VPS]] · [[Node-Updates-and-Hot-Swap]] · [[Keys-and-Secrets]]
