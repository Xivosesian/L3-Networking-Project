# canari.local – Enterprise L3 Network

A three-tier enterprise Layer 3 network design built around a redundant FortiGate firewall pair, a stacked Catalyst 3850 core, and two access-layer switches. The project emphasizes **security** and **redundancy** at every tier, and this repository contains the technical documentation and sanitized configuration references for the build.

## Highlights

- **Resilient edge:** Active-passive FortiGate 200D HA pair (FortiOS 6.0.18) with stateful session pickup, dual heartbeat links, and dual-ISP SD-WAN with health-check monitoring.
- **Redundant core:** Two-member Catalyst WS-C3850-48U stack running SSO with a persistent stack MAC. Firewall links and access uplinks are split across both members.
- **Cross-stack LACP:** Port-channels from the core to each access switch, so a link or member failure doesn't break connectivity.
- **Segmentation:** Dedicated VLANs for Guest, Staff, Admin, Services and rack servers, enforced with ACLs and firewall policy. Guests are limited to internet access and approved DNS resolvers.
- **Centralized services:** Inter-VLAN routing and DHCP at the core. UTM inspection (AV, IPS, application control, web and DNS filtering) at the edge.
- **Layer 2 hardening:** DHCP snooping, Dynamic ARP Inspection, port security, BPDU guard, root guard, loop guard, UDLD, storm control, and black-hole VLAN parking for unused ports.
- **Secure management:** SSH v2 only, restricted to the Admin subnet, with login throttling, local AAA, centralized syslog, and NTP.

## Architecture

| Tier | Devices | Role |
| --- | --- | --- |
| Edge | FGT-A / FGT-B (FortiGate 200D) | HA firewall, NAT, SD-WAN, UTM |
| Core | Catalyst 3850 stack (2 members) | L3 routing, DHCP, ACLs, aggregation |
| Access | R1SA, R1SB | Server and management connectivity |

**Address space:** 10.42.0.0/16 (VLANs 11, 22, 33, 42, 55, 60, 111, 112, 999)

## Repository Contents

- Technical reference covering the architecture, addressing and VLAN plan, firewall policy, core and access configuration, security controls, and redundancy behavior
- Verification checklist for HA, SD-WAN, stack, port-channel, ACL, and Layer 2 security testing
- Port maps and feature inventory by device
