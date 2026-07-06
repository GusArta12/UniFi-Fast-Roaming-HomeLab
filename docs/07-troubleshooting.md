# Troubleshooting Guide

## Overview

This document summarizes the issues encountered during the deployment of the UniFi Fast Roaming Home Lab along with the solutions that were applied.

The purpose of this guide is to provide practical references for future deployments and simplify troubleshooting if similar issues occur again.

---

# Issue 1 — UniFi OS Server Could Not Start

## Symptoms

- UniFi OS Server failed to start.
- Controller became inaccessible.
- Services stopped unexpectedly.

## Cause

The external storage used by UniFi OS Server was no longer mounted after system startup.

## Resolution

- Verify storage mount status.
- Mount the external storage.
- Restart UniFi OS Server.

## Result

✅ Controller returned to normal operation.

---

# Issue 2 — HTTPS Certificate Warning

## Symptoms

Opening the controller displayed a browser security warning.

```
Your connection is not private
```

## Cause

UniFi OS Server uses a self-signed TLS certificate by default.

## Resolution

Continue to the web interface after verifying the server IP address.

## Result

✅ Controller accessible via HTTPS.

---

# Issue 3 — UniFi Verify Authentication

## Symptoms

Unable to continue using UniFi Verify cloud authentication.

## Cause

Cloud authentication was unavailable during the deployment.

## Resolution

Create and use a Local Administrator account.

## Result

✅ Local management successfully configured.

---

# Issue 4 — Access Point Not Discovered

## Symptoms

The access point did not appear inside UniFi Network.

## Possible Causes

- Network connectivity
- Previous controller configuration
- Incorrect Inform URL

## Resolution

- Verify Ethernet connection.
- Verify DHCP.
- Factory reset if necessary.
- Rediscover the device.

## Result

✅ Device successfully discovered.

---

# Issue 5 — Adoption Failed

## Symptoms

The device remained in Pending Adoption.

## Cause

The access point was still associated with a previous controller.

## Resolution

Reset the access point and repeat the adoption process.

## Result

✅ Adoption completed successfully.

---

# Issue 6 — Provisioning Loop

## Symptoms

The device continuously switched between:

- Adopting
- Provisioning
- Disconnecting

## Cause

Temporary communication interruption between the controller and the access point.

## Resolution

- Verify controller status.
- Verify network connectivity.
- Wait for provisioning to complete.

## Result

✅ Stable connection established.

---

# Issue 7 — Roaming Did Not Occur

## Symptoms

The client remained connected to AP Studio even after moving toward AP Bedroom.

## Cause

Roaming decisions are primarily controlled by the client device.

Signal strength was still considered acceptable by the client.

## Resolution

Continue moving until RSSI decreased sufficiently.

Monitor roaming events through UniFi Network.

## Result

✅ Client eventually roamed successfully.

---

# Issue 8 — Client Switched to 2.4 GHz

## Symptoms

The client connected to the 2.4 GHz radio instead of 5 GHz.

## Cause

The client selected the radio based on its internal roaming algorithm.

Band Steering only provides recommendations.

## Resolution

Verify signal quality and maintain proper AP placement.

## Result

✅ Client later returned to the 5 GHz band.

---

# Issue 9 — SSH Authentication

## Symptoms

Unable to authenticate using HTTPS credentials.

## Cause

GitHub no longer supports password authentication for Git operations.

## Resolution

Configure SSH authentication.

- Generate SSH key.
- Register the public key in GitHub.
- Change repository remote from HTTPS to SSH.

Example:

```bash
git remote set-url origin git@github.com:GusArta12/UniFi-Fast-Roaming-HomeLab.git
```

Verify:

```bash
ssh -T git@github.com
```

Expected Output

```
Hi GusArta12!
You've successfully authenticated...
```

## Result

✅ Git operations performed successfully using SSH.

---

# Issue 10 — Wireshark Permissions

## Symptoms

Wireshark could not capture packets.

## Cause

The current user was not a member of the **wireshark** group.

## Resolution

```bash
sudo usermod -aG wireshark $USER
```

Logout and login again.

Verify:

```bash
groups
```

## Result

```
wireshark
```

appears in the group list.

✅ Packet capture available.

---

# Lessons Learned

Several important lessons were identified during the deployment.

- Always verify storage before starting services.
- Use SSH authentication for GitHub repositories.
- Keep controller and firmware updated.
- Client devices determine roaming behavior.
- Proper channel planning significantly improves wireless performance.
- Document every issue encountered during deployment.

---

# Summary

The deployment process involved multiple technical challenges related to storage, authentication, controller configuration, access point adoption, wireless roaming, and GitHub integration.

All identified issues were successfully resolved, resulting in a stable and fully operational UniFi Fast Roaming Home Lab suitable for testing, learning, and future expansion.