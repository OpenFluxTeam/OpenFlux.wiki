# Glossary

**The exact meaning of every OpenFlux term, so the same word means the same thing in the code, the docs, and here.** When a page uses a term, this is what it means.

> **Status / Canonical location** — The vocabulary of record for the whole project. If a term is used in the code or another page in a way this page doesn't cover, that's a gap to fix here, not a second meaning to tolerate.

---

## The traffic path: two ends

There are exactly **two ends**, and the whole project is about the link between them:

- **client** — your device (Android, Desktop on macOS/Windows/Linux, iOS, or the CLI). It takes your apps' traffic and sends it, wrapped, through a carrier. A client never reaches the internet on its own — it reaches it *through* an exit node.
- **exit node** — the end where traffic leaves the tunnel and goes to the open internet. Run with the CLI role `--role=exit` and a backend chosen with `--mode` (see *mode*). This is the canonical name for that end.

```
client  ──(carrier: an ordinary web service)──▶  exit node  ──▶  internet
```

> «exit», «node», and «exit node» all name the **same end** — the one opposite the client. They are **not** two different hops. Use «exit node» as the full term; use «exit» only for the CLI role.

## node vs channel (the "node" word, pinned down)

- **node** — an exit node seen as a thing you **deploy and manage** (install, select in the app, update). One physical server (VDS) can host **several nodes**.
- **channel** — the code/CLI name for exactly that unit. From `node-provisioning.md`: *"each channel is an independent node — its own carrier mix, key, port and systemd instance; installing one never touches another."* So **node = channel**: one provisioned exit configuration.

In short: **client ↔ exit node** is the path; a **node (= channel)** is one deployed exit node, and a server can run many.

## Carrying the traffic

- **carrier** (also **transport**) — the ordinary web service a tunnel rides inside (a shared board, a document's co-editing stream, a conference's media, a chat). "Carrier" is the plain-language word; "transport" is the code word for the same thing. Two kinds:
  - **native transport** — built into the core (Go), e.g. `direct`, `avito`, `telemost`.
  - **script transport** — written in JavaScript, run by the core's script host, shipped as a signed `.flux` (see below), e.g. `pruffme`, `boards`, `mtslink`.
  - Some carriers exist as **both** a native and a script transport (`cupsonline`, `mailru`, `yandex`); which copy is canonical is set by `ADR-002` — the standalone `OpenFluxTransports` repo. See [[Native-vs-Script-Transports]].
- **direct** — the carrier that is *not* a disguise: a plain socket from client to exit node. Fastest; used when a direct connection is available.
- **`.flux`** — a signed package holding a script transport (`<id>.js` + its signature + manifest). The apps and the node installer load transports only as `.flux`. Rebuilding a shipped `.flux` from an older loose copy **downgrades** it — see [[Source-of-Truth]].
- **setup wizard** — the small guided page a transport shows the first time, to turn one link (a board/document/room) into a working profile. Most run on the shared **wizard kit**; a few are hand-written. See [[Setup-Wizards]].

## Connecting

- **mode** — how an exit node hands traffic to the internet, chosen on the exit node, not the client:
  - **l3** — raw packet forward (SNAT/DNAT); a full network-layer tunnel.
  - **l4** — a gVisor proxy (client → gVisor on the exit → real server); works on any OS without root.
  - **stream** — the no-VPS form: the exit is a small PHP program on ordinary hosting. See [[Run-without-a-VPS]].
- **link** (**share link**, `openflux://…`) — one string (and its QR code) that sets a client up: the carriers, the encryption secret, and the exit's address, all in one. Treat it like a key — it contains the secret. See [[Links-and-QR]] and [[Link-Format-Spec]].
- **secret** / **context** — the shared encryption key (**secret**) and the value both ends derive keys against (**context**, e.g. the exit's document URL). Both ends must agree or nothing decodes.

## Moving more data

- **striping** / **lane** — splitting one profile's traffic across several same-type carriers (several rooms/documents) to go faster; each parallel carrier is a **lane**. See [[Striping-and-Lanes]].
- **subscription** — how a client and exit node find and stay attached to each other through a carrier. See [[Subscription-and-Delivery]].
- **prompt** (`TransportPrompt`) — anything a transport needs the user to pass in the built-in browser: a site's own check (what used to be called a *captcha* — the person solves it, OpenFlux never does) **or** the transport's own setup/sign-in page. The client shows it, the user resolves it, and the result goes back to the transport. A setup wizard is the `own=true` kind of prompt. See [[Transport-Prompts]] and [[Setup-Wizards]].

## Build & release

- **core / app / suite** — the three things that version independently: the **core** (`vX.Y.Z`, the Go tunnel + CLI), each **app** (Android/Desktop, own `vX.Y.Z`), and the bundled transport **suite** (`suite-vX.Y.Z`) the apps carry. The node runtime is `node-vX.Y.Z`. See [[Versioning-and-Release-Lines]].
- **team org / fork** — `OpenFluxTeam/*` on GitHub is home (canonical); a developer's `p1neappleXpress/*` fork is a staging area. See [[Source-of-Truth]].

> **Invariants — do not break**
> - The path is **client ↔ exit node**. Never write or draw it as if «exit» and «node» were two separate hops.
> - **node = channel** = one provisioned exit node; one server can host several. «node» is only used in the deploy/manage sense.
> - **carrier = transport** (plain word vs code word); they are never two different things.
> - One term, one meaning. A new word used in the code gets defined *here* before it spreads.

**See also:** [[Client-and-Exit-Node]] · [[Nodes-and-Channels]] · [[What-is-a-Carrier]] · [[Tunnel-Modes]] · [[Source-of-Truth]]
