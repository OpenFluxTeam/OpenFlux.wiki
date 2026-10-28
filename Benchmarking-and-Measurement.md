# Benchmarking and Measurement

**Most throughput numbers in this project's history were wrong the first time — because they counted bytes *sent* instead of *delivered*, or pushed *compressible* data through a compressing carrier. This page is the method that produces numbers you can trust. Follow it, or don't quote a speed.**

> **Status / Canonical location** — Core **v0.17.0** (nightly). `--role=bench-send` / `bench-sink`, `--bench-bytes`, `--bench-compressible` (`core/bench.go`); `BENCH_SEND_KBPS` paces a run. Loss/latency simulation: `SIM`, `SIM_AUTO`, `SIM_INFO`. Script-bench rigs live with the transports. The hard-won rules below are the project's measurement doctrine.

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

## Window length and warm-up

- **Pick a window long enough to clear slow-start.** TCP congestion windows take seconds to open on a fresh connection; a 20 s `curl` against a long-haul socks5 reads the slow-start ramp, not the steady state, and shows **1.5–2× less** than a 45 s window on the same path. Default to **≥45 s** for socks5h benches and **≥60 s** for anything bursty (SFU, striped).
- **Measure after pairing.** A real-time media carrier is not ready to carry bytes the moment the process starts: the handshake, candidate gathering and (for a striped tunnel) every lane finishing its subscriber path add up to 20–40 s. Wait for the carrier's own "ready" marker before you start the clock; counting the pairing in the window reads as a false regression.
- **One run is noise.** Repeat each A and each B at least three times, interleaved; room state (SFU caps, carrier back-off, intermediate relay load) drifts between runs.

## Regression gates for carrier changes

A change to the way a carrier pushes bytes — payload sizing, pacing, slot/channel setup, batch defaults — has to clear a measured gate before it ships. The project's rule is:

1. **Keep the sweep script that produced the current numbers.** It is the only answer to "did we break it." A sweep that lives in a session scratchpad is not a gate.
2. **Any PR to the carrier's hot path re-runs the sweep.** If the single-stream delivered throughput drops ≥20 % against the stored baseline, the PR does not merge until the regression is explained.
3. **Record both the pass numbers and the configuration that produced them** with the change, so the next person can tell what counts as "the same" sweep.
4. **Breaking numbers are not fixed by tightening the gate.** If the sweep script's result has drifted, re-measure on a quiet room; don't lower the expected number to pass a bad build.

> **Invariants — do not break**
> - **Delivered, not sent.** Every quoted throughput is measured at the receiver.
> - **Incompressible data.** `--bench-compressible` stays off for any real number; cross-check against wire counters.
> - **Different machines, `curl` 200** for an end-to-end claim; loopback is not a result.
> - Record **both endpoints and the path** with every number — a speed without a path is not reproducible.
> - Never quote a speed that wasn't measured this way. "Untested" is an honest status; a fabricated number is not.

**See also:** [[Recovery]] · [[Backpressure]] · [[Striping-and-Lanes]] · [[Transport-Testing]] · [[Interop-Testing]] · [[Environment-Variables]]
