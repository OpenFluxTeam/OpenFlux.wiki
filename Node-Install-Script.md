# Node Install Script

**`deploy/node-install.sh` is the one script that turns a bare Linux box into a running exit node — and keeps it current. It's what the SSH wizard downloads (pinned by hash) and runs, and what the auto-update timer calls. It's tested against ten Linux distributions on every change.**

> **Status / Canonical location** — `core/deploy/node-install.sh`. Pinned by commit + SHA-256 in `provision/pin.go` and verified by the app before it runs ([[Node-Provisioning]]). CI: `.github/workflows/node-install.yml` across ten distros. Publishes/tracks the `node-vX.Y.Z` channel ([[Versioning-and-Release-Lines]]).

---

## Subcommands

| Subcommand | Does |
|---|---|
| `plan` | print what an `apply` would change — no side effects |
| `apply` | install or update a [[Nodes-and-Channels|channel]]: fetch the pinned exit binary, write the config and a per-channel systemd instance, start it (takes the key/sudo password on stdin) |
| `status` | report the installed version and each channel's state |
| `update` | move the node to the newest `node-v*` release, verifying + rolling back on failure (below) |
| `remove` | tear a channel down cleanly |

## What `apply` installs

- The **exit-only binary** (`-tags exitnode`) at a pinned version, verified against that release's `SHA256SUMS`.
- A **per-channel systemd unit** — each [[Nodes-and-Channels|channel]] is its own instance, so channels start/stop independently.
- The channel **config** (carriers, priorities, key, port, encryption context) — the same values `shareLink` later builds the node's link from.
- An optional **`openflux-node-update.service` + `openflux-node-update.timer`** for hands-off updates.

## Safe updates

`update` (and the timer) move the node to the newest `node-v*` **only if it's really that release**: it downloads the release, **verifies the core against that release's own `node-install.sh` and `SHA256SUMS`**, restarts the channels, and **rolls back (and skips that release)** if a channel doesn't stay up. See [[Node-Updates-and-Hot-Swap]].

## Why it's pinned and distro-tested

- **Pinned by hash:** the app runs a *specific* commit whose SHA-256 it knows, so a file changed upstream is never executed on your server ([[Node-Provisioning]]).
- **Ten distros in CI:** `node-install.yml` exercises the whole path — plan, apply with a sudo password, update/rollback, remove — on Ubuntu, Debian, Rocky, Alma, Fedora, Arch and openSUSE in Docker/systemd containers, on any push or PR touching `deploy/` or `provision/`. A node installer that only works on your laptop's distro isn't shipped.

## Running it yourself

For a box you manage directly you can run the subcommands by hand instead of through the wizard — that's [[Bring-Your-Own-Node]]. The systemd units and the update timer are the same either way.

> **Invariants — do not break**
> - The script is **pinned by commit + SHA-256**; the app verifies before running. Don't bypass the pin.
> - `update` **verifies against the release's own hashes and rolls back** on a failed channel — never ship an update path that can leave a node down.
> - Each channel is a **separate systemd instance** — install/remove must not disturb siblings.
> - Changes under `deploy/`/`provision/` must keep the **ten-distro** CI green.

**See also:** [[Node-Provisioning]] · [[Node-Wizard-Protocol]] · [[Node-Updates-and-Hot-Swap]] · [[Nodes-and-Channels]] · [[Bring-Your-Own-Node]] · [[Build-and-Releases]]
