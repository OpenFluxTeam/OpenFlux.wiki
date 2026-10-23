# Links and QR

**A whole OpenFlux profile — which carriers to use, the encryption secret, and how to reach the exit node — travels as one string (`openflux://…`) and its QR code. Open the link in the app and the device is set up.**

> **Status / Canonical location** — Released. Links are built and parsed by `share/` in core **v0.15.1** (CLI: `--share`, `--make-link`, `--parse-link` in `share_cli.go`); the apps parse them in-process, and a browser build parses them via [[Share-Link-Parser-WASM]]. This page is the **concept**; the step-by-step is [[Make-Links-and-QR]]; the byte-level format is [[Link-Format-Spec]].

---

## What a link is

A share link is the complete recipe a client needs to connect:

- the **carriers** the profile uses (and their parameters — which board, which document, which room);
- the **secret** the two ends encrypt against, and the **context** keys are derived from;
- the **exit node's** address (or how to find it through the carrier).

One string carries all of it. Its QR code is the same data, for setup by camera. There is nothing else to type — no separate server address, password, or carrier list.

## A link is a key

Because the link contains the **secret**, anyone who has the link can connect as you and read your traffic to that exit. **Treat a link like a password:**

- share it only over a channel you trust, to the person you mean to set up;
- a QR code on a screen or in a photo is the secret in the clear — don't post it publicly;
- to cut someone off, the exit node rotates its secret and you distribute a new link (see [[Keys-and-Secrets]]).

The wiki never prints a real link's secret in an example — placeholders only.

## Where links come from

- An **operator** who runs an exit node generates the link (or QR) for it and gives it to the people who will use that node — see [[Make-Links-and-QR]].
- A **user** receives a link and opens it: on mobile, tapping an `openflux://` link or scanning the QR hands it to the app; on desktop, paste it in. The app decodes it into a profile and connects. See [[Connect-with-a-Link]].

## One link, several carriers and lanes

A single link can describe a profile that uses more than one carrier, and one that **stripes** across several same-type carriers for speed — each parallel carrier is a lane (see [[Striping-and-Lanes]]). The link lists them; the client sets them all up at once.

## Why one string

Everything a connection needs is bound together so there is exactly one thing to move from the node operator to the user, and one thing for the user to act on. It also keeps the secret *with* the carrier/exit description — you can't accidentally connect to the right exit with the wrong key, or vice versa; if the link is wrong in any part, nothing decodes (see [[Encryption-and-Context-Rotation]]).

> **Invariants — do not break**
> - **A link contains the secret — it is a credential.** Never log a full link at a normal level, never print one in docs or examples, and never send one to a third-party service.
> - The link is the **single** unit of setup: carriers + secret + exit, together. Don't split a profile across a link plus some out-of-band field the user must also enter.
> - The `openflux://` scheme and format are defined once in [[Link-Format-Spec]]; this page stays conceptual and the how-to stays in [[Make-Links-and-QR]] — three altitudes, no duplication.

**See also:** [[How-OpenFlux-Works]] · [[Make-Links-and-QR]] · [[Link-Format-Spec]] · [[Connect-with-a-Link]] · [[Keys-and-Secrets]] · [[Striping-and-Lanes]] · [[Share-Link-Parser-WASM]]
