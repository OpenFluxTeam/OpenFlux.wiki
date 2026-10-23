# Interop Testing

**OpenFlux has several implementations of the same ideas — a native carrier and its script port, a Go exit and a PHP exit, four client platforms — and they all have to interoperate. Interop testing proves a client built one way talks to an exit built another, across every wire it claims to support.**

> **Status / Canonical location** — Core **v0.15.1**. CI: `.github/workflows/ci.yml` (`go test ./...` ±`-race`, `go vet`, the cross-build matrix, the isolated `l3` netns test). Live interop points at a real exit/doc/key/host via the `OPENFLUX_TEST_*` environment ([[Environment-Variables]]). Format-freeze: `share/compat_test.go`.

---

## The pairs that must interoperate

| One side | Other side | What's being proven |
|---|---|---|
| A **native** carrier | its **script** port | both speak the same on-carrier format at the same `wire` ([[Native-vs-Script-Transports]]) |
| A **client** | an **exit** on either backend | the same client works against `l3` and `l4` ([[L3-and-L4-Backends]]) |
| A **packet** client | a **stream** exit | the [[The-Stream-Mux-Protocol|mux]] protocol matches (a Go stream exit stands in for the PHP one in tests) |
| **CLI / Android / iOS / Desktop** | each other's [[Link-Format-Spec|links]] | one parser, identical links everywhere |
| A **new build** | an **old link** | `share/compat_test.go` freezes old links as literals that must keep parsing |

## Same `wire`, or a coordinated break

Interop hinges on the `wire` generation ([[Wire-and-API-Versions]]): the **same** `wire` on both ends must interoperate, and a **different** `wire` is a deliberate break that requires both ends to update together. An interop test's job is to catch an *accidental* wire change — a native/script pair that silently stopped agreeing — before it ships.

## What CI covers, and what it can't

`ci.yml` runs the unit/race/vet suite, a cross-build matrix (linux/windows/darwin × amd64/arm64, plus linux/arm), and an **isolated Linux raw-socket/UDP/ICMP test** inside a disposable network namespace (`unshare --net`) that exercises `l3` without a real network. `node-install.yml` exercises the whole SSH install path against **ten Linux distributions** in systemd containers.

What CI **cannot** prove is a live carrier riding a real third-party service — those need a real account, document and network, driven by the `OPENFLUX_TEST_*` variables against a real exit. CI greenness is necessary, not sufficient: a carrier is proven by a [[Benchmarking-and-Measurement|200 through the tunnel, client≠exit]], not by a passing build.

## Pointing a live interop run at real endpoints

The `OPENFLUX_TEST_*` set (`OPENFLUX_TEST_DIRECT`, `_DOC`, `_KEY`, `_PINNED`, `_SSH`, `_USER`, `_ROOT_PASSWORD`, `_CORE_FILE`, `_CORE_SHA`, `_EXPECT`) hands the integration tests a real exit, document, key and SSH host so a build can be checked end-to-end. Keep those values out of logs — several are secrets.

> **Invariants — do not break**
> - A **native carrier and its script port** must interoperate at the same `wire` — add an interop check when you touch either.
> - The same **client** must work against **both** exit backends and against a **stream** exit; don't fork client behaviour per backend.
> - `share/compat_test.go` stays green — old links keep parsing across builds.
> - **CI green ≠ carrier proven.** A live carrier needs a real end-to-end run; don't claim interop from a unit build.
> - `OPENFLUX_TEST_*` carry secrets — never log them.

**See also:** [[Transport-Testing]] · [[Benchmarking-and-Measurement]] · [[Wire-and-API-Versions]] · [[Link-Format-Spec]] · [[L3-and-L4-Backends]] · [[The-Stream-Mux-Protocol]]
