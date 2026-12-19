# 10. Time Synchronization and NTP Configuration

## 1. Objective

Configure and validate centralized time synchronization across the Enterprise IAM and SOC homelab.

Accurate time synchronization is essential for correlating security events across Windows Server, Windows endpoints, FortiGate and Elastic SIEM.

## 2. Lab Architecture

| Component | Configuration |
|---|---|
| Domain Controller | LAB-DC01 |
| Active Directory Domain | corp.lab |
| DC AD-facing IP | 192.168.109.10 |
| DC NAT-facing IP | 192.168.92.134 (removed from the DC host A record) |
| Windows Client | DESKTOP-CLIENT01 |
| Client IP | 192.168.110.100 |
| FortiGate LAN Gateway | 192.168.110.1 |
| External NTP source | time.windows.com |
| FortiGate NTP source | FortiGuard NTP |

## 3. Time Synchronization Architecture

The PDC Emulator synchronizes with an external NTP source. Domain-joined Windows clients use the Active Directory time hierarchy.

FortiGate maintains its own NTP synchronization through FortiGuard.

- LAB-DC01: External NTP synchronization.
- DESKTOP-CLIENT01: Domain hierarchy synchronization (NT5DS).
- FortiGate: Independent FortiGuard NTP synchronization.

## 4. Domain Controller Configuration

Verified that LAB-DC01 holds all five FSMO roles, including the PDC Emulator role.

Commands used:

```cmd
netdom query fsmo
w32tm /query /source
w32tm /query /status
w32tm /query /configuration
```

Verified configuration:

- Type: NTP
- NTP Server: time.windows.com,0x8
- NtpClient Enabled: 1
- NtpServer Enabled: 1
- AnnounceFlags: 5

The domain controller successfully synchronized with its external NTP source.

## 5. Windows Client Configuration

Verified the Windows Time configuration on DESKTOP-CLIENT01.

```cmd
w32tm /query /configuration
```

Verified:

- Type: NT5DS
- NtpClient Enabled: 1
- Active time source: LAB-DC01.corp.lab

The client uses the Active Directory domain time hierarchy.

## 6. DNS Correction

Initially, the DC hostname resolved to two addresses:

- 192.168.92.134
- 192.168.109.10

The NAT-facing A record was removed from the corp.lab forward lookup zone.

After flushing the client DNS cache:

```cmd
ipconfig /flushdns
nslookup LAB-DC01.corp.lab
```

The hostname resolved to the intended AD-facing address:

```text
192.168.109.10
```

## 7. FortiGate Firewall Configuration

During troubleshooting, the client could reach the DC using ICMP, but NTP requests timed out.

The existing `LAN_to_AD_SERVICES` firewall policy was updated to include the predefined NTP service.

NTP uses UDP port 123.

No additional firewall policy was required.

## 8. Troubleshooting and Validation

### Initial NTP test

```cmd
w32tm /stripchart /computer:LAB-DC01.corp.lab /dataonly /samples:5
```

Initial result:

```text
error: 0x800705B4
```

This indicated that the NTP requests were timing out.

### Successful NTP test

After adding NTP to the existing FortiGate policy:

```text
19:41:47, +00.0503952s
19:41:49, +00.0504468s
19:41:51, +00.0505902s
19:41:53, +00.0506186s
19:41:55, +00.0506761s
```

The client successfully received NTP responses from LAB-DC01.

### Final synchronization

```cmd
w32tm /resync /rediscover
w32tm /query /source
w32tm /query /status
```

Final verified results:

- Resynchronization: Successful
- Source: LAB-DC01.corp.lab
- Reference IP: 192.168.109.10
- Leap Indicator: 0 (no warning)
- Stratum: 6
- Last Successful Sync Time: 19 December 2026, 19:42:30

## 9. Key Learning Outcomes

1. Understanding the Active Directory time hierarchy.
2. Understanding the PDC Emulator's time synchronization responsibility.
3. Configuring domain clients to use NT5DS.
4. Understanding DNS multi-homed domain controller records.
5. Understanding NTP communication over UDP port 123.
6. Troubleshooting firewall-related NTP communication failures.
7. Using Windows Time commands to verify synchronization.

## 10. Evidence Screenshots

Add genuine screenshots of the following:

1. LAB-DC01 NTP configuration and status.
2. DESKTOP-CLIENT01 NT5DS configuration.
3. Corrected DNS resolution.
4. FortiGate LAN_to_AD_SERVICES policy with NTP included.
5. Successful NTP stripchart output.
6. Successful final Windows Time synchronization.

## 11. Conclusion

Time synchronization was successfully validated across the lab's domain controller and Windows client. FortiGate NTP synchronization was also verified independently.

The lab now has a verified time synchronization foundation for subsequent firewall logging, Windows event correlation and SOC monitoring exercises.
