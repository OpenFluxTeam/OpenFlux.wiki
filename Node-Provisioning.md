# Node Provisioning

**The app can stand up a whole exit node on a fresh VDS for you — over SSH, without ever shelling out to `ssh` and without you touching the command line. It connects, has the server download a pinned, hash-checked installer, runs it, and hands back a ready `openflux://` link.**

> **Status / Canonical location** — Core **v0.15.1**. `--node-wizard` (the [[Node-Wizard-Protocol|JSON-over-stdio protocol]]); `provision/` drives SSH; the installer is `deploy/node-install.sh`, pinned by commit + SHA-256 in `provision/pin.go`. Prose: `core/docs/node-provisioning.md`.

---

## What it does for you

1. **Connects over SSH** to the VDS with the credentials you give the app. The app drives this through the core's `provision/` package — it never spawns an `ssh` process.
2. **Downloads a pinned installer.** The server fetches `deploy/node-install.sh` at a **specific commit whose SHA-256 is pinned** (`provision/pin.go`). A file changed on GitHub is therefore **never** run — the pin and the hash travel together.
3. **Runs the installer** to set up a [[Nodes-and-Channels|channel]]: the carrier mix, key, port and a systemd instance.
4. **Builds the link.** `shareLink` assembles the node's `openflux://` link from the same priorities and encryption context the installer wrote to the node's config — so the link always matches what the node actually runs ([[Make-Links-and-QR]]).

## Host-key safety

A new server's host key comes back to you as `{"hostKey": "…", "trust": true}` so you can **compare the fingerprint** before trusting it. If a known server's key later **changed**, the wizard returns `"mismatch": true` instead of silently trusting it — the same protection `ssh` itself gives, surfaced in the app.

## Secrets stay off the wire you can see

SSH and sudo passwords, the private key, and the channel key arrive **only on stdin** of the wizard process — never on a command line, never in a log. The wizard's whole reason to exist is to provision non-interactively *without* those secrets leaking into process lists or logs.

## Where it runs

The same JSON protocol backs every client:

- the **desktop app** shells out to `--node-wizard`;
- the **Android** app calls `mobile.Node*` in-process;
- **iOS** calls the `OpenFlux*` C API.

So provisioning behaves identically whether the app embeds the core or drives the CLI. For a box you manage yourself (no wizard), see [[Bring-Your-Own-Node]]; for hosting with no server at all, [[Run-without-a-VPS]].

> **Invariants — do not break**
> - The installer is **pinned by commit + SHA-256** — a server never runs an unpinned or hash-mismatched `node-install.sh`.
> - Secrets travel **only on stdin**; never a flag, never a log line.
> - A **changed host key** surfaces as `mismatch`, never a silent re-trust.
> - The link is built from the **node's actual config** — don't hand out a link that doesn't match what the node runs.

**See also:** [[Node-Wizard-Protocol]] · [[Node-Install-Script]] · [[Nodes-and-Channels]] · [[Make-Links-and-QR]] · [[Bring-Your-Own-Node]] · [[Keys-and-Secrets]]
