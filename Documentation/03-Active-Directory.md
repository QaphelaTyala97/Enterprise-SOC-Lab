# Phase 03 — Active Directory Infrastructure and Secure Domain Integration

**Project:** Enterprise SOC Lab  
**Author:** Qaphela Tyala  
**Date:** 23 December 2026 – 2 January 2027  
**Status:** In progress — domain controller deployed, directory services, segmented workstation domain join and standard domain user authentication validated; secure-channel and security policy testing pending.

## 1. Objective

Deploy an on-premises Windows Server 2022 Active Directory forest in the isolated SERVERS network, implement centralised identity and DNS services, provision a representative enterprise directory, and enable Windows 11 domain membership through narrowly scoped firewall exceptions without removing network segmentation.

This phase builds on [Phase 02 — Network Segmentation and Firewall Validation](02-Network-Segmentation.md).

## 2. Architecture

```mermaid
flowchart TD
    Internet((Internet)) --> NAT[VirtualBox NAT]
    NAT --> FW[FW01-OPNsense]
    FW -->|192.168.56.254/24| MGMT[Management LAN]
    MGMT --> HOST[Host management workstation]
    FW -->|192.168.10.1/24| SRV[LAB-SERVERS]
    FW -->|192.168.20.1/24| USR[LAB-USERS]
    SRV --> DC[DC01 - 192.168.10.10]
    USR --> WS[ADMIN-PC01 - 192.168.20.160]
    WS -. Scoped AD traffic via FW01 .-> DC
```

| Component | Configuration |
|---|---|
| Hypervisor | VirtualBox |
| Firewall/router | FW01-OPNsense |
| Management subnet | 192.168.56.0/24 |
| SERVERS subnet | 192.168.10.0/24 |
| USERS subnet | 192.168.20.0/24 |
| Domain controller | DC01.lab.example.test |
| Domain controller IPv4 | 192.168.10.10/24 (static) |
| Server default gateway | 192.168.10.1 |
| Workstation | ADMIN-PC01 (WS01-Windows11 VM) |
| Workstation IPv4 | 192.168.20.160/24 (observed DHCP lease) |
| Workstation gateway / DHCP server | 192.168.20.1 |
| Workstation DNS | 192.168.10.10 |
| AD forest and root domain | lab.example.test |
| NetBIOS domain | LAB |

The network segments are separate VirtualBox internal networks and a host-only management network, routed by OPNsense. They are not VLAN-tagged networks.

## 3. Windows Server deployment

| Item | Configuration |
|---|---|
| VM name | DC01-WindowsServer2022 |
| Operating system | Windows Server 2022 Standard Evaluation (Desktop Experience) |
| Guest hostname | DC01 |
| vCPU / RAM | 2 vCPU / 4 GB |
| Virtual disk | 50 GB |
| Adapter | Internal Network: LAB-SERVERS |
| MAC address | 08:00:27:2F:9E:18 |
| DHCP | Disabled |
| IPv4 subnet mask | 255.255.255.0 |

Installed Windows Server, configured the hostname and assigned the static IPv4 address and gateway. Initially the server used the OPNsense resolver at 192.168.10.1. After AD DS promotion, the NIC used its own DNS service through loopback addresses (::1 and 127.0.0.1).

Verification commands:

```powershell
hostname
ipconfig /all
Get-NetIPConfiguration
Get-DnsClientServerAddress
```

Server evaluation activation was observed; update attempts encountered delays/errors and final patch compliance has not been confirmed. The evaluation is not a permanent production licence.

## 4. Server firewall policy and connectivity

Created the host alias `DC01_HOST` = 192.168.10.10. The SERVERS policy permits required services and web traffic while restricting other private-network access.

| Order | Action | Protocol | Source | Destination | Port |
|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | DC01_HOST | SERVERS address | 53 |
| 2 | Pass | UDP | DC01_HOST | SERVERS address | 123 |
| 3 | Block | Any | SERVERS net | RFC1918_NETWORKS | Any |
| 4 | Pass | TCP | DC01_HOST | NOT RFC1918_NETWORKS | 80 |
| 5 | Pass | TCP | DC01_HOST | NOT RFC1918_NETWORKS | 443 |

