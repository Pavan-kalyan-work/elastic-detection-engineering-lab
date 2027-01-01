# 10. Time Synchronization and NTP Configuration

## 1. Objective

Configure and validate a consistent time hierarchy across the Enterprise IAM and SOC homelab. Accurate time is required for correlating authentication, endpoint, firewall and SIEM events.

## 2. Lab Architecture

| Component | Configuration |
|---|---|
| Active Directory domain | `corp.lab` |
| Domain Controller | `LAB-DC01` |
| DC AD-facing IP | `192.168.109.10/24` |
| Windows domain client | `DESKTOP-CLIENT01` |
| Client IP | `192.168.110.100/24` |
| FortiGate NTP/L3 interface | `port3` |
| FortiGate AD-network IP | `192.168.109.2` |
| FortiGate timezone | `Asia/Kolkata` |
| Upstream NTP provider | FortiGuard NTP |

## 3. Intended Time Hierarchy

The validated design uses FortiGate as the upstream NTP source for the domain controller. The Windows domain client follows the Active Directory time hierarchy.

```text
FortiGuard NTP
      |
      v
FortiGate (192.168.109.2)
      |
      v
LAB-DC01 (192.168.109.10)
      |
      v
DESKTOP-CLIENT01
```

- FortiGate synchronizes with FortiGuard and provides NTP service on `port3`.
- LAB-DC01 uses the FortiGate address as its manual NTP peer.
- DESKTOP-CLIENT01 uses the domain hierarchy (NT5DS) and identifies LAB-DC01 as its time source.

## 4. FortiGate Configuration and Verification

The following configuration was inspected on FortiGate:

```text
config system ntp
    set ntpsync enable
    set server-mode enable
    set interface "port3"
end
```

The global timezone was verified as:

```text
timezone : Asia/Kolkata
```

The latest captured `diagnose sys ntp status` output reported:

- `synchronized: yes`
- NTP synchronization and server mode enabled.
- All four displayed FortiGuard NTP server entries reachable.
- Selected server: `ntp1.fortiguard.com` (`208.91.112.61`).
- Selected-server clock offset: approximately `-1.256819 seconds`.
- Selected-server stratum: 4.

The `execute time` output showed local time `18:44:27` and last NTP sync `Fri Jan 1 18:31:00 2027`. The timezone and current upstream status were consistent with the intended India-local configuration.

### Historical offset anomaly

Earlier diagnostics had reported an offset of approximately 20,824 seconds even while FortiGate displayed a plausible local time. In the later captured status, the offset was approximately -1.26 seconds. The original cause of the earlier anomaly was not established. It is recorded as an observed transient discrepancy, not as a diagnosed or root-cause-resolved fault.

## 5. Domain Controller Configuration and Verification

LAB-DC01 was configured to use the FortiGate NTP address:

```cmd
w32tm /query /status
w32tm /query /peers
```

A verified status sample after resynchronization reported:

```text
Leap Indicator: 0(no warning)
Stratum: 6
Root Delay: 0.1561816s
Root Dispersion: 0.9764495s
ReferenceId: 0xC0A86D02 (source IP: 192.168.109.2)
Last Successful Sync Time: 01-01-2027 19:01:10
Source: 192.168.109.2,0x8
Poll Interval: 7 (128s)
```

The peer query reported one active peer, `192.168.109.2,0x8`, in client mode. The DC was gracefully restarted during validation and subsequently re-established its active peer relationship and successful synchronization.

## 6. Windows 10 Domain Client Verification

DESKTOP-CLIENT01 uses the domain controller as its time source. A post-resynchronization status sample reported:

```text
Leap Indicator: 0(no warning)
Stratum: 7
ReferenceId: 0xC0A86D0A (source IP: 192.168.109.10)
Last Successful Sync Time: 1/1/2027 7:04:27 PM
Source: LAB-DC01.corp.lab
Poll Interval: 10 (1024s)
```

The client peer query reported `LAB-DC01.corp.lab` as Active. The client was also restarted during validation and continued to identify LAB-DC01 as its source. A later manual resynchronization completed successfully and updated the last successful synchronization time to 19:04:27.

## 7. NTP Traffic Validation

A FortiGate packet capture on `port3` using the filter `udp port 123` showed request and response traffic:

| Direction | Observed flow |
|---|---|
| Request | `192.168.109.10:123 → 192.168.109.2:123` |
| Response | `192.168.109.2:123 → 192.168.109.10:123` |

This confirms bidirectional UDP/123 packet exchange between LAB-DC01 and FortiGate. The subsequent Windows Time status confirmed successful synchronization; the packet capture alone is not treated as proof of clock accuracy.

## 8. Restart and Recovery Tests

| Test | Observed result |
|---|---|
| Windows 10 restart | Client returned with source `LAB-DC01.corp.lab` and Leap Indicator 0 |
| LAB-DC01 restart | DC re-established an Active peer to `192.168.109.2` and reported successful synchronization |
| DC manual resynchronization | Command completed; subsequent status showed source `192.168.109.2` and a new successful sync time |
| Client manual resynchronization | Command completed; subsequent status showed source `LAB-DC01.corp.lab` and a new successful sync time |

These tests validate recovery after individual Windows VM restarts and manual resynchronization. A simultaneous cold-start test of all VMs and a VMware suspend/resume test have not been documented as completed.

## 9. Validation Summary and Outstanding Note

**Verified:**
- FortiGate reports upstream NTP synchronization.
- FortiGate timezone is `Asia/Kolkata`.
- FortiGate NTP server mode is enabled on `port3`.
- Bidirectional UDP/123 traffic was observed between FortiGate and LAB-DC01.
- LAB-DC01 uses FortiGate as its time source and recovered after restart.
- DESKTOP-CLIENT01 uses LAB-DC01 through the domain time hierarchy and recovered after restart.
- Manual resynchronization succeeded on both Windows systems.

**Outstanding:** The cause of the earlier approximately 20,824-second FortiGate NTP offset remains unknown. The later diagnostic showed approximately -1.26 seconds. Continue monitoring after future VM power cycles before treating the anomaly as permanently resolved.

## 10. Key Learning Outcomes

1. Understand the upstream NTP and Active Directory domain time hierarchy.
2. Configure a FortiGate NTP server interface.
3. Verify Windows Time source, stratum, peer state and last successful synchronization.
4. Validate NTP packet exchange over UDP port 123.
5. Test time-service recovery after individual VM restarts.
6. Distinguish successful NTP communication from proof of accurate clock synchronization.
7. Record an observed anomaly without claiming an unverified root cause.

## 11. Evidence

Evidence collected during this validation includes FortiGate NTP status, FortiGate local time and timezone, FortiGate NTP configuration, UDP/123 packet capture, Windows Time status and peer output, and successful manual resynchronization results.

Screenshots should be stored with descriptive filenames in the repository's screenshot evidence area and linked here when uploaded.

## 12. Conclusion

The lab's intended time-source relationships were verified: FortiGate synchronizes with FortiGuard, LAB-DC01 synchronizes with FortiGate, and DESKTOP-CLIENT01 synchronizes through LAB-DC01. Individual Windows restart recovery and manual resynchronization were also verified. The earlier FortiGate offset anomaly is currently absent but its original cause remains undetermined.
