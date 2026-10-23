# Signing and Packaging `.flux`

**A script transport runs only if its bytes verify against a key the user's app or node trusts — the signature is the one gate, checked before the script is ever evaluated. This page is how a carrier is bundled, signed, and trusted.** Everything else about a script is unrestricted precisely because this gate holds.

> **Status / Canonical location** — Engine: `transport/script/` in `OpenFluxTeam/OpenFlux` — `trust.go` (`VerifyScript`, `OfficialKeyHex`, `officialKeys`, `InspectTrust`), `flux.go` (the package), `cmd/scriptsign` (the tool), `cmd/scriptbundle` (the bundler). Build scripts: `transport/script/js/build.sh <key>` (core-bundled scripts) and `OpenFluxTransports/scripts/build.sh <id> <key>` (released packages). Narrative: `docs/scripted-transports.md`.

---

## Two shippable forms

- **Bare script** — `<name>.js` plus a detached `<name>.js.sig`.
- **`.flux` package** — a zip of `manifest.json` + `main.js` (+ optional icon) + `package.sig`. The signature covers **all** of it, length-prefixed in a fixed order (`PackagePayload`), so a package's `name`/`author`/`description`/icon can't be swapped without invalidating it. This is the unit the apps and the node installer load, and the unit of an update.

The manifest (covered by the signature):

```json
{ "id": "example", "name": "example", "version": "1.0.0", "author": "OpenFlux",
  "description": "One neutral line: what this carrier rides.",
  "wire": 1, "api": 1,
  "update": ["https://raw.githubusercontent.com/p1neappleXpress/OpenFluxTransports/updates/example/update.json"] }
```

`id` is the stable identity (filed as `<id>.flux`); `version` **must equal** the script's `info().version` (`pack` checks); `wire` is the interop generation; `api` is the [[Script-Host-API|host-API]] generation. See [[Transport-Auto-Update]] for `update`/`wire`/`api` in depth.

## Bundle, then sign — in that order

If your script uses `require("./…")` (e.g. the [[Wizard-Kit-Reference|wizard kit]] or `lib/captcha.js`), those are **author-time only** — the runtime never loads a module from disk. `scriptbundle` inlines each local `require` into one flat, self-contained file:

```
scriptbundle -entry src/example.js -out example.js
```

Then **sign the output**, never the pre-bundled sources. (The bundler is a regex scan for this project's own sources, not a general JS parser.) `build.sh` does bundle-then-sign for you.

## The tool: `scriptsign`

| Subcommand | Does |
|---|---|
| `genkey` | Make an ed25519 keypair. |
| `sign` | Write a detached `<name>.js.sig`. |
| `verify` | Verify a bare script or a `.flux`. |
| `pack` | Build and sign a `.flux` from manifest + script (+ icon); checks `version == info().version`. |
| `index` | Write `update.json` from the built package, so `id`/`version`/`wire`/`api`/`sha256` can't disagree with what's published. |

## Trust: official vs author-pinned

- A transport is **official** when it verifies under a key in `officialKeys` (`OfficialKeyHex` is the one packages are signed with today). Official transports are the only ones an app updates **without asking** (`UpdateReport.autoOk`).
- Every other key is an **unknown author, pinned on first trust (TOFU)** — the key arrives with the [[Links-and-QR|share link]], not inside the package. The app shows a "trust this transport?" dialog built from `InspectTrust` / a `TrustReport` (name, version, params, signature `valid|invalid|unverified`, fingerprint, official/author) — computed **without running `open()` or touching the network**. The desktop app reaches this via `--inspect-script` (it has only the compiled core and shells out; always exits 0 — "untrusted" is a report field, not a failure).
- A third-party transport **never changes key through an update**; an update index announcing a different key is blocked (`key_changed`) — that's a new trust decision (re-import), not an update.

## Where the signing key lives, and rotation

- The private key is on the key holder's machine (`~/oflx-keys/script-signing.key`), **not** a CI secret — the `OpenFluxTransports` release workflow notices a missing `SIGNING_KEY` and a release is made by hand. Reference keys **by path only**; never commit or print one.
- **Rotating** takes two core releases: first add the new public key to `officialKeys` and ship it (every installed app now trusts both), then sign with the new key. An official transport re-signed under another official key is accepted and reported `NewKey`; the app re-pins. A kept-for-rollback previous version that predates the rotation is still accepted.
- A **leaked** key is removed from `officialKeys` in a release: anything it signed stops being first-party (updates are asked about), and the transports are re-signed under a new key shipped first in the list.

> **Invariants — do not break**
> - **No unsigned-but-trusted path.** A script is verified (`VerifyScript`, ed25519) before goja ever evaluates it. The freedom of the [[Script-Host-API|host API]] exists only because this gate holds.
> - **Sign the bundled output**, never the pre-bundle sources; `version` must equal `info().version`.
> - **A changed key is a new import, never an update** — don't try to ship a key change as an update.
> - The signing key is referenced by path, never committed or printed; releases are signed by hand, not in CI.
> - `InspectTrust` must stay side-effect-free — no `open()`, no network — so trust can be judged before anything runs.

**See also:** [[Write-a-Script-Transport]] · [[Script-Host-API]] · [[Transport-Auto-Update]] · [[Wizard-Kit-Reference]] · [[Conventions]] · [[Versioning-and-Release-Lines]]
