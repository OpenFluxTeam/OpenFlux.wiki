# Encrypted DNS in the Apps (DoH/DoT)

**On iOS the app resolves the device's DNS over an encrypted channel (DNS-over-TLS), because the local network's resolver may give wrong answers for the hosts the carriers need. On the other platforms, DNS is resolved at the exit once traffic is in the tunnel.**

> **Status / Canonical location** — Core **v0.15.1**. iOS: `mobile/ios` — `OpenFluxSetDoTResolver`, `dnsOverTLS`, `defaultDoTServers`; the extension points `net.DefaultResolver` at a secure dialer. Exit/CLI: `OPENFLUX_DNS` picks the resolver the exit uses. Android/Desktop don't ship an in-app DoH/DoT resolver today.

---

## Why encrypted DNS

A device's own DNS resolver may return **wrong answers for the hosts a carrier rides** — so the app couldn't even reach the carrier to build the tunnel. The iOS client therefore resolves those lookups itself over **DNS-over-TLS (DoT)**: an encrypted query to a trusted resolver the local network can't tamper with.

## On iOS

- The packet-tunnel extension sets the Go client's `net.DefaultResolver` to a **secure DoT dialer** (`dialSecureDNS` → `dnsOverTLS`), with `OpenFluxSetDoTResolver` taking a `;`-separated list of DoT upstreams (there are sensible defaults).
- The extension **excludes the DoT resolvers** (and the carrier's own backend) from the tunnel, so those queries go out directly and don't loop back into the tunnel it's still building.
- This is also what makes **domain routing** possible on iOS: because the extension sees every DNS query and its answer, it can send matched domains direct ([[Routing-and-Geosite]]).

## On Android and Desktop

These apps don't run an in-app DoH/DoT resolver. Instead, once traffic is in the tunnel, **DNS is resolved at the exit** — the query leaves from the exit's network, not the device's. In the [[StreamNet-and-Fake-DNS|stream-mode]] full tunnel the app answers lookups locally with placeholder addresses and the **name is opened at the exit**, so no lookup leaves the device in the clear there either.

## On the exit

An exit picks its resolver with **`OPENFLUX_DNS`** ([[Environment-Variables]]) — useful when the exit host's default resolver isn't what you want for destination lookups.

> **Invariants — do not break**
> - iOS resolves over **DoT** because the local resolver may be poisoned for carrier hosts — keep the secure resolver, and keep the DoT upstreams **excluded** from the tunnel.
> - Don't claim Android/Desktop run an in-app DoH resolver — they resolve **at the exit** (or by-name at the exit in stream mode).
> - A name must not be resolved by the device's untrusted resolver when the whole point is to reach a possibly-poisoned host.

**See also:** [[Routing-and-Geosite]] · [[StreamNet-and-Fake-DNS]] · [[iOS-App-and-C-API]] · [[Environment-Variables]] · [[Install-iOS]] · [[Troubleshooting]]
