# Quick-Settings Tile

**Android has a quick-settings tile that connects and disconnects the tunnel without opening the app — one tap from the notification shade.**

> **Status / Canonical location** — `OpenFluxAndroid`, `androidApp/.../platform/ConnectTileService.kt` (an Android `TileService`). App **v3.10.3**. Android only — the desktop equivalent is the [[Install-Desktop|tray]] icon.

---

## Add the tile

1. Pull down the notification shade fully to show the quick-settings tiles.
2. Tap the **edit** (pencil) button.
3. Find the **OpenFlux** tile and drag it into the active area.

## Use it

- **Tap to connect / disconnect** your last-used connection. The tile reflects the state (off / connecting / connected), so you can see at a glance whether the tunnel is up.
- It acts on the current profile — to **choose** a different connection, open the app ([[Choosing-a-Connection]]).
- The first connection still needs Android's **VPN permission**; once granted, the tile connects without further prompts.

## Why it exists

The common action is just "turn it on / off." The tile makes that a single tap from any screen, instead of opening the app each time — the same reason the desktop app lives in the tray.

> **Invariants — do not break**
> - The tile is a **shortcut**, not a separate connection path — it connects the current profile through the same session as the app.
> - It shows the **real** state (connecting vs connected = peer heard), not just "tapped."
> - Choosing/adding a connection stays in the app; the tile only toggles.

**See also:** [[Install-Android]] · [[Choosing-a-Connection]] · [[Switching-Carriers]] · [[App-Auto-Update]] · [[Troubleshooting]]
