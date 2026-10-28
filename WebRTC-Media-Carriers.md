# WebRTC Media Carriers

**Some carriers don't ride a document or a chat — they ride a real-time media session (a conference SFU, or a peer-to-peer data channel over a relay). These are the one place OpenFlux still prefers native code, because real-time media is the thing the script host can't yet express well.**

> **Status / Canonical location** — Core **v0.17.0**. Script-host WebRTC: `transport/script/host_webrtc.go` (`commonPCObject`, pacing config) and `host_media_pc.go` (media peer connection). Native real-time media is the carved-out exception in [[ADR-009]]. Carrier *specifics* (which media service, its signalling, its tuning) live in the transports project ([[ADR-010]]) — this page is the mechanism only.

---

## Two shapes of media carrier

- **Conference / SFU** — the carrier joins a many-party media conference and uses its media channels to move tunnel data. An SFU (selective forwarding unit) fans one sender out to subscribers; it behaves like a lossy, rate-limited broadcast medium, so the carrier must cope with **bursty loss, bandwidth estimation (BWE/REMB), and retransmission (NACK)** rather than a clean reliable socket.
- **Peer-to-peer data channel** — the carrier opens a WebRTC **data channel** to the far end, often **through a TURN relay** when a direct path won't form. The data channel is the byte pipe; signalling (offer/answer/candidates) is exchanged over whatever side channel the service provides.

Both are real-time transports: they need **pacing** (send at a controlled rate, not in bursts) and feedback-driven rate control to avoid collapsing the media session.

## In the script host

The script engine exposes a peer-connection object so a script transport *can* drive WebRTC: `host_webrtc.go` builds the common peer-connection object (`commonPCObject`) with an optional **pacing config**, and `host_media_pc.go` adds the media peer connection (it passes no pacer — media pacing is handled in its own path). This is enough for data-channel and media-assisted carriers to be written as scripts over time.

## Why these stay native (for now)

[[ADR-009]] makes **script the default** and native **legacy** — except where the script host genuinely can't express a carrier. Real-time SFU/WebRTC media is today's standing exception: tight pacing loops, BWE/NACK feedback, and codec/RTP handling are latency-sensitive in a way the current host API doesn't cover cleanly. So a media carrier may remain native until a proven script replacement exists — the same rule every native carrier lives under, just the last to migrate.

## Where the throughput ceiling lives

Three gates between the data and the wire — each one caps the whole carrier if it's wrong:

1. **The subscriber slot the SFU is forwarding into.** Most SFUs size the forwarded bitrate to the slot the subscriber announced it will render into — a thumbnail-sized slot asks for a thumbnail-sized stream, and the SFU happily caps the forward there regardless of what the publisher is actually sending. A pure tunnel renders nothing but still has to **declare a slot the SFU will forward the full stream into**, or it caps itself. Setting the slot to the full share dimension (1920×1080 is a safe worst-case) unlocks the SFU's normal per-stream ceiling.
2. **The per-RTP payload size.** RTP payloads near the path MTU get dropped or re-fragmented on the way, and this is **asymmetric** — a size that goes up fine from a server can lose far more coming down to a phone. The payload size has to be measured end-to-end against the real path, not inferred, and once a size is proven to cross the SFU in both directions it is the **ceiling**, not a starting point to tune up from.
3. **The inner TUN packet size.** The gVisor netstack and every layer between it and the wire works per packet, so a carrier that moves large packets as easily as small ones makes the whole pipeline several times cheaper per byte. `OPENFLUX_TUNNEL_MTU` ([[Environment-Variables]]) forces a value when a long-lived media carrier can carry one — a carrier should also implement `transport.CarrierMTUer` to declare its native size.

## Measuring them honestly

A media carrier's throughput is **delivered** bytes over a lossy medium, measured against incompressible data — an SFU's per-subscriber rate and its loss bursts make "sent" numbers especially misleading here. See [[Benchmarking-and-Measurement]]. Measurement windows have to be long enough for slow-start to clear (≥45 s per curl); short windows read as a false regression.

> **Invariants — do not break**
> - Media carriers are **paced and feedback-driven**; never fire data into an SFU or data channel without rate control — it collapses the session.
> - [[ADR-009]] still applies: native media is an **exception that migrates when it can**, not a licence for new native carriers of other kinds.
> - The specific media service, its signalling and its tuning are the **transports project's** to document, not this wiki ([[ADR-010]]).
> - Report **delivered** throughput against incompressible data; SFU loss makes sent-byte claims wrong.
> - **Never raise a payload size past the one measured to cross the SFU in both directions.** The uphill path forgives sizes the downhill path drops; a size that looks fine from a server disappears to zero on a phone.

**See also:** [[Native-vs-Script-Transports]] · [[ADR-009]] · [[Script-Host-API]] · [[Striping-and-Lanes]] · [[Benchmarking-and-Measurement]]
