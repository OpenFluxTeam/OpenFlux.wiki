# Per-User and Auto Nodes

**Beyond handing out a single link, OpenFlux can run a *subscription*: a user pastes one key, and the app fetches a living list of the locations they may connect through — kept up to date, time-limited, and (for a per-user pool) backed by a node provisioned just for them.**

> **Status / Canonical location** — Core **v0.15.1**. Client side: the `subscription/` package (`invite.go`, `document.go`) — the core is the one place that fetches and checks a subscription, so every app behaves alike. Server side: `subscription/server/` + the `opensub` command, config `/etc/openflux-sub/config.json` (`OPENSUB_CONFIG`). Design: `core/docs/subscriptions.ru.md`.

---

## The subscription model

- A **subscription key** (an *invite*) is a short string the user pastes into the app. It says **where to fetch** the subscription document and **which certificate to trust** there. `LooksLikeInvite` lets the app tell a subscription key from a plain profile link on paste.
- The **document** the server answers with is the user's list of **profiles** — one per location, each a stable id (the app recognises it across updates), a display name, and an `openflux://` [[Links-and-QR|link]] with its key — plus a **status** and an **until** time. A non-active subscription returns **no** profiles.
- Because the **core** fetches and validates the document, the desktop (CLI) and Android apps behave identically — there's no per-app subscription logic to drift.

## Two kinds of automatic

- **Auto-node (in-session).** An exit that creates its own rooms publishes the joined links through its **room list**; the client **subscribes** to them rather than being handed static URLs ([[Subscription-and-Delivery]]). The operator doesn't pre-create or hand-copy rooms.
- **Per-user node (subscription service).** A pool in the subscription service can back each subscriber with their **own** node/channel, rather than sharing one fixed channel across a pool.

## Running the service (`opensub`)

`opensub` is the subscription service plus its owner commands (they call the admin API on the same machine):

```
opensub serve                 run the service (under systemd)
opensub status                certificate pin, locations, whether they read
opensub users | grant <login> <plan|days> | ban/unban <login>
opensub key-add <name> [days] [pools] | keys | key-extend <id> <days> | key-revoke <id>
opensub orders | paid <order>
opensub rotate <pool>         new key for a pool's FIXED channel (root; not per-user pools)
opensub config-example
```

- **Pools** group the locations a key may use. A **fixed-channel** pool shares one channel (rotate its key with `opensub rotate`); a **per-user** pool provisions a node per subscriber (and is *not* rotated as a group).
- Accounts, devices, plans and orders live in `subscription/server/`; the config is `/etc/openflux-sub/config.json`.

> **Invariants — do not break**
> - The **core** fetches and checks a subscription — don't reimplement it per app, or the apps drift.
> - A non-active subscription returns **no profiles**; the app shows status, never a stale profile list.
> - A profile's **stable id** is how the app tracks a location across updates — keep it stable when a link's details change.
> - `opensub rotate` is for a **fixed-channel** pool's key, **not** per-user pools; don't rotate a per-user pool as a group.
> - Subscription keys, the server config, and channel keys are **secret** ([[Keys-and-Secrets]]).

**See also:** [[Subscription-and-Delivery]] · [[Nodes-and-Channels]] · [[Node-Provisioning]] · [[Make-Links-and-QR]] · [[Keys-and-Secrets]] · [[Links-and-QR]]
