# Transport Auto-Update

**A script transport can be updated after it ships — the app or node fetches a newer signed `.flux`, checks it the same way it checked the first one, and swaps it in, keeping the old copy so it can roll back.** This is what lets a carrier be fixed without a core or app release, and it is the mechanism `ADR-009` (script-first) leans on.

> **Status / Canonical location** — `transport/script` in `OpenFluxTeam/OpenFlux`: `CheckUpdate`/`ApplyUpdate`/`RollbackPackage`, `UpdateReport`. The index is written by `scriptsign index`. Trust rules are shared with [[Signing-and-Packaging-flux]]. CLI (desktop): `--check-script-update`, `--apply-script-update [--allow-wire-break]`, `--rollback-script`; mobile: `CheckScriptUpdate`, `ApplyScriptUpdate`, `RollbackScript`.

---

## The pieces

- The **unit of update** is the signed `.flux` (see [[Signing-and-Packaging-flux]]). Its manifest carries `update`: `https` URLs of the author's `update.json` — the first that answers wins, the rest are mirrors.
- **`update.json`** is written by `scriptsign index` from the built package, so `id`/`version`/`wire`/`api`/`sha256` can't disagree with what's actually published:

```json
{ "format": 1, "id": "example-carrier",
  "channels": { "stable": { "version": "1.4.0", "wire": 2, "api": 1,
                            "url": "example-carrier-1.4.0.flux", "sha256": "…",
                            "mirrors": ["https://…"], "notes": "…" } } }
```

## What makes an update acceptable

**Nothing in `update.json` is trusted by itself.** `CheckUpdate` / `ApplyUpdate` accept a package only if **all** of these hold:

1. It **verifies under the key the user pinned** when they first trusted this transport. A changed key is never an update — it is a new import with a new fingerprint (reported `key_changed`).
2. Its manifest **agrees with the index** (`id`, `version`, `wire`, `api`).
3. Its **hash matches** the index `sha256`.
4. It is **strictly newer** than what's installed.
5. **Every URL is `https`.**

A rejected update leaves the installed file untouched. An accepted one keeps the replaced file as `<id>.flux.prev`, and `RollbackPackage` swaps it back — re-verified on the way, so rollback fails closed too.

## `wire` and `api` — when an update is safe vs breaking

- **`wire`** is the wire-format generation. **Same `wire`** = a client and a node interoperate and the update is safe to apply on one side. A **different `wire`** is breaking: both ends must update together, so an app won't apply it silently (`--allow-wire-break`, or an explicit yes, is required).
- **`api`** is the [[Script-Host-API|host-API]] generation the script needs. A core that only knows an older `api` refuses the package — the update won't be offered where it can't run.

## Who gets updated without being asked

`UpdateReport` carries machine codes only (`status`, `code`, `wireBreak`, `official`, `autoOk`) — the apps own the wording. **`autoOk`** (install without asking) is true only for: a **first-party (official) key**, the **same wire**, and the **same author key**. Everything else — a wire break, a third-party transport, a key change — is asked about. See [[Signing-and-Packaging-flux]] for official vs author-pinned trust.

## On a node

A node keeps its transports current the same way, so an exit doesn't fall behind the clients that reach it; where supported it hot-swaps the updated carrier without dropping the tunnel, and falls back through a recovery ladder if a fetch fails. Keep a node's `wire` in step with the clients' — a `wire` bump is the one update both ends must take together.

> **Invariants — do not break**
> - **The pinned key is the root of trust.** An update must verify under it; a key change is a re-import, never an update.
> - **`update.json` is not trusted on its own** — manifest agreement, hash, strictly-newer, and https are all required.
> - **A `wire` bump is breaking** — never apply it to one side silently; both ends move together.
> - **Keep the previous version** (`<id>.flux.prev`) and re-verify on rollback — rollback fails closed.
> - The report is machine codes; **wording lives in the apps** (`core = logic, apps = words`).

**See also:** [[Signing-and-Packaging-flux]] · [[Write-a-Script-Transport]] · [[Script-Host-API]] · [[Versioning-and-Release-Lines]] · [[Native-vs-Script-Transports]] · [[Node-Updates-and-Hot-Swap]]
