<p align="center">
  <img src="assets/fleetnet-banner.svg" alt="UNSC FLEETNET, AS218293" width="100%" />
</p>

# UNSC FLEETNET

**AS218293 | Independently operated dual-stack network**

FLEETNET is how UNSC connects its sites to the public Internet using its own autonomous system. It grew from a BGP lab into an operating network with multiple transit providers, regional points of presence (POPs), and independently routed branches. The design gives each branch control over where it exits while keeping public routing separate from private site access.

## Architecture

```mermaid
flowchart LR
    Internet(["Internet transit"])
    POPs["FLEETNET POPs<br/>ANCHOR · ATHENS"]
    Branches["FLEETNET branches<br/>CITADEL · STRONGHOLD"]
    Internet <-->|"Public BGP"| POPs
    POPs <-->|"Direct branch attachments"| Branches
```

This view shows the established public-routing baseline, not every circuit. ANVIL is a separate expansion, and SANCTUM uses FLEETNET for selected household IPv4 egress.

| Layer | What it does |
| --- | --- |
| **Public routing** | MikroTik RouterOS CHRs exchange IPv4 and IPv6 routes with upstreams and carry branch reachability over WireGuard and BGP. |
| **Branch edge** | A branch selects its preferred POP. The POP selects its own upstream. Palo Alto firewalls enforce local security policy separately from transit selection. |
| **Route validation** | Routinator provides RPKI origin-validation data. Rejection of invalid origins has been verified on selected upstream import paths. |
| **Operations** | Graylog receives NetFlow from four FLEETNET routers. CrowdSec distributes decisions to enforcement points, including selected RouterOS POPs. |

Catalyst SD-WAN handles private intersite reachability. [DN42](https://github.com/ksmoove21/unsc-dn42) is a separate routing domain. Neither is FLEETNET’s public Internet transit.

## Sites and Roles

| Location | Role and status |
| --- | --- |
| **ANCHOR · Ashburn**, **ATHENS · New Jersey** | Operational dual-stack POPs. |
| **CITADEL · Maryland lab**, **STRONGHOLD · Cybertron** | Operational branch-routing baselines and local firewall handoffs. At CITADEL the CHR took over routing and tunnel processing while the CRS326 kept its Layer 2 role. |
| **SANCTUM · Maryland home** | FLEETNET IPv4 egress via ANCHOR; fallback to native WAN and return to FLEETNET verified. |
| **ANVIL · Ashburn** | POP expansion. Upstream BGP and the CITADEL tunnel are established; end-to-end service forwarding remains under validation. |
| **OUTPOST1 · Ashburn** | Separate service-hosting site in progress. ANVIL provides the public-routing role; private management via SD-WAN is part of the build. |

## Public Geofeed

[Geofeed CSV](https://ksmoove21.github.io/unsc-fleetnet/geofeed.csv) · [Source CSV](geofeed.csv) · [RFC 8805](https://www.rfc-editor.org/rfc/rfc8805.html)

## Explore UNSC

[Homelab showcase](https://github.com/ksmoove21/homelab) · [Citadel](https://github.com/ksmoove21/homelab/tree/main/networking/home-base) · [Sanctum](https://github.com/ksmoove21/homelab/tree/main/networking/sanctum)
