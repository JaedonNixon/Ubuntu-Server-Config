# Ubuntu Server Configuration Repository

---

## Server Description
- **Operating System:** Ubuntu Server 22.04.3 LTS
- **Hostname:** jaedonubuntuserver
- **Purpose:** Central unit that manages DNS, DHCP, firewall security, and SSH access.

---

## Network Topology

| Interface | Role | IP Address | Notes |
|------------|------|-------------|--------|
| `ens19` | LAN | 10.204.0.250 | Provides DNS and DHCP services to local clients |
| `ens18` | WAN | 172.16.144.112 | Static external interface for Internet access and NAT |

---

## Network Services Overview

| Service | Description | Folder |
|----------|--------------|--------|
| **Hardening** | Secures the system using SSH configuration and user access controls. | `hardening/` |
| **DNS** | Provides name resolution for the local `innovate.lab` domain using BIND9. | `dns/` |
| **DHCP** | Manages automatic IP assignment for LAN clients using Kea DHCPv4. | `dhcp/` |
| **Firewall** | Controls inbound/outbound network traffic using UFW/iptables rules. | `fw/` |

---

## Installation Notes

1. Installed **Ubuntu Server 22.04.3 LTS** via ISO file.
2. Selected **OpenSSH Server** during setup for remote management.
3. Configured **static IP addresses** for both interfaces:
   - `ens18` (WAN) → 172.16.144.112/24
   - `ens19` (LAN) → 10.204.0.250/24
4. Installed and configured all required network services:
   ```bash
   sudo apt install bind9 kea-dhcp4-server ufw openssh-server

