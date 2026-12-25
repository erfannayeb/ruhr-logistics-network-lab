# NetBox – Network Source of Truth

The whole Ruhr Logistics network is documented in **NetBox** (hosted on the NetBox Cloud free plan). NetBox answers the questions a NOC asks every day: *What is connected to this port? Which IP is free? Where is this device?*

## What is documented
| Area | Content | Status |
|---|---|---|
| **Organization** | Region *Ruhr*, 4 sites (HQ Bochum, Branch Dortmund, Branch Essen, simulated Internet) | ✅ Done |
| **Devices** | 23 devices with roles (edge, core, distribution, access, branch router, ISP, server, WLC, AP) | ✅ Done |
| **Interfaces** | Physical ports, Port-channels (L2 and L3 LACP), SVIs, loopbacks, subinterfaces, GRE tunnels | ✅ Done |
| **Cables** | Every link between devices, so a cable trace works end to end | ✅ Done |
| **IPAM** | VLANs per site, prefixes nested in site containers, /30 point-to-point links, /32 loopbacks, public NAT block, every IP assigned to its interface | ✅ Done |
| **Racks** | One rack per site with every device in its rack unit | 🔜 Coming |
| **HSRP** | FHRP groups per VLAN with virtual IPs and priorities (105 active / 100 standby) | 🔜 Coming |
| **VPN** | IKE and IPsec proposals, policies and profile, tunnel with both terminations | 🔜 Coming |
| **Contacts and journal** | NOC on-call, site IT and ISP support contacts; change log entries per site and device | 🔜 Coming |

## IP plan (summary)
| Range | Use |
|---|---|
| 10.10.0.0/16 | HQ Bochum (VLAN 10 users, 20 voice, 40 staff Wi-Fi, 50 guest Wi-Fi, 99 management) |
| 10.20.0.0/16 | Branch Dortmund (VLAN 10, 20, 30 servers, 99) |
| 10.30.0.0/16 | Branch Essen (VLAN 10, 20, 99) |
| 10.255.0.0/24 | Routed /30 links (core, distribution, edge) |
| 10.255.1.0/29 | GRE tunnels |
| 10.255.255.0/24 | Loopback0 /32 = OSPF router IDs |
| 203.0.113.64/28 | Public block (PAT pool, static NAT for SRV1) |

Gateway convention in every user, voice, Wi-Fi, server and management subnet: **.1 = HSRP virtual IP, .2 = DSW1, .3 = DSW2**.

## Screenshots

**Sites**

![Sites](screenshots/01-sites.png)

**Devices: 23 devices with role, site, type and primary IP**

![Devices](screenshots/02-devices.png)

**Prefixes: subnets nested per site, with VLAN, role and utilisation**

![Prefixes](screenshots/05-prefixes.png)

| Cable trace: HQ-DSW1 → HQ-ASW1 | IP addresses in the HQ management subnet |
|---|---|
| ![Cable trace](screenshots/04-cable-trace.png) | ![IP addresses](screenshots/06-ip-addresses.png) |

*Screenshots of interfaces, rack elevations and the VPN tunnel will be added together with the remaining parts.*

## Rebuild it yourself
All data is in [`csv/`](csv/) and can be loaded with NetBox's **Import** function (Upload File tab), in file order:
1. `csv/part1-core-data/` – `0-regions` → `a-sites` → … → `n-cables-extra`
2. `csv/part2-racks-hsrp-vpn-contacts/` – `07-racks` → … → `21-journal-entries` *(prepared, not imported yet)*

Notes:
- Some files reference objects by **ID** (site scope of prefixes, rack positions, contact and journal assignments). They assume a fresh NetBox instance where objects get IDs in import order.
- Field names can differ slightly between NetBox versions (tested on NetBox Cloud, December 2026).
- Contacts and e-mail addresses are fictional (`.example` domains).
