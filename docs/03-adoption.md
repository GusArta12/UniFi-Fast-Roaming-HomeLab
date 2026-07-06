# Access Point Adoption

## Introduction

This document describes the adoption process of two UniFi UAP AC Pro Gen2 access points into the UniFi OS Server controller.

The adoption process is a critical step in a UniFi deployment because all wireless configuration, firmware management, monitoring, and roaming features are controlled centrally by the controller.

---

# Deployment Environment

| Component | Value |
|-----------|-------|
| Controller | UniFi OS Server |
| Controller Version | 5.1.19 |
| UniFi Network | 10.4.57 |
| Access Point | UniFi UAP AC Pro Gen2 |
| Quantity | 2 |
| Connection | Wired Ethernet |
| PoE | Supported |

---

# Adoption Workflow

```text
Factory Reset
        │
        ▼
Power On
        │
        ▼
DHCP Address Assignment
        │
        ▼
Discovery by UniFi Controller
        │
        ▼
Adoption
        │
        ▼
Provisioning
        │
        ▼
Connected
```

---

# Step 1 — Connect the Access Point

Each access point was connected to the managed switch using Ethernet.

Power was supplied using Power over Ethernet (PoE).

After booting, the access point requested an IP address from the MikroTik DHCP Server.

---

# Step 2 — Discovery

Once powered on, the UniFi OS Server automatically discovered the access points.

The devices appeared under:

Devices → Pending Adoption

Each device displayed its:

- Model
- MAC Address
- IP Address
- Firmware Version
- Adoption Status

---

# Step 3 — Adoption

The **Adopt** button was selected.

The controller initiated the adoption process.

During this stage:

- SSH communication was established
- Device credentials were exchanged
- Controller ownership was transferred
- Initial provisioning began

---

# Step 4 — Provisioning

After adoption, UniFi automatically provisioned the access point.

Provisioning included:

- Wireless configuration
- Radio settings
- Security settings
- Controller synchronization

The provisioning process required several minutes.

---

# Step 5 — Rename Devices

After successful adoption, the access points were renamed for easier management.

| Original Name | New Name |
|---------------|-----------|
| UAP AC Pro | AP Studio |
| UAP AC Pro | AP Bedroom |

Using descriptive names simplifies monitoring and troubleshooting.

---

# Controller Communication

After adoption, both access points established persistent communication with the UniFi OS Server.

The controller continuously monitored:

- Connection status
- Client count
- Signal quality
- Radio utilization
- Roaming events

---

# Issues Encountered

## Access Point Not Appearing

### Symptoms

The access point did not appear inside UniFi Network.

### Cause

The device was still configured with an old Inform URL.

### Solution

Reconnect the access point and update the Inform URL if required.

---

## Adoption Failed

### Symptoms

Adoption remained pending.

### Possible Causes

- Incorrect controller address
- Network connectivity issues
- Previous controller ownership
- Firmware incompatibility

### Solution

Factory reset the access point and repeat the adoption process.

---

## Provisioning Loop

### Symptoms

Provisioning repeatedly restarted.

### Possible Causes

- Controller communication interrupted
- Storage issue
- Controller service restart

### Solution

Verify controller health and ensure UniFi OS Server services remain operational.

---

# Adoption Verification

A successful adoption is confirmed when:

- Device status shows **Connected**
- Green status indicator appears
- Device receives wireless configuration
- Device is manageable through UniFi Network

---

# Final Deployment

The final deployment consists of:

| Device | Status |
|----------|--------|
| AP Studio | Connected |
| AP Bedroom | Connected |

Both access points are centrally managed through UniFi OS Server.

---

# Conclusion

Both UniFi UAP AC Pro Gen2 access points were successfully adopted into the UniFi OS Server controller.

The deployment provides centralized configuration, monitoring, firmware management, and serves as the foundation for seamless wireless roaming throughout the home lab.