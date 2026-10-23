# Encryption and Context Rotation

**How OpenFlux keeps a carrier from reading your traffic: every byte is encrypted end to end between client and exit before it touches a carrier, using a secret only the two ends hold.**

> **Status / Canonical location** — Released, core **v0.15.1**. Implementation: `transport/encrypted.go` (`EncryptedTransport`, AES-256-GCM). Full wire layout for negotiated sessions: `core/PROTOCOL_NEGOTIATION.md`. The user-facing summary is in [[Security-and-Privacy-Model]].

---

## What protects the traffic

- **Cipher:** AES-256-GCM, authenticated. The carrier's provider only ever observes ciphertext.
- **Keys:** derived from a shared **secret** via scrypt. **Each direction** (client→exit, exit→client) uses its own derived key — compromising one direction's traffic doesn't help decrypt the other.
- **Replay protection:** every packet carries a random nonce and is checked against a bounded replay window (up to 4096 recent nonces), so a packet captured from a carrier can't be replayed back at either peer. Anyone with access to the underlying document/room can see the ciphertext; this is why replay defence matters.
- **Packet header:** a small header (magic `OFX`, a version byte) precedes the ciphertext.

**Secrecy comes exclusively from the secret.** Both peers must share it out of band — it travels inside the [[Links-and-QR|link]], which is why a link is a credential.

## What the context is

The **context** is a *public* per-session KDF salt — for example the exit's document URL (`--url`), or an explicit `--session-context=<str>`. It is **not** a secret: it only ensures both ends derive the same keys. If the two ends disagree on the context, the keys differ and nothing decodes.

Both peers must agree on the context. In a profile that uses a document carrier, the document's own URL is the natural context, so it comes along with the link for free.

## Context rotation and fallback

Different builds once derived the context slightly differently, and a mismatch used to drop every packet silently. The fallback makes a client try the candidate contexts until the exit answers — it weakens nothing, because the context is a public salt and every candidate still requires the secret.

| Timing (default) | Meaning |
|---|---|
| `contextFirstRotate` = **4 s** | A client that has **not** heard a single valid packet within 4 s of its first send moves to the next candidate context. |
| `contextRotateEvery` = **2 s** | …and keeps moving to the next candidate every 2 s while it keeps sending. |
| `contextUnlockAfter` = **2 min** | A client that *had* heard the peer but then hears nothing for 2 minutes while sending starts trying candidates again (the exit may have been reconfigured). |

`SetAlternateContexts` gives a transport the contexts a peer might have used; the exit answers under whichever context the client actually used.

## Negotiated vs classic

- **Negotiated session** (`--negotiate`): the capability handshake runs **inside** AES-GCM, confirms fresh random challenges and peer roles, and carries session IDs + a sequence number under a 4096-packet sliding replay window. It **never** falls back to an unencrypted or legacy peer. This is not forward secrecy or a key-exchange/rekey design — those are future work.
- **Classic** (single-transport with a key): AES-256-GCM with directional keys; `--encryption-key-file` sets the secret, `--session-context` or `--url` sets the context. Unset key = unencrypted (legacy, unchanged).

## What it is not

This encrypts the carrier hop (client ↔ exit). It does **not** hide traffic from the exit node, and it is not anonymity — see [[Security-and-Privacy-Model]].

> **Invariants — do not break**
> - Encryption happens **before** a carrier sees any byte; never add a plaintext carrier path.
> - The **secret** is the only source of secrecy; the **context** is a public salt. Never treat the context as secret or the secret as optional in a negotiated session.
> - **Fail closed:** a secret/context mismatch yields no connection, never a downgraded one. Negotiated mode must never fall back to unencrypted.
> - Per-direction keys, random nonce, bounded replay window — don't remove any of them.

**See also:** [[Security-and-Privacy-Model]] · [[Links-and-QR]] · [[Subscription-and-Delivery]] · [[Keys-and-Secrets]] · [[Wire-and-API-Versions]]
