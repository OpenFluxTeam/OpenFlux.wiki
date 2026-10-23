# Recovery

**The dangerous failure isn't a carrier that visibly drops — it's one that looks alive (reconnecting, exchanging keepalives) while delivering nothing. OpenFlux detects that stall, refreshes the carrier, and re-sends what was lost, without a human restarting anything.**

> **Status / Canonical location** — Core **v0.15.1**. Stall/liveness: `transport/session.go` + `transport/session_liveness_test.go` ("working" = peer heard). Re-send: the stripe in `transport/registry/group.go`. In-order retry: `transport/batched.go`. Design record behind the stall detector: `core/docs/plans/` (carrier-recovery design).

---

## The stall problem

A carrier whose session authorizes once at startup can keep its listener reconnecting forever with stale credentials. The relay still **accepts** packets while the other end **receives none** — a half-open, silent stall that no connection-level error reveals. The same shape caused a multi-hour outage once: a receive path deadlocked on a link that never actually carried data, and only an exit restart cleared it. Recovery exists so that never needs a human again.

## Detect it: "working" means the peer is heard

A transport counts as **working only while the peer is actually heard on it** — not merely while it is attached to its document/room/connection. Quiet transports are pinged. The detector:

- **No inbound response for ~1 minute ⇒ tear the carrier down** so the normal reconnect path rebuilds it (and refreshes any credentials atomically on both the send and receive sides).
- **Rotate the connection periodically** even when keepalives are flowing, so a slowly-staling session is replaced before it fails.
- **Transport keepalives must not satisfy the detector** — only real peer data/acks count, or a keepalive would mask the very stall we're hunting.
- **On a refresh failure, keep the existing session and retry with backoff** — never drop a working-enough carrier because a re-auth blipped. And never log tokens or cookies while doing it.

## Re-send what was lost

Detecting a stall is half the job; the data in flight must survive it:

- **[[Striping-and-Lanes|Striped]] carriers** number every piece, notice a hole, and **re-request/re-send** it when a lane goes quiet past its `HoleDeadline`; a lane counts as dead only after `DeadAfter` seconds of silence, so a brief stall doesn't thrash.
- **[[Backpressure|Batched]] carriers** keep the one pending batch and retry it **in order** across a transient disconnect.
- **The [[Subscription-and-Delivery|session]]** re-attaches a restarted peer with a fresh challenge/echo (so replayed old ciphertext can't hijack it) and, if every transport went silent, starts a fresh handshake on its own within about a minute.

## What stays unchanged

Recovery does not alter the transport's wire format or a profile's configuration — it's a liveness-and-retry behaviour around the existing carrier. Both ends should run the updated binary for the full benefit (a stale end can still stall its own receive path).

> **Invariants — do not break**
> - "Working" = **peer heard**. Never mark a carrier live just because it attached to its target.
> - **Keepalives don't reset the stall detector** — only genuine inbound peer data does.
> - On re-auth failure, **keep the session + backoff**; don't drop a usable carrier, and never log tokens/cookies.
> - The challenge/echo re-attach is what stops replayed carrier ciphertext from displacing a live session — keep it.

**See also:** [[Backpressure]] · [[Striping-and-Lanes]] · [[Subscription-and-Delivery]] · [[Encryption-and-Context-Rotation]] · [[Architecture-Overview]]
