# Make Links and QR

**The operator's job after a node runs: produce the `openflux://` link (and QR) that sets a client up in one scan, and hand it out safely. The link carries the key — so making and sharing it is a security step, not just a convenience.**

> **Status / Canonical location** — Core **v0.15.1**. `--share` / `--share-host` on an exit; `--make-link` / `--parse-link` as standalone tools; the wizard's `shareLink`; the WASM parser on the PHP status page. Concept: [[Links-and-QR]]; wire spec: [[Link-Format-Spec]].

---

## From a running exit (`--share`)

Add `--share` and the exit prints an `openflux://` link **and** a terminal QR for the carriers and key it's actually running:

```bash
./openflux --role=exit --mode=l3 --negotiate \
    --transports=direct:100,<carrier-id>:50 --direct-listen=0.0.0.0:8445 \
    --encryption-key-file=secret.txt --url="<carrier target>" \
    --share --share-host=<exit-public-ip>
```

- `--share-host` is the address clients dial for `direct` (default: the first public IPv4).
- Carriers that **can't** be shared are left out automatically: one whose access is a single account's token (it's personal), and one whose rooms are created only at startup (there's no stable URL). The link still works for the rest.

## From the wizard (`shareLink`)

When you provision through the app, the wizard's `shareLink` builds the link from the **same** priorities and encryption context the installer wrote to the node's config — so the link always matches what the node runs ([[Node-Provisioning]]). No manual copying of keys or URLs.

## Build or inspect a link by hand

```bash
# build a link for a share config (or "-" to read JSON from stdin)
./openflux --make-link '{"transports":[{"type":"<carrier-id>","url":"..."}],"secret":"..."}'

# parse one back to {"config","context"} or {"error","code",...}
./openflux --parse-link "openflux://v1/..."
```

The same core `share` code backs every client, so a link made anywhere reads everywhere ([[Share-Link-Parser-WASM]]). On the [[Run-without-a-VPS|no-VPS PHP exit]], the status page renders a pasted link's QR **in the browser** with the WASM parser — the secret never reaches the PHP host.

## Hand it out safely

The link **contains the encryption key.** Treat it and its QR exactly like the key file:

- send it over a channel you trust (not a public post);
- a QR photographed off a screen is as sensitive as the string;
- rotating the key means re-issuing the link.

> **Invariants — do not break**
> - A link/QR **carries the key** — it's secret ([[Keys-and-Secrets]]); never post one publicly or log it.
> - Links are made by the **core's `share` code** (natively or via WASM) on every client — never hand-roll link text in an app or script ([[Link-Format-Spec]]).
> - A `--share` link reflects the node's **real** config; don't distribute a link that doesn't match what the node runs.
> - Non-shareable carriers are **omitted** on purpose — don't force them into a link.

**See also:** [[Links-and-QR]] · [[Link-Format-Spec]] · [[Share-Link-Parser-WASM]] · [[Node-Provisioning]] · [[Keys-and-Secrets]] · [[Run-an-Exit]]