Rules are inbound IPv4 interface rules; unmatched traffic remains subject to the firewall's default deny and any higher-priority rules. The private-networks alias contains 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16.

### Time synchronisation

Configured the server to use the firewall's NTP service before domain promotion. The troubleshooting included checking UDP 123 policy, inspecting the Windows Time status and comparing clock offsets.

```powershell
w32tm /query /status
w32tm /query /source
w32tm /stripchart /computer:192.168.10.1 /samples:5 /dataonly
```

Pre-promotion synchronisation with OPNsense was observed (stratum 4 and offsets of approximately a few milliseconds). Recheck the PDC emulator's time source after promotion and verify the joined workstation follows the domain time hierarchy.

### Connectivity verification

```powershell
nslookup microsoft.com 192.168.10.10
curl.exe -4 -I --connect-timeout 15 https://microsoft.com
curl.exe -4 -I --connect-timeout 15 http://microsoft.com
Test-NetConnection microsoft.com -Port 443
```

The server returned DNS answers, HTTP 307 and HTTPS 301 redirects, and a successful TCP 443 connection. These confirm tested IPv4 Internet connectivity, despite the Windows network icon subsequently reporting no Internet.

## 5. Active Directory Domain Services deployment

Installed the Active Directory Domain Services role through Server Manager and promoted DC01 using the AD DS Configuration Wizard.

- Deployment: Add a new forest.
- Root domain: `lab.example.test`.
- NetBIOS name: `LAB`.
- Forest and domain functional levels: Windows Server 2016.
- DNS server: enabled.
- Global Catalog: enabled.
- Writable domain controller.
- DSRM password: set privately; not recorded in this repository.
- Prerequisite checks passed with warnings about legacy cryptography compatibility and DNS delegation. No parent DNS zone delegation was available for this new isolated lab forest.

The server restarted following promotion. The restart took longer than expected; subsequent checks confirmed the directory service was operational.

```powershell
Get-ADDomain
Get-ADForest
Get-ADDomainController
Get-Service NTDS,DNS,Netlogon,KDC,DFSR
net share
```

Observed results:
- DC01 advertised itself as the writable domain controller and Global Catalog.
- The domain and forest resolved to lab.example.test.
- DC01 holds the forest/domain FSMO roles in this single-DC design.
- AD DS, DNS, Netlogon, Kerberos KDC and DFS Replication were running.
- SYSVOL and NETLOGON shares were present.

No password or DSRM credential is included in this documentation.

## 6. Active Directory DNS

### Configuration

| Setting | Observed configuration |
|---|---|
| AD-integrated forward zone | lab.example.test |
| Forest locator zone | _msdcs.lab.example.test |
| Reverse zone | 10.168.192.in-addr.arpa |
| DC01 A record | 192.168.10.10 |
| DC01 PTR record | dc01.lab.example.test |
| DNS forwarder | 192.168.10.1 |
| Root hints fallback | Enabled when checked |

Created a reverse lookup zone and verified the PTR record. The domain controller's NIC uses its own DNS service; external resolution is handled through the DNS server configuration rather than configuring a public resolver directly on the domain controller.

```powershell
Get-DnsServerZone
Get-DnsServerForwarder
nslookup dc01.lab.example.test 192.168.10.10
nslookup -type=SRV _ldap._tcp.dc._msdcs.lab.example.test 192.168.10.10
nslookup 192.168.10.10 192.168.10.10
nslookup lab.example.test 192.168.10.10
dcdiag /test:DNS
```

The A, PTR and LDAP SRV queries returned the expected DC01 hostname/address; the SRV answer advertised port 389. Both DC01 and the enterprise DNS test passed.

## 7. Troubleshooting and health validation

### 7.1 Initial replication, DNS registration and Group Policy warnings

`dcdiag /q` initially reported DFSREvent and SystemLog failures. The output included recent SYSVOL replication warnings, an unexpected shutdown event, a failed dynamic DNS registration and a Group Policy SYSVOL access error.

Follow-up checks:

```powershell
dcdiag /q
dcdiag /test:DNS
gpupdate /force
net share
```

