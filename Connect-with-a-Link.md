# Connect with a Link

**One `openflux://` link (or its QR) carries a whole connection — the carriers, their priorities, the key, the codec. Paste it or scan it and you're set up; no manual keys or URLs. A subscription key instead fetches a list of connections for you.**

> **Status / Canonical location** — Core **v0.15.1**, the `share` package (every app reads links with the same core code — [[Link-Format-Spec]], [[Share-Link-Parser-WASM]]). Subscription keys: the `subscription` package ([[Per-User-and-Auto-Nodes]]).

---

## Three ways to add a connection

1. **Paste an `openflux://` link.** Copy it from whoever runs the exit and paste it into the app's "add connection" field. It sets up every carrier, priority and the key at once.
2. **Scan a QR.** The same link as a QR — the app's camera reads it in. Handy when the link is on another screen.
3. **Paste a subscription key.** A shorter key that points the app at a subscription; the app then fetches your **list of connections** (profiles) and keeps it current ([[Per-User-and-Auto-Nodes]]). The app can tell a subscription key from a plain link automatically.

## What's inside a link

A link is a compressed, versioned blob (`openflux://v1/…`) holding the connection's **carriers and targets**, their **priorities**, the **encryption key**, the **codec**, and the mode. Because it carries the key, **treat a link and its QR like a password** — anyone with it can use that connection. See [[Links-and-QR]] for the concept and [[Link-Format-Spec]] for the exact format.

## If the link won't take

The app shows a specific reason (the same fixed set of codes on every platform — [[Link-Format-Spec]]):

- **"damaged"** — the link got mangled or cut pasting through a chat or terminal; copy it again, whole. Links tolerate line breaks and padding, but not a missing piece.
- **"unsupported version" / "case changed"** — the link isn't a current `openflux://v1/` link, or its casing was altered.
- **"short secret" / "no transports"** — the link was built wrong; ask whoever made it to re-issue it.

See [[Troubleshooting]] for connecting problems after a link is accepted.

> **Invariants — do not break**
> - A link/QR **carries the key** — it's as sensitive as a password; don't paste one into a public place.
> - Every app reads links with the **same core parser** — a link made anywhere works everywhere ([[Share-Link-Parser-WASM]]).
> - A failed link shows a **reason code**, worded by the app — copy the whole link again before assuming it's broken.

**See also:** [[Links-and-QR]] · [[Link-Format-Spec]] · [[Choosing-a-Connection]] · [[Per-User-and-Auto-Nodes]] · [[Troubleshooting]] · [[Switching-Carriers]]
