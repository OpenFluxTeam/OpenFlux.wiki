# Keys and Secrets

**What's actually secret in an OpenFlux deployment, where each one lives, and the rules that keep them out of logs and process lists. Get this wrong and a link or a journal line hands someone your tunnel.**

> **Status / Canonical location** — Core **v0.15.1** + apps. Encryption key: `--encryption-key-file`. Cookie store: `--cookie-store`. App id: [[App-Ids-and-Sign-in]]. Subscription server config/keys: `/etc/openflux-sub/config.json`. The `--sensitive` gate: [[Logging-Levels]].

---

## The secrets, and where they live

| Secret | Where | Notes |
|---|---|---|
| **Encryption key** | `--encryption-key-file` (e.g. `secret.txt`), and **inside every `openflux://` link** | the shared AES-256-GCM secret both ends use. A link/QR is as sensitive as the key file ([[Make-Links-and-QR]]). |
| **Channel key** | each [[Nodes-and-Channels|channel]]'s config on the node | per-channel; rotating it re-issues that channel's link. |
| **Cookie store** | `--cookie-store` (default `./cookies-<transport>.json`) | captured logins/sessions — a live credential. Under `ProtectSystem=strict`, put it on a **writable** path. |
| **Account credentials** | carrier `--<id>-token` / cookies files | belong to one account; a token-based carrier is left out of shared links on purpose. |
| **SSH / sudo / FTP passwords, private key** | the [[Node-Wizard-Protocol|wizard]]'s **stdin only** | never a flag, never a log. |
| **Subscription server** | `/etc/openflux-sub/config.json`, pool/channel keys | the `opensub` service's state ([[Per-User-and-Auto-Nodes]]). |

## The app id is *not* a secret

An [[App-Ids-and-Sign-in|app id]] is an **identifier** that names a build to the sign-in service — it grants nothing on its own, so it ships inside app binaries. The user's resulting **session** is the secret, and it lives in the app's own storage. Don't confuse the two: don't log sessions, and don't treat the id as if it protected anything.

## The rules

- **Never log a key, token, cookie, or password.** `-dd`/`-ddd` deliberately stop short of secrets; only `--sensitive` unlocks them, and it stays **off** on anything that keeps logs, especially a node.
- **Secrets travel on stdin / the IPC pipe,** never on a command line (process lists are world-readable) — this is why the wizard takes passwords on stdin.
- **A link carries the key** — distribute it over a trusted channel, treat a QR photo as the key itself, and re-issue on rotation.
- **Rotate deliberately.** A fixed-channel pool's key rotates with `opensub rotate`; a per-user pool is not rotated as a group ([[Per-User-and-Auto-Nodes]]). Rotating the encryption key invalidates existing links for that channel.
- **No project name in a third-party `deviceName`/User-Agent** — a neutral one, per [[Conventions]]. (Not a secret, but an exposure the same discipline covers.)

## Hardened units need writable secret paths

Under systemd `ProtectSystem=strict`, the filesystem is read-only except where you allow writes. The cookie store **must** be on a writable path (`ReadWritePaths=`), or the node re-solves the same login on every restart ([[Server-Recipes]], [[Logging-and-Monitoring]]).

> **Invariants — do not break**
> - **Keys, tokens, cookies, passwords are never logged**; `--sensitive` is off on nodes.
> - Secrets go through **stdin/IPC**, never a command line or a flag that lands in a process list.
> - A **link = the key**; share it like the key file, re-issue on rotation.
> - The **app id is an identifier, the session is the secret** — don't swap their handling.
> - Under `ProtectSystem=strict`, the cookie store is on a **writable** path.

**See also:** [[App-Ids-and-Sign-in]] · [[Make-Links-and-QR]] · [[Logging-Levels]] · [[Logging-and-Monitoring]] · [[Server-Recipes]] · [[Per-User-and-Auto-Nodes]] · [[Conventions]]
