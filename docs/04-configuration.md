# Wireless Configuration

## Introduction

This document describes the wireless configuration applied to the UniFi Fast Roaming Home Lab.

The primary objective of this configuration is to provide seamless wireless roaming while maintaining stable signal quality, minimizing channel interference, and improving the overall wireless experience for mobile clients.

All wireless settings are managed centrally through UniFi OS Server.

---

# Deployment Goals

The wireless configuration was designed to achieve the following objectives:

- Seamless wireless roaming
- Stable client connectivity
- Reduced channel interference
- Optimized signal coverage
- Enterprise-style wireless deployment

---

# Wireless Network

| Parameter | Value |
|------------|----------------|
| SSID | Gus Arta's Home |
| Security | WPA2/WPA3 Personal |
| Password | ******** |
| Network | Default LAN |
| Broadcast SSID | Enabled |
| Fast Roaming | Enabled |
| BSS Transition | Enabled |
| Band Steering | Enabled |

---

# Security Configuration

| Setting | Status |
|----------|---------|
| WPA2 | Enabled |
| WPA3 | Enabled |
| PMF | Optional |
| Client Isolation | Disabled |
| MAC Authentication | Disabled |

The selected security configuration provides compatibility with modern devices while maintaining strong wireless encryption.

---

# Radio Configuration

## AP Studio

### 2.4 GHz

| Parameter | Value |
|------------|-----------|
| Channel | 1 |
| Channel Width | 20 MHz |
| Transmit Power | Low |

### 5 GHz

| Parameter | Value |
|------------|-----------|
| Channel | 36 |
| Channel Width | 80 MHz |
| Transmit Power | Medium |

---

## AP Bedroom

### 2.4 GHz

| Parameter | Value |
|------------|-----------|
| Channel | 11 |
| Channel Width | 20 MHz |
| Transmit Power | Low |

### 5 GHz

| Parameter | Value |
|------------|-----------|
| Channel | 44 |
| Channel Width | 80 MHz |
| Transmit Power | Medium |

---

# Channel Planning

## 2.4 GHz

The access points operate on different non-overlapping channels.

| Access Point | Channel |
|---------------|----------|
| AP Studio | 1 |
| AP Bedroom | 11 |

This configuration minimizes co-channel interference.

---

## 5 GHz

| Access Point | Channel |
|--------------|----------|
| AP Studio | 36 |
| AP Bedroom | 44 |

Different channels reduce interference and improve roaming decisions.

---

# Roaming Features

## IEEE 802.11r Fast Roaming

Status

Enabled

Purpose

Reduces authentication time when a wireless client moves between access points.

---

## IEEE 802.11v BSS Transition

Status

Enabled

Purpose

Allows the controller to recommend a better access point for the client.

---

## Band Steering

Status

Enabled

Purpose

Encourages compatible clients to connect using the 5 GHz radio instead of 2.4 GHz whenever possible.

---

# Design Considerations

Several design decisions were made during deployment.

## Low Transmit Power (2.4 GHz)

The 2.4 GHz radios were configured with Low transmit power.

Reason

- Reduce excessive signal overlap
- Improve roaming behavior
- Reduce interference

---

## Medium Transmit Power (5 GHz)

The 5 GHz radios use Medium transmit power.

Reason

- Better throughput
- Higher client capacity
- Improved roaming decisions

---

## Channel Width

20 MHz was selected for 2.4 GHz to improve channel availability.

80 MHz was selected for 5 GHz to maximize throughput.

---

# Configuration Summary

| Component | Configuration |
|------------|----------------|
| SSID | Gus Arta's Home |
| Security | WPA2/WPA3 |
| Fast Roaming | Enabled |
| BSS Transition | Enabled |
| Band Steering | Enabled |
| AP Studio | Channel 1 / 36 |
| AP Bedroom | Channel 11 / 44 |

---

# Expected Behaviour

After applying this configuration:

- Clients automatically discover both access points.
- Roaming occurs when signal quality decreases.
- Wireless connectivity remains uninterrupted.
- Controller records roaming events.
- Channel interference is minimized.

---

# Conclusion

The wireless configuration follows enterprise wireless deployment principles and provides the foundation for seamless roaming between AP Studio and AP Bedroom.

This configuration is suitable for small office, home office, and home lab environments where wireless mobility and centralized management are required.