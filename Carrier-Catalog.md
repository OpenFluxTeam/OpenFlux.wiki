# Carriers

**OpenFlux rides ordinary web services as carriers. The individual carriers — which services, how to get a link for each, their wizards, limits, and status — are documented with the carriers themselves, in the separate open-source transports project, not in this wiki.**

> **Status / Canonical location** — By decision ([[ADR-010]]), this wiki covers the **core** and the **generic carrier mechanism**; it does not name specific carrier services or keep a catalog of them. The carrier catalog and per-carrier docs live in the **transports project** (currently `OpenFluxTransports`; the long-term home is a separate open-source site, TBD).

---

## Why the catalog isn't here

Carriers ride third-party services. The project keeps the public core wiki free of specific service names and per-service documentation — partly because the transports are a **separate open-source project** in the OpenFlux model (core + wiki in git; transports on their own site), and partly to keep the wiki a neutral description of the tool rather than a directory of who is being ridden. See [[ADR-010]] and [[ADR-008]].

## What this wiki *does* cover about carriers

The generic, service-agnostic side lives here:

- **[[What-is-a-Carrier]]** — the concept: an ordinary web service used as the pipe.
- **[[Native-vs-Script-Transports]]** — the two ways a carrier is built, and how the core's registry picks one.
- **[[Setup-Wizards]]** · **[[Transport-Prompts]]** · **[[Built-in-Browser]]** · **[[Sign-in-and-Capture]]** — the mechanisms a carrier uses to get set up and to pass a check or sign-in.
- **[[Striping-and-Lanes]]** · **[[Subscription-and-Delivery]]** — going faster, and how the two ends stay attached.
- **[[Script-Host-API]]** · **[[Write-a-Script-Transport]]** · **[[Wizard-Kit-Reference]]** · **[[Signing-and-Packaging-flux]]** — how to *build* a carrier (the extension mechanism).

## Where the actual carriers live

The catalog of carriers and each carrier's own page (get a link, its wizard, limits, status, known issues) is in the **transports project**. For now that is the `OpenFluxTransports` repository; check there before starting a carrier, and add or extend one there.

> **Invariants — do not break**
> - **No specific carrier/service name in this wiki** ([[ADR-010]]). If a page needs an example, it uses a generic family ("a document carrier", "a conference carrier") or an OpenFlux-internal type (`direct`, `script`, `mixed`).
> - The carrier catalog and per-carrier docs belong to the transports project; don't recreate a service list here.

**See also:** [[What-is-a-Carrier]] · [[Native-vs-Script-Transports]] · [[ADR-010]] · [[Write-a-Script-Transport]] · [[Status-and-Roadmap]]
