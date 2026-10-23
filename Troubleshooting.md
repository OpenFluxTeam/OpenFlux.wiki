# Troubleshooting

**The usual problems and what actually fixes them — adding a connection, getting the tunnel up, slow or flapping carriers, and prompts a carrier shows. Most come down to a mangled link, a carrier that needs a sign-in, or an exit that isn't there.**

> **Status / Canonical location** — Behaviour described against core **v0.15.1** and apps **v3.10.3**. Deeper references are linked per symptom. For logs, see [[Logging-Levels]] (app log) and [[Logging-and-Monitoring]] (node).

---

## A link won't add

- **"damaged" / won't parse** — the link got cut or mangled copying through a chat or terminal. Copy the **whole** link again. Links tolerate line breaks and padding but not a missing piece ([[Connect-with-a-Link]]).
- **"unsupported version" / "case changed"** — it isn't a current `openflux://v1/` link or its casing changed; get a fresh one.
- **"short secret" / "no transports"** — the link was built wrong; whoever made it should re-issue it ([[Link-Format-Spec]]).

## It won't connect

1. **A carrier wants a sign-in or check.** The app opens a [[Built-in-Browser|built-in browser]] for a login wall or a check — complete it, and the cookies are kept for next time ([[Sign-in-and-Capture]], [[Transport-Prompts]]).
2. **The exit is down or unreachable.** If every carrier is silent, the app re-handshakes on its own within ~a minute ([[Subscription-and-Delivery]]); if it keeps failing, the exit may be off or the **key/context** may not match what the exit runs — re-add from a current link.
3. **`direct` blocked, no fallback.** If the profile is `direct`-only and the network blocks it, it can't connect; use a profile that also has a web-service carrier ([[Choosing-a-Connection]]).
4. **Sign-in (subscription) fails.** Only subscription accounts need sign-in; an official build has the [[App-Ids-and-Sign-in|app id]] baked in. A self-built app with no app id can connect but can't sign in.

## It's slow or keeps switching

- **One carrier has a ceiling.** A single web-service carrier only moves so much; a profile with **lanes** or with `direct` is faster ([[Striping-and-Lanes]], [[Choosing-a-Connection]]).
- **Constant switching** means the preferred carrier keeps stalling — it may be throttled or blocked on this network. Try another network, re-order priorities, or another profile ([[Switching-Carriers]]).
- **It looks connected but nothing loads** — a carrier can be attached yet not actually carrying (a stall); the app should move off it ([[Recovery]]). If it doesn't recover, reconnect.

## UDP / QUIC issues

Some paths carry UDP poorly, and the no-VPS [[Run-without-a-VPS|stream mode]] is **TCP-only** — browsers fall back to TCP, which is expected. On iOS, UDP is TCP-fallback by default ([[Install-iOS]]). If a UDP app misbehaves, prefer a profile/exit that carries it well.

## Getting a useful log

Turn on the app's debug log (`-dd` level — sessions, carriers, handshakes) to see where it's stuck; keep **`--sensitive` off** so keys/cookies stay out of the log ([[Logging-Levels]]). For a node you run, [[Logging-and-Monitoring]] covers what to watch.

> **Invariants — do not break**
> - First suspect a **mangled link** (copy it whole) before assuming the connection is broken.
> - "Connected" means the **peer is heard** — an attached-but-silent carrier is the real failure to look for ([[Recovery]]).
> - Never ask a user to paste **`--sensitive`** output anywhere public — it contains secrets.

**See also:** [[Connect-with-a-Link]] · [[Choosing-a-Connection]] · [[Switching-Carriers]] · [[Sign-in-and-Capture]] · [[Built-in-Browser]] · [[FAQ]]
