# Script Host API

**The set of globals the core gives a script transport — HTTP, WebSockets, UDP, WebRTC, its own loopback server, codecs, crypto, timers — plus the handful of calls it uses to hand packets and status back. This is the whole surface a carrier author programs against.** It is deliberately broad: a script can do real I/O, because the one gate is the signature on the file, not a sandbox.

> **Status / Canonical location** — The contract is `transport/script/js/template.js` in `OpenFluxTeam/OpenFlux` ("read that before writing one"); the Go implementation is `transport/script/host.go` and `host_webrtc.go`; the narrative is `docs/scripted-transports.md`. The host-API generation a script targets is its manifest `api` (default 1, `script.APIVersion`); a core that only knows an older generation refuses a newer package. This page tracks `api = 1`.

---

## The trust model behind "unrestricted"

Nothing below is capability-scoped — a script may dial anywhere and fetch anything. That is safe only because **the signature is checked before the file is ever evaluated** (`VerifyScript`, ed25519). A script ships as `<name>.js` + `<name>.js.sig` or as a signed `.flux`, verified against a key the exit/node trusts. Freedom inside the runtime is traded for a hard gate at the door. See [[Signing-and-Packaging-flux]] and [[Write-a-Script-Transport]].

## Execution model

Each transport instance gets **its own goja runtime**, single-threaded. All real I/O happens in Go; results are marshalled back onto that runtime's event loop, so your JS never blocks and two goroutines never touch one runtime. `setTimeout`/`setInterval` and every callback (`onmessage`, an `http.fetch` promise) run on that one loop. Real parallelism comes from Go via `concurrency.pool` (below), not from threads in JS.

## HTTP

```js
http.fetch(opts) -> Promise<{status, url, body, headers}>
```
`opts = {url, method, headers, body, redirect}`. The result's `url` is the **final** URL after redirects — compare it to what you asked for to notice a bounce to a login page. `redirect: "manual"` (default `"follow"`) stops Go auto-following so you see the 3xx and its `Location` yourself.

```js
http.newSession() -> Session { fetch(opts), cookies }
```
An **isolated** cookie jar + client pair (same dialer and pool tuning as the default). Use one per independent logical session on the same domain, so one session's cookies don't clobber another's. `session.cookies.get(url)` / `session.cookies.set(url, {name:value}, domain?)`.

## WebSocket

```js
ws.open(url, headers, opts?) -> Promise<Socket>
```
`opts.readTimeoutMs` resets before every read — a silent connection fires `onclose` instead of hanging the reader forever (omit/0 = no deadline). `Socket.send(text)` is a text frame; `Socket.send(bytes)` (ArrayBuffer/TypedArray) a binary frame. `Socket.onmessage = fn(textOrBytes)` (string for text, ArrayBuffer for binary), `Socket.onclose = fn(reason)`, `Socket.close()`. Handlers are read lazily on each dispatch, so re-assigning mid-connection is fine.

## UDP

```js
udp.open(remoteAddr, opts?) -> Promise<Socket>
```
A dial-only (connected) datagram socket, same shape as a WebSocket `Socket` (`send(bytes)`/`onmessage`/`onclose`/`close`). `opts.readTimeoutMs` as above.

## WebRTC

```js
webrtc.newPeerConnection({iceServers, iceTransportPolicy}) -> PeerConnection
```
`createDataChannel(label, {ordered, maxRetransmits})`, `createOffer()`/`createAnswer()` → sdp string, `setLocalDescription(type, sdp)`, `setRemoteDescription(type, sdp)` (`type: "offer"|"answer"`), `addIceCandidate({candidate, sdpMid, sdpMLineIndex})`, `close()`, and the callbacks `onicecandidate`, `onconnectionstatechange`, `oniceconnectionstatechange`, `ondatachannel`. A `DataChannel` has `send(bytesOrText)`, `onmessage`, `onopen`, `onclose`, `close()`. ICE/DTLS/SCTP are native (pion) and genuinely can't be JS; everything above — signaling, when to offer/answer, retry policy — is yours. This is the one carrier shape that is still native-only at the transport level (real-time WebRTC/SFU media); the DataChannel path is what the WebRTC carrier scripts use. See [[WebRTC-Media-Carriers]].

## HTTP server (a setup / login mini-app)

