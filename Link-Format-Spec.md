# Link Format Spec (`openflux://`)

**The exact bytes of an `openflux://` link: a versioned, compressed, base64url-wrapped JSON config that sets a client up from one string or QR scan. [[Links-and-QR]] is the concept; this is the wire spec.**

> **Status / Canonical location** — Core, **v0.15.1**, the `share` package (`core/share/share.go`): `share.Config`, `Encode`/`Decode`/`PNG`/`Bitmap`/`Terminal`, `share.Read`/`share.Make`. Prose: `core/docs/links.md`. **Links are read and made by the core only** — every client (CLI, Android, iOS, Desktop, and the PHP status page via `cmd/sharewasm`) calls the same functions, so one config gives one link everywhere.

---

## The envelope

```
openflux://v1/<base64url(DEFLATE(JSON))>
```

The JSON payload is `share.Config`:

```json
{
  "name": "profile name (optional)",
  "negotiate": true,
  "codec": "batched",
  "secret": "shared encryption secret",
  "context": "encryption context (usually the exit's --url)",
  "mode": "",
  "transports": [
    {"type": "<carrier-id>", "url": "..."},
    {"type": "direct", "dial": "host:port"}
  ]
}
```

- **`secret`** is the encryption key — **the link and its QR are as sensitive as the key file.**
- **`context`** binds both ends' keys ([[Encryption-and-Context-Rotation]]); usually the exit's `--url`.
- **`mode`** is `""` for the classic packet tunnel or `"stream"` for a link to the [[Run-without-a-VPS|no-VPS PHP exit]]. A reader that predates the field ignores it; so a link is tagged `"stream"` **only** when it was actually made for stream mode (a classic reader can't run a stream exit).
- **`transports`** is the carrier list with the `type` = [[What-is-a-Carrier|carrier]] id and its target (`url`, or `dial` for `direct`). Priorities/ordering become a [[Subscription-and-Delivery|session]] on the client.

Some carriers are **not shareable** and are left out of a generated link: one whose access is a single account's token (the token is personal), and one whose rooms are created only at exit startup (there's no stable URL to embed).

## Making & parsing from the CLI

```bash
# Parse a link (or "-" for stdin) → {"config","context"} or {"error","code","param"}
./openflux --parse-link "openflux://v1/..."

# Build a link for a share config (or "-" for stdin) → {"link","config","context"} or the error
./openflux --make-link '{"transports":[{"type":"<carrier-id>","url":"..."}],"secret":"..."}'
```

## Error codes (`share.Code*`)

A parse/make error is **always** one of a fixed set of codes — never free text — so each app words it for its own users:

`not_link` · `unsupported_version` · `case_changed` · `damaged` (not base64url/DEFLATE — mangled or cut in transit) · `too_large` · `bad_payload` · `bad_config` · `no_transports` · `several_need_session` · `session_secret` · `short_secret` · `unknown_codec` · `not_shareable` · `unknown_transport` · `direct_no_dial` · `direct_needs_session` · `unknown_mode` · `stream_transport` · `stream_one_transport` · `stream_plain_only`.

## Robustness rules

- Links tolerate base64 padding, the standard alphabet, whitespace and line breaks — chat clients and terminals mangle them.
- A secret's **minimum length is counted in characters the way Kotlin counts them**, not bytes, so the same rule rejects a too-short secret identically on every client.
- `share/compat_test.go` freezes links written by earlier builds as literals that must keep parsing — a format change can't silently break an old link.

> **Invariants — do not break**
> - **One parser, every client.** New entry points call `share.Read`/`share.Make`; never hand-roll link parsing in an app, the CLI, or the PHP page.
> - Errors are **codes from the fixed set**, worded by the apps — the core never emits user-facing link text.
> - `secret` in a link is key material: UIs treat a link/QR like the key file.
> - Keep `share/compat_test.go` green — old links must keep reading. Bump `v1` → a new version rather than redefining it.
> - Carrier `type` ids are the transports project's to name ([[ADR-010]]); the spec shows the built-in `direct` and a generic `<carrier-id>`.

**See also:** [[Links-and-QR]] · [[Share-Link-Parser-WASM]] · [[Subscription-and-Delivery]] · [[Encryption-and-Context-Rotation]] · [[Wire-and-API-Versions]] · [[CLI-Flags]]
