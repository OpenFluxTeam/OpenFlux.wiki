# Benchmarking and Measurement

**Most throughput numbers in this project's history were wrong the first time — because they counted bytes *sent* instead of *delivered*, or pushed *compressible* data through a compressing carrier. This page is the method that produces numbers you can trust. Follow it, or don't quote a speed.**

> **Status / Canonical location** — Core **v0.15.1**. `--role=bench-send` / `bench-sink`, `--bench-bytes`, `--bench-compressible` (`core/bench.go`); `BENCH_SEND_KBPS` paces a run. Loss/latency simulation: `SIM`, `SIM_AUTO`, `SIM_INFO`. Script-bench rigs live with the transports. The hard-won rules below are the project's measurement doctrine.

---

## The two rules that break most numbers

1. **Count delivered bytes, at the receiver.** A sender can *enqueue* megabytes that never arrive; counting them invents throughput that never existed. Measure at the **`bench-sink`** (or the receiving app), not the sender. A past "447 KB/s per room" was a sender-side count — the delivered rate was a fraction of it.
2. **Use incompressible data.** Carriers compress (the batched codec applies zstd). Push a compressible file — a page of zeros, a text blob, a public `10mb.test` — and you measure the *compressor*, not the carrier: past runs were inflated **10–30×** this way. Keep `--bench-compressible` **off** (the default), feed random/incompressible bytes, and the number is real.

## The built-in bench pair

Measure raw goodput through a carrier without touching the host network:

```bash
# Sender: push 100 MB of incompressible data through a carrier
./openflux --role=bench-send --bench-bytes=100 --transport=<id> --url="..."

# Receiver: measure delivered goodput
./openflux --role=bench-sink --transport=<id> --url="..."
```

`bench-send`/`bench-sink` isolate the carrier from the OS network stack, so you're measuring the transport, not your uplink. `BENCH_SEND_KBPS` paces the sender to study behaviour under a fixed offered load.

## Cross-check against wire counters

A bench number should agree with independent evidence: the carrier's own byte counters, the service's network panel, or a packet count. If `bench-sink` says X and the wire counters say 10X, something is compressing or being double-counted — trust the cross-check, not the headline.

## End-to-end vs. carrier-only

- **Carrier-only** (`bench-send`/`bench-sink`) answers "how fast is this carrier."
- **End-to-end** answers "does real traffic work": a **`curl` that returns 200 through the tunnel**, with the **client and the exit on different machines**. A loopback test proves nothing about a carrier that rides a remote service.

And **path matters**: the same carrier measured from two different client hosts can differ several-fold (one measured ~5× another purely from network path). Note where both ends sit when you record a number.

## Simulating bad networks

`SIM` / `SIM_AUTO` inject loss and latency so recovery, backpressure and striping can be exercised without waiting for a real bad network; `SIM_INFO` reports what was injected. Use these to reproduce a [[Recovery|stall]] or a lossy [[WebRTC-Media-Carriers|media]] path deterministically.

> **Invariants — do not break**
> - **Delivered, not sent.** Every quoted throughput is measured at the receiver.
> - **Incompressible data.** `--bench-compressible` stays off for any real number; cross-check against wire counters.
> - **Different machines, `curl` 200** for an end-to-end claim; loopback is not a result.
> - Record **both endpoints and the path** with every number — a speed without a path is not reproducible.
> - Never quote a speed that wasn't measured this way. "Untested" is an honest status; a fabricated number is not.

**See also:** [[Recovery]] · [[Backpressure]] · [[Striping-and-Lanes]] · [[Transport-Testing]] · [[Interop-Testing]] · [[Environment-Variables]]
