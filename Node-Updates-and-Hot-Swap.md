# Node Updates and Hot-Swap

**Two different things keep a running node current without a human: the **node updater** moves the whole exit to the newest release (and rolls back if it breaks), and **transport hot-swap** pulls a newer signed carrier without restarting the tunnel. Both are verify-first and reversible.**

> **Status / Canonical location** — Core **v0.15.1**. Node updater: `deploy/node-install.sh update` + `openflux-node-update.timer`, config `/etc/openflux-node/update.conf`. Transport hot-swap: the [[Transport-Auto-Update|auto-update engine]] + the node AutoUpdater. Prose: `core/docs/node-provisioning.md`, `building-and-releases.md`.

---

## The node updater (whole-binary)

The optional `openflux-node-update.timer` moves the node to the newest `node-v*` release **every 6 hours**:

1. download the release;
2. **verify** the core against that release's own `node-install.sh` and `SHA256SUMS`;
3. restart the channels;
4. **roll back — and skip that release — if a channel does not stay up.**

Because the installer verifies against the release's *own* pinned hashes, **an app with an older pinned installer can no longer downgrade a server the updater has already moved on.** That was a real failure mode; the verify-and-skip logic closes it.

Point the updater at a different release source with `repo=owner/name` in `/etc/openflux-node/update.conf` — e.g. your own fork's `node-v*` releases ([[Bring-Your-Own-Node]]).

## Transport hot-swap (one carrier)

A [[Native-vs-Script-Transports|script carrier]] can be updated **without restarting the tunnel**: the node's AutoUpdater pulls a newer signed `.flux` from its update index and swaps it in live. The gate is strict ([[Transport-Auto-Update]], [[Wire-and-API-Versions]]):

- same **author key** (a different key is a new import, not an update);
- manifest agrees with the index (`id`, `version`, `wire`, `api`), hash matches, **strictly newer**;
- **same `wire`** to apply silently (`autoOk`); a `wire` change is a coordinated break of both ends, never a silent hot-swap;
- the replaced package is kept as `<id>.flux.prev` for rollback.

## Which one you want

| Change | Mechanism | Restart? |
|---|---|---|
| A new core release (bug fix, new backend) | node updater (`update` / timer) | channels restart |
| A newer carrier at the **same** `wire` | transport hot-swap | no restart |
| A carrier `wire` **break** | coordinated: update both ends | yes, both ends |

> **Invariants — do not break**
> - The node updater **verifies against the release's own hashes and rolls back** on a down channel — an update must never be able to strand a node.
> - A hot-swap is **same-key, same-`wire`, strictly-newer, hash-matched**; anything else is asked about, not applied silently.
> - A `wire` change is **never** a silent hot-swap — both ends update together ([[Wire-and-API-Versions]]).
> - Keep `<id>.flux.prev` so a bad carrier can roll back.

**See also:** [[Node-Install-Script]] · [[Transport-Auto-Update]] · [[Wire-and-API-Versions]] · [[Nodes-and-Channels]] · [[Bring-Your-Own-Node]] · [[Signing-and-Packaging-flux]]
