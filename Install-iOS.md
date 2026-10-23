# Install (iOS)

**Install the iOS app through TestFlight or the App Store, add a connection, and allow the VPN. iOS forwards whole packets through a system packet-tunnel extension.**

> **Status / Canonical location** — The iOS app lives in the core repo at `core/ios-app/` (SwiftUI); it's packaged and distributed via the App Store / TestFlight by `core/build_ios_app.sh`. The tunnel is the Go core bound through its [[iOS-App-and-C-API|C API]].

---

## Install

- Install from the **App Store**, or join the **TestFlight** beta if one is offered. (iOS apps aren't sideloaded like an Android APK — distribution goes through Apple.)
- On first connect, iOS asks to **allow the VPN configuration** — that's the app's `NEPacketTunnelProvider` taking your traffic into the tunnel.

## First run

- **Add a connection** by pasting an [[Connect-with-a-Link|`openflux://` link]] or scanning its QR, or a subscription key.
- **No account required** to connect; an account is only for subscriptions.

## What's different on iOS

- **Pure L3 forwarding.** The iOS client is a packet-tunnel extension that forwards IP packets; it has no SOCKS5/proxy mode like desktop.
- **UDP is conservative.** UDP falls back to TCP unless the app has enabled it for a known UDP-capable exit; physical-device QUIC isn't validated. Most traffic works over TCP ([[iOS-App-and-C-API]]).
- **Routing by domain** uses the geosite "direct" path — some domains can be sent direct instead of through the tunnel ([[Routing-and-Geosite]]).
- **Older builds** have no session-negotiation setting and must connect to a non-negotiated exit ([[Subscription-and-Delivery]]).

## Verify

App Store / TestFlight builds are signed by Apple's distribution chain; there's no `SHA256SUMS` step as on the other platforms.

> **Invariants — do not break**
> - iOS is **App Store / TestFlight** only — don't document sideloading an IPA as the user path.
> - iOS is **packet-tunnel (L3) forwarding**, no proxy mode — don't imply SOCKS5 on iOS.
> - UDP is **TCP-fallback by default**; QUIC on device isn't validated — set expectations accordingly.

**See also:** [[Connect-with-a-Link]] · [[iOS-App-and-C-API]] · [[Routing-and-Geosite]] · [[Choosing-a-Connection]] · [[Troubleshooting]] · [[Install-Android]]
