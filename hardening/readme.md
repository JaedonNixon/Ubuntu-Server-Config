# Hardening Configuration

## Overview
This folder documents the security configuration applied to the Ubuntu Server appliance.
Hardening improves system security by tightening SSH access, restricting login permissions,
and enforcing safer authentication settings. The primary focus is securing remote access
through the SSH daemon.

---

## Configuration Details

- **Service:** OpenSSH Server
- **Config File:** `/etc/ssh/sshd_config`
- **Purpose:** Secure remote access and limit login permissions
- **Login Access:** Restricted to authorized users
- **Root Login:** Disabled
- **Port:** 2222 (custom SSH port used on this server)
- **Password Authentication:** Enabled

