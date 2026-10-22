# Write a Script Transport

**How to build a carrier as a script transport — one JavaScript file that implements an entire transport (dial, auth, framing, reconnect) on the [[Script-Host-API|host API]], signed and shipped as a `.flux`.** This is the default way to add a carrier (`ADR-009`); start here.

> **Status / Canonical location** — Write it in the standalone `p1neappleXpress/OpenFluxTransports` repo (`ADR-002`), one directory per carrier (`transports/<id>/`). The contract is `transport/script/js/template.js` in the core; the full author's guide is the SDK's `07-settings-and-setup-pages.md` and the other `OpenFluxSDK/docs`. Dev tools (`scriptsign`, `scripttest`, `scriptbundle`, `devhost`) live in `transport/script/cmd/`.

---

## The shape: one `Transport` object

A script is a global `Transport` with a few members. Keep the shape; delete what you don't need.

```js
var Transport = {
  info:   function ()      { return { name, version, cookieDomain, params, ... }; },
  open:   async function (cfg) { /* dial + auth; call setState(...) */ },
  write:  function (bytes) { /* send one packet (ArrayBuffer) */ },
  close:  function ()      { /* clean up on Stop() */ },
  onEvent: function (kind, payload) { /* optional: downward events */ },
  // settings: function (values) { return "<!doctype html>…"; }  // optional custom page
};
```

- **`info()`** — called once, synchronously, right after the file is evaluated (before `open()`). All fields optional except `name`. It declares identity (`name`, `version`), the cookie domain, channel hints (`mtu`, `reliable`, `ordered`, `halfDuplex`, `minIntervalMs` — all advisory; the default is plain passthrough), HTTP pool tuning, and **`params`** (below).
- **`open(cfg)`** — `cfg = {url, params:{…}}`. Do all dialing/auth here. It is **not** awaited by Go — return as soon as you've kicked off connecting, like a native `Start()`. Call `setState("connected")` the moment the link is usable; call the other states at every transition.
- **`write(bytes)`** — called once per queued packet, off the hot path; `bytes` is an ArrayBuffer (raw packet, no copy). Send it as a binary frame, or `base64.encode(bytes)` into a text protocol. **Throwing is safe and expected** when the socket momentarily isn't open — Go retries the same packet after a short backoff.
- **`close()`** — on `Stop()`. The core already clears your timers; close your sockets here.
- **`onEvent(kind, payload)`** — optional; the core's way to hand you something (a fresh cookie set as `"cookiesApplied"`, a captcha answer). Omit it if you never need it.
- **`settings(values)`** — optional; a custom settings page instead of the auto-generated one (runs like `info()`: no I/O, 3 s, sync). See [[Setup-Wizards]].

You receive packets and report status with the host globals `emit(bytes)`, `setState(...)`, and `raise(...)` — see [[Script-Host-API]].

## The lifecycle

```
evaluate → info() → open(cfg) ──setState("connecting"/"connected"/…)──▶ core
                        │                                   ▲
   write(bytes) ◀── core queues Send()                      │  emit(bytes) delivers a received packet up
                        │                                   │
   raise("needsSetup"/"captchaRequired"/…) ─▶ app browser   onEvent("cookiesApplied"/…) ◀── app
                        │
                     close() on Stop()
```

**Reconnect and keepalive are yours.** The core never retries `open()` or pings for you — put your backoff in `open()`'s `catch` and your keepalive on a `setInterval`. `IsConnected()` on the Go side is driven **only** by your `setState` calls.

## Asking the user for input

Declare what you need in `info().params`; the apps build the profile field and the [[Setup-Wizards|wizard page]] from it — no HTML to write. The **first** param is the profile's one input and arrives as `cfg.url`; every other param is a setting delivered in `cfg.params` (**always strings**, declared defaults filled in). Each param carries `key, label, type (text|url|secret|number|boolean|select|textarea), required, default, description, placeholder, options, min, max, pattern, group, advanced`. When fields aren't enough, raise a run-time setup page instead (`raise("needsSetup", {html|url, reason})`) — see [[Setup-Wizards]] and [[Transport-Prompts]].

## Package, sign, ship

A release is a signed `.flux`: a zip of `manifest.json` + `main.js` (+ optional icon) + `package.sig`, the signature covering all of it. The manifest (covered by the signature):

```json
{
  "id": "example",
  "name": "example",
  "version": "1.0.0",
  "author": "OpenFlux",
  "description": "One neutral line: what this carrier rides.",
  "wire": 1,
  "api": 1,
  "update": ["https://raw.githubusercontent.com/p1neappleXpress/OpenFluxTransports/updates/example/update.json"]
}
```

- `id` is the stable identity (the package is filed as `<id>.flux`); `version` must equal the script's own `info().version` (`scriptsign pack` checks).
- `wire` is the wire-format generation — same `wire` interoperates and updates safely; a different `wire` is breaking and both ends must update together.
- `api` is the [[Script-Host-API|host-API]] generation you wrote against; an older core refuses a newer one.
- Build & sign with `OpenFluxTransports/scripts/build.sh <id> <key>` (or `transport/script/js/build.sh <key>` for the core-bundled scripts). If your script uses `require("./…")`, [[Signing-and-Packaging-flux|scriptbundle]] inlines those **before** signing — sign the bundled output, never the sources. The project signing key is held by the key holder, not a CI secret; releases are made by hand. See [[Signing-and-Packaging-flux]].

## Test it

- **`scripttest`** — a live smoke test: loads the signed script exactly as the real factory does, runs it against a real URL, and prints every state/event/received packet until a deadline. `-settings` opens the wizard and prints what a Save would hand the script; `-open`/`-submit` drive a raised setup page; `-cookies-file` applies an out-of-band-solved session; `-burst`/`-burst-size` measure real submission throughput. Measure **delivered** bytes with a second peer, not just what you sent — see [[Benchmarking-and-Measurement]].
- **`devhost`** plays the app for a script under development (it's the reference for the setup-page contract).
- A carrier that also has a native twin must stay wire-compatible with it until the native one retires — [[Interop-Testing]].

## Where it lives, and updates

Your carrier's one home is `transports/<id>/` in the standalone repo (`ADR-002`). Publish an `update.json` next to the release (`scriptsign index` writes it from the built package so id/version/wire/api/sha can't disagree); the apps and nodes auto-update within the pinned key, same wire, and strictly-newer rules — see [[Transport-Auto-Update]]. New carriers are script, not native (`ADR-009`) — don't add a native case to the core registry.

> **Invariants — do not break**
> - Call `setState("connected")` when the link is actually usable; drive every transition. It is the only health signal.
> - **Don't fragment or reorder unless you opt in.** The default is passthrough — `write(bytes)` sends exactly what the core gave you.
> - **Reconnect/keepalive is the script's job**, not the core's.
> - Sign the **bundled** output; `version` must match `info().version`; a changed signing key is a new import, never an update.
> - One home for the carrier (standalone repo). New carriers are script. Keep a native twin wire-compatible until it's retired.

**See also:** [[Script-Host-API]] · [[Setup-Wizards]] · [[Transport-Prompts]] · [[Signing-and-Packaging-flux]] · [[Transport-Auto-Update]] · [[Native-vs-Script-Transports]] · [[Carrier-Catalog]] · [[Interop-Testing]]
