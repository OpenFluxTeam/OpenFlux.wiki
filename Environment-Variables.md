# Environment Variables

**Flags are the supported surface ([[CLI-Flags]]); environment variables are mostly tuning and diagnostic knobs on top of them. Treat the list below as *current*, not as a stable API — a knob can change or vanish between releases.**

> **Status / Canonical location** — Core **v0.17.0** (nightly), read via `os.Getenv` across the core; the app id is read by the apps (`shared`/`android`/`desktop`). This page lists the **generic** (non-carrier) variables; a carrier's own `OPENFLUX_<ID>_*` / `<ID>_*` knobs are documented with that carrier in the transports project ([[ADR-010]]).

---

## Batching & codec

| Variable | Effect |
|---|---|
| `OPENFLUX_BATCH_BYTES` | target bytes per batched frame |
| `OPENFLUX_BATCH_COUNT` | max packets per batched frame |
| `OPENFLUX_BATCH_LINGER_MS` | how long a batch waits to fill before it's flushed |
| `OPENFLUX_TUNNEL_MTU` | force the inner tunnel's TUN endpoint MTU (`[576, 65000]`). Carriers declare a packet size via `CarrierMTUer` — the tunnel sizes to the smallest active one; this env overrides. Larger MTU = fewer packets per byte through the gVisor netstack, which measurably cheapens the per-byte path on long-lived carriers. Peer advertises its own MSS, so a 1500-only peer still gets 1460-byte segments. |
| `OPENFLUX_SCTP_MTU` | force the outbound SCTP MTU for script-host WebRTC data channels (vendored pion/sctp fork). Only affects transports that ride a DC — real-time media carriers that use RTP tracks ignore it. |
| `OPENFLUX_EXPERIMENTAL_WIRE_V3` | opt-in to the experimental packet wire (both ends; off by default) — see [[Wire-and-API-Versions]] |

## Striping (groups of lanes)

| Variable | Effect |
|---|---|
| `STRIPE_PACE` | pacing of pieces across lanes |
| `STRIPE_ACK_MS` | how often a lane acks (each ack is itself a carrier message) |
| `STRIPE_DUP` | allow/forbid duplicate copies on reliable lanes |
| `STRIPE_LANEWIN` | per-lane flow-control window |

See [[Striping-and-Lanes]] for what these tune.

## TCP-style link tuning

| Variable | Effect |
|---|---|
| `OPENFLUX_TCP_CC` | congestion-control choice for TCP-like carriers |
| `OPENFLUX_TCP_MIN_RTO_MS` | floor on the retransmit timeout |
| `OPENFLUX_TCP_RACK` | enable RACK-style loss detection |

## Exit / routing

| Variable | Effect |
|---|---|
| `OPENFLUX_DNS` | DNS resolver the exit uses for destination lookups |
| `OPENFLUX_L3_INTEGRATION` | gate for the `l3` integration tests (needs root/netns) |

## Subscription & simulation

| Variable | Effect |
|---|---|
| `OPENSUB_CONFIG` | path to a subscription/auto-node config ([[Per-User-and-Auto-Nodes]]) |
| `SIM`, `SIM_AUTO`, `SIM_INFO` | network-condition simulation for tests (loss/latency injection + reporting) |
| `BENCH_SEND_KBPS` | pace a `bench-send` run ([[Benchmarking-and-Measurement]]) |

## Apps

| Variable | Effect |
|---|---|
| `OPENFLUX_APP_ID` | the build's app id for the OpenFlux sign-in service; blank ⇒ sign-in is off. Also settable as the JVM/Gradle property `openflux.appId`. See [[App-Ids-and-Sign-in]]. |

## Test harness (not for normal runs)

`OPENFLUX_TEST_CORE_FILE`, `OPENFLUX_TEST_CORE_SHA`, `OPENFLUX_TEST_DIRECT`, `OPENFLUX_TEST_DOC`, `OPENFLUX_TEST_EXPECT`, `OPENFLUX_TEST_KEY`, `OPENFLUX_TEST_PINNED`, `OPENFLUX_TEST_ROOT_PASSWORD`, `OPENFLUX_TEST_SSH`, `OPENFLUX_TEST_USER` — point the integration/interop tests at a real exit, document, key and SSH host. See [[Interop-Testing]].

## Per-carrier knobs *(not listed here)*

A carrier may read its own `OPENFLUX_<ID>_*` or `<ID>_*` variables — live-mode toggles, rotation timings, protocol dumps, stripe counts, per-carrier batch sizes. Those are **diagnostic**, carrier-specific, and documented with the carrier in the transports project, not in this wiki ([[ADR-010]]).

> **Invariants — do not break**
> - Env vars are **tuning/diagnostics, not the supported interface** — a user-facing capability belongs on a [[CLI-Flags|flag]], not hidden in an env var.
> - Anything that unlocks secrets or raw dumps (`--sensitive`, carrier `*_DUMP` knobs) stays off by default and out of public logs ([[Logging-Levels]]).
> - Carrier-specific env vars are **not** enumerated in the wiki; keep them with the carrier ([[ADR-010]]).

**See also:** [[CLI-Flags]] · [[Logging-Levels]] · [[Striping-and-Lanes]] · [[Wire-and-API-Versions]] · [[Benchmarking-and-Measurement]] · [[App-Ids-and-Sign-in]]
