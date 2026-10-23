# Striping and Lanes

**One carrier has a ceiling. When a profile needs more throughput, OpenFlux spreads its traffic across several carriers of the same kind — several rooms, several documents — and reassembles them at the far end. Each parallel carrier is a lane.**

> **Status / Canonical location** — Released, core **v0.15.1**. Implementation: `transport.StripedTransport` with a group built in `transport/registry/group.go`. A group is **N carriers of one type**; the stripe numbers pieces, orders them on the far side, and resends what a dead lane lost.

---

## Why stripe

A single room or document moves only so much, and a service may throttle **per document or per connection**. Running N of them as lanes multiplies the throughput and isolates trouble: one lane's drop or throttle stalls only its share of the data, not the whole tunnel.

## How a group works

- A **group** is several carriers of **one type** (several documents, several rooms — all of one carrier) driven as lanes of a single `StripedTransport`.
- The stripe cuts the traffic into numbered **pieces**, sends them across the lanes, **orders** them again on the far side, and **resends** pieces a dead lane lost. Lanes need no pairing beyond **naming the same links on both ends** (any order).
- Both ends must group. A client with a group and an exit without one (or vice versa) do **not** understand each other.

## Naming the lanes

The links come from `params["urls"]` (a list) or from `url` itself, separated by **whitespace, commas, or `|`**:

```
# three document lanes, by url
--url="DOC_A DOC_B DOC_C"          # or "DOC_A,DOC_B,DOC_C" or "DOC_A|DOC_B|DOC_C"
```

An **exit with no url** and `params["lanes"] = N` builds N carriers that each **create their own rooms**; the exit's room list (`RoomList`) then hands the client the joined links — so the operator doesn't pre-create rooms. One link is **no** group: the carrier is built as a single transport, as before.

## Tuning (StripeOptions)

The stripe is tuned per carrier family. For carriers whose lanes are reliable, ordered sockets that limit **messages, not bytes** (e.g. a chat-channel carrier), the group uses settings like:

| Option | Example | Why |
|---|---|---|
| `PieceBytes` | 32 KiB | the unit the stripe numbers and reorders |
| `NoDups` | true | reliable lanes lose nothing while up, so no spare copies |
| `InitRTO` / `MinRTO` / `MaxRTO` | 3 s / 2 s / 15 s | a lane answers in 1–3 s; a throttled one goes quiet ~10 s |
| `DeadAfter` | 12 s | a lane counts as dead only after seconds of silence |
| `HoleDeadline` | 20 s | how long a missing piece waits before it's re-requested |
| `AckInterval` | 100 ms | every ack is itself a carrier message, so acks are sparse |
| `LaneWindow` | true | per-lane flow control |

Carriers with different wire characteristics get different `StripeOptions`; see `registry/group.go` for each family's values. Measuring striped throughput correctly (count **delivered**, not sent; use incompressible data) is covered in [[Benchmarking-and-Measurement]].

> **Invariants — do not break**
> - A group is carriers of **one type**; don't mix carrier types in a single stripe.
> - **Both ends must group** and name the same links; a grouped end and an ungrouped end are incompatible — don't "helpfully" let one side single-stream.
> - The stripe's job is ordered, loss-recovered delivery over lossy/throttled lanes; keep piece numbering + reorder + resend intact.
> - Throughput claims are **delivered** bytes measured against incompressible data ([[Benchmarking-and-Measurement]]).

**See also:** [[What-is-a-Carrier]] · [[Subscription-and-Delivery]] · [[Backpressure]] · [[Recovery]] · [[Carrier-Catalog]] · [[Benchmarking-and-Measurement]]
