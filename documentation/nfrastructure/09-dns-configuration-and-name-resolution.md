# 09 - DNS Configuration and Active Directory Name Resolution

## 1. Overview

This document covers DNS configuration and name-resolution validation in the `corp.lab` Active Directory environment.

Active Directory relies on DNS to locate Domain Controllers and services such as LDAP, Kerberos, and Global Catalog.

**DNS Server:** `LAB-DC01`  
**Domain:** `corp.lab`  
**DNS Server IP (Host-only):** `192.168.109.10`

## 2. DNS Zone Configuration

The following DNS zones were identified on `LAB-DC01` using:

```powershell
Get-DnsServerZone
```

| Zone | Type | AD Integrated | Reverse Lookup |
|---|---|---|---|
| `_msdcs.corp.lab` | Primary | Yes | No |
| `corp.lab` | Primary | Yes | No |
| `0.in-addr.arpa` | Primary | No | Yes |
| `127.in-addr.arpa` | Primary | No | Yes |
| `255.in-addr.arpa` | Primary | No | Yes |
| `TrustAnchors` | Primary | No | No |

The `corp.lab` and `_msdcs.corp.lab` zones are Active Directory-integrated primary zones.

## 3. DNS Resource Records

The forward lookup zone contains several DNS record types:

- **A records:** Map hostnames to IPv4 addresses.
- **SRV records:** Help domain members locate services such as LDAP and Kerberos.
- **NS records:** Identify authoritative DNS servers.
- **SOA records:** Contain zone authority and administrative information.

The zone contains service records for LDAP, Kerberos, Kpasswd, Global Catalog, DomainDnsZones, and ForestDnsZones.

The records were inspected using:

```powershell
Get-DnsServerResourceRecord -ZoneName "corp.lab" |
Format-Table HostName,RecordType,RecordData -AutoSize
```

## 4. Domain Controller DNS Records

The `LAB-DC01` hostname has two A records.

| Hostname | IPv4 Address | Network |
|---|---|---|
| LAB-DC01 | `192.168.109.10` | Host-only |
| LAB-DC01 | `192.168.92.134` | NAT |

The records were inspected using:

```powershell
Get-DnsServerResourceRecord -ZoneName "corp.lab" -Name "lab-dc01" |
Select-Object HostName,Timestamp,
@{Name='IPAddress';Expression={$_.RecordData.IPv4Address}},
TimeToLive |
Format-Table -AutoSize
```

**Observed results:**
- Both records have blank timestamps.
- Both records have a TTL of one hour.
- The blank timestamps are consistent with static DNS records.
- The NAT address is present even though DNS registration is disabled on the NAT interface.

The reason for the NAT record's presence has not been established. Both records were retained during this validation.

## 5. Domain Controller DNS Client Settings

The DNS client registration settings were inspected using:

```powershell
Get-DnsClient |
Format-Table InterfaceAlias,ConnectionSpecificSuffix,RegisterThisConnectionsAddress,UseSuffixWhenRegistering -AutoSize
```

Observed configuration:

| Interface | Network | DNS Registration | Connection-Specific Suffix |
|---|---|---|---|
| Ethernet0 | Host-only | Enabled | Blank |
| Ethernet1 | NAT | Disabled | `localdomain` |
| Loopback Pseudo-Interface 1 | Loopback | Enabled | Blank |

The host-only interface uses the static IP `192.168.109.10`.

## 6. Windows Client DNS Configuration

The Windows 10 domain-joined client uses the following network configuration:

| Interface | Network | IPv4 Address | DNS Server |
|---|---|---|---|
| Ethernet0 | NAT | `192.168.92.132` | `192.168.109.10` |
| Ethernet1 | Host-only | `192.168.109.20` | `192.168.109.10` |

During configuration validation, an incorrect DNS address (`19.168.109.10`) was identified on the host-only interface.

The configuration was corrected using an elevated PowerShell session running as `CORP\Administrator`:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet1" -ServerAddresses 192.168.109.10
```

The updated DNS settings were verified using:

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

Both client interfaces were subsequently confirmed to use `192.168.109.10` as their DNS server.

## 7. DNS Resolution Validation

### 7.1 Domain Controller A Record

Command:

```powershell
Resolve-DnsName lab-dc01.corp.lab -Type A
```

Result:

The hostname successfully resolved to both addresses:

- `192.168.92.134`
- `192.168.109.10`

### 7.2 Active Directory LDAP SRV Record

Command:

```powershell
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.lab -Type SRV
```

Result:

The LDAP service record resolved successfully and returned:

- Target: `lab-dc01.corp.lab`
- Priority: `0`
- Port: `389`

The additional DNS response included both Domain Controller A records.

### 7.3 Domain Name Resolution

Command:

```powershell
nslookup corp.lab
```

Result:

- DNS server address: `192.168.109.10`
- Domain name: `corp.lab`
- Resolved address: `192.168.109.10`

The DNS server appeared as `Unknown` in the output because its reverse name was not resolved. The forward lookup itself succeeded.

### 7.4 DNS Connectivity Test

Command:

```powershell
Test-NetConnection 192.168.109.10 -Port 53
```

Result:

- Remote address: `192.168.109.10`
- Remote port: `53`
- Interface: `Ethernet1`
- Source address: `192.168.109.20`
- TCP connection: Successful

This confirmed TCP connectivity to the DNS service on port 53.

## 8. Active Directory Domain Controller Discovery

The following command was executed on the Windows client:

```cmd
nltest /dsgetdc:corp.lab
```

Result:

The client successfully located:

- Domain Controller: `\\LAB-DC01.corp.lab`
- Address: `\\192.168.109.10`
- Domain: `corp.lab`
- Forest: `corp.lab`
- Domain Controller site: `Default-First-Site-Name`
- Client site: `Default-First-Site-Name`

The returned flags included:

- PDC
- GC
- DS
- LDAP
- KDC
- TIMESERV
- WRITABLE
- DNS_DC
- DNS_DOMAIN
- DNS_FOREST
- CLOSE_SITE

This confirmed successful Domain Controller discovery through Active Directory.

## 9. Troubleshooting Summary

The DNS validation exercise identified an incorrect DNS server address on the Windows client's host-only interface.

The issue was resolved by:

1. Inspecting the DNS client configuration.
2. Identifying the incorrect IPv4 DNS address.
3. Opening PowerShell with `CORP\Administrator` privileges.
4. Correcting the DNS server address.
5. Verifying the updated configuration.
6. Repeating DNS resolution and Domain Controller discovery tests.

The DNS and Active Directory name-resolution tests completed successfully.

## 10. Conclusion

DNS configuration and Active Directory name resolution were validated in the `corp.lab` environment.

The Windows client successfully resolved the Domain Controller hostname, located the LDAP service record, established DNS connectivity, and discovered `LAB-DC01` using `nltest`.

The dual-interface DNS records were documented as observed, without removing or modifying either record.

**Status:** DNS configuration and name-resolution validation completed.