DNS tests subsequently passed, both computer and user policy refreshes completed successfully, and SYSVOL/NETLOGON shares were available. Historical event warnings may remain within DCDiag's look-back window; the original root causes were not conclusively isolated. Follow-up DFSR and System event review is still required.

### 7.2 Windows network icon reported no Internet

**Symptom:** Windows reported IPv4 LocalNetwork or NoTraffic despite successful external web requests. The Ethernet network was initially classified as Public.

**Investigation:**

```powershell
Get-NetConnectionProfile
Get-Service NlaSvc,netprofm,Netlogon,Dnscache
nslookup www.msftconnecttest.com
nslookup dns.msftncsi.com
curl.exe -4 --connect-timeout 15 http://www.msftconnecttest.com/connecttest.txt
nslookup -timeout=10 www.msftconnecttest.com 192.168.10.10
nslookup -timeout=10 www.msftconnecttest.com ::1
nltest /dsgetdc:lab.example.test /force
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\NlaSvc\Parameters\Internet' -Name EnableActiveProbing
```

- A DNS probe initially timed out, but later succeeded using both the DC IPv4 address and IPv6 loopback.
- The HTTP probe returned Microsoft Connect Test.
- NCSI active probing was enabled and all inspected network/domain services were running.
- Domain controller discovery succeeded.

**Remediation:** From the VM console, restarted the Ethernet adapter and rechecked its profile.

```powershell
Restart-NetAdapter -Name "Ethernet"
Get-NetConnectionProfile
Get-NetFirewallProfile | Format-Table Name,Enabled
```

The domain profile changed to DomainAuthenticated for lab.example.test. All three Windows Firewall profiles remained enabled. IPv4 connectivity classification remained LocalNetwork at the last check, although tested Internet traffic succeeded. The NCSI discrepancy is unresolved rather than evidence that Internet access is absent. No firewall profiles were disabled to resolve it.

## 8. Enterprise directory structure and user administration

Created an Enterprise organisational unit (OU) containing nine child OUs:

```text
lab.example.test
└── Enterprise
    ├── IT
    ├── Finance
    ├── HR
    ├── Operations
    ├── Security
    ├── Workstations
    ├── Member Servers
    ├── Security Groups
    └── Service Accounts
```

Created ten fictional employee accounts using AD Users and Computers and PowerShell. The following inventory reflects the final verified user list.

| Name | sAMAccountName | Department | Enabled |
|---|---|---|---|
| Daniel Smith | dsmith | IT | True |
| Liam Jones | ljones | IT | True |
| Sarah Williams | swilliams | Finance | True |
| Michael Brown | mbrown | Finance | True |
| Emma Davis | edavis | HR | True |
| Olivia Wilson | owilson | HR | True |
| James Taylor | jtaylor | Operations | True |
| Noah Anderson | nanderson | Operations | True |
| Ethan Thomas | ethomas | Security | True |
| Sophia Moore | smoore | Security | True |

Passwords were supplied interactively rather than embedded in scripts. The first user's missing department and a disabled HR account were corrected:

```powershell
Set-ADUser -Identity dsmith -Department "IT"
Set-ADAccountPassword -Identity edavis -Reset -NewPassword (Read-Host "Enter new temporary password" -AsSecureString) -ErrorAction Stop
Set-ADUser -Identity edavis -ChangePasswordAtLogon $true
Enable-ADAccount -Identity edavis
Get-ADUser -Filter * -SearchBase "OU=Enterprise,DC=lab,DC=example,DC=test" -Properties Department |
    Format-Table Name,SamAccountName,Department,Enabled
```

Final output confirmed all ten accounts were enabled with the intended department value. The later workstation Group Policy result confirmed GG_IT exists and Daniel Smith is a member. The other departmental global security groups (GG_Finance, GG_HR, GG_Operations and GG_Security) and their full membership remain to be independently verified. No elevated rights are assumed for these accounts.

## 9. Firewall exceptions for domain services

The original Phase 02 private-network block prevented USERS from directly reaching the server network. To support domain operations while retaining segmentation, added narrowly scoped exceptions to DC01.

### Port aliases

