# Network Topology

## Overview

This document describes the physical and logical network topology used in the **UniFi Fast Roaming Home Lab** project.

The laboratory environment was designed to simulate a small enterprise wireless network where multiple access points provide seamless wireless coverage while maintaining uninterrupted connectivity through IEEE 802.11r Fast Roaming and IEEE 802.11v BSS Transition.

The network consists of a centralized UniFi OS Server, a MikroTik router, a managed Layer 2 switch, two UniFi UAP AC Pro Gen2 access points, and a mobile client used for roaming validation.

---

# Design Objectives

The network was designed with the following objectives:

- Centralized wireless management
- Seamless client roaming
- Enterprise wireless deployment
- Easy scalability
- Real-world testing environment
- Documentation for reproducible deployment

---

# Physical Topology

```text
                            Internet
                                │
                        ISP Modem / ONT
                                │
                        MikroTik Router
                                │
                    Ruijie Managed Switch
          ┌─────────────────────┼─────────────────────┐
          │                     │                     │
          │                     │                     │
 Dell OptiPlex 3040      UniFi AP Studio      UniFi AP Bedroom
 (Debian 13 Server)             │                     │
   UniFi OS Server              │                     │
                                └──────────┬──────────┘
                                           │
                                    iPhone 16 Pro
```

---

# Logical Topology

```text
                        UniFi OS Server
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
         UniFi AP Studio             UniFi AP Bedroom
                 │                           │
                 └────────── Client ─────────┘
```

The UniFi OS Server centrally manages both access points and provides wireless configuration, monitoring, firmware management, and roaming event logging.

---

# Network Components

| Device | Model | Function |
|----------|-------|-----------------------------|
| Server | Dell OptiPlex 3040 Micro | UniFi OS Server |
| Operating System | Debian GNU/Linux 13 | Server Platform |
| Router | MikroTik | Routing, NAT, DHCP |
| Switch | Ruijie Managed Switch | Layer 2 Switching |
| Access Point 1 | UniFi UAP AC Pro Gen2 | Studio Coverage |
| Access Point 2 | UniFi UAP AC Pro Gen2 | Bedroom Coverage |
| Client | iPhone 16 Pro | Roaming Validation |

---

# Wireless Design

Both access points broadcast the same wireless network (SSID).

The deployment follows the enterprise wireless design principle where wireless clients automatically transition between access points based on signal quality and roaming algorithms.

Wireless Features

- Same SSID
- Same Authentication
- IEEE 802.11r Fast Roaming
- IEEE 802.11v BSS Transition
- Band Steering
- WPA2/WPA3 Personal

---

# Coverage Layout

```text
┌──────────────────────────────┐
│                              │
│          Studio              │
│      [ AP Studio ]           │
│                              │
├──────────── Door ────────────┤
│                              │
│         Bedroom              │
│      [ AP Bedroom ]          │
│                              │
└──────────────────────────────┘
```

The approximate distance between both access points is approximately **8 meters**.

---

# Wireless Channel Planning

| Access Point | 2.4 GHz | 5 GHz |
|--------------|----------|--------|
| AP Studio | Channel 1 | Channel 36 |
| AP Bedroom | Channel 11 | Channel 44 |

The channel assignment minimizes co-channel interference while maintaining reliable wireless coverage.

---

# Network Services

| Service | Provider |
|----------|----------|
| DHCP | MikroTik Router |
| DNS | MikroTik Router |
| Gateway | MikroTik Router |
| UniFi Controller | UniFi OS Server |
| Wireless Management | UniFi OS Server |

---

# Roaming Architecture

The roaming process is coordinated through UniFi Network using IEEE 802.11r and IEEE 802.11v.

When a wireless client moves between coverage areas, the controller assists the transition by providing optimized roaming information while maintaining session continuity.

---

# Scalability

This topology was intentionally designed for future expansion.

Planned enhancements include:

- VLAN segmentation
- Guest Wireless Network
- NAS Server
- Docker Services
- Network Monitoring
- Grafana Dashboard
- SNMP Monitoring
- Syslog Server
- Home Assistant
- Additional UniFi Access Points

---

# Summary

The topology represents a small-scale enterprise wireless deployment suitable for studying wireless roaming technologies.

The environment provides a reproducible platform for evaluating roaming performance, wireless optimization techniques, and centralized network management using UniFi OS Server.