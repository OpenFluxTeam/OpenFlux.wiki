# Switching Carriers

**When the carrier you're on slows or stalls, the session moves to the next one on its own — without dropping the tunnel. You can also switch profiles by hand. The app always shows which carrier is actually carrying your traffic.**

> **Status / Canonical location** — Core **v0.15.1**. Automatic failover is the negotiated [[Subscription-and-Delivery|session]]; the active carrier is reported via `mobile.CurrentTransport` (the app's "which carrier now" indicator).

---

## Automatic failover

A profile with several carriers is one **session**. The session uses the highest-priority carrier that's working and, when it **stalls** (stops being heard — not just disconnects), moves to the next one **without tearing the tunnel down** ([[Recovery]]). Apps and connections on top don't reset; they keep running on the new carrier.

This is why a profile usually lists more than one carrier: `direct` for speed, a web-service carrier as a fallback that's harder to block. You rarely need to switch anything by hand.

## Seeing the active carrier

The app shows the carrier currently carrying traffic (and follows failover live). If it keeps flipping or sits on a slow carrier, that's a signal — the preferred carrier may be blocked or stalling.

## Switching by hand

- **Switch profile** — if a whole profile is poor (its exit is down, its carriers blocked), connect a different profile, or pick another location from a [[Per-User-and-Auto-Nodes|subscription]].
- **Re-order priorities** — in a profile's settings, raise the carrier you want tried first.
- **Restrict networks** — pin a carrier to Wi-Fi or mobile data if one network treats it differently.

## When switching won't help

If **every** carrier in a profile is silent, the client starts a fresh handshake on its own within about a minute ([[Subscription-and-Delivery]]). If that keeps failing, the exit may be down or the key/context wrong — see [[Troubleshooting]].

> **Invariants — do not break**
> - Failover is **seamless** — the tunnel is not torn down when a carrier changes; don't present a carrier switch as a disconnect.
> - The app switches away from a carrier that is **not heard**, even if it looks "connected" ([[Recovery]]).
> - Manual control is **priority and profile**, never the exit's backend.

**See also:** [[Choosing-a-Connection]] · [[Subscription-and-Delivery]] · [[Recovery]] · [[Striping-and-Lanes]] · [[Per-User-and-Auto-Nodes]] · [[Troubleshooting]]
