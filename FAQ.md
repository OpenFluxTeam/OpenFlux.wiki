# FAQ

**Short answers to the questions new users ask. The theme throughout: OpenFlux is a neutral networking tool — a tunnel that carries your traffic over ordinary web services to an exit node, so you can reach the internet when a direct connection doesn't work.**

> **Status / Canonical location** — Answers reflect core **v0.15.1** and apps **v3.10.3**. Each links to the page with the detail.

---

**What is OpenFlux?**
A tunnel. Your device sends its traffic to an **[[Exit-Node-Basics|exit node]]** over one or more **[[What-is-a-Carrier|carriers]]** — ordinary web services the traffic rides inside — and the exit passes it on to the internet. See [[How-OpenFlux-Works]].

**Is it a VPN?**
It can work like one — a full-device tunnel (utun/Wintun/VpnService/packet tunnel) — or as a per-app SOCKS5/HTTP proxy ([[Inbounds-SOCKS5-HTTP-TUN]]). What's different is that the path to the exit can be an ordinary web service, not only a dedicated server, so it still works where a plain server connection doesn't.

**Do I need an account?**
No. Everything works without one. An optional account is only for **[[Per-User-and-Auto-Nodes|subscriptions]]** (a ready list of connections). ([[App-Ids-and-Sign-in]].)

**Is it free? Is it open source?**
The software is open source — the **core and this wiki live in git**, and the **carrier transports are a separate open-source project** ([[ADR-010]], [[Native-vs-Script-Transports]]). Running your own exit costs whatever your server or hosting costs; a subscription (if you use one) is separate.

**Is my traffic private?**
Between your device and the exit it's **AES-256-GCM encrypted** with a key ([[Encryption-and-Context-Rotation]]). The web service that carries the traffic then sees only ciphertext. (The one exception is the no-VPS [[Run-without-a-VPS|stream mode]] in its current form, where the carrier frames aren't separately encrypted — your apps' own TLS still protects content, but wrap it in the core's encryption for anything sensitive.)

**Which platforms?**
Android, Desktop (macOS + Windows), iOS, and the CLI — all driving the same core. See [[Install-Android]], [[Install-Desktop]], [[Install-iOS]].

**Who runs the exit?**
You can, on a cheap Linux server ([[Run-an-Exit]]), on hosting with no server at all ([[Run-without-a-VPS]]), or on a box you already own ([[Bring-Your-Own-Node]]). Or you connect to one someone shares with you via a link or a subscription.

**Why did a carrier ask me to sign in or pass a check?**
Some web services need a login or a one-time check before you can use them. The app opens a **[[Built-in-Browser|built-in browser]]** for it and keeps the result, so you're not asked every time ([[Sign-in-and-Capture]], [[Transport-Prompts]]).

**Is it safe to share my connection link?**
No — a link (and its QR) **carries the encryption key**. Treat it like a password; anyone who has it can use that connection ([[Make-Links-and-QR]], [[Keys-and-Secrets]]).

**Why can't I find a list of which services it uses here?**
By design. The wiki documents the **mechanism** — how a carrier plugs in — not which specific services are carriers. Those live in the transports project ([[ADR-010]]).

**It's slow / keeps reconnecting / won't connect.**
See [[Troubleshooting]] — usually a mangled link, a carrier that wants a sign-in, a single carrier's ceiling, or an exit that's down.

> **Invariants — do not break**
> - Keep the framing **neutral**: a tool to reach the internet, apolitical — never a circumvention/authority framing ([[Wiki-Style-Guide]]).
> - Answer **privacy honestly**, including the stream-mode caveat — don't overstate what's encrypted.
> - Don't **name specific carrier services** in an answer ([[ADR-010]]).

**See also:** [[How-OpenFlux-Works]] · [[Security-and-Privacy-Model]] · [[Troubleshooting]] · [[Connect-with-a-Link]] · [[Start-Here]]
