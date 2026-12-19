# Lab Network Architecture and IP Addressing

## 1. Overview

This document describes the virtual network architecture, IP addressing, DNS configuration, and network connectivity of the Enterprise IAM and SOC Homelab.

The lab uses two VMware virtual network types:

- NAT Network — provides external network connectivity.
- Host-only Network — provides isolated communication between lab virtual machines.

The network design supports Active Directory domain services and communication between the Domain Controller and domain-joined Windows client.

## 2. Lab Network Architecture

Two virtual network segments are used.

| Network | Subnet | Purpose |
|---|---|---|
| VMware NAT | `192.168.92.0/24` | External network connectivity |
| VMware Host-only | `192.168.109.0/24` | Internal lab communication |

### NAT Network

- Network: `192.168.92.0/24`
- Gateway: `192.168.92.2`
- DHCP Server: `192.168.92.254`

### Host-only Network

- Network: `192.168.109.0/24`
- Subnet Mask: `255.255.255.0`
- No default gateway configured on the host-only adapters.

The host-only network is used for communication between the Domain Controller and Windows client.

## 3. Domain Controller Network Configuration

**Hostname:** `LAB-DC01`  
**Domain:** `corp.lab`

The Domain Controller has two network adapters.

### 3.1 Ethernet0 — Host-only Network

| Property | Configuration |
|---|---|
| Adapter | Ethernet0 |
| IPv4 Address | `192.168.109.10` |
| Subnet Mask | `255.255.255.0` |
| DHCP | Disabled |
| Default Gateway | None |
| DNS Server | `127.0.0.1`, `::1` |

This adapter uses a static IP address and provides the Domain Controller's address on the internal lab network.

### 3.2 Ethernet1 — NAT Network

| Property | Configuration |
|---|---|
| Adapter | Ethernet1 |
| IPv4 Address | `192.168.92.134` |
| Subnet Mask | `255.255.255.0` |
| DHCP | Enabled |
| Default Gateway | `192.168.92.2` |
| DHCP Server | `192.168.92.254` |
| DNS Server | `192.168.109.10` |

This adapter obtains its network configuration through VMware DHCP.

## 4. Windows 10 Client Network Configuration

**Hostname:** `DESKTOP-CLIENT01`  
**Domain:** `corp.lab`

The domain-joined Windows client also uses two network adapters.

### 4.1 Ethernet0 — NAT Network

| Property | Configuration |
|---|---|
| Adapter | Ethernet0 |
| IPv4 Address | `192.168.92.132` |
| Subnet Mask | `255.255.255.0` |
| DHCP | Enabled |
| Default Gateway | `192.168.92.2` |
| DHCP Server | `192.168.92.254` |
| DNS Server | `192.168.109.10` |

### 4.2 Ethernet1 — Host-only Network

| Property | Configuration |
|---|---|
| Adapter | Ethernet1 |
| IPv4 Address | `192.168.109.20` |
| Subnet Mask | `255.255.255.0` |
| DHCP | Disabled |
| Default Gateway | None |
| DNS Server | `192.168.109.10` |

The host-only adapter was initially configured with an incorrect DNS address.

The incorrect value was identified during verification and corrected to the Domain Controller's IP address:

`192.168.109.10`

The correction was performed using an elevated PowerShell session with the domain Administrator account.

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet1" -ServerAddresses 192.168.109.10
```

The final DNS configuration was verified using:

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4 |
Format-Table InterfaceAlias,ServerAddresses -AutoSize
```

Both client adapters subsequently displayed `192.168.109.10` as their DNS server.

## 5. DNS Configuration

The Active Directory domain is:

`corp.lab`

The Domain Controller acts as the DNS server for the lab environment.

**DNS Server IP Address:**

`192.168.109.10`

The Windows client uses the Domain Controller's IP address for DNS resolution.

### DNS Resolution Validation

The following command was executed on the Windows client:

```cmd
nslookup corp.lab
```

Observed result:

```text
Server:  UnKnown
Address:  192.168.109.10

Name:    corp.lab
Address: 192.168.109.10
```

The domain name successfully resolved to the Domain Controller's IP address.

The DNS server appeared as `Unknown` because its reverse DNS name was not resolved in this query. The forward DNS lookup itself succeeded.

## 6. Domain Controller Discovery

The Windows client was tested for Active Directory Domain Controller discovery.

Command:

```cmd
nltest /dsgetdc:corp.lab
```

Observed results:

| Property | Result |
|---|---|
| Domain Controller | `LAB-DC01.corp.lab` |
| IP Address | `192.168.109.10` |
| Domain Name | `corp.lab` |
| Forest Name | `corp.lab` |
| Domain Controller Site | `Default-First-Site-Name` |
| Client Site | `Default-First-Site-Name` |

The command completed successfully.

The returned flags included:

- PDC
- GC
- DS
- LDAP
- KDC
- TIMESERV
- DNS_DC
- DNS_DOMAIN
- DNS_FOREST
- WRITABLE

This confirmed that the Windows client could locate the Domain Controller and identify its Active Directory services.

## 7. DNS Network Connectivity Validation

The Windows client was tested for TCP connectivity to the Domain Controller's DNS service.

Command:

```powershell
Test-NetConnection 192.168.109.10 -Port 53
```

Observed result:

| Property | Result |
|---|---|
| ComputerName | `192.168.109.10` |
| RemoteAddress | `192.168.109.10` |
| RemotePort | `53` |
| InterfaceAlias | Ethernet1 |
| SourceAddress | `192.168.109.20` |
| TcpTestSucceeded | True |

This confirmed successful TCP connectivity to port 53 over the host-only network.

## 8. Network Configuration Summary

| System | Adapter | Network | IP Address | Address Assignment |
|---|---|---|---|---|
| LAB-DC01 | Ethernet0 | Host-only | `192.168.109.10` | Static |
| LAB-DC01 | Ethernet1 | NAT | `192.168.92.134` | DHCP |
| DESKTOP-CLIENT01 | Ethernet0 | NAT | `192.168.92.132` | DHCP |
| DESKTOP-CLIENT01 | Ethernet1 | Host-only | `192.168.109.20` | Static |

### DNS Server Configuration

| System | Adapter | DNS Server |
|---|---|---|
| LAB-DC01 | Ethernet0 | `127.0.0.1`, `::1` |
| LAB-DC01 | Ethernet1 | `192.168.109.10` |
| DESKTOP-CLIENT01 | Ethernet0 | `192.168.109.10` |
| DESKTOP-CLIENT01 | Ethernet1 | `192.168.109.10` |

## 9. Validation Summary

| Validation | Result |
|---|---|
| Domain DNS resolution | Successful |
| Domain Controller discovery | Successful |
| DNS TCP connectivity | Successful |
| Client host-only IP configuration | Verified |
| Client NAT IP configuration | Verified |
| Domain Controller host-only IP configuration | Verified |
| Domain Controller NAT IP configuration | Verified |
| Client DNS correction | Completed and verified |

## 10. Conclusion

The lab network uses VMware NAT and host-only networks to provide external connectivity and internal communication between virtual machines.

The Domain Controller and Windows client have separate NAT and host-only interfaces, with static addressing on the internal lab network.

DNS resolution, Domain Controller discovery, and TCP connectivity to the DNS service were successfully validated.

This network configuration provides the foundation for Active Directory services, endpoint management, and future enterprise firewall and network security implementation.
