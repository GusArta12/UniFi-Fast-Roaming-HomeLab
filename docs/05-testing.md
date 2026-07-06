# Roaming Testing

## Introduction

This document describes the testing methodology used to validate seamless wireless roaming within the UniFi Fast Roaming Home Lab.

The objective of this testing is to evaluate whether a wireless client can transition between access points while maintaining network connectivity and minimizing service interruption.

---

# Test Objectives

The following objectives were defined before testing:

- Validate access point roaming
- Verify UniFi roaming events
- Evaluate wireless connectivity
- Observe client behavior during movement
- Confirm IEEE 802.11r functionality
- Confirm IEEE 802.11v functionality

---

# Test Environment

## Hardware

| Device | Model |
|----------|----------------|
| Server | Dell OptiPlex 3040 Micro |
| Router | MikroTik |
| Switch | Ruijie Managed Switch |
| Access Point | 2 × UniFi UAP AC Pro Gen2 |
| Client | iPhone 16 Pro |

---

## Software

| Software | Version |
|------------|----------|
| Debian | 13 |
| UniFi OS Server | 5.1.19 |
| UniFi Network | 10.4.57 |

---

# Wireless Configuration

| Parameter | Value |
|------------|----------------|
| SSID | Gus Arta's Home |
| Security | WPA2/WPA3 |
| Fast Roaming | Enabled |
| BSS Transition | Enabled |
| Band Steering | Enabled |

---

# Test Scenario

The roaming validation was performed using a single wireless client.

The testing procedure was as follows:

1. Connect the client to the wireless network.
2. Verify the initial connection to AP Studio.
3. Walk toward AP Bedroom.
4. Observe roaming events inside UniFi Network.
5. Repeat multiple times.
6. Record the roaming results.

---

# Test Topology

```text
Studio
┌───────────────────────┐
│                       │
│     AP Studio         │
│                       │
└──────────┬────────────┘
           │
     Walking Path
           │
┌──────────┴────────────┐
│                       │
│     AP Bedroom        │
│                       │
└───────────────────────┘
```

---

# Test Methodology

The roaming process was evaluated using the following methods.

## UniFi Event Log

The UniFi Network controller records every roaming event.

The following information was analyzed:

- Source Access Point
- Destination Access Point
- Signal Strength
- Roaming Result
- Event Timestamp

---

## Client Observation

The client device was monitored during movement between both rooms.

The following parameters were observed:

- Connected Access Point
- Signal Strength
- Wireless Band
- Connection Stability

---

# Test Results

Roaming events were successfully detected by UniFi Network.

The controller recorded multiple roaming transitions between AP Studio and AP Bedroom.

| Test | Result |
|---------|------------|
| Studio → Bedroom | Success |
| Bedroom → Studio | Success |
| Studio → Bedroom | Success |
| Studio → Bedroom | Success |
| Bedroom → Studio | Failed (Recovered) |

---

# Roaming Statistics

| Item | Value |
|----------|-----------|
| Successful Roaming | 4 |
| Failed Roaming | 1 |
| Total Events | 5 |

---

# Observations

During testing the following behavior was observed.

- The client remained connected to the wireless network.
- The controller detected roaming events correctly.
- Roaming decisions were influenced by client behavior and signal strength.
- One roaming attempt failed but the following transition completed successfully.

---

# Current Limitations

The current testing focuses on validating roaming events through UniFi Network.

Advanced packet-level roaming analysis using Wireshark has not yet been completed and is planned for a future update.

---

# Future Testing

The following tests are planned.

- Wireshark packet capture
- Ping latency analysis
- Packet loss measurement
- Throughput testing using iPerf3
- RSSI comparison
- Wireless performance benchmarking

---

# Conclusion

The roaming implementation successfully demonstrated seamless wireless mobility between AP Studio and AP Bedroom.

The UniFi controller confirmed multiple successful roaming events while maintaining centralized management and wireless connectivity throughout the testing process.