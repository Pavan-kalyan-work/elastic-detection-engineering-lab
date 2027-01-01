# 11. FortiGate Firewall and Active Directory Connectivity Validation

## 1. Objective

Validate the FortiGate Layer 3 and firewall path between the Windows 10 client network and the Active Directory domain controller network. The checks combine configuration inspection with client-originated service tests.

## 2. Lab Network

| Component | Interface / network | Address |
|---|---|---|
| FortiGate WAN | `port1` | `192.168.92.143/24` (DHCP) |
| FortiGate client LAN | `port2` | `192.168.110.1/24` |
| FortiGate AD network | `port3` | `192.168.109.2/24` |
| Windows 10 client | VMnet2 | `192.168.110.100/24` |
| Domain controller | VMnet1 | `192.168.109.10/24` |

The client uses FortiGate `192.168.110.1` as its default gateway and LAB-DC01 `192.168.109.10` for DNS. LAB-DC01 has no default gateway in this design.

## 3. FortiGate Interface and Routing Inspection

The physical-interface output showed all three required interfaces UP:

- `port1`: DHCP address `192.168.92.143/24`.
- `port2`: static address `192.168.110.1/24`.
- `port3`: static address `192.168.109.2/24`.

The routing table showed:

```text
S* 0.0.0.0/0 [5/0] via 192.168.92.2, port1
C 192.168.92.0/24 is directly connected, port1
C 192.168.109.0/24 is directly connected, port3
C 192.168.110.0/24 is directly connected, port2
```

This confirms the default route through the WAN and connected routes for both lab networks.

## 4. Address Objects and Firewall Policies

The inspected address objects were:

| Object | Interface | Subnet |
|---|---|---|
| `CLIENT_LAN_110` | `port2` | `192.168.110.0/24` |
| `LAB_DC01` | `port3` | `192.168.109.10/32` |

The `/32` object represents the single domain-controller host.

### LAN to AD policy

Policy `LAN_to_AD_SERVICES` (ID 3) was inspected with:

- Incoming interface: `port2`
- Outgoing interface: `port3`
- Source: `CLIENT_LAN_110`
- Destination: `LAB_DC01`
- Action: accept
- Schedule: always
- Services: `Windows AD`, `DNS`, `PING`, `NTP`
- Traffic logging: all
- No NAT enable setting was shown in the inspected policy output.

### LAN to WAN policy

Policy `LAN_to_WAN_INTERNET` (ID 2) was inspected with:

- Incoming interface: `port2`
- Outgoing interface: `port1`
- Source: `CLIENT_LAN_110`
- Destination: all
- Action: accept
- Service: `ALL`
- Traffic logging: all
- NAT: enabled

The broad `ALL` service on the WAN policy is recorded as the current configuration, not as a least-privilege recommendation. Review and tighten it only after identifying the lab's required outbound services and validating the impact.

## 5. Windows AD Service Group Inspection

The custom service definitions included DNS TCP/UDP 53, NTP TCP/UDP 123, LDAP TCP 389, LDAP_UDP UDP 389, Kerberos TCP/UDP 88 and 464, DCE-RPC TCP/UDP 135, SAMBA TCP 139, and SMB TCP 445. The PING custom service was ICMP echo type 8.

The `Windows AD` service group contained:

```text
DCE-RPC
DNS
KERBEROS
LDAP
LDAP_UDP
SAMBA
SMB
```

The group includes the RPC endpoint mapper service on port 135. Dynamic RPC high ports were not independently tested in this validation; therefore this document does not claim that every possible AD/RPC operation has been verified. NTP and PING were separate services in the firewall policy, not members of the `Windows AD` group.

## 6. Client-Originated Validation

Tests were run from `DESKTOP-CLIENT01` unless otherwise stated.

| Test | Result | What it establishes |
|---|---|---|
| `nltest /sc_verify:corp.lab` | `NERR_Success`; trust verification `NERR_Success` | Domain secure-channel verification succeeded. |
| `Resolve-DnsName LAB-DC01.corp.lab -Server 192.168.109.10 -Type A -DnsOnly` | Returned `192.168.109.10` | The DC A record was resolved using the specified DNS server. |
| `klist get krbtgt/corp.lab` | Successfully retrieved a TGT; KDC shown as LAB-DC01 | Kerberos ticket acquisition succeeded. |
| `Test-NetConnection LAB-DC01.corp.lab -Port 445` | `TcpTestSucceeded: True` | TCP connectivity to SMB was successful. |
| `Test-NetConnection LAB-DC01.corp.lab -Port 389` | `TcpTestSucceeded: True` | TCP connectivity to LDAP was successful; this does not itself prove an LDAP bind or query. |
| `Test-NetConnection LAB-DC01.corp.lab -Port 135` | `TcpTestSucceeded: True` | TCP connectivity to the RPC endpoint mapper was successful. |
| `gpupdate /force` | Computer and User Policy update completed successfully | Group Policy refresh completed successfully. |
| `dir \\\\LAB-DC01.corp.lab\\SYSVOL` | Listed the `corp.lab` directory | SYSVOL share access and directory listing succeeded. |
| `dir \\\\LAB-DC01.corp.lab\\NETLOGON` | Completed without an error; no entries displayed | NETLOGON share access succeeded; no files were listed in this output. |

An earlier `nslookup` attempt showed a DNS request timeout before returning the expected address. The later PowerShell `Resolve-DnsName` test completed and returned the correct A record. The initial timeout is retained as an intermittent observation; its cause was not determined. The `Server: UnKnown` label in the nslookup output was not treated as a forward-resolution failure.

## 7. Interpretation and Scope

The combined results demonstrate successful client-originated access to key AD dependencies: DNS resolution, Kerberos ticket acquisition, SMB TCP reachability, LDAP TCP reachability, RPC endpoint-mapper TCP reachability, Group Policy refresh, and direct SYSVOL/NETLOGON share access.

These checks do not prove every AD protocol or operation. In particular:

- TCP port tests prove reachability, not successful application-level authentication or query execution.
- Secure-channel verification is not a test of every AD service.
- RPC endpoint mapper port 135 success does not independently validate dynamic RPC ports.
- No new DC-initiated session to the client was tested. Stateful replies to client-originated sessions are distinct from a new session initiated from the AD network.

No firewall policy changes were made as part of these validation checks.

## 8. Evidence and Follow-up

The command outputs and configuration inspections were collected during the lab session. Screenshot files have not yet been added to this document. Add genuine screenshots to the repository evidence area and link them here when available.

Potential follow-up validation, if required by a later lab task, includes a controlled test of AD operations that use dynamic RPC and a review of the WAN policy's broad service scope. Do not change policy scope without a specific requirement and a before/after validation plan.

## 9. Conclusion

The FortiGate interfaces and routes were consistent with the intended two-network design. The configured client-to-AD policy and its referenced address/service objects were inspected. From DESKTOP-CLIENT01, the domain secure channel, DNS A-record lookup, Kerberos TGT acquisition, SMB/LDAP/RPC endpoint-mapper TCP reachability, Group Policy refresh, and SYSVOL/NETLOGON share access all produced successful results. Dynamic RPC coverage and the cause of the initial DNS timeout remain unverified.
