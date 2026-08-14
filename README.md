# 🌐 Multi-Site Enterprise Network Design

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Platform](https://img.shields.io/badge/platform-Cisco%20Packet%20Tracer-1BA0D7)
![Protocol](https://img.shields.io/badge/routing-OSPF%20Area%200-orange)
![IP](https://img.shields.io/badge/addressing-IPv4%20%2B%20IPv6-blueviolet)

A hierarchical, three-site enterprise network built in Cisco Packet Tracer — **Headquarters (HQ)**, **Branch 1**, and **Branch 2** — connected over an **OSPF Area 0** WAN backbone, with Layer 3 inter-VLAN routing, EtherChannel redundancy, and a consistent VLAN scheme across all sites.

---

## 📐 Topology Overview

```
                OSPF Area 0                          OSPF Area 0
  BRANCH 1  ◄────────────────►   HEADQUARTERS   ◄────────────────►  BRANCH 2
 10.1.12.0/30                     (HQ)                            10.1.23.0/30
     │                              │                                  │
    R1                            R-HQ                                R2
     │                              │
   SW-B1                        SW-Core (L3)
  (L2 Access)                  Inter-VLAN Routing (SVIs)
     │                          OSPF Enabled
  VLANs 10/20/30/40                │
     │                    ┌────────┴────────┐
    PCs                 Gi1/1              Gi1/2
                     SW-Acc1 ══════════ SW-Acc2
                    (EtherChannel / LACP between Core & Access)
                     │                       │
              VLANs 10/20/30/40/50   VLANs 10/20/30/40
                (Servers on Acc1)
```

- **HQ** hosts the Layer 3 core switch responsible for all inter-VLAN routing (SVIs) and runs OSPF toward both branches.
- **SW-Acc1** and **SW-Acc2** are dual-homed to **SW-Core** via an **EtherChannel (LACP)** bundle for link redundancy and load balancing.
- **Branch 1** and **Branch 2** are simple two-tier sites (Router → L2 Access Switch → VLANs) connected back to HQ over point-to-point OSPF links.

---

## 🗺️ Site Summary

| Site | Router | Switch(es) | Role |
|------|--------|-----------|------|
| **Headquarters** | R-HQ | SW-Core (L3), SW-Acc1, SW-Acc2 (L2) | Core routing, server hosting, redundant access layer |
| **Branch 1** | R1 | SW-B1 (L2) | Remote site, local VLANs, WAN link to HQ |
| **Branch 2** | R2 | SW-B2 (L2) | Remote site, local VLANs, WAN link to HQ |

---

## 🏷️ VLAN Plan (Consistent Across All Sites)

| VLAN ID | Name | Purpose |
|:-------:|------|---------|
| 10 | ADMIN | Administration Department |
| 20 | FINANCE | Finance Department |
| 30 | IT | IT Department |
| 40 | GUEST | Guest Users (Internet Only) |
| 50 | SERVERS | Servers (HQ Only) |
| 99 | MANAGEMENT | Network Management |

---

## 🔢 IP Addressing

### Headquarters (HQ)

| VLAN | Name | Network |
|------|------|---------|
| 10 | ADMIN | `10.10.10.0/24` |
| 20 | FINANCE | `10.10.20.0/24` |
| 30 | IT | `10.10.30.0/24` |
| 40 | GUEST | `10.10.40.0/24` |
| 50 | SERVERS | `10.10.50.0/24` |
| 99 | MGMT | `10.10.99.0/24` |

### Branch 1

| VLAN | Name | Network |
|------|------|---------|
| 10 | ADMIN | `10.20.10.0/24` |
| 20 | FINANCE | `10.20.20.0/24` |
| 30 | IT | `10.20.30.0/24` |
| 40 | GUEST | `10.20.40.0/24` |
| 99 | MGMT | `10.20.99.0/24` |

### Branch 2

| VLAN | Name | Network |
|------|------|---------|
| 10 | ADMIN | `10.30.10.0/24` |
| 20 | FINANCE | `10.30.20.0/24` |
| 30 | IT | `10.30.30.0/24` |
| 40 | GUEST | `10.30.40.0/24` |
| 99 | MGMT | `10.30.99.0/24` |

### Point-to-Point WAN Links (OSPF Area 0)

| Link | Network |
|------|---------|
| HQ ↔ Branch 1 | `10.1.12.0/30` |
| HQ ↔ Branch 2 | `10.1.23.0/30` |

---

## ⚙️ Design Summary

- ✅ Inter-VLAN routing performed on the HQ Layer 3 core switch via SVIs
- ✅ OSPF Area 0 running between all three site routers
- ✅ EtherChannel (LACP) between the Core switch and both Access switches at HQ
- ✅ Redundant access layer at HQ (SW-Acc1 + SW-Acc2)
- ✅ ACLs in place to control inter-VLAN traffic
- ✅ DHCP provided at HQ for all VLANs (except the Servers VLAN)
- ✅ IPv6 enabled on all routers and VLANs

---

## 🖥️ Devices Legend

| Icon | Meaning |
|:---:|---|
| 🌀 | Router |
| 🔀 | Layer 3 Switch |
| 🔁 | Layer 2 Switch |
| 💻 | PC / End Device |
| 🖧 | Server |
| ── | Ethernet Link |
| ┄┄ | OSPF Link |
| ⚭ | EtherChannel (LACP) |

---

## 🚀 Getting Started

1. Open the topology file in **Cisco Packet Tracer**.
2. Verify OSPF neighbor adjacencies on `R-HQ`, `R1`, and `R2` (`show ip ospf neighbor`).
3. Confirm EtherChannel status between `SW-Core` and `SW-Acc1` / `SW-Acc2` (`show etherchannel summary`).
4. Validate SVI reachability and inter-VLAN routing on `SW-Core`.
5. Test end-to-end connectivity between VLANs across all three sites.

---

## 📌 Notes

- Guest VLANs (40) are intended for internet-only access and should be restricted from internal VLANs via ACLs.
- The Servers VLAN (50) exists only at HQ and is reachable per the ACL policy, not open to all VLANs by default.
- The Management VLAN (99) should be locked down to authorized admin access only.
