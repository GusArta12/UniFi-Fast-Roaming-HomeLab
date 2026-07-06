# UniFi OS Server Installation

## Introduction

This document explains the complete installation process of UniFi OS Server on Debian 13.

The objective of this deployment is to provide centralized management for UniFi network devices while maintaining a lightweight, stable, and scalable home lab environment.

---

# System Requirements

## Hardware

| Component | Specification |
|------------|----------------------------|
| Server | Dell OptiPlex 3040 Micro |
| CPU | Intel Core i5-6400T |
| Memory | 8 GB DDR3L |
| Storage | SSD + External HDD |
| Network | Gigabit Ethernet |

---

## Software

| Software | Version |
|-----------|---------|
| Debian GNU/Linux | 13 |
| UniFi OS Server | 5.1.19 |
| UniFi Network | 10.4.57 |

---

# Installation Workflow

```text
Debian Installation
        │
        ▼
System Update
        │
        ▼
Install UniFi OS Server
        │
        ▼
Initialize Container
        │
        ▼
Start Services
        │
        ▼
Open Web Interface
        │
        ▼
Complete Initial Setup
```

---

# Step 1 — Update System

Before installing UniFi OS Server, update the operating system.

```bash
sudo apt update
sudo apt upgrade -y
```

---

# Step 2 — Install UniFi OS Server

Download the latest installer from Ubiquiti and install it.

```bash
sudo dpkg -i <installer>.deb
```

If dependency issues occur:

```bash
sudo apt --fix-broken install
```

---

# Step 3 — Start UniFi OS Server

Verify the installation.

```bash
sudo uosserver version
```

Example output

```text
5.1.19
```

Start the service.

```bash
sudo uosserver start
```

Verify status.

```bash
sudo uosserver status
```

---

# Step 4 — Verify Running Services

The following services should be active.

- UniFi Network
- UniFi Core
- ULP Service

Example

```text
Status : Running
Controller : Healthy
Application : Ready
```

---

# Step 5 — Access Web Interface

Open the controller using HTTPS.

```text
https://<server-ip>:11443
```

Example

```text
https://10.77.40.254:11443
```

---

# Step 6 — Initial Configuration

During the initial setup:

- Create Local Administrator
- Configure Controller Name
- Skip Remote Access (Optional)
- Complete Setup Wizard

---

# Validation

Verify:

- Controller loads correctly.
- Dashboard accessible.
- UniFi Network application running.
- Controller ready to adopt devices.

---

# Problems Encountered

Several issues occurred during deployment.

## External Storage Unmounted

### Symptoms

- UniFi OS Server failed to start.
- Podman returned storage errors.

### Cause

The external HDD used as the storage location became unmounted.

### Solution

Remount the storage volume and restart UniFi OS Server.

---

## HTTPS Certificate Warning

During the first access, browsers displayed a self-signed certificate warning.

This behavior is expected because UniFi OS Server generates a self-signed certificate by default.

The warning can safely be bypassed within a trusted home lab environment.

---

## UniFi Verify Authentication

Cloud authentication was unavailable during the deployment.

To continue the setup, a local administrator account was used for controller management.

---

# Installation Result

The installation completed successfully.

The controller was operational and ready to manage UniFi network devices.

Current deployment includes:

- Dual UniFi UAP AC Pro Gen2
- Centralized wireless management
- IEEE 802.11r support
- IEEE 802.11v support
- Enterprise wireless configuration

---

# Conclusion

UniFi OS Server was successfully deployed on Debian 13 and provides centralized management for the wireless infrastructure used throughout this project.

The installation serves as the foundation for access point adoption, wireless configuration, roaming optimization, and performance analysis.