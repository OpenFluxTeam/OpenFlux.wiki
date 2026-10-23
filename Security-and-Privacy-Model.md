# Security and Privacy Model

**What OpenFlux protects, from whom, and what it does not — stated plainly so you can decide what to trust.**

> **Status / Canonical location** — Concept + current behaviour (core **v0.15.1**). The encryption wrapper is `transport/encrypted.go` (AES-256-GCM); context rotation and key derivation are described in [[Encryption-and-Context-Rotation]]. This page is the threat model; the mechanism pages are linked below.

---

## The short version

- **The carrier cannot read your traffic.** Everything is encrypted end to end — between your client and the exit node — before it ever touches a carrier. The carrier service only ever moves an opaque blob.
- **The exit node can see your traffic** as it leaves the tunnel, exactly like the exit of any VPN or proxy. Choose an exit you run yourself or an operator you trust.
- **A link is a credential.** It holds the secret; whoever has it can connect as you.

## Who sees what

| Party | Sees | Does not see |
|---|---|---|
| The **carrier** service (board, doc, call, chat) | That some account is using the service, and an opaque stream of bytes | The real destinations, the content, or that OpenFlux is involved (no project name is ever sent — [[ADR-005]]) |
| The **exit node** | Your decrypted traffic as it goes to the internet, and the destinations | Nothing extra — but this is the trust boundary: treat it like any VPN exit |
| A **network observer** between client and carrier | A normal connection to an ordinary web service | The tunnel's contents (encrypted) |
| Whoever holds your **link** | Everything you can do with it — it *is* the key | — |

## What the encryption binds to

Traffic is encrypted with a **secret** only the two ends hold, and keys are derived against a **context** both ends already agree on — for a document carrier, for example, the document's own address. If the two ends don't share the same secret *and* the same context, nothing decodes. This means:

- a carrier operator who copied the opaque bytes still cannot read them;
- a wrong or stale link fails closed — it doesn't connect insecurely, it just doesn't connect;
- the secret is rotated over time within a session (forward secrecy of the stream), see [[Encryption-and-Context-Rotation]].

## What OpenFlux deliberately does not do

- **It does not hide your traffic from the exit node.** That is inherent to being a tunnel — the exit has to put real traffic on the internet. Run your own node ([[Run-an-Exit]]) or the no-VPS exit ([[Run-without-a-VPS]]) if you want the exit to be yours.
- **It is not anonymity.** It carries your traffic over a different path; it is not a mix network and makes no claim about unlinkability.
- **It does not solve a site's own checks for you.** When a carrier service shows its own check, *you* pass it in the [[Built-in-Browser|built-in browser]] — OpenFlux never automates that (see [[Transport-Prompts]]).

## Keeping the secret safe

- The app stores profiles locally; a link's secret lives in the profile.
- Logs never print secrets or cookie values at a normal level — names are fine, values are not ([[Logging-Levels]]).
- To revoke access, rotate the node's secret and hand out a new link ([[Keys-and-Secrets]]).

## Sign-in and cookies

Some carriers need you to sign in to the underlying service through the [[Built-in-Browser|built-in browser]]; the session that results can be captured so the carrier can keep using it. Those cookies are handled as secrets — see [[Sign-in-and-Capture]]. A carrier never presents itself to the service as anything but an ordinary browser.

> **Invariants — do not break**
> - **End-to-end encryption against secret + context happens before any carrier sees a byte.** Never add a path where a carrier handles plaintext.
> - **Fail closed:** a mismatched secret/context must result in *no* connection, never a downgraded or unencrypted one.
> - Secrets, link bodies, and cookie *values* are never logged at a normal level or shown in docs; names only.
> - Be honest in user-facing text: the exit sees your traffic. Never imply OpenFlux hides traffic from its own exit or provides anonymity.

**See also:** [[How-OpenFlux-Works]] · [[Encryption-and-Context-Rotation]] · [[Links-and-QR]] · [[Keys-and-Secrets]] · [[Sign-in-and-Capture]] · [[Transport-Prompts]] · [[Run-an-Exit]]