| Alias | Protocol | Destination ports |
|---|---|---|
| AD_TCP_UDP_PORTS | TCP/UDP | 53, 88, 389, 464 |
| AD_TCP_PORTS | TCP | 135, 445, 3268, 49152–65535 (intended RPC range; verify full alias contents) |
| AD_UDP_PORTS | UDP | 123 |
| DC01_HOST | Host | 192.168.10.10 |

The dynamic RPC range is scoped to DC01, not all private hosts. TCP 3389 is deliberately not included. Additional ports may be needed for future services such as LDAPS depending on configuration; do not expose them without a requirement.

### Final USERS rule order

| Order | Action | Protocol | Source | Destination | Port |
|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | USERS net | USERS address | 53 |
| 2 | Pass | TCP/UDP | USERS net | DC01_HOST | AD_TCP_UDP_PORTS |
| 3 | Pass | TCP | USERS net | DC01_HOST | AD_TCP_PORTS |
| 4 | Pass | UDP | USERS net | DC01_HOST | AD_UDP_PORTS |
| 5 | Block | Any | USERS net | RFC1918_NETWORKS | Any |
| 6 | Pass | TCP | USERS net | NOT RFC1918_NETWORKS | 80 |
| 7 | Pass | TCP | USERS net | NOT RFC1918_NETWORKS | 443 |

All rules above are scoped to inbound IPv4 on USERS, with source port any. The AD passes were moved above the private-address block, one rule at a time. An overly broad RPC rule was corrected to use USERS net as its source and DC01_HOST as its destination. DNS and RPC allow-rule logging was enabled in the final screenshot; NTP logging and live-event correlation remain follow-up items.

The previous DNS-to-firewall exception still exists. Review whether it is needed once domain DNS is fully validated; clients should use the AD DNS server for domain records. Review IPv6 policy separately.

## 10. DHCP integration

Updated OPNsense Dnsmasq DNS & DHCP on the USERS interface:

| Field | Setting |
|---|---|
| Type | Set |
| Option | dns-server [6] |
| Value | 192.168.10.10 |
| Interface | USERS |
| DHCP pool | 192.168.20.100–192.168.20.199 |
| Gateway | 192.168.20.1 |
| DNS suffix | lab.example.test |

Refreshed the workstation lease using Command Prompt:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /flushdns
ipconfig /all
```

Verified DHCP enabled, IPv4 192.168.20.160/24, gateway and DHCP server 192.168.20.1, DNS server 192.168.10.10, and connection-specific DNS suffix lab.example.test.

## 11. Segmentation and workstation domain discovery

Executed from ADMIN-PC01 in PowerShell (not Command Prompt):

```powershell
Test-NetConnection 192.168.10.10 -Port 389
Test-NetConnection 192.168.10.10 -Port 445
Test-NetConnection 192.168.10.10 -Port 88
Test-NetConnection 192.168.56.254 -Port 443
Test-NetConnection 192.168.10.10 -Port 3389
nslookup lab.example.test
nltest /dsgetdc:lab.example.test /force
```

| Test | Observed result | Assessment |
|---|---|---|
| DC01 TCP 389 (LDAP) | True | Allowed connectivity |
| DC01 TCP 445 (SMB) | True | Allowed connectivity |
| DC01 TCP 88 (Kerberos) | True | Allowed connectivity |
| Management TCP 443 | False | Unreachable as intended |
| DC01 TCP 3389 (RDP) | False | Unreachable as intended |
| Domain DNS query | 192.168.10.10 | Passed |
| DC locator | DC01.lab.example.test | Passed |

The successful locator query advertised LDAP, KDC, DNS, time service and Global Catalog capabilities. These results demonstrate selective reachability and successful domain discovery from the USERS network. A failed TCP connection alone does not identify the blocking component; OPNsense Live View must corroborate the rule hits before claiming firewall enforcement for these specific tests.

## 12. Workstation domain join

On ADMIN-PC01, opened System Properties with `sysdm.cpl`, selected Computer Name > Change, chose Domain and entered `lab.example.test`. Authenticated interactively using the lab domain administrator account. The operator reported a successful domain join on 2 January 2027. A later workstation sign-in and Group Policy result confirmed domain membership and standard domain user authentication. Explicit secure-channel and workstation time checks remain outstanding.

### Post-join authentication verification — 2 January 2027

The workstation session returned `\\DC01` as LOGONSERVER. The `gpresult /r` output identified the session as LAB\dsmith on ADMIN-PC01, an OS configuration of Member Workstation, a local profile of C:\Users\dsmith, and the IT organisational unit. Group Policy retrieval was recorded from DC01.lab.example.test. GG_IT and Domain Users were listed in the user's security groups; the visible list did not show administrative groups. No applied user GPOs were listed (N/A), and the empty Local Group Policy was filtered out. This confirms domain user authentication and IT group membership, not deployment of a custom GPO.

```powershell
echo $env:LOGONSERVER
gpresult /r
```

### Remaining post-join verification

1. If not yet recorded, capture the user identity using the following commands in the standard domain user session:

```powershell
whoami
echo $env:LOGONSERVER
gpresult /r
```

2. From a local/domain administrative session on the member workstation, run:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name,Domain,PartOfDomain
Test-ComputerSecureChannel -Verbose
w32tm /query /status
```

