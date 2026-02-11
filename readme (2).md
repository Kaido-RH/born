*This project has been created as part of the 42 curriculum by ahrahmou.*

# Born2beRoot

## Overview

Born2beRoot is an introductory system administration project where a secure Linux server is deployed inside a virtual machine. The objective is not only to make the machine work, but to understand **why each security rule exists** and how a minimal server should be maintained.

The project focuses on:
- Installing a minimal Debian server in VirtualBox
- Creating encrypted LVM storage
- Restricting remote access through SSH hardening
- Applying strict user and password policies
- Configuring a firewall and mandatory access control
- Automating system monitoring using a Bash script

---

## Instructions

### Virtual Machine
1. Install Debian Stable without a graphical interface
2. Configure encrypted LVM partitions
3. Ensure only essential packages are installed
4. Enable SSH on port `4242` and disable root login
5. Activate firewall rules allowing only SSH access

### Users & Password Rules
- Create a personal user and add it to `sudo` and `user42` groups
- Password expiration: 30 days
- Minimum days before another chanage: 2 days
- Warning period: 7 days
- Password must contain uppercase, lowercase and digits
- Must not contain username or repeated sequences

### Sudo Policy
- Limit authentication attempts to 3
- Log every command execution
- Require TTY
- Restrict executable paths

### Monitoring Script
A Bash script (`monitoring.sh`) runs at startup and every 10 minutes via cron. It displays:
- CPU and RAM usage
- Disk and LVM status
- Logged-in users
- Network information (IP & MAC)
- Active connections
- Number of sudo commands executed

## Resources

### Documentation
- Debian Official Guide — https://debian.org/doc
- SSH Manual — https://man.openbsd.org/sshd_config
- UFW Documentation — https://help.ubuntu.com/community/UFW
- AppArmor Documentation — https://wiki.debian.org/AppArmor
- AI Usage:consulted for guidance on how to setup the virtual machine.


## Design Choices

### Operating System — Debian
Chosen for its stability, simple configuration, and extensive documentation which makes it ideal for learning administration fundamentals.

**Advantages**
- Reliable and lightweight
- Massive documentation
- Predictable updates

**Drawbacks**
- Less enterprise tooling compared to RHEL-based systems

### Partitioning
Encrypted LVM volumes were used to allow flexible resizing and protect stored data while keeping `/boot` separate.

### Security Measures
- SSH restricted to port 4242
- Root login disabled
- Strong password policy enforced
- AppArmor enabled
- UFW firewall configured
- No GUI installed

## Comparisons

### Debian vs Rocky Linux
- Debian: beginner‑friendly and universal
- Rocky: enterprise oriented

### AppArmor vs SELinux
- AppArmor: path‑based, easier to configure
- SELinux: label‑based, complex

### UFW vs firewalld
- UFW: simple rule management
- firewalld: zone‑based enterprise firewall

### VirtualBox vs UTM
- VirtualBox: cross‑platform and widely documented
- UTM: optimized mainly for macOS environments



