# Phase 1: Enterprise Firewall Deployment

## Objective

Deploy and configure an OPNsense virtual firewall to establish the foundation for a simulated enterprise network and security operations environment.

## Tools and Technologies

- Oracle VirtualBox
- OPNsense 26.7
- Windows 11
- PowerShell
- TCP/IP
- NAT
- ICMP
- HTTPS
- DNS

## Network Configuration

| Component | Configuration |
|---|---|
| Firewall hostname | FW01 |
| WAN interface | em0 |
| WAN IP address | 10.0.2.15/24 |
| LAN interface | em1 |
| LAN IP address | 192.168.56.254/24 |
| Management workstation | 192.168.56.1/24 |
| WAN connection | VirtualBox NAT |
| LAN connection | Host-only network |

## Implementation

1. Created an OPNsense virtual machine in VirtualBox.
2. Configured NAT and host-only network adapters.
3. Installed OPNsense on a virtual hard disk.
4. Identified network interfaces using MAC addresses.
5. Configured WAN and LAN interface assignments.
6. Assigned a static LAN IP address.
7. Established HTTPS access to the management interface.
8. Completed the initial firewall configuration.
9. Verified external connectivity and DNS resolution.

## Troubleshooting

### Issue: Incorrect WAN and LAN interface assignments

The firewall initially assigned the WAN and LAN interfaces in reverse order.

### Investigation

Compared the VirtualBox network adapter MAC addresses with the interface details displayed in the OPNsense console.

### Resolution

Reassigned em0 as WAN and em1 as LAN, then configured the LAN interface with the correct static IP address.

### Outcome

Successfully established communication between the management workstation and the firewall.

## Testing and Validation

| Test | Result |
|---|---|
| Management workstation to firewall ping | Passed — 0% packet loss |
| TCP port 443 connectivity | Passed |
| Firewall web interface access | Passed |
| External IP connectivity | Passed |
| DNS name resolution and connectivity | Passed |

## Change Management and Backup

Created a baseline firewall configuration backup before implementing network segmentation.

The backup was stored privately to support configuration recovery and rollback in the event of an unsuccessful change.

## Skills Demonstrated

- Network configuration
- Virtualisation
- Firewall administration
- IP addressing and subnetting
- Network troubleshooting
- DNS and connectivity testing
- Change management
- Configuration backup
- Technical documentation

## Outcome

Successfully deployed an operational virtual firewall with verified management access, external network connectivity and DNS resolution.