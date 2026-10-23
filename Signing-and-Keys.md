# Signing and Keys

**The keys OpenFlux uses to vouch for what it ships, and the rule for handling them: a script transport is signed so the apps run only code the project vouches for.**

> **Status / Canonical location** — Released. Script-transport signing: `core/transport/script/cmd/scriptsign` (produces a `.sig` or packs a `.flux`); verification against the official public key happens at load ([[ADR-006]]). Packaging detail: [[Signing-and-Packaging-flux]]. The node-binary integrity gate is separate — see [[Node-Install-Script]].

---

## Rule zero: keys by path, never by value

This wiki, and the logs, **never print key material** — not a private signing key, not an SSH private key, not a cookie value. Refer to a key by its **path** (e.g. `~/oflx-keys/script-signing.key`) or its **name**. A public key's fingerprint is fine to show for out-of-band comparison; a private key's bytes never appear anywhere.

## Script-transport signing

A script transport ships as a signed `.flux` ([[ADR-006]]). Two keys are involved:

- **The official signing key (private).** Held by the project; it signs every shipped `.flux`. Path-only here. Used by `scriptsign` at pack time.
- **The official public key.** Compiled into the apps/core as the value the loader verifies against. A `.flux` whose signature doesn't verify under it is **refused at the door**. This key is public by nature (it only verifies).

`scriptsign` produces a transport's `.sig` or packs the `.flux`; `scripttest`/`scriptbundle` are the companion dev tools. All three ship prebuilt in every nightly ([[Nightly-Channels]]) so a contributor can sign/test without a special setup. The full flow is in [[Signing-and-Packaging-flux]] and [[Write-a-Script-Transport]].

## Node-binary integrity (a different mechanism)

The exit-node installer does **not** use a code-signing key — it pins **SHA-256 hashes**. `node-release.yml` fails to publish if the built binary's hash doesn't match the one pinned in `deploy/node-install.sh`, and the installer verifies that hash on download. This keeps the installer and the release in lockstep. See [[Build-and-Releases]] and [[Node-Install-Script]].

## Provisioning keys (operators)

Deploying an exit over SSH uses the operator's own SSH key — the project neither holds nor ships it. The provisioning wizard runs over an existing SSH connection; keys are the operator's to manage. See [[Node-Provisioning]] and [[Keys-and-Secrets]].

## The connection secret (users)

The tunnel's encryption **secret** is not a signing key — it's the shared secret inside a [[Links-and-QR|link]], handled as a credential. It's covered in [[Keys-and-Secrets]] and [[Encryption-and-Context-Rotation]], not here.

> **Invariants — do not break**
> - **Never** print or commit a private key or secret value — path/name only, everywhere, including logs and examples.
> - The apps/installer verify a `.flux` against the official public key at load; don't add a path that loads unsigned or differently-keyed script code ([[ADR-006]]).
> - Node-binary integrity is **hash-pinning**, not code-signing — keep the two mechanisms distinct and both intact.

**See also:** [[Signing-and-Packaging-flux]] · [[ADR-006]] · [[Write-a-Script-Transport]] · [[Build-and-Releases]] · [[Node-Install-Script]] · [[Keys-and-Secrets]] · [[Encryption-and-Context-Rotation]]
