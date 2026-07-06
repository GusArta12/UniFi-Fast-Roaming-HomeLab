# Roaming Analysis

## Introduction

This document presents the analysis of the wireless roaming implementation performed in the UniFi Fast Roaming Home Lab.

The analysis evaluates how the deployed wireless configuration influences roaming behavior, signal quality, wireless stability, and overall client experience.

---

# Analysis Objectives

The primary objectives of this analysis are:

- Evaluate roaming performance.
- Analyze wireless configuration.
- Assess roaming reliability.
- Identify deployment strengths.
- Identify current limitations.
- Recommend future improvements.

---

# Wireless Architecture Analysis

The deployment follows a centralized wireless architecture.

A single UniFi OS Server manages both access points, allowing wireless configurations to remain synchronized across the entire network.

This approach simplifies administration and ensures consistent roaming behavior.

---

# Channel Planning Analysis

## 2.4 GHz

| Access Point | Channel |
|--------------|----------|
| AP Studio | 1 |
| AP Bedroom | 11 |

The use of non-overlapping channels reduces co-channel interference and improves overall wireless stability.

---

## 5 GHz

| Access Point | Channel |
|--------------|----------|
| AP Studio | 36 |
| AP Bedroom | 44 |

Separate channels provide cleaner spectrum utilization while maintaining continuous wireless coverage.

---

# Transmit Power Analysis

## 2.4 GHz

Transmit power was configured to **Low**.

Advantages:

- Smaller cell size
- Reduced overlap
- Lower interference
- Better roaming decisions

Potential disadvantages:

- Reduced coverage distance
- More sensitive to physical obstacles

---

## 5 GHz

Transmit power was configured to **Medium**.

Advantages:

- Higher throughput
- Better client capacity
- Improved roaming performance

Potential disadvantages:

- Shorter propagation compared to 2.4 GHz

---

# Fast Roaming Analysis

IEEE 802.11r Fast Roaming was enabled.

This feature allows clients to perform a fast security key transition between access points, significantly reducing authentication delay.

Benefits include:

- Faster AP transitions
- Reduced latency during roaming
- Improved user experience for real-time applications

---

# BSS Transition Analysis

IEEE 802.11v BSS Transition was enabled.

This mechanism allows the infrastructure to recommend a more suitable access point to the client.

Advantages include:

- Better load distribution
- Improved roaming decisions
- Enhanced wireless efficiency

It should be noted that client devices ultimately decide whether to accept the transition recommendation.

---

# Band Steering Analysis

Band Steering was enabled to encourage capable devices to prefer the 5 GHz radio.

Advantages:

- Less congestion
- Higher throughput
- Better spectrum utilization

However, the final decision remains under the control of the client device.

---

# Roaming Event Analysis

Several roaming events were successfully recorded.

Observed behavior:

- Successful transitions between AP Studio and AP Bedroom
- Stable wireless connectivity
- Controller correctly detected roaming events
- No manual reconnection required

One roaming attempt did not immediately complete but the client recovered automatically during subsequent movement.

---

# Signal Strength Analysis

During testing, roaming behavior was influenced primarily by Received Signal Strength Indicator (RSSI).

The client generally maintained its connection to the current access point until signal quality dropped sufficiently to justify roaming.

This behavior is expected and depends on the roaming algorithm implemented by the client device.

---

# Client Behavior Analysis

The iPhone 16 Pro demonstrated stable roaming performance throughout the testing process.

Roaming decisions remained client-driven despite infrastructure assistance provided by IEEE 802.11r and IEEE 802.11v.

This observation is consistent with enterprise wireless design principles.

---

# Strengths

The deployment demonstrated several strengths.

- Centralized management
- Stable controller
- Reliable AP communication
- Proper channel planning
- Successful roaming events
- Modern wireless security
- Enterprise deployment methodology

---

# Limitations

The following limitations remain.

- Testing performed using a single client device.
- Packet-level analysis using Wireshark has not yet been completed.
- Throughput benchmarking has not yet been performed.
- Long-term roaming stability has not yet been evaluated.

---

# Future Improvements

Future work will include:

- Wireshark packet analysis
- RSSI logging
- iPerf3 throughput testing
- Multiple client testing
- VLAN deployment
- Guest Wi-Fi
- Network monitoring
- Wireless performance benchmarking

---

# Conclusion

The UniFi Fast Roaming Home Lab successfully demonstrates a centralized enterprise wireless deployment capable of supporting seamless roaming between multiple access points.

The selected wireless configuration, combined with IEEE 802.11r Fast Roaming and IEEE 802.11v BSS Transition, provides reliable roaming performance suitable for home lab, small office, and educational environments.

Future enhancements involving packet-level analysis and performance benchmarking will provide deeper insights into wireless roaming behavior.