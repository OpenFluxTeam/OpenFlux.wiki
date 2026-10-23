# Subscription and Delivery

**How a client and an exit node find each other through a carrier, confirm they're really talking, and stay attached across reconnects — the session layer that sits above the carriers.**

> **Status / Canonical location** — Released, core **v0.15.1**. Implementation: `transport/session.go` (negotiated multi-transport session), `transport/manager/` (transports, cookies and checks per session), `subscription/` + `subscription/server/`. Prose: `core/docs/sessions.md`; full wire layout: `core/PROTOCOL_NEGOTIATION.md`.

---

## A session, not just a connection

A profile can run **several transports at once** — for example a `direct` TCP link to the exit plus a document carrier as fallback. They are one **negotiated session**:

- **Every transport starts at once.** One that fails to start (e.g. because it needs a [[Transport-Prompts|prompt]]) is retried in the background with backoff.
- **Priority is the failover order.** Traffic uses the highest-priority transport that currently reaches the peer; equal-priority transports share flows.
- **"Working" means the peer is heard.** A transport counts as working only while the peer is actually heard on it (quiet ones are pinged), not merely while it is attached to its document/room.

```bash
# priorities: direct (100) preferred, a document (50) as fallback
--transports=direct:100,<carrier>:50
```

## Finding each other (subscription)

The two ends attach to the **same** carrier target — the same document, room, or direct port — and the encryption **context** (usually that target's URL) ties their keys together, so hearing a valid packet is itself proof the peer is the right one. For an exit that creates its own rooms, the exit publishes the joined links through its room list and the client subscribes to them (this is also how auto-node and per-user-node provisioning hand a client its carriers — see [[Per-User-and-Auto-Nodes]]).

## Capability negotiation

With `--negotiate` (and the same secret + codec on both ends), a handshake runs **inside** AES-GCM and confirms:

- fresh random challenges and the peers' roles;
- IPv4 / TCP / UDP support, ICMP-error support, and the maximum IPv4 packet size.

Only the **intersection** of capabilities is enabled. `l4` does not advertise raw ICMP forwarding. Data then carries both session IDs and a sequence number under a 4096-packet sliding replay window that tolerates bounded reordering. `--max-packet-size=1280..65000` caps the complete IPv4 packet (default 65000, leaving room for the authenticated envelope).

## Staying attached across reconnects

- **Carrier reconnects keep the session.** A restarted peer is accepted again without restarting the other: a hello from an unknown sender gets a challenge minted for it alone, and the session is replaced only once that challenge is echoed — so old ciphertext replayed from a document can't displace the live session.
- **One active client per exit** at a time (a consequence of the above).
- A client whose exit went silent on **every** transport starts a fresh handshake on its own, within about a minute.
- Negotiated mode **gives up after 20 s** if it can't complete (wrong key, incompatible codec, missing option, unavailable peer); the exit waits for a client indefinitely.

## Classic peers still interoperate

A classic (pre-session) profile with a key runs a session and **speaks classic** to an exit that doesn't answer the handshake, switching once it does. A classic-configured exit serves both classic and session clients. `--negotiate` is strict the other way: an exit configured as a session (wizard, `.conf`, `--transports`) serves session clients only. Existing iOS builds have no negotiation setting and must use a non-`--negotiate` exit.

> **Invariants — do not break**
> - A transport is "working" only while the **peer is heard** on it — never mark a transport live just because it attached to its document.
> - The challenge/echo handshake is what stops replayed carrier ciphertext from displacing a live session; keep it. One exit serves one active client at a time.
> - Negotiated mode never falls back to unencrypted/legacy; classic interop is a separate, explicit path.
> - Capability is the **intersection** of both peers; don't enable a capability one side didn't advertise.

**See also:** [[Architecture-Overview]] · [[Encryption-and-Context-Rotation]] · [[Striping-and-Lanes]] · [[Recovery]] · [[Transport-Manager-and-Control]] · [[Per-User-and-Auto-Nodes]] · [[Wire-and-API-Versions]]
