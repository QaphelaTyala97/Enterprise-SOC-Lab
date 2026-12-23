# Phase 02 — Network Segmentation and Firewall Validation

**Project:** Enterprise SOC Lab  
**Author:** Qaphela Tyala  
**Date:** 22–23 December 2026  
**Status:** Core IPv4 connectivity and firewall policy tests passed; follow-up items remain.

## 1. Objective

Extend the OPNsense firewall deployed in Phase 01 into a segmented enterprise lab. Provide controlled Internet access to a Windows workstation, restrict unauthorised access to private network interfaces, and validate the rules with client-side tests and firewall logs.

## 2. Network architecture

```mermaid
flowchart TD
    Internet((Internet)) --> NAT[VirtualBox NAT]
    NAT -->|WAN 10.0.2.15/24| FW[FW01-OPNsense]
    FW -->|192.168.56.254/24| MGMT[Management LAN - Host-only]
    FW -->|192.168.10.1/24| SRV[LAB-SERVERS - Internal Network]
    FW -->|192.168.20.1/24| USR[LAB-USERS - Internal Network]
    MGMT --> HOST[Host management workstation]
    SRV --> DC[Future server deployment]
    USR --> WS[WS01-Windows11 / ADMIN-PC01]
```

| Zone | Interface | VirtualBox network | Subnet | Firewall address |
|---|---|---|---|---|
| WAN | em0 | NAT | 10.0.2.0/24 | 10.0.2.15 |
| Management (LAN) | em1 | Host-only | 192.168.56.0/24 | 192.168.56.254 |
| SERVERS | em2 | LAB-SERVERS (internal) | 192.168.10.0/24 | 192.168.10.1 |
| USERS | em3 | LAB-USERS (internal) | 192.168.20.0/24 | 192.168.20.1 |

The host management address is 192.168.56.1. The WAN gateway is 10.0.2.2. Segmentation uses distinct VirtualBox virtual networks and routed firewall interfaces, not VLAN tagging.

### MAC address inventory

| VirtualBox adapter | MAC address | Purpose |
|---|---|---|
| Adapter 1 | 08:00:27:8E:D0:0F | WAN |
| Adapter 2 | 08:00:27:BF:DB:1C | Management |
| Adapter 3 | 08:00:27:23:FF:2E | Server network |
| Adapter 4 | 08:00:27:FF:B4:58 | User network |

### Implementation

- Added two VirtualBox adapters and created the LAB-SERVERS and LAB-USERS internal networks.
- Recorded the MAC addresses to identify the intended OPNsense interfaces accurately.
- Assigned the server and user interfaces and configured their static IPv4 gateway addresses.
- Preserved the existing WAN and management configuration.


## 3. Troubleshooting incident — administrative access and UFS filesystem recovery

### Incident and objective

Administrative access to OPNsense was unavailable due to a forgotten root password. The objective was to recover access without reinstalling the firewall or losing the existing configuration.

### Investigation and root cause

Booted OPNsense into Single User Mode using option 2 in the boot menu. Attempted to mount the root filesystem in read/write mode:

```sh
/sbin/mount -o rw /
```

The operation failed because the UFS filesystem was not clean. Warnings indicated that it had not been properly dismounted. The exact cause of the unclean shutdown was not established.

### Resolution

Performed a filesystem consistency check:

```sh
/sbin/fsck -p /dev/gpt/rootfs
```

The filesystem journal was recovered and the following success message displayed:

```text
FILE SYSTEM MARKED CLEAN
```

Mounted the repaired filesystem and initiated the OPNsense password recovery procedure:

```sh
/sbin/mount -o rw /
opnsense-shell password
```

Confirmed the recovery operation with `y` when prompted, then rebooted:

```sh
reboot
```

### Validation

- Successfully regained access to the OPNsense administration console.
- Confirmed WAN retained 10.0.2.15/24 and LAN retained 192.168.56.254/24.
- Confirmed the existing hostname and domain configuration were preserved.
- No firewall reinstallation was required.