3. On the domain controller verify the computer object, move it to Enterprise > Workstations and confirm group memberships before deploying GPOs:

```powershell
Get-ADComputer -Identity ADMIN-PC01
Get-ADGroup -Filter * -SearchBase "OU=Security Groups,OU=Enterprise,DC=lab,DC=example,DC=test"
Get-ADPrincipalGroupMembership -Identity dsmith | Select-Object Name
```

4. Use Group Policy Management to configure and test a workstation-scoped policy; capture resultant policy evidence.
5. In OPNsense Firewall > Log Files > Live View, correlate workstation source 192.168.20.160 and destination/port with the expected pass or block rules.

## 13. Screenshot evidence index

Suggested filenames under `Screenshots/Phase-03/` (use the actual image extension, not a renamed extension). These are an index of planned evidence, not a claim that all images are present in GitHub. Review local files before committing.

| No. | Filename stem | Evidence / status |
|---|---|---|
| 01 | Windows-Server-VM-Configuration | VM configuration |
| 02 | Server-Network-Adapter | Server adapter |
| 03 | Windows-Server-Edition-Selection | Edition |
| 04 | Windows-Server-Deployment | Desktop deployment |
| 05 | Server-Hostname-Verification | DC01 |
| 06 | Server-Static-IP-Configuration | Static address |
| 07 | Domain-Controller-Host-Alias | Firewall host alias |
| 08 | Servers-Firewall-Policies | Server rules |
| 09 | Server-Management-Isolation-Test | Restricted access test |
| 10 | Server-DNS-Resolution | DNS |
| 11 | Server-Internet-Connectivity | Web connectivity |
| 12 | Windows-Server-Activation | Evaluation |
| 13 | Server-Firewall-Log-Verification | Verify evidence availability |
| 14 | NTP-Synchronisation-Troubleshooting | Time investigation |
| 15 | OPNsense-NTP-Verification | Firewall time service |
| 16 | Server-NTP-Firewall-Rule | NTP exception |
| 17 | NTP-Synchronisation-Verification | Pre-promotion status |
| 18 | NTP-Clock-Accuracy-Test | Clock comparison |
| 19 | Windows-Update-Troubleshooting | Update investigation |
| 20 | AD-DS-Role-Selection | AD DS installation |
| 21 | AD-DS-Installation-Success | Role installation |
| 22 | Domain-Controller-Prerequisites-Check | Passed with warnings |
| 23 | Active-Directory-Deployment-Verification | Domain, forest, DC |
| 24 | AD-DNS-Zone-and-Forwarder-Verification | DNS zones |
| 25 | AD-Services-and-DNS-Resolution-Verification | Services, A/SRV |
| 26 | Post-Promotion-Internet-Connectivity | HTTP/HTTPS |
| 27 | Reverse-DNS-Zone-Creation | Reverse zone |
| 28 | Initial-Domain-Controller-Health-Check | Initial DCDiag warnings |
| 29 | AD-DNS-and-Group-Policy-Validation | DNS pass, gpupdate pass |
| 30 | Enterprise-Organisational-Unit-Structure | OU structure |
| 31 | Network-Connectivity-and-Profile-Troubleshooting | NCSI |
| 32 | Domain-Discovery-and-Network-Service-Verification | DC locator |
| 33 | Domain-Network-Profile-Remediation | DomainAuthenticated |
| 34 | Authenticated-Network-and-Firewall-Verification | Firewall profiles |
| 35 | First-Domain-User-Provisioning | Initial user |
| 36 | PowerShell-Bulk-User-Provisioning | Final corrected list |
| 37 | Departmental-Security-Group-Creation | Confirmation pending |
| 38 | Role-Based-Group-Membership | Confirmation pending |
| 39 | Active-Directory-Firewall-Port-Aliases | AD aliases |
| 40 | Active-Directory-Firewall-Access-Policies | Final rule order |
| 41 | DHCP-Active-Directory-DNS-Configuration | DHCP option 6 |
| 42 | Workstation-DHCP-and-AD-DNS-Verification | Lease |
| 43 | Post-AD-Management-Network-Isolation | Negative control |
| 44 | Workstation-AD-Port-and-Isolation-Tests | Positive/negative controls |
| 45 | Workstation-Domain-Discovery-Verification | DNS and NLTEST |
| 46 | Workstation-Domain-Join-Success | Reported success; attach screenshot when available |
| 47 | Domain-User-Login | Login confirmed by resultant policy evidence; separate screenshot if available |
| 48 | Domain-Authentication-Verification | LOGONSERVER, member workstation, user profile, GG_IT and Group Policy source verified |

