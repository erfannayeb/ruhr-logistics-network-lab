# Ruhr Logistics GmbH – Enterprise Network Lab

![NetBox](https://img.shields.io/badge/NetBox-source%20of%20truth-00ADD8?style=flat-square) ![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white) ![Status](https://img.shields.io/badge/status-in%20progress-F57C00?style=flat-square)

![Devices in NetBox](netbox/screenshots/02-devices.png)

> 🚧 **Work in progress.** The core network documentation in NetBox is done (sites, devices, interfaces, cables, IPAM). Racks, HSRP, VPN, the Cisco Packet Tracer lab, configs and test results are coming next.

A fictional logistics company with three sites in the Ruhr area, designed and documented like a real enterprise network.

| Site | Role | Connection |
|---|---|---|
| **HQ Bochum** | Edge router, two core switches, HSRP distribution pair, access layer, wireless | Dual ISP (ISP1 primary, ISP2 backup) |
| **Branch Dortmund** | Distribution pair, access layer, server SRV1 | WAN link to the HQ core (carrier Ethernet in production) |
| **Branch Essen** | Small branch: router + switch | Own internet line, **GRE over IPsec** VPN to HQ |

## Technologies
VLANs · 802.1Q trunks · VTP transparent · LACP EtherChannel (L2 and L3) · Rapid PVST+ · HSRPv2 · OSPF (MD5, point-to-point) · static and floating default routes · NAT/PAT · DHCP relay · DNS · NTP · SNMP · Syslog · SSH · ACLs · port security · DHCP snooping · DAI · GRE over IPsec · **NetBox** (source of truth)

## Repository structure
| Folder | Content | Status |
|---|---|---|
| [`netbox/`](netbox/) | Network documentation in NetBox: sites, devices, interfaces, cables, VLANs, IPAM | ✅ Core done · racks, HSRP, VPN coming |
| `topology/` | Packet Tracer file and topology diagram | 🔜 Coming |
| `configs/` | Running configs per device (secrets removed) | 🔜 Coming |
| `tests/` | Failover and security test results | 🔜 Coming |

## Credits
The lab is based on the CCNA Mega Lab by Jeremy's IT Lab, redesigned and extended (third site with VPN, dual-ISP failover, L3 EtherChannel core, NetBox documentation).
