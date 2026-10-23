# Backpressure

**A carrier can only absorb so much so fast. When it fills up or briefly drops, OpenFlux makes the sender *wait* instead of dropping packets or spinning — and keeps one batch pending to retry in order. This is why a slow carrier degrades gracefully instead of losing data.**

> **Status / Canonical location** — Core **v0.15.1**. Implementation: `transport/batched.go` (`BatchedTransport.Send`), counters in `transport/transport.go` (`TransportStats`) aggregated in `transport/session.go`, reported from `tunnel/tunnel.go`. Design record: `core/docs/plans/2026-09-29-transport-backpressure.md`.

---

## The contract

The batched transport holds a **finite** queue of encoded batches behind the inner carrier. The rule is:

- **`Send` waits for capacity or shutdown.** When the queue is full, `Send` blocks (selecting on free capacity and the stop channel) instead of returning `batch queue full`. The producer is slowed to the carrier's real pace — the definition of backpressure. `Stop` releases a blocked `Send` at once.
- **One encoded batch stays pending across a transient failure.** When the inner carrier is momentarily full or disconnected, the current batch is kept and **retried in order**, after a short bounded wait, until it is accepted or the transport stops. A later batch is **never** dequeued ahead of it — ordering is preserved.
- **No busy-spin, no silent loss.** Waiting is event-driven (channels), and a packet that can't be sent yet is held, not dropped.

## Low-cost diagnostics

Two atomic counters live in `TransportStats` and aggregate up through the `Session`:

- **queue-wait** — how often/long `Send` had to wait for capacity;
- **inner-retry** — how often the pending batch was retried against a full/disconnected carrier.

They are reported alongside TCP retransmits **once per the existing 30-second tunnel-stats tick** when non-zero — never per packet, so diagnosing backpressure costs almost nothing. A rising inner-retry count with flat throughput is the signature of a carrier that is throttling or flapping.

## How it fits the rest

Backpressure is the local, per-carrier half of staying healthy under load. Its siblings:

- **[[Striping-and-Lanes]]** spreads load across several carriers so one slow lane backpressures only its share.
- **[[Recovery]]** handles the case where a carrier looks alive but delivers nothing (a stall), which backpressure alone can't see.
- **[[Subscription-and-Delivery]]** fails traffic over to a higher-priority carrier that is actually moving data.

> **Invariants — do not break**
> - `Send` **waits**; it does not drop packets or return "queue full" to the tunnel. Keep the block-on-capacity-or-stop contract.
> - The pending batch is retried **in order** — never send a later batch ahead of a stuck earlier one.
> - `Stop` must interrupt both a blocked `Send` and an inner retry promptly.
> - Counters are reported at the **30 s tick**, not per packet. Don't add per-packet backpressure logging.

**See also:** [[Striping-and-Lanes]] · [[Recovery]] · [[Subscription-and-Delivery]] · [[Benchmarking-and-Measurement]] · [[Architecture-Overview]]
