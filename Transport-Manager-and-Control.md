# Transport Manager and Control

**Above the carriers sits a small control plane: a fixed, authenticated envelope that lets two peers negotiate, start and stop carriers, pass cookies, and raise out-of-band prompts — plus the manager that runs the carriers per session and the IPC that lets the app drive the core.**

> **Status / Canonical location** — Core **v0.15.1**. Wire format: `transport/control/` (`control.go`, `capabilities.go`, `subtypes.go`, `cookies.go`, `transports.go`). Per-session runtime: `transport/manager/`. App↔core: `transport/ipc/` + root `ipc_handler.go`; out-of-band errors: `transport/error_notifier.go`; local check proxy: `auth_proxy.go`.

---

## The control envelope

Everything that travels over a negotiated transport is one small, fixed-size **envelope** (78 bytes) plus a kind-specific tail. The `control` package only encodes/decodes bytes — the cryptography is the outer AES-GCM layer ([[Encryption-and-Context-Rotation]]) that authenticates the envelope. Every envelope starts with a 4-byte magic + a version byte, and names its sender **role** (the two peers must be opposite roles).

Three kinds:

| Kind | Carries |
|---|---|
| `KindHello` | the capability/role handshake, no payload |
| `KindIPv4` | exactly one complete IPv4 packet (the tunnelled traffic) |
| `KindControl` | an opaque control message — cookies, and future extensions |

## Capabilities

`KindHello` advertises a **`Capabilities`** bitmap (IPv4/TCP/UDP/ICMP-error support, max packet size, …). Each peer enables only the **intersection** of what both advertised — the negotiation described in [[Subscription-and-Delivery]]. The bitmap lives in `control` because it is part of the authenticated wire format, not of any one carrier.

## Control subtypes

Inside `KindControl`, a **`Subtype`** says what the message is:

- **Cookies** — `CookiesRequest` / `Response` / `Offer`. `CookiesPayload` is a `name → value` map with an optional `Domain` (empty means "the host of the document this carrier is attached to"). This is how a login captured on one end reaches the other — see [[Sign-in-and-Capture]].
- **Auth required** — `AuthRequiredPayload`, the out-of-band signal that a carrier needs a login/prompt before it can proceed ([[Transport-Prompts]]).
- **Transport control** — `TransportConfig` in `TransportStart` / `TransportStop`: a `Name` (a local id the client picks, e.g. `<id>-1`, `direct-main`), a `Type` (which carrier), a `URL`, and a free-form `Params` bag (tokens, room lists, dial addresses). The exit reports back with `TransportStatus` / `TransportStatusList`. This is how an exit is told **which carriers to bring up** — the basis of [[Per-User-and-Auto-Nodes|auto-node provisioning]].

## The manager and IPC

- The **manager** (`transport/manager/`) owns the carriers, cookies and liveness checks for one session — it brings carriers up per the control messages, tracks which are "working" ([[Recovery]]), and holds the cookie jars.
- **IPC** (`transport/ipc/`, `ipc_handler.go`) is a Unix socket the app talks to the core over: it delivers captured cookies into the core and carries [[Transport-Prompts|prompt]] requests out to the app. `--ipc-socket` names it.
- **`error_notifier.go`** is the out-of-band path for a carrier to raise a captcha/login need to whoever is driving (the app, or a CLI handler); **`auth_proxy.go`** is the small local HTTP proxy an exit uses for its own checks.

> **Invariants — do not break**
> - The envelope is **authenticated by the outer AES-GCM layer** — the `control` package never does crypto itself; don't move keys into it.
> - Roles are **opposite** on the two peers, and capabilities are the **intersection** — never enable one a peer didn't advertise.
> - Control messages are **typed subtypes with fixed payloads**, round-trip-tested; extend via a new subtype, don't overload an existing one.
> - A cookie's empty `Domain` means "this carrier's current host" — preserve that default.
> - The FTP/login secrets that flow over IPC travel **only** through the socket, never a flag or a log line.

**See also:** [[Subscription-and-Delivery]] · [[Sign-in-and-Capture]] · [[Transport-Prompts]] · [[Per-User-and-Auto-Nodes]] · [[Encryption-and-Context-Rotation]] · [[Recovery]]
