# Wireshark Filters

## General

```text
wlan
```

---

## Authentication

```text
wlan.fc.type_subtype == 0x0b
```

---

## Association Request

```text
wlan.fc.type_subtype == 0x00
```

---

## Association Response

```text
wlan.fc.type_subtype == 0x01
```

---

## Reassociation Request

```text
wlan.fc.type_subtype == 0x02
```

---

## Reassociation Response

```text
wlan.fc.type_subtype == 0x03
```

---

## Beacon Frames

```text
wlan.fc.type_subtype == 0x08
```

---

## Probe Request

```text
wlan.fc.type_subtype == 0x04
```

---

## Probe Response

```text
wlan.fc.type_subtype == 0x05
```

---

## EAPOL

```text
eapol
```

---

## Fast Roaming

```text
wlan_rsna_eapol.keydes.msg_type
```

---

## DHCP

```text
bootp
```

---

## DNS

```text
dns
```

---

## ICMP

```text
icmp
```