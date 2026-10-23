# Android Build Chain

**The Android app is Kotlin, but the tunnel is the Go core. `build_android.sh` turns the core into a `.aar` with gomobile; Gradle builds the app around it and the `shared` submodule. Three things bite every newcomer: the NDK version, the `.aar` staleness, and the app id.**

> **Status / Canonical location** — Core build script `core/build_android.sh` (gomobile `bind` from the `mobile/` package → `.aar`). App: `OpenFluxTeam/OpenFluxAndroid` (Kotlin/Gradle) + its `shared` submodule. App **v3.10.3**. Prebuilt core bindings also ride the [[Nightly-Channels|nightlies]].

---

## The two halves

1. **Core → `.aar`.** `build_android.sh` runs `gomobile bind` over the `mobile/` package. `mobile/` is a **separate Go module** (`mobile/go.mod`) exposing a public Go API (`IsConnected`, `CurrentTransport`, `MakeShareLink`, the `Node*` provisioning calls, prompt/update calls, …) that gomobile turns into Java/Kotlin bindings. The result is an `.aar` the app links.
2. **App around it.** The Gradle project builds the Kotlin UI, links the `.aar`, and pulls shared logic from the `shared` submodule ([[Shared-Client-and-Submodules]]).

## The NDK trap

`build_android.sh` needs the Android **NDK r27+**:

```bash
ANDROID_NDK_HOME="${ANDROID_NDK_HOME:-$HOME/Android/Sdk/ndk/27.0.12077973}"
```

An older NDK, or an unset `ANDROID_NDK_HOME`, fails at the LLVM toolchain lookup (`toolchains/llvm/prebuilt/<host>/bin`). The build links with explicit rpaths for Android's system libs and `-checklinkname=0`; don't strip those flags trying to "clean up" the ldflags.

## The staleness trap

The `.aar` is a **build artifact**. A Kotlin-only change rebuilds through Gradle, but a change to the **Go core** does nothing until you **re-run `build_android.sh`** to regenerate the `.aar`. Debugging "my core fix isn't in the app" almost always ends here: the app linked an old binding.

## The app-id trap

A build with no [[App-Ids-and-Sign-in|app id]] runs the tunnel but **cannot sign in**. Pass it at build time:

```bash
./gradlew assembleRelease -Popenflux.appId=ofa_… # or set OPENFLUX_APP_ID
```

CI reads the id from the `OPENFLUX_APP_ID` secret and **warns** when publishing a build with it unset.

## Carrier-specific note

The `mobile/` public API includes a few carrier-specific room-creation calls (used by node setup). Those are the **transports project's** concern to name and document ([[ADR-010]]); the app wires them generically through the `Node*` surface.

> **Invariants — do not break**
> - **NDK r27+**, `ANDROID_NDK_HOME` set — and keep the rpath/`-checklinkname=0` ldflags.
> - A **core change needs a fresh `.aar`** (`build_android.sh`); Gradle alone won't pick it up.
> - Build with an **app id** (`-Popenflux.appId` / `OPENFLUX_APP_ID`) or sign-in is dead.
> - `mobile/` is a **separate Go module** — keep its public API gomobile-compatible (exported types gomobile can bind).

**See also:** [[Shared-Client-and-Submodules]] · [[Desktop-Build]] · [[iOS-Build]] · [[App-Ids-and-Sign-in]] · [[Build-and-Releases]] · [[Install-Android]]