### Preventive measures

- Store administrative credentials securely in a password manager.
- Shut down the firewall gracefully through the operating system.
- Maintain encrypted configuration backups outside the public repository.
- Replace default or temporary credentials after recovery.
- Check filesystem integrity before attempting to force write access.

## 4. Network services

### DHCP

Dnsmasq DHCP was configured for USERS, with a 24-hour lease period.

| Setting | Value |
|---|---|
| Network | 192.168.20.0/24 |
| Pool | 192.168.20.100–192.168.20.199 |
| Lease duration | 86400 seconds |
| Gateway | 192.168.20.1 |
| DNS server | 192.168.20.1 |
| DNS suffix | lab.example.test |

Dnsmasq and Unbound were configured to avoid listening on the same DNS port (Dnsmasq 53053; Unbound 53). The workstation subsequently received the expected DHCP options.

### DNS and NAT

- Unbound provides DNS resolution on port 53.
- Automatic IPv4 source NAT includes the USERS and SERVERS networks and translates outbound traffic to the WAN interface address.
- The Windows workstation uses LAB-USERS, rather than a direct VirtualBox NAT adapter.
- DNS listener exposure on WAN and access-list scope should be reviewed before expanding the lab.

## 5. Firewall policy

The alias `RFC1918_NETWORKS` contains:

- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

The following quick, inbound IPv4 rules were configured on USERS, in order:

| Order | Action | Protocol | Source | Destination | Destination port |
|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | USERS net | USERS address | 53 (DNS) |
| 2 | Block | Any | USERS net | RFC1918_NETWORKS | Any |
| 3 | Pass | TCP | USERS net | NOT RFC1918_NETWORKS | 80 (HTTP) |
| 4 | Pass | TCP | USERS net | NOT RFC1918_NETWORKS | 443 (HTTPS) |

Other unmatched traffic is denied by default. Placing the DNS exception first allows clients to reach the local resolver before the private-address block is evaluated. DHCP has its own automatically generated service rules.

The block rule is logged. Live View also confirmed matching HTTP and HTTPS pass events. This is an IPv4 policy, not proof of complete IPv6 isolation or filtering within a single Layer 2 segment.

## 6. Windows workstation deployment

| Component | Configuration |
|---|---|
| VM name | WS01-Windows11 |
| Guest hostname | ADMIN-PC01 |
| OS | Windows 11 Enterprise Evaluation |
| Memory | 4096 MB |
| Virtual disk | 80 GB |
| Firmware | UEFI, Secure Boot, TPM 2.0 |
| Display | VBoxSVGA, 128 MB, 3D disabled |
| Network | Internal Network: LAB-USERS |
| Local administrative account | LabAdmin |

### Installation troubleshooting

The Windows VM initially stalled at a black screen with two virtual CPUs. Earlier diagnostic logs showed VirtualBox using the Windows host hypervisor backend (NEM); increasing the allocation to three virtual CPUs allowed setup to boot. An installation then failed with guest bugcheck 0xA (IRQL_NOT_LESS_OR_EQUAL), followed by an EFI boot failure.

Actions taken:
1. Updated VirtualBox.
2. Re-tested boot behaviour and restored the three-vCPU workaround when the two-vCPU black screen recurred.
3. Restarted Windows Setup from the installation ISO.
4. Recreated the partitions on the new, disposable 80 GB guest virtual disk and performed a clean installation.
5. Completed Windows offline setup and created the LabAdmin local administrator account.

The guest eventually reached the Windows desktop. The exact cause of the earlier kernel crash was not established. Three vCPUs exceeded the host's two physical cores and were used as a troubleshooting workaround; review the allocation once a compatible configuration is established.

## 7. DHCP failure and recovery

**Symptom:** The workstation reported a 169.254.223.228/16 APIPA address with no IPv4 default gateway. DHCP was enabled, but no valid lease had been received.

**Troubleshooting:** Checked that OPNsense was running, verified the intended internal network configuration and renewed the DHCP lease using:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

