# Install (Android)

**Install the Android app from a release APK, allow installs from your browser or file manager, and open it. No account is needed to use it.**

> **Status / Canonical location** — `OpenFluxTeam/OpenFluxAndroid`, current **v3.10.3**. APKs on the repo's **releases page**, signed with one release key and checked against the release's `SHA256SUMS.txt`. The tunnel core is built into the APK (no separate download).

---

## Install

1. Open the [releases page](https://github.com/OpenFluxTeam/OpenFluxAndroid/releases/latest).
2. Download an APK:
   - **universal** — works on any phone, largest file; or
   - **per-processor** — `arm64-v8a` (most phones), `armeabi-v7a` (older phones), `x86` / `x86_64` (emulators). Smaller.
3. Your phone will ask to **allow installs** from the browser or file manager you used — allow it, then open the APK to install.
4. Launch the app. On first connect Android asks to **allow the VPN** — that's the app's `VpnService` taking the device's traffic into the tunnel.

## Verify what you downloaded (optional)

Each release lists `SHA256SUMS.txt`. Compare the APK's SHA-256 against it if you want to be sure the file is the published one. The app's own [[App-Auto-Update|updates]] do this check for you.

## First run

- **Add a connection** by pasting an [[Connect-with-a-Link|`openflux://` link]], scanning its QR with the camera, or pasting a subscription key — see [[Connect-with-a-Link]].
- **No account required.** Everything works without one; an optional account at `openflux.dev` is only for subscriptions ([[App-Ids-and-Sign-in]]).
- **Connect/disconnect** from the app, or add the [[Quick-Settings-Tile|quick-settings tile]].

## Which ABI?

If unsure, take the **universal** APK. The per-ABI builds just save space: nearly all modern phones are `arm64-v8a`.

> **Invariants — do not break**
> - Install only a **release APK** (signed, listed in `SHA256SUMS.txt`) — not a random rebuild.
> - No account is needed to connect; don't imply one is.
> - The core is **inside** the APK; there's no separate engine to install.

**See also:** [[Connect-with-a-Link]] · [[Quick-Settings-Tile]] · [[App-Auto-Update]] · [[Choosing-a-Connection]] · [[Troubleshooting]] · [[Install-Desktop]]
