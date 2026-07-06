# 🚀 UniFi Fast Roaming Home Lab

> Enterprise Wi-Fi roaming implementation using **UniFi UAP AC Pro Gen2**, **UniFi OS Server**, and **Debian 13**.

![Status](https://img.shields.io/badge/Status-Active-success)
![Platform](https://img.shields.io/badge/Platform-Debian%2013-red)
![UniFi](https://img.shields.io/badge/UniFi%20Network-10.4.57-0099FF)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📖 Overview

This repository documents the complete deployment of a UniFi wireless network designed for seamless Wi-Fi roaming in a real home lab environment.

The project covers the entire implementation process, including server installation, access point adoption, wireless configuration, roaming optimization, testing methodology, troubleshooting, and performance analysis.

This repository is intended to serve as both a learning resource and a professional portfolio for network engineering.

---

# 🎯 Objectives

- Deploy UniFi OS Server on Debian 13
- Adopt multiple UniFi Access Points
- Configure seamless Wi-Fi roaming
- Implement IEEE 802.11r Fast Roaming
- Implement IEEE 802.11v BSS Transition
- Analyze roaming performance
- Document the deployment process

---

# 🖥 Hardware

| Device | Specification |
|----------|----------------|
| Server | Dell OptiPlex 3040 Micro |
| Operating System | Debian GNU/Linux 13 |
| Router | MikroTik |
| Switch | Ruijie Managed Switch |
| Access Point | 2 × UniFi UAP AC Pro Gen2 |
| Client Device | iPhone 16 Pro |

---

# 💻 Software

| Software | Version |
|------------|------------|
| Debian | 13 |
| UniFi OS Server | 5.1.19 |
| UniFi Network | 10.4.57 |
| Wireshark | Latest |

---

# ✨ Features

- Centralized UniFi Management
- IEEE 802.11r Fast Roaming
- IEEE 802.11v BSS Transition
- WPA2/WPA3 Security
- Band Steering
- Dual Access Point Deployment
- Enterprise Wi-Fi Configuration
- Roaming Event Analysis
- Wireshark Packet Analysis

---

# 🏗 Network Topology

```text
                     Internet
                         │
                    ISP Modem
                         │
                  MikroTik Router
                         │
               Ruijie Managed Switch
          ┌──────────────┼───────────────┐
          │              │               │
          │              │               │
Dell OptiPlex      UniFi AP Studio   UniFi AP Bedroom
 UniFi OS                │               │
   Server                └──── Wi-Fi ────┘
                              │
                        iPhone 16 Pro
```

---

# 📂 Repository Structure

```text
UniFi-Fast-Roaming-HomeLab
│
├── configs
├── docs
├── images
├── reports
└── wireshark
```

---

# 📑 Documentation

| Document | Description |
|--------------|---------------------------|
| 01-topology | Physical & Logical Topology |
| 02-installation | UniFi OS Installation |
| 03-adoption | Access Point Adoption |
| 04-configuration | Wireless Configuration |
| 05-testing | Roaming Testing |
| 06-analysis | Test Analysis |
| 07-troubleshooting | Troubleshooting Guide |
| 08-performance | Performance Evaluation |
| lab-notes | Deployment Notes |

---

# 📊 Current Status

| Component | Status |
|---------------|-----------|
| UniFi OS Server | ✅ Running |
| Access Point Adoption | ✅ Completed |
| Fast Roaming | ✅ Enabled |
| BSS Transition | ✅ Enabled |
| Wireless Configuration | ✅ Completed |
| Initial Testing | ✅ Completed |
| Documentation | 🚧 In Progress |

---

# 📸 Screenshots

The screenshots used in this project are available inside the **images/** directory.

- UniFi Dashboard
- Wireless Settings
- Radio Settings
- Access Point Overview
- Client Overview
- Roaming Events
- Performance Testing

---

# 📈 Future Improvements

- VLAN Implementation
- Guest Network
- RADIUS Authentication
- SNMP Monitoring
- Syslog Server
- Grafana Dashboard
- Zabbix Monitoring
- Home Assistant Integration

---

# 🤝 Contributing

Pull requests and suggestions are welcome.

Feel free to fork this repository and improve it.

---

# 📄 License

This project is licensed under the MIT License.