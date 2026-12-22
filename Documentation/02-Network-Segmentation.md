
# Phase 2: Enterprise Network Segmentation

Date: 22 December 2026
Status: In Progress

## 1. Objective

Extend the existing OPNsense firewall infrastructure by creating separate network segments for enterprise servers and employee workstations.

## 2. Network Architecture

| Adapter | Network | Connection Type | IP Subnet |
|---|---|---|---|
| Adapter 1 | WAN | NAT | 10.0.2.0/24 |
| Adapter 2 | Management | Host-only | 192.168.56.0/24 |
| Adapter 3 | LAB-SERVERS | Internal Network | 192.168.10.0/24 (Planned) |
| Adapter 4 | LAB-USERS | Internal Network | 192.168.20.0/24 (Planned) |

## 3. MAC Address Inventory

| Adapter | MAC Address | Purpose |
|---|---|---|
| Adapter 1 | 08:00:27:8E:D0:0F | WAN |
| Adapter 2 | 08:00:27:BF:DB:1C | Management |
| Adapter 3 | 08:00:27:23:FF:2E | Server Network |
| Adapter 4 | 08:00:27:FF:B4:58 | Employee Network |

## 4. Implementation

- Configured two additional VirtualBox network adapters.
- Created LAB-SERVERS and LAB-USERS internal networks.
- Recorded MAC addresses for accurate interface identification.
- Preserved the existing WAN and management network configurations.

## 5. Troubleshooting Incident: Administrative Access Recovery

### Incident Description

Administrative access to the OPNsense firewall was unavailable due to a forgotten root password.

### Objective

Recover administrative access without reinstalling the firewall or losing the existing network configuration.

### Investigation

Booted OPNsense into Single User Mode by selecting option 2 from the boot menu.

Attempted to mount the root filesystem with read/write permissions:

```bash
/sbin/mount -o rw /
```

### Error Encountered

The filesystem could not be mounted with write permissions because it was not clean.

The system displayed warnings indicating that the UFS filesystem had not been properly dismounted.

### Root Cause

An unclean filesystem state prevented write access. The exact cause of the unclean shutdown was not established.

### Resolution

Performed a filesystem consistency check:

```bash
/sbin/fsck -p /dev/gpt/rootfs
```

The command recovered the filesystem journal and resolved filesystem inconsistencies.

The following successful result was displayed:

```text
FILE SYSTEM MARKED CLEAN
```

Mounted the repaired filesystem with read/write permissions:

```bash
/sbin/mount -o rw /
```

Initiated the OPNsense root password recovery procedure:

```bash
opnsense-shell password
```

Confirmed the recovery operation when prompted:

```text
y
```

Rebooted the firewall:

```bash
reboot
```

### Validation

- Successfully regained access to the OPNsense administration console.
- Verified that the WAN interface retained its IP address: 10.0.2.15/24.
- Verified that the LAN interface retained its IP address: 192.168.56.254/24.
- Confirmed that the existing hostname and domain configuration were preserved.
- No firewall reinstallation was required.

### Preventive Measures

- Store administrative credentials securely in a password manager.
- Perform graceful shutdowns through the operating system.
- Maintain encrypted firewall configuration backups.
- Replace default administrative credentials after password recovery.
- Verify filesystem integrity before forcing write access.

## 6. Skills Demonstrated

- Network segmentation
- VirtualBox network administration
- MAC address identification
- FreeBSD Single User Mode
- UFS filesystem recovery
- Administrative password recovery
- Command-line troubleshooting
- Disaster recovery
- Technical incident documentation

## 7. Outstanding Tasks

- Assign the server and employee interfaces in OPNsense.
- Configure static gateway IP addresses.
- Implement inter-network firewall policies.
- Verify network isolation and permitted connectivity.
- Confirm secure administrative web access.

## 8. References

- https://docs.opnsense.org/troubleshooting/password_reset.html
- https://docs.freebsd.org/en/books/handbook/

