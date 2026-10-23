# Desktop Build

**The Desktop app (macOS + Windows) is Kotlin/Compose Multiplatform. Like Android it binds the Go core and the `shared` submodule; unlike Android its full-tunnel inbound uses the OS's own adapters (utun / Wintun) and it needs elevation to take the default route.**

> **Status / Canonical location** — `OpenFluxTeam/OpenFluxDesktop` (Kotlin / Compose Multiplatform / Gradle) + its `shared` submodule. App **v3.10.3**. The tunnel engine is the Go core ([[L3-and-L4-Backends]], [[Inbounds-SOCKS5-HTTP-TUN]]); the client inbound is the core's utun (macOS) / Wintun (Windows) path.

---

## The pieces

- **Core** — the same Go tunnel, reached through the desktop binding of `mobile/`'s API (the `Node*` calls, share links, prompts, stats). A core change needs the binding rebuilt, same as [[Android-Build-Chain|Android]].
- **Shared** — setup pages, link parsing and model from the `shared` submodule ([[Shared-Client-and-Submodules]]).
- **UI** — Compose Multiplatform screens, built with Gradle, packaged per OS (mac `.app`/`.dmg`, Windows installer).

## Inbound & elevation

The desktop client is a **full-device tunnel** by default:

- **macOS** — a utun interface; the client watches its own sockets to install bypass routes, then takes the default route. No SOCKS5/gVisor on the client.
- **Windows** — a **Wintun** adapter: needs **administrator** and `wintun.dll` next to the binary. The core binds its *own* sockets (to carriers, to a direct exit) to the real interface via `netbind/` so carriers never loop into the tunnel; IPv6 is routed into the adapter and dropped so programs fall back to IPv4; the routes live only as long as the adapter.

Taking the default route needs elevation on both platforms; the app requests it when connecting.

## Sign-in on desktop

Sign-in opens the OpenFlux page in the **system browser** while the app listens on `127.0.0.1` on the first free port of **47621–47625**, then brings the user back. It needs an [[App-Ids-and-Sign-in|app id]] baked in (`-Popenflux.appId=…` / `OPENFLUX_APP_ID`), or the build can't sign in.

## Build

```bash
# with the shared submodule present and an app id
./gradlew packageDistributionForCurrentOS -Popenflux.appId=ofd_…
```

Mind the [[Shared-Client-and-Submodules|submodule ordering]]: a desktop build pins an exact `shared` commit, which must already be on the shared repo's canonical branch.

> **Invariants — do not break**
> - A **core change needs the binding rebuilt** — Gradle alone won't pick up a Go-side fix.
> - Windows full-tunnel relies on `netbind/` keeping the core's own sockets **off** the tunnel; don't route carrier traffic into the adapter.
> - The desktop sign-in loopback is **47621–47625**; keep that range (and the app-id requirement).
> - Pin `shared` to a **pushed** commit on its canonical branch, bumped **after** shared merges.

**See also:** [[Shared-Client-and-Submodules]] · [[Android-Build-Chain]] · [[iOS-Build]] · [[Inbounds-SOCKS5-HTTP-TUN]] · [[App-Ids-and-Sign-in]] · [[Install-Desktop]]
