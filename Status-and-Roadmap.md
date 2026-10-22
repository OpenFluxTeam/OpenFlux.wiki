# Status and Roadmap

**What is already done, what is in progress, and what is deliberately not being done — so you extend existing work instead of starting it over.** Read this before you pick up a task.

> **Status / Canonical location** — A living snapshot, **as of 2026-10-23**. It is only as true as its last edit; dates and versions go stale. Verify a line against the repos before you rely on it, and update this page when you start or finish work (see *Invariants*).

---

## Components (latest released)

| Component | Released | Notes |
|---|---|---|
| Core / CLI | `v0.14.5` | `node-v1.7.3` runtime, `suite-v3.9.5` bundled transports. Feature branch `huinya` is ahead: native↔JS unification (`--native-scripts`), a media API for conference carriers, cups JS 1.3.0 — **not merged**. |
| Android | `v3.9.6` | Sign-in window can capture a site session by page (cookies+page); pruffme ships as `.flux`. On `feature/vk-mts-wizards`. |
| Desktop | `v3.7.0` | — |
| Shared client (KMP) | `v3.9.5` | cookies+page `LoginRequest` on `feature/signin-window-cookies`. |
| Transports (standalone) | per carrier | Setup-wizard work on `feature/mtslink-webrtc-vkteams`. |

## Carriers — wizard & readiness

7 of 12 carriers have a setup wizard; 5 do not. (Full per-carrier detail lives in the [[Carrier-Catalog]].)

| Carrier | Wizard | Notes |
|---|---|---|
| pruffme, boards, bitrix, mtslink | ✅ kit | On the shared wizard kit; tested in Node + goja + signed `.flux`. |
| vkteams, mtslink-webrtc, oneme-webrtc | ✅ hand-made | Own `setup_html.js`; could be ported to the kit later. |
| mailru | ⏳ next | Needs a view-only warning (a read-only link drops the socket on first write). |
| cupsonline | — | May not need one (the exit creates rooms; the client reads them from the link). Canonical JS is **1.3.0 on `huinya`**, not 1.1.0 standalone — see [[Source-of-Truth]] §4. |
| oneme-iceinject | — | Reuses the oneme-webrtc sign-in (which exists); live test blocked on expired tokens. |
| yandex, vyandex | ✖ skip | The anonymous editor was removed upstream; would need an account. |

## Recently landed (local, not pushed)

- **phpbox self-revival** via a screenshot service — `69ebeef` on `feature/striped-transport`. See [[Run-without-a-VPS]].
- **phpbox avito exit** + plain-carrier unwrap for `--mode=stream` — `9ac9516`, same branch.
- **Sign-in window cookies+page capture** — shared `8fd5f8d`, Android `d54e994`.

## Open decisions (decide before related work — record in [Decisions])

- **`ADR-002` — canonical home of a script transport** (standalone repo vs core-bundled vs split). Unblocks the transport-canonical rule in [Conventions]. *Open.*
- **Striping vs plain client for phpbox exits.** The app would stripe and not talk to a plain PHP exit; ship a compatible pair. *Open.*
- **DoH in the app and desktop.** `stream` mode is TCP-only, so full-tunnel DNS needs a `:443` resolver. *Backlog.*

## In progress

- **This wiki** — the steering layer is being drafted (`Start-Here`, `Source-of-Truth`, `Glossary`, `Conventions`, `Status-and-Roadmap`, `Run-without-a-VPS`); not yet published.
- **mailru setup wizard** — next carrier.

## Not being done (on purpose)

- **telemost / avito wizards** — native transports, no script-wizard mechanism.
- **yandex / vyandex wizards** — anonymous editor gone (above).
- **Research / recon / reverse-engineering in the wiki** — stays internal (`ADR-008`).

> **Invariants — do not break**
> - **Look here before starting a task.** Most duplicated work was work already done on a branch you hadn't checked.
> - This page carries an **as-of date**; a line without a recent date is a hint, not a fact — verify against the repos.
> - When you start or finish a piece of work, **update this page in the same change**, or it stops doing its job.
> - A version here is "released" only if it is a tag on the team org; branch work says its branch.

**See also:** [[Start-Here]] · [[Source-of-Truth]] · [[Carrier-Catalog]] · [Decisions] · [Conventions]
