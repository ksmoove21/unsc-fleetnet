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

| Layer | What it does |
| --- | --- |
| **Public routing** | MikroTik RouterOS CHRs exchange IPv4 and IPv6 routes with upstreams and carry branch reachability over WireGuard and BGP. |
| **Branch edge** | A branch selects its preferred POP. The POP selects its own upstream. Palo Alto firewalls enforce local security policy separately from transit selection. |
| **Route validation** | Routinator provides RPKI origin-validation data. Selected upstream import policies reject RPKI-invalid origins. |
| **Operations** | Graylog receives NetFlow from four FLEETNET routers. CrowdSec distributes decisions to enforcement points, including selected RouterOS POPs. |

Catalyst SD-WAN provides private intersite connectivity. [DN42](https://github.com/ksmoove21/unsc-dn42) is a separate routing domain.

## Branch data flow

Outbound IPv4 TCP/UDP sessions and their replies through the FleetNET POPs, branch edges, and firewall NAT boundaries.

![FleetNET branch Internet NAT flows](assets/branch-data-flow.svg)

[PDF](docs/branch-data-flow.pdf) · [Editable SVG](assets/branch-data-flow.svg)

## Sites and Roles

| Location | Role and status |
| --- | --- |
| **ANCHOR · Ashburn**, **ATHENS · New Jersey** | Operational dual-stack POPs. |
| **CITADEL · Maryland lab**, **STRONGHOLD · Cybertron** | Branch routing and local firewall handoffs. CITADEL uses CHR for routing and tunnels and CRS326 for Layer 2 switching. |
| **SANCTUM · Maryland home** | Household IPv4 egress via ANCHOR, with native WAN fallback. |
| **ANVIL · Ashburn** | POP expansion with upstream BGP and a CITADEL tunnel. |
| **OUTPOST1 · Ashburn** | Service-hosting site in development. |

## Explore UNSC

[Homelab showcase](https://github.com/ksmoove21/homelab) · [Citadel](https://github.com/ksmoove21/homelab/tree/main/networking/home-base) · [Sanctum](https://github.com/ksmoove21/homelab/tree/main/networking/sanctum)
