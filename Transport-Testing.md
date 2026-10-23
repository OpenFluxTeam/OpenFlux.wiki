# Transport Testing

**A script transport has to be tried against the real service it rides and against the app it runs inside — not just unit-tested. The `script/` dev tools let you load a signed transport, drive its setup wizard, and run a live smoke test exactly as the app would.**

> **Status / Canonical location** — Core **v0.15.1**. Tools in `transport/script/cmd/` — `scripttest`, `scriptsign`, `scriptbundle` — plus `transport/script/devhost` (plays the app for a script) and `InspectTrust` / `InspectSettings`. Prose: `core/docs/scripted-transports.md`. The tools ship prebuilt in every [[Nightly-Channels|nightly]].

---

## `scripttest` — a live-network smoke test

`scripttest` loads a **signed** script transport and runs it against the real network, the way a user would:

- `-settings` — build and print the transport's [[Setup-Wizards|settings wizard]] from its `info().params` (via `InspectSettings`: runs like `Inspect`, no I/O, a 3-second sync cap);
- `-open` / `-submit` — drive a [[Transport-Prompts|prompt]] / setup page: open the page the script raises, submit a value back as the app would;
- then it starts the transport and moves real bytes.

It uses **`devhost`**, which plays the role of the app for a script under development — the same bridge the shipping apps implement, so a transport that works under `scripttest` works in the app.

## `scriptsign` — keys, signatures, packages

`scriptsign` is the signing tool ([[Signing-and-Packaging-flux]]):

- `genkey` — make an author ed25519 keypair;
- `sign` — write a detached `.sig` for a bare `.js`;
- `verify` — check a `.js` against a `.sig` + public key;
- `pack` — build and sign a `.flux` (checks the manifest `version` equals the script's own `info().version`);
- `index` — write the [[Transport-Auto-Update|update index]] from the built packages.

## `scriptbundle` — one file from many

`scriptbundle` inlines a script's local `require("./…")` modules into the single file that gets signed, so a transport can be developed as several source files but shipped as one. (Mind the `.flux` script traps — `require()` references are read even inside comments.)

## Trust before run

A downloaded transport is checked before it runs: `InspectTrust(data, sig, pubkeyHex, officialKeyHex)` reads it and reports whether the signature is valid, whether it's the **official** key, and the manifest's `wire`/`api`. The desktop app reaches this through `--inspect-script --data=<path> [--sig=<path>] [--pubkey=<hex>]`, which prints the JSON trust report. Never run an unsigned or mismatched transport outside a dev loop.

## What counts as "tested"

A transport isn't proven by a green unit test. The bar (see [[Benchmarking-and-Measurement]]):

- a **`curl` returning 200** through the tunnel it carries;
- **client and exit on different machines** (a loopback run proves nothing about a remote carrier);
- **delivered** throughput on **incompressible** data, if a speed is quoted.

> **Invariants — do not break**
> - Test a **signed** transport through **`devhost`/`scripttest`** — the same bridge the app uses — not a bespoke harness that diverges from the app.
> - A carrier is "working" only with a **200 through the tunnel, client≠exit**; don't mark it done on a unit test.
> - Verify trust (`InspectTrust`) before running a downloaded transport; the official-key check is not optional in shipping paths.
> - Carrier-specific test fixtures and credentials live with the carrier in the transports project ([[ADR-010]]), not here.

**See also:** [[Interop-Testing]] · [[Benchmarking-and-Measurement]] · [[Write-a-Script-Transport]] · [[Signing-and-Packaging-flux]] · [[Setup-Wizards]] · [[Transport-Auto-Update]]