**Observed result:**

| Parameter | Observed |
|---|---|
| IPv4 address | 192.168.20.160 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.20.1 |
| DHCP server | 192.168.20.1 |
| DNS server | 192.168.20.1 |
| DNS suffix | lab.example.test |
| Lease duration | Approximately 24 hours |

DHCP recovery and delivery of the expected options were confirmed on 23 December 2026. The precise reason for the initial missing lease was not conclusively isolated.

## 8. DNS and Internet connectivity validation

Initial DNS lookups intermittently timed out. IPv4-specific lookups were repeated with a longer timeout:

```cmd
nslookup -timeout=10 -type=A google.com 192.168.20.1
nslookup -timeout=10 -type=A microsoft.com 192.168.20.1
nslookup -timeout=10 -type=A example.com 192.168.20.1
curl.exe -4 -I --connect-timeout 15 http://google.com
curl.exe -4 -I --connect-timeout 15 https://google.com
```

| Test | Observed outcome | Status |
|---|---|---|
| Google DNS A record | 142.251.216.14 | Resolved |
| Microsoft DNS A record | 150.171.109.2 | Resolved |
| Example DNS A records | 104.20.23.154, 172.66.147.243 | Resolved |
| IPv4 HTTP | HTTP 301 redirect | Pass |
| IPv4 HTTPS | HTTP 301 redirect | Pass |

DNS answer addresses represent a point-in-time observation and may change. Successful responses establish basic DNS functionality, but earlier timeouts were observed and their cause remains open.

Firewall Live View showed matching USERS HTTP/HTTPS pass-rule entries from 192.168.20.160, alongside outbound WAN traffic using 10.0.2.15. This corroborates the successful web connectivity and source NAT configuration.

## 9. Restricted network access validation

The following commands were executed from ADMIN-PC01 in PowerShell:

```powershell
Test-NetConnection 192.168.56.254 -Port 443
Test-NetConnection 192.168.10.1 -Port 443
```

| Source IPv4 | Destination | Tested traffic | Client result | Firewall result |
|---|---|---|---|---|
| 192.168.20.160 | 192.168.56.254 | TCP 443 | False | Block |
| 192.168.20.160 | 192.168.56.254 | ICMP | False | Block |
| 192.168.20.160 | 192.168.10.1 | TCP 443 | False | Block |
| 192.168.20.160 | 192.168.10.1 | ICMP | False | Block |

The client tests confirmed that the connections failed. The firewall logs independently confirmed that the failures matched the intended custom policy, rather than relying on connectivity failures alone.

These destinations are the firewall's management and server-facing interface addresses. Host-to-host isolation between USERS and a deployed server has not yet been tested.

## 10. Firewall log analysis

Opened **Firewall → Log Files → Live View** from the management host and applied two display filters:

- action contains `block`
- label contains `Block USERS access to private networks`

The filtered log showed inbound USERS TCP 443 and ICMP traffic from 192.168.20.160 to both 192.168.56.254 and 192.168.10.1, with action `block` and the custom rule label. Relevant events were observed at approximately 18:56–18:58 in the firewall's displayed log time on 23 December 2026.

Additional observations:
- Outbound UDP 443 was blocked by the default deny/state violation rule. It may represent QUIC traffic; application identity was not independently confirmed.
- UDP 137 traffic to 192.168.20.255 was blocked by the private-network policy, consistent with NetBIOS broadcast traffic.
- Neither observation alone establishes malicious activity.

## 11. Screenshot evidence index

The following filenames are the intended repository names for evidence captured during the phase. Confirm local filenames, file extensions and redaction before publishing; these are not claims that files have already been copied into Git.

