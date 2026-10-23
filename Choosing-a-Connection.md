# Choosing a Connection

**A connection (profile) can hold several carriers at once, each with a priority and the networks it may use. The app prefers the fastest that's working and falls back automatically. You pick the profile; the app picks the carrier.**

> **Status / Canonical location** — Core **v0.15.1**, the negotiated [[Subscription-and-Delivery|session]]. A profile = a set of transports with priorities + allowed networks; `direct` is preferred while alive. Apps **v3.10.3**.

---

## What a profile is

A **profile** is one saved connection. It can carry:

- **Several carriers**, each with a **priority** — the app uses the highest-priority one that's actually reaching the exit, and shares equal priorities;
- **Allowed networks per carrier** — e.g. use one carrier only on Wi-Fi, another on mobile data;
- a **codec** (the default batched one, or the legacy codec for an old exit).

You don't choose a backend (`l3`/`l4`) — that's fixed on the exit. You choose which **profile** to connect, and the app negotiates the rest ([[Subscription-and-Delivery]]).

## Direct first

If a profile includes **`direct`** (a plain connection straight to the exit) and it's reachable, the app uses it **ahead of** the web-service carriers — it's the fastest path. When `direct` isn't reachable (a network blocks it), the app falls back to the other carriers, which ride ordinary web services and are harder to block.

## More carriers, more throughput

Several carriers of one kind can run as **lanes** of a single stripe, multiplying throughput and isolating trouble — [[Striping-and-Lanes]]. A profile with lanes connects both ends the same way; you just see a faster, steadier connection.

## Which one should I connect?

- **One profile with `direct` + a web carrier fallback** is the usual best choice: fast when the network is open, resilient when it isn't.
- **A subscription** gives you a ready list of locations to pick from, kept current ([[Per-User-and-Auto-Nodes]]).
- If a connection is slow or drops, [[Switching-Carriers|switch carriers]] or try another profile; [[Troubleshooting]] covers the rest.

> **Invariants — do not break**
> - **You pick the profile; the app picks the carrier** by priority and liveness. The backend is the exit's choice, not the user's.
> - A carrier is used only while the **peer is heard** on it — the app won't sit on a silently-stalled carrier ([[Recovery]]).
> - `direct` is preferred **while alive**; fallback to web carriers is automatic, not a failure.

**See also:** [[Connect-with-a-Link]] · [[Switching-Carriers]] · [[Subscription-and-Delivery]] · [[Striping-and-Lanes]] · [[Per-User-and-Auto-Nodes]] · [[Troubleshooting]]
