## DNS Service Configuration

## Overview
This folder documents the configuration of the **BIND9 DNS Server** used on my Ubuntu Server appliance.
The DNS service provides **name resolution** for the internal domain `innovate.lab`, allowing LAN clients to resolve local hostnames to IP addresses.  
It is configured as a **master zone** and works together with the DHCP service to support automatic client connectivity.

---

## Configuration Details

- **Service:** bind9
- **Domain (Zone):** `innovate.lab`
- **Server Hostname:** `ns1.innovate.lab`
- **Server IP:** `172.16.144.112` (WAN) / `10.204.0.250` (LAN)
- **Zone Type:** Master
- **Zone File Path:** `/etc/bind/db.innovate.lab`
- **Config File:** `/etc/bind/named.conf.local`
- **Forwarders:** 8.8.8.8 (Google DNS)
- **Associated Service:** Kea DHCPv4 Server
