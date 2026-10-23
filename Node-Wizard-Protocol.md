# Node Wizard Protocol

**`--node-wizard` turns the `openflux` binary into a JSON-speaking provisioning backend: one request object per line in, one response per line out. It's how an app provisions a VDS (over SSH) or a no-VPS PHP node (over FTP) without reimplementing any of it per platform.**

> **Status / Canonical location** — Core **v0.15.1**. A standalone entry point (`--node-wizard` must be the **only** argument): `node_wizard.go`, `node_wizard_*.go`. SSH side: `provision/`; PHP side: `provision/phphost` (`phphost.Call`). Prose: `core/docs/node-provisioning.md`, `phpbox.md`.

---

## The shape

One JSON object per line, request → response:

```
Request:  {"id": 1, "method": "connect", "params": { … }}
Response: {"id": 1, "ok": true,  … }
      or  {"id": 1, "ok": false, "error": "…"}
```

Long operations also emit **progress** lines before the final response, so the app can show a live status. Secrets (SSH/sudo passwords, private key, channel key, FTP password) arrive **only on stdin** — never a flag or a log line.

## SSH methods (provision a VDS)

`newChannel`, `connect`, `disconnect`, `plan`, `apply`, `remove`, `checkDocument`, `createRooms`, `shareLink`.

- `connect` returns a new server's `{"hostKey": "…", "trust": true}` to compare before trusting; a changed key returns `"mismatch": true`.
- `plan` previews what `apply` will do; `apply` installs/updates a [[Nodes-and-Channels|channel]]; `remove` tears one down.
- `createRooms` makes the resources a room-creating carrier needs (kept by the node across restarts); `shareLink` builds the finished `openflux://` link ([[Make-Links-and-QR]]).

## PHP methods (provision a no-VPS node)

The **same dispatcher** serves `php.*`: `php.probe`, `php.deploy`, `php.check`, `php.start`, `php.stop`, `php.node`, `php.newRoom`, `php.link`, `php.remove` — the lifecycle of a [[Run-without-a-VPS|PHP exit]] on ordinary hosting, over FTP/FTPS.

## Every answer is a code, not prose

Both the SSH and PHP sides answer with a **fixed code** (`ftp_login`, `ftp_no_webroot`, `site_antibot`, `php_missing`, a host-key `mismatch`, …) — never free text. The **app words each code** for its own users, so the wording lives in the apps and the core stays a decision engine. (This is the same core-vs-apps split the whole project follows.)

## One protocol, three front ends

`phphost.Call` (and the SSH wizard) back all three clients identically:

- desktop — shells out to `--node-wizard` (methods `php.*` with progress lines);
- Android — `mobile.PhpCall` / `PhpProgress` / `PhpCancel`, `mobile.Node*`;
- iOS — `OpenFluxPhpCall` / `OpenFluxPhpCancel` / `OpenFluxPhpProgress`.

> **Invariants — do not break**
> - `--node-wizard` is the **only** argument when used — it's a standalone entry point, not a modifier.
> - Secrets arrive **only on stdin**; responses are **codes**, worded by the apps, never free text from the core.
> - Host-key changes surface as `mismatch` — never auto-trust.
> - One dispatcher serves all three clients — don't fork provisioning logic into an app.

**See also:** [[Node-Provisioning]] · [[Run-without-a-VPS]] · [[Node-Install-Script]] · [[The-Stream-Mux-Protocol]] · [[CLI-Reference]] · [[Make-Links-and-QR]]
