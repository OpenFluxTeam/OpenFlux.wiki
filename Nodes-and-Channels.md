# Nodes and Channels

**In OpenFlux a *node* and a *channel* are the same thing: one independent exit — its own carriers, key, port and service instance. One server can run several, side by side, and installing or removing one never touches another.**

> **Status / Canonical location** — Core **v0.15.1**. `provision.ChannelTransport` and the per-channel systemd instance written by `deploy/node-install.sh`; `node_wizard.go` `newChannel`. Prose: `core/docs/node-provisioning.md` ("each channel is an independent node").

---

## One server, many nodes

A single VDS is not limited to one exit. Each **channel** is a complete, independent node:

- its own **carrier mix** (which carriers, with what priorities);
- its own **encryption key**;
- its own **port** (for any `direct` carrier);
- its own **service instance** (a separate systemd unit).

Installing a new channel, updating one, or removing one **never disturbs the others**. So one box can offer, say, a fast `l3` channel for one group of users and a different carrier mix for another, each with its own link.

## Why "node = channel"

Operators think in *nodes* ("I run three nodes"); the installer and wizard think in *channels* (the unit it creates, updates and removes). They're the same object seen from two sides. The wiki uses **"exit node"** as the plain term and **"channel"** where the deploy/manage machinery is the subject — but there is no third thing between them.

## What a channel carries

A channel's carrier set is any mix of carriers plus the built-in **`direct`** (a plain host:port link to the exit). Some carriers need the node to **create and own a resource** (a room) so the node keeps it — and its link — across restarts; the app creates those at setup time. A carrier that rides a **pre-existing shared document** needs no such creation — the client and node just point at the same target. Either way the carrier *ids* and their specifics belong to the transports project ([[ADR-010]]); the node config just lists them.

## Creating and managing channels

- From the app: the [[Node-Wizard-Protocol|node wizard]]'s `newChannel` / `apply` / `remove`.
- On the server: `deploy/node-install.sh` writes a per-channel systemd instance; [[Node-Install-Script]] covers the subcommands.
- Each channel gets its own [[Links-and-QR|link]] via `shareLink` / `--share`.

> **Invariants — do not break**
> - A channel is **independent**: separate carriers, key, port, service instance. One channel's install/update/remove must not affect another.
> - **Node = channel.** Don't introduce a third concept between them, or imply "exit" and "node" are different hops.
> - A room-creating carrier's resource is **created once and kept** by the node across restarts — don't recreate it each start (the link would change).

**See also:** [[Exit-Node-Basics]] · [[Node-Provisioning]] · [[Node-Install-Script]] · [[Per-User-and-Auto-Nodes]] · [[Make-Links-and-QR]] · [[Keys-and-Secrets]]