| Expected filename under Screenshots/Phase-02/ | Evidence |
|---|---|
| 01-Server-Network-Adapter.png | VirtualBox server segment |
| 02-User-Network-Adapter.png | VirtualBox user segment |
| 03-UFS-Filesystem-Recovery.png | Firewall recovery troubleshooting |
| 04-Interface-Assignments.png | OPNsense interfaces |
| 05-Servers-Interface-Configuration.png | Server network addressing |
| 06-Users-Interface-Configuration.png | User network addressing |
| 07-Interface-Verification.png | Connected interfaces |
| 08-Users-DHCP-Configuration.png | DHCP pool |
| 09-RFC1918-Network-Alias.png | Private network alias |
| 10-Users-Firewall-Policies.png | User firewall rule order |
| 11-Outbound-NAT-Verification.png | Automatic source NAT |
| 12-Unbound-DNS-Configuration.png | DNS configuration |
| 13-Workstation-Network-Adapter.png | Isolated workstation adapter |
| 14-Windows-Boot-Resolution.png | Boot troubleshooting |
| 15-Windows11-Workstation-Deployment.png | Workstation deployment |
| 16-DHCP-APIPA-Troubleshooting.png | Initial DHCP failure |
| 17-DHCP-Lease-Verification.png | Successful DHCP lease |
| 18-DNS-Resolution-Troubleshooting.png | Initial DNS timeouts |
| 19-DNS-IPv4-Resolution.png | Successful IPv4 DNS responses |
| 20-Internet-Connectivity-Verification.png | HTTP/HTTPS responses |
| 21-Network-Isolation-Testing.png | Client-side restricted connection tests |
| 22-Firewall-Allowed-Traffic.png | Pass rules and WAN traffic |
| 23-Firewall-Blocked-Traffic.png | General blocked traffic |
| 24-Firewall-Custom-Rule-Verification.png | Filtered custom rule matches |

## 12. Skills demonstrated

- VirtualBox network administration, MAC address identification and IPv4 subnetting.
- OPNsense interface configuration, firewall rule ordering, access control and outbound NAT.
- DHCP lease troubleshooting, APIPA diagnosis and DNS validation.
- FreeBSD Single User Mode, UFS filesystem recovery and administrative password recovery.
- Windows endpoint deployment and VirtualBox diagnostic-log analysis.
- TCP/ICMP connectivity testing, firewall event filtering and log correlation.
- Disaster recovery, technical incident documentation and evidence-based security validation.

## 13. Outcome and next steps

- [x] Recovered firewall administrative access without reinstalling.
- [x] Recorded adapter MAC addresses and configured isolated management, user and server segments.
- [x] Deployed Windows workstation on the user segment.
- [x] Validated DHCP allocation and network options.
- [x] Demonstrated successful IPv4 DNS resolution and HTTP/HTTPS access.
- [x] Verified blocked TCP 443 and ICMP traffic to protected firewall interfaces.
- [x] Correlated client-side test results with firewall logs.
- [ ] Investigate intermittent DNS timeouts.
- [ ] Verify Windows Enterprise Evaluation activation and use a valid licence.
- [ ] Confirm secure administrative web access: trusted HTTPS configuration, credential hygiene and management-only access.
- [ ] Verify current DNS listener and access-list exposure; review IPv6 policy.
- [ ] Deploy a server and prove host-to-host isolation with positive and negative controls.
- [ ] Create narrowly scoped directory-service exceptions for Active Directory, then validate domain joining.
- [ ] Review screenshot redaction and commit Phase 02 documentation to GitHub.

**Next phase:** Windows Server and Active Directory infrastructure deployment, followed by further segmentation validation.

## References

- [OPNsense — Password reset](https://docs.opnsense.org/troubleshooting/password_reset.html)
- [FreeBSD Handbook](https://docs.freebsd.org/en/books/handbook/)

- [OPNsense — Firewall log files](https://docs.opnsense.org/manual/logging_firewall.html)
- [OPNsense — Unbound DNS](https://docs.opnsense.org/manual/unbound.html)
- [Microsoft — nslookup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup)
- [VirtualBox issue #799 — two-vCPU UEFI boot hang under host hypervisor](https://github.com/VirtualBox/virtualbox/issues/799)
