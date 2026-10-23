# iOS Build

**iOS is the odd one out: no Kotlin, no `shared` submodule. The Go core is compiled to a C archive and linked into a SwiftUI app whose packet-tunnel extension does the forwarding. Two scripts do it: `build_ios.sh` (core → C archive) and `build_ios_app.sh` (app → IPA).**

> **Status / Canonical location** — The iOS app lives **inside the core repo** at `core/ios-app/` (SwiftUI, generated with XcodeGen); the Go→C bridge is `core/mobile/` built by `core/build_ios.sh`; packaging is `core/build_ios_app.sh`. Needs **Xcode 26.6+**, `xcodegen`, Go 1.26+. The C surface is documented in [[iOS-App-and-C-API]].

---

## Two scripts, two stages

1. **Core → C archive** — `build_ios.sh`:
   ```bash
   export CGO_ENABLED=1
   export CGO_CFLAGS="-isysroot $SDK_PATH -arch arm64 -miphoneos-version-min=13.0"
   go build -buildmode=c-archive ...     # → a .a + a generated C header
   ```
   Unlike Android's gomobile `.aar`, iOS uses a **C archive** (`-buildmode=c-archive`) with CGO on; the SwiftUI app calls the `OpenFlux*` C functions it exports ([[iOS-App-and-C-API]]). arm64, minimum iOS 13.0.

2. **App → IPA** — `build_ios_app.sh`:
   ```bash
   xcodegen generate                      # project.yml → OpenFlux.xcodeproj
   xcodebuild -scheme OpenFlux -configuration Release \
       -archivePath build/OpenFlux.xcarchive archive
   # → export App Store IPA → (optional) upload to TestFlight
   ```
   XcodeGen generates the Xcode project from `project.yml` (so the project file isn't hand-edited), then `xcodebuild` archives and exports.

## Why no `shared` submodule

The KMP `shared` library targets Android and Desktop. iOS instead gets the **same logic from the Go core** through the C API — link parsing via `OpenFluxShareEncode`/`Decode`, prompts via the `OpenFlux*Captcha*` bridge, and so on. That means a behaviour the apps share must stay consistent between the KMP `shared` library and the Go core; a divergence is a bug to reconcile, not a per-platform choice ([[Shared-Client-and-Submodules]]).

## Forwarding model

The iOS client is a **`NEPacketTunnelProvider`** doing pure L3 forwarding: device packets in, tunnel out. UDP is TCP-fallback by default unless the app calls `OpenFluxTunSetUDPEnabled(1)` for a known UDP-capable exit (reset to `0` when switching to an older exit). Physical-device QUIC isn't validated. Domain routing on iOS is the geosite/excluded-routes path ([[Routing-and-Geosite]]).

> **Invariants — do not break**
> - iOS binds the core as a **C archive** (`-buildmode=c-archive`, CGO on), not gomobile — keep the exported `OpenFlux*` surface stable.
> - The Xcode project is **generated** by XcodeGen from `project.yml`; don't hand-edit `OpenFlux.xcodeproj`.
> - iOS has **no `shared` submodule** — logic parity with the KMP library comes through the C API; reconcile divergence, don't fork.
> - UDP stays TCP-fallback unless explicitly enabled per exit; reset it when downgrading the exit.

**See also:** [[iOS-App-and-C-API]] · [[Android-Build-Chain]] · [[Desktop-Build]] · [[Shared-Client-and-Submodules]] · [[Routing-and-Geosite]] · [[Install-iOS]]
