# What is a Carrier

**A carrier is an ordinary web service that already moves data between people — a shared board, a document two people edit at once, a video call, a group chat — which OpenFlux uses as the pipe between your device and an exit node.**

> **Status / Canonical location** — Concept. The carriers that ship today are listed in [[Carrier-Catalog]]; the code word for a carrier is *transport* (`transport/` in core **v0.15.1**, and the script transports in the standalone `OpenFluxTransports` repo). Terms pinned in [[Glossary]].

---

## The idea

Most web services move data between their users all the time: a whiteboard syncs strokes, a document syncs edits, a call carries audio and video, a chat carries messages. A carrier is OpenFlux **using that normal data channel to pass its own bytes**. The traffic rides inside the service the way any other user's data does, so a tunnel over a carrier looks, on the wire, like someone using that service.

**carrier = transport.** "Carrier" is the plain word; "transport" is the code word for the exact same thing. They are never two different concepts.

## The direct carrier

The simplest carrier is **not** a disguise at all: `direct` is a plain socket straight from the client to the exit node. It is the fastest path, and when a direct connection to the exit is available OpenFlux just uses it. Every other carrier exists for when a plain connection to the server you want doesn't complete but ordinary web services still work normally.

## Two kinds, by how they're built

- **Native transport** — built into the core in Go. Ships only with a whole core release. (`direct`, the plain socket, is the native non-disguise carrier.)
- **Script transport** — written in JavaScript, run by the core's script host, shipped as a signed `.flux` package. Can be shipped, updated, and rolled back on its own.

Some carriers exist as **both**. New carriers are written as scripts — native is legacy (see [[ADR-009]]). The full comparison is [[Native-vs-Script-Transports]]; the specific carriers live in the separate transports project ([[ADR-010]]).

## What every carrier must provide

For a web service to work as a carrier, OpenFlux needs two things from it: a way for the two ends to **find each other** through it (a shared room, a document URL, a call id) and a **duplex byte channel** (both ends can send and receive). On top of that the tunnel layers its own:

- **framing** — OpenFlux's bytes are packed into whatever unit the service moves (a stroke, an edit, a message, a media packet);
- **encryption** — the service only ever sees an opaque blob (see [[Encryption-and-Context-Rotation]]); it cannot read or usefully alter the traffic;
- **subscription** — how the client and exit attach to the same room/document and stay attached (see [[Subscription-and-Delivery]]).

A single carrier has a ceiling — one room or one document moves only so much. When a profile needs more, OpenFlux spreads traffic across several carriers of the same kind; see [[Striping-and-Lanes]].

## Getting a carrier working

Most non-direct carriers need a link to the underlying thing (a board URL, a document, a room) and sometimes a one-time **setup wizard** to turn that link into a working profile; a carrier may occasionally ask you to pass a check or sign in through the app's [[Built-in-Browser|built-in browser]]. Both are **prompts** — see [[Transport-Prompts]] and [[Setup-Wizards]].

> **Invariants — do not break**
> - **The carrier is untrusted and is only the pipe — never the destination.** Traffic is encrypted end to end against the secret + context *before* it reaches a carrier.
> - **A carrier never sends the project's name or branding** to the third-party service it rides on — no «OpenFlux» in a device name, user-agent, or payload; it presents as an ordinary browser ([[ADR-005]]).
> - "Carrier" and "transport" are the same thing at two altitudes of language; don't split them into two concepts.
> - How a carrier service works internally is **not** documented in this wiki ([[ADR-008]]); pages describe how to *use and build* a carrier, not how a service was analysed.

**See also:** [[How-OpenFlux-Works]] · [[Glossary]] · [[Native-vs-Script-Transports]] · [[Carrier-Catalog]] · [[Striping-and-Lanes]] · [[Subscription-and-Delivery]] · [[Encryption-and-Context-Rotation]]