Before public release, ensure images do not reveal passwords, tokens, licence keys, recovery credentials, personal accounts or unrelated host information. Do not commit VM disks, private exports or full firewall backups.

## 14. Skills demonstrated

- Windows Server deployment and static IPv4 configuration.
- AD DS forest/domain promotion and directory service verification.
- AD-integrated DNS, A/PTR/SRV records, DNS forwarding and troubleshooting.
- Organisational unit design, user provisioning, secure password handling and PowerShell administration.
- Stateful firewall rule ordering, host/port aliases, scoped inter-segment access and DHCP options.
- Network Location Awareness troubleshooting, DNS probes, TCP connectivity testing and evidence-based diagnosis.
- Windows workstation domain integration and documentation of remaining validation tasks.

## 15. Outcome and next steps

- [x] Deploy DC01 and configure server-network addressing.
- [x] Install AD DS and promote a new forest.
- [x] Verify core AD services, DNS and expected SYSVOL/NETLOGON shares.
- [x] Create nine departmental/administrative child OUs under Enterprise.
- [x] Provision and verify ten enabled fictional employee accounts.
- [x] Configure scoped AD firewall access and deliver AD DNS by DHCP.
- [x] Verify LDAP, SMB and Kerberos connectivity and negative management/RDP tests.
- [x] Verify workstation domain discovery.
- [x] Join ADMIN-PC01 to lab.example.test (operator-reported success).
- [x] Confirm standard domain user login and Group Policy retrieval from DC01.
- [ ] Confirm workstation secure channel and custom Group Policy application.
- [x] Verify Daniel Smith belongs to GG_IT.
- [ ] Verify remaining departmental security groups and membership; move workstation into the correct OU.
- [ ] Confirm complete RPC port alias, firewall log matches and NTP logging.
- [ ] Verify post-promotion time synchronisation, patch status, remaining event warnings and licensing.
- [ ] Review DNS-to-firewall exception, DNS listener/access scope and IPv6 policy.
- [ ] Configure and test workstation Group Policy; capture final evidence.
- [ ] Complete Phase 03 documentation and proceed to security monitoring.

**Next phase:** Security monitoring and event collection, followed by controlled detection/incident-response exercises.

## References

- [Microsoft — Join a computer to a domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain)
- [Microsoft — DCDiag](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag)
- [Microsoft — Windows Time service tools and settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [Microsoft — Configure a firewall for AD domains and trusts](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/config-firewall-for-ad-domains-and-trusts)
- [OPNsense — Firewall](https://docs.opnsense.org/manual/firewall.html)
- [OPNsense — Firewall logging](https://docs.opnsense.org/manual/logging_firewall.html)
