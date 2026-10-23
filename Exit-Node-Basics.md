# Exit Node Basics

**An exit node is the far end of the tunnel — where your traffic leaves to the internet. It can be a Go binary on a Linux VDS, a tiny PHP program on ordinary hosting with no server at all, or a box you already own. This page is the operator's starting point.**

> **Status / Canonical location** — Core **v0.15.1**, `--role=exit`. Backends: `--mode=l3|l4` ([[L3-and-L4-Backends]]). Prose: `core/docs/architecture.md`, `node-provisioning.md`, `phpbox.md`.

---

## What an exit node does

The tunnel has exactly two ends: a **[[Client-and-Exit-Node|client]]** on your device and an **exit node** somewhere with working internet. The client sends its traffic to the exit over one or more [[What-is-a-Carrier|carriers]]; the exit sends it on to the real internet and relays the answers back. Choosing a backend and carriers is done **on the exit**; the same client works against any exit.

## The three ways to run one

| Way | What you need | When |
|---|---|---|
| **A Linux VDS** | a cheap Linux server; root for `l3`, nothing special for `l4` | the normal, fastest exit — see [[Run-an-Exit]], [[Node-Provisioning]] |
| **No VPS (PHP)** | any web hosting with PHP + FTP; no server, no root | when you can't run a server, only upload files — see [[Run-without-a-VPS]] |
| **A box you own** | any machine you control that can reach the internet | a home server, an existing VPS — see [[Bring-Your-Own-Node]] |

## Pick a backend

- **`l3`** — raw SNAT/DNAT, a single end-to-end TCP connection: **faster**, but **Linux + root** only. It needs a kernel RST drop rule ([[Server-Recipes]]).
- **`l4`** — a userspace gVisor proxy: works **everywhere without root**, at the cost of terminating TCP twice.

On a Linux box with root, prefer `l3`; otherwise `l4`. See [[L3-and-L4-Backends]] and [[Tunnel-Modes]].

## Set it up and hand out a link

Once an exit runs, it can print an **[[Links-and-QR|`openflux://` link]]** (and QR) that configures a client in one scan — carriers, key and all. Making and distributing that link is [[Make-Links-and-QR]]. Provisioning a VDS from the app (no manual SSH) is [[Node-Provisioning]].

## A node is a channel

One server can host **several independent exit nodes** — each with its own carriers, key, port and service instance. That's [[Nodes-and-Channels]], and it's why "node" and "channel" mean the same thing in this project.

> **Invariants — do not break**
> - **Two ends only**: client ↔ exit node. "Exit" and "node" are the same end, not two hops.
> - The **backend is chosen on the exit** (`--mode`); never make the client pick one.
> - `l3` needs root **and** the kernel-RST drop rule, or connections tear down ([[Server-Recipes]]).
> - The link an exit hands out carries the **key** — treat it like the key file ([[Keys-and-Secrets]]).

**See also:** [[Run-an-Exit]] · [[Nodes-and-Channels]] · [[Run-without-a-VPS]] · [[Bring-Your-Own-Node]] · [[Node-Provisioning]] · [[L3-and-L4-Backends]]
