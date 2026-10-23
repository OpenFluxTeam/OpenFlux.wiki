# Routing and Geosite

**Not everything needs to go through the tunnel. Split routing lets chosen destinations go *direct* from the device — a local or latency-sensitive service you don't want tunnelled — while the rest flows through the exit. This is a per-destination choice, made on the client.**

> **Status / Canonical location** — Core **v0.15.1**, in the mobile layer. Android: `mobile/split_dialer.go` (`splitDialer`, domain-suffix bypass) + `mobile/route.go` (which carrier the UI shows). iOS: `mobile/ios/geosite.go` (`setGeositeDirect`, GeoSite "direct" set via DoT + excluded routes). Per-app split tunnelling is **not** built.

---

## Two different jobs that share a page

**1. Which carrier am I on (display).** `route.go` tracks the carrier the running connection currently uses, for the UI: `CurrentTransport()` returns the carrier type (or `""` when disconnected) and, in a [[Subscription-and-Delivery|session]], follows failover between carriers. This is reporting, not routing.

**2. Which destinations bypass the tunnel (split routing).** This is the real routing, and it works differently on each platform because each OS exposes routing differently.

## Android — the split dialer

`splitDialer` wraps the encrypted tunnel dialer and dials **matched domains directly from the device** instead of through the exit — the app's "Маршрутизация" (*Routing*) split-routing presets and custom domains. Rules:

- Domains are **suffix-matched**: a bare `youtube.com` also matches `www.youtube.com`.
- The same direct-or-tunnel choice applies to UDP: `DialUDP` keeps SOCKS5 `UDP ASSOCIATE` available behind the split dialer (offered only when the dialer can dial UDP).

## iOS — geosite + excluded routes

On iOS the OS routes L3 traffic, and "direct" means **"excluded from the tunnel."** Routing by *domain* is only possible because the packet-tunnel extension already proxies every device DNS query over **DoT**, so it sees both the queried domain and the resolved IPs. `setGeositeDirect` loads a newline-separated domain-suffix list (leading `*.`/`.` and comments tolerated); when a domain matches the geosite **"direct"** set, its answer IPs are recorded and handed to the Swift provider, which adds them to the tunnel's `excludedRoutes`. That way a domain goes direct **even when its IP is on a foreign CDN** that no IP-based rule would catch.

## Why domain-based, not just IP-based

A pure GeoIP/IP rule can't follow a service that sits behind a shared CDN — the IP says nothing about the site. Matching the **domain** (and, on iOS, pinning the IPs that domain resolved to) routes by *what the user is actually reaching*, which is the only rule that stays correct as CDNs shuffle addresses.

> **Invariants — do not break**
> - Split routing is a **client-side** choice; the exit forwards whatever reaches it.
> - Domain matching is **suffix-based** and case-folded — keep the bare-domain-matches-subdomains rule identical across platforms.
> - iOS "direct" = **excluded route**; the DoT-seen answer IPs are what make domain routing possible there. Don't break the DNS-visibility path.
> - Per-app split tunnelling is **not implemented** — don't document it as if it were (if it is ever built, a `SO_BINDTODEVICE`-style socket-binding leak is the trap to design around).

**See also:** [[StreamNet-and-Fake-DNS]] · [[Inbounds-SOCKS5-HTTP-TUN]] · [[DoH-in-the-Apps]] · [[Subscription-and-Delivery]] · [[Architecture-Overview]]
