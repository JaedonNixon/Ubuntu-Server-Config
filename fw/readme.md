## Firewall (UFW) Configuration

This directory documents the firewall setup used to protect and manage network traffic on the Ubuntu Server.

## Configuration Details

- **Service:** UFW (Uncomplicated Firewall)
- **Config File:** `/etc/ufw/ufw.conf`
- **Tool Command:** `ufw`
- **Default Policy:**
  - Incoming: Deny
  - Outgoing: Allow
- **Enabled:** Yes (set to start at boot)

## Allowed Services

| Service | Port/Protocol | Description |
|----------|----------------|-------------|
| **SSH** | 2222/tcp | Remote management (custom port) |
| **DNS** | 53/tcp, 53/udp | Internal name resolution |
| **DHCP** | 67/udp | IP assignment for LAN clients |
| **HTTP/HTTPS** | 80/tcp, 443/tcp | Web and update access |
| **LAN Access** | 10.204.0.0/24 | Local network traffic allowed |
