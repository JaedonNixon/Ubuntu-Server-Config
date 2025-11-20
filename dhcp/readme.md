## DHCP Service Configuration

## Overview
This folder documents the setup and configuration of the **Kea DHCPv4 Server** on my Ubuntu Server appliance.
The DHCP service automatically assigns IP addresses and network information to LAN clients connected to the `ens19` interface.

---

## Configuration Details
- **Service:** kea-dhcp4-server
- **Interface:** `ens19` (LAN)
- **Server IP:** 10.204.0.250
- **Address Pool:** 10.204.0.100 – 10.204.0.200
- **Gateway:** 10.204.0.250
- **DNS Server:** 10.204.0.250 (local BIND9 DNS)
- **Subnet:** 10.204.0.0/24
- **Config File:** `/etc/kea/kea-dhcp4.conf`