```js
httpserver.listen(handler, port?) -> Server { port, addr, close() }
```
A real HTTP server bound to **`127.0.0.1` only** — there is no host argument, by design: it is the one primitive another local process could reach, so it never listens off-loopback. `handler(req) -> response | Promise<response>`, with `req = {method, path, query, headers, body(ArrayBuffer)}` and `response = {status, headers, body(string|ArrayBuffer)}`. Point the app's browser at it with `raise("needsSetup", {url: "http://" + srv.addr + "/"})`; for a single static page, skip the server and pass inline `html` instead. See [[Setup-Wizards]].

## Cookies

```js
cookieJar.get() -> {name: value, ...}        // against info().cookieDomain
cookieJar.set({name: value, ...}, domain?)
```
The transport's own jar, scoped to `info().cookieDomain` (or its parent if `scopeCookiesToParentDomain`). The same jar `http.fetch` uses. Cookies supplied by the app after a sign-in arrive through `onEvent("cookiesApplied")` — see [[Sign-in-and-Capture]].

## Codecs & crypto

```js
base64.encode(bytes)->string   base64.decode(string)->ArrayBuffer
text.encode(string)->ArrayBuffer   text.decode(bytes)->string          // UTF-8
gzip.compress(bytes)/gzip.decompress(bytes)->ArrayBuffer
lz4.decompressBlock(bytes, expectedSize)->ArrayBuffer                   // BLOCK format, size up front
crypto.sha256(bytes)->ArrayBuffer
crypto.solvePow(prefixHexOrRaw, complexity)->{nonceHex, attempts}
```
`crypto.solvePow` is the one native-speed exception: a hash-based proof-of-work needs millions of attempts, and a per-attempt JS↔Go call would dwarf the hash. Everything *around* it stays in JS. Don't reach for a native primitive for anything a script can do itself.

## Concurrency & misc

```js
concurrency.pool(n) -> Pool { run(fn)->Promise, size() }
```
Gates at most `n` in-flight `fn()` calls through a Go semaphore; each `fn`'s own work still runs with real OS concurrency. This is how a high-fan-out transport gets parallelism despite goja being single-threaded.

`url.parse(str)` → `{href, protocol, hostname, host, pathname, search, hash}` (goja has no WHATWG `URL`). `setTimeout`/`setInterval`/`clearTimeout`/`clearInterval` and `console.log/warn/error` run on this transport's loop. `require("./local.js")` works **only at author time** — [[Signing-and-Packaging-flux|scriptbundle]] inlines local requires into one flat file before signing; the runtime never loads a module from disk.

## The Go ↔ JS boundary

These four are how a script talks to the core:

| Call | Direction | Meaning |
|---|---|---|
| `emit(bytes)` | JS → core | Deliver one received application packet up (ArrayBuffer/TypedArray, zero-copy). |
| `setState(state, errMsg?)` | JS → core | `"connecting"\|"connected"\|"reconnecting"\|"degraded"\|"dead"`. **The only thing that flips `IsConnected()`** — the core has no other way to know your link health. |
| `raise(kind, payload)` | JS → core/app | Upward out-of-band event. `"captchaRequired"` and `"needsSetup"` additionally reach the app's browser (`payload.url`/`payload.html`/`payload.reason`) as a [[Transport-Prompts|prompt]]; every other `kind` reaches the app's event log / `scripttest`. |
| `onEvent(kind, payload)` | core → JS | Your optional export for the reverse direction (e.g. `"cookiesApplied"`). A script that doesn't define it ignores the event. |

> **Invariants — do not break**
> - `setState` is the **only** signal of link health. If you connect and never call `setState("connected")`, the core thinks you're down.
> - Keep native-speed/native-capability exceptions **narrow and explicit** (`crypto.solvePow`, WebRTC's ICE/DTLS/SCTP). Don't push ordinary logic into Go to "make it faster"; grow the API deliberately, with a reason.
> - `httpserver.listen` is **loopback-only** — never expose a script's server off `127.0.0.1`.
> - One runtime per instance, single-threaded: never assume two callbacks run in parallel; get real parallelism from `concurrency.pool`, not from racing the loop.
> - The API is versioned (`api`). Adding to it bumps `script.APIVersion`; a script may rely only on what its declared `api` guarantees.

**See also:** [[Write-a-Script-Transport]] · [[Setup-Wizards]] · [[Transport-Prompts]] · [[Sign-in-and-Capture]] · [[Signing-and-Packaging-flux]] · [[Native-vs-Script-Transports]] · [[WebRTC-Media-Carriers]]
