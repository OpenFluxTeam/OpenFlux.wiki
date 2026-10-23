# Share Link Parser (WASM)

**There is exactly one `openflux://` link parser in the project — the core's `share` package. Every surface that reads a link, including the PHP exit's web page in a browser, runs *that* parser, compiled to WebAssembly where it can't run as Go. One parser, identical results, secret never leaving the page.**

> **Status / Canonical location** — Core **v0.15.1**. The parser is the `share` package ([[Link-Format-Spec]]); the WASM build is `core/cmd/sharewasm`, embedded in the no-VPS PHP bundle (`deploy/phpbox`). Prose: `core/docs/links.md`, `core/docs/phpbox.md`.

---

## Why compile the parser to WASM

A [[Links-and-QR|link]] carries the encryption **secret**. The [[Run-without-a-VPS|no-VPS PHP exit]]'s status page lets an operator paste a link to render its QR for clients — but that parsing must happen **in the operator's browser**, so the secret never travels to the PHP host or anything on-path. The browser has no Go runtime, so the same `share` code is compiled to **WebAssembly** (`cmd/sharewasm`) and run client-side on the page.

The alternative — a second parser written in JavaScript — is exactly the duplication the project refuses: two parsers drift, and a link that one accepts the other mangles. Compiling the **one** parser avoids that.

## One parser, every client

The same `share.Read` / `share.Make` back **every** entry point:

- the CLI (`--parse-link` / `--make-link`);
- the Android and iOS bridges;
- the Desktop app;
- the PHP status page (via the WASM build).

So one configuration yields one link on every client, a link made anywhere reads everywhere, and an error is always one of a fixed set of `code`s ([[Link-Format-Spec#error-codes-sharecode|the Code* set]]) that each app words for its own users — never free text from the core. `share/compat_test.go` freezes old links so a format change can't silently break them.

## On the PHP page

The status page parses a pasted `openflux://` link and draws its QR **entirely in the browser** with the WASM parser. The secret in the link never leaves the browser tab — the PHP host sees only whatever the operator chooses to do with the rendered QR, not the key. See [[Run-without-a-VPS]].

> **Invariants — do not break**
> - **One parser.** New surfaces call `share.Read`/`share.Make` (natively or via the WASM build) — never hand-roll link parsing in JS, PHP, or an app.
> - The WASM parser runs **client-side**; a link's secret must not be sent to the PHP host or any server to be parsed.
> - Errors stay a **fixed code set**, worded by the apps; the core (and its WASM build) emit codes, not user text.
> - Keep `share/compat_test.go` green across builds — old links must keep reading.

**See also:** [[Link-Format-Spec]] · [[Links-and-QR]] · [[Run-without-a-VPS]] · [[Build-and-Releases]] · [[Source-of-Truth]]
