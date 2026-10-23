# How OpenFlux Works

**OpenFlux moves a device's network traffic through an ordinary web service — a shared board, a document being co-edited, a conference, a chat — to a server that puts it on the open internet, so the device stays connected when a direct connection doesn't get through.** This page is the one-sitting explanation of the whole system; every piece here has its own deeper page.

> **Status / Canonical location** — Concept overview; the behaviour it describes is the released core (**v0.15.1**), the apps (**Android v3.10.3**, **Desktop v3.10.3**), and the node runtime (**node-v1.8.1**). Canonical code: `OpenFluxTeam/OpenFlux` (core). Terms used here are defined once in [[Glossary]].

---

## The two ends and what sits between them

There are exactly two ends, and everything OpenFlux does is about the link between them:

```
  your device                an ordinary web service              a server you (or a
  (the CLIENT)      ──▶      used as a CARRIER          ──▶       friend) run (the EXIT NODE)   ──▶   internet
  apps' traffic              board · document · call · chat       traffic leaves the tunnel here
```

- The **client** is your device — the Android or Desktop app, iOS, or the CLI. It takes the traffic from your apps and, instead of sending it straight out, wraps it and feeds it into a carrier.
- The **carrier** is an everyday web service that already moves data between people: a collaborative whiteboard, a document two people edit at once, a video call's media stream, a group chat. OpenFlux uses that normal data channel to pass its own bytes. See [[What-is-a-Carrier]].
- The **exit node** is the far end — a server running the OpenFlux core in an exit role. It reads the bytes back out of the carrier, sends them to wherever they were going, and returns the replies the same way. See [[Exit-Node-Basics]].

«exit», «node», and «exit node» all name that **same far end** — not two separate hops. One server can run several independent exit nodes; each one is a **channel** (see [[Nodes-and-Channels]]).

## Why route through a carrier at all

A plain connection from a device to a server is the fastest path, and when it is available OpenFlux just uses it — that is the **direct** carrier. The rest of the project exists for when a plain connection to the server you want doesn't complete, but ordinary web services still work normally. Because a carrier *is* one of those ordinary services, traffic that rides inside it looks like someone using that service. See [[Choosing-a-Connection]] for how a profile decides which carrier to use.

## How the bytes are protected

OpenFlux does not trust the carrier with your data. Before anything enters a carrier it is encrypted with a **secret** that only the two ends hold, bound to a **context** both ends already agree on (for a document carrier, for example, the document's own address). The carrier only ever moves an opaque blob; it cannot read or usefully alter the traffic. If the two ends don't share the same secret and context, nothing decodes. See [[Encryption-and-Context-Rotation]] and the [[Security-and-Privacy-Model]].

## How an exit node puts traffic on the internet (modes)

The **mode** is chosen on the exit node, not the client, and decides how traffic leaves the tunnel:

| Mode | What it does | When |
|---|---|---|
| **l3** | Raw packet forwarding (SNAT/DNAT) — a full network-layer tunnel. | A node with the needed network privileges. |
| **l4** | A gVisor proxy: the client's connections are re-made by the exit to the real servers. | Any OS, no special privileges. |
| **stream** | The exit is a small PHP program on ordinary web hosting — no server to rent. | [[Run-without-a-VPS]]. |

See [[Tunnel-Modes]] for the full comparison.

## Getting faster: lanes

One carrier has a ceiling — a single conference stream or one document's edit channel only moves so much. When a profile needs more, OpenFlux **stripes**: it spreads the traffic across several carriers of the same kind (several rooms, several documents), each one a **lane**, and reassembles them at the other end. See [[Striping-and-Lanes]].

## Setting a device up: one link

A whole profile — which carriers to use, the secret, and how to reach the exit node — travels as a single **share link** (`openflux://…`) and its QR code. Open the link in the app and the device is configured. Because the link contains the secret, it is treated like a key. See [[Links-and-QR]] and [[Link-Format-Spec]].

Some carriers need one more step the first time: a short **setup wizard** turns a plain link to a board or document into a working profile, and a carrier may occasionally ask you to pass a check or sign in through the app's built-in browser. Both of those are **prompts** — see [[Transport-Prompts]].

## Native and script carriers

A carrier can be built into the core in Go (a **native transport**) or written in JavaScript and loaded as a signed package (a **script transport**). Both plug into the same tunnel; the difference is only how they are built and shipped. See [[Native-vs-Script-Transports]].

> **Invariants — do not break**
> - The path is **client ↔ exit node**, with a carrier in between. Never describe or draw «exit» and «node» as two different hops, and never imply the carrier is the destination — it is only the pipe.
> - **The carrier is untrusted.** Traffic is always encrypted end to end against the secret + context before it touches a carrier; a carrier only ever sees opaque bytes.
> - **A carrier never sends the project's name to the third-party service** it rides on (no «OpenFlux» in a device name, user-agent, or payload). See [[Conventions]].
> - This page stays an *overview*. Depth belongs on the linked pages; if this page starts duplicating them, trim it back to the summary.

**See also:** [[Glossary]] · [[What-is-a-Carrier]] · [[Tunnel-Modes]] · [[Client-and-Exit-Node]] · [[Native-vs-Script-Transports]] · [[Links-and-QR]] · [[Architecture-Overview]]
