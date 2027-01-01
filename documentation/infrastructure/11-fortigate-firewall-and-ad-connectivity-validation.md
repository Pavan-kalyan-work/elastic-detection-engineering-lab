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

The client uses FortiGate `192.168.110.1` as its default gateway and LAB-DC01 `192.168.109.10` for DNS. LAB-DC01 has a persistent default route through FortiGate `192.168.109.2`; its outbound access is constrained by FortiGate policy.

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

### AD to WAN DNS policy

A restricted outbound policy was subsequently created and inspected:

- Policy ID: `4`
- Name: `AD_to_WAN_DNS`
- Incoming interface: `port3`
- Outgoing interface: `port1`
- Source: `LAB_DC01` (`192.168.109.10/32`)
- Destination: `PUBLIC_DNS_1_1_1_1` (`1.1.1.1/32`)
- Action: accept
- Service: `DNS`
- Schedule: always
- NAT: enabled
- Traffic logging: all

The destination address object is associated with `port1`. This policy permits DNS service traffic from the DC to the specified public resolver; it does not provide general internet access.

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

## 7. Controlled DC Outbound DNS Validation

The DC initially had no IPv4 default route. A persistent default route was added on LAB-DC01:

```powershell
route -p add 0.0.0.0 mask 0.0.0.0 192.168.109.2 metric 25
```

A subsequent `route print -4` showed the active default route via `192.168.109.2` and the matching persistent route. The existing route to `192.168.110.0/24` via the same FortiGate interface remained present. Windows displayed an active route metric of 50; the configured route metric was 25 and the effective metric also reflects the interface metric.

Windows DNS on LAB-DC01 was configured with Cloudflare as a forwarder:

```powershell
Set-DnsServerForwarder -IPAddress 1.1.1.1 -PassThru
```

The returned configuration showed `IPAddress: 1.1.1.1`, `UseRootHint: True`, and a 3-second timeout.

Validation results:

| Test | Result | Meaning |
|---|---|---|
| On LAB-DC01: `Resolve-DnsName www.microsoft.com -Server 1.1.1.1` | Returned CNAME chain and A record `184.28.110.44` | DC successfully queried the specified external resolver through its route and FortiGate policy. |
| On DESKTOP-CLIENT01: `Resolve-DnsName www.microsoft.com` | Returned CNAME chain and A record `184.28.110.44` | Client's normal DNS resolution path through LAB-DC01 succeeded after forwarder configuration. |

The end-to-end path validated was `DESKTOP-CLIENT01 → LAB-DC01 DNS → FortiGate → 1.1.1.1`. This confirms the tested DNS resolution path. It does not establish that the DC has unrestricted internet access or that other outbound services are permitted.

### FortiGate traffic-log evidence

FortiGate traffic logs were inspected using `execute log filter category 0` followed by `execute log display`. The returned records included accepted UDP/53 sessions matching policy ID 4:

| Log field | Observed value |
|---|---|
| Source | `192.168.109.10` on `port3` |
| Destination | `1.1.1.1:53` |
| Destination interface | `port1` |
| Protocol | UDP (`proto=17`) |
| Action | `accept` |
| Policy | ID `4`, `AD_to_WAN_DNS` |
| NAT | `snat` |
| Translated source | `192.168.92.143` |
| Traffic counters | Records showed sent and received bytes and packets |

Additional accepted UDP/53 records showed client `192.168.110.100` querying LAB-DC01 `192.168.109.10` under policy ID 3, `LAN_to_AD_SERVICES`. Together, these records corroborate both legs of the observed DNS forwarding path.

The same ten-record output also contained TCP/9200 connection-failure and timeout records from the client `192.168.110.100` to `192.168.92.131` under policy ID 2. This is a separate traffic observation; its purpose and cause were not established in this DNS validation, so no conclusion is drawn from it.



## 9. Implicit-Deny Logging Validation

FortiGate memory logging was enabled:

```text
config log memory setting
    set status enable
end
```

The effective logging settings initially showed IPv4 and IPv6 implicit-deny logging disabled. IPv4 implicit-deny logging was then enabled; IPv6 implicit-deny logging was left disabled:

```text
config log setting
    set fwpolicy-implicit-log enable
end
```

A subsequent `get log setting` confirmed:

```text
fwpolicy-implicit-log: enable
fwpolicy6-implicit-log: disable
```

No firewall allow policy was changed for this test. From DESKTOP-CLIENT01, a TCP connection test was made to the DC on port 65000:

```powershell
Test-NetConnection -ComputerName 192.168.109.10 -Port 65000 -InformationLevel Detailed
```

The client output showed `TcpTestSucceeded: False`, while `PingSucceeded: True`. This showed that ICMP reachability remained available but the TCP connection was unsuccessful. The client-side result alone did not identify the cause.

FortiGate was then filtered by destination port 65000 and the traffic log was displayed. Five matching deny records were returned. Their common fields were:

| Log field | Observed value |
|---|---|
| Source IP / interface | `192.168.110.100` / `port2` |
| Destination IP / interface | `192.168.109.10` / `port3` |
| Destination port | `65000` |
| Protocol | TCP (`proto=6`) |
| Action | `deny` |
| Policy ID | `0` |
| Policy type | `policy` |
| Service | `tcp/65000` |
| NAT disposition | `noop` |
| Traffic counters | `sentbyte=0`, `rcvdbyte=0`, `sentpkt=0`, `rcvdpkt=0` |

The records had the same client source port (`58854`) and appeared over a short interval. They are recorded as five firewall log records for the controlled connection test; the output does not establish that they were five separate user-initiated tests.

The combination of `action="deny"` and `policyid=0` is direct evidence that the tested TCP/65000 traffic was rejected by the implicit deny policy. This validates IPv4 implicit-deny logging on the FortiGate. It does not establish anything about IPv6 implicit-deny logging, which remains disabled.

## 10. Interpretation and Scope

The combined results demonstrate successful client-originated access to key AD dependencies: DNS resolution, Kerberos ticket acquisition, SMB TCP reachability, LDAP TCP reachability, RPC endpoint-mapper TCP reachability, Group Policy refresh, and direct SYSVOL/NETLOGON share access. The controlled outbound DNS tests also demonstrated the intended DNS forwarding path and its corresponding accepted firewall logs.

The controlled TCP/65000 test demonstrated that traffic not matching the permitted client-to-AD services was rejected by the FortiGate implicit deny policy and that the rejection was recorded in memory traffic logs.

These checks do not prove every AD protocol or operation. In particular:

- TCP port tests prove reachability, not successful application-level authentication or query execution.
- Secure-channel verification is not a test of every AD service.
- RPC endpoint mapper port 135 success does not independently validate dynamic RPC ports.
- No new DC-initiated session to the client was tested. Stateful replies to client-originated sessions are distinct from a new session initiated from the AD network.
- IPv6 implicit-deny logging remains disabled and was not tested.

The restricted `AD_to_WAN_DNS` policy and DC default route were added as part of the later outbound DNS validation. IPv4 implicit-deny logging was enabled for the controlled deny test.

## 11. Evidence and Follow-up

The command outputs and configuration inspections were collected during the lab session. Screenshot files have not yet been added to this document. Add genuine screenshots to the repository evidence area and link them here when available.

Potential follow-up validation, if required by a later lab task, includes a controlled test of AD operations that use dynamic RPC and a review of the WAN policy's broad service scope. Do not change policy scope without a specific requirement and a before/after validation plan.

## 12. Conclusion

The FortiGate interfaces and routes were consistent with the intended two-network design. Client-to-AD connectivity was validated for the listed tests. A restricted AD-to-WAN DNS policy, a persistent DC default route through FortiGate, and a Windows DNS forwarder to `1.1.1.1` were configured and validated. External DNS resolution succeeded both directly from LAB-DC01 and through the normal DNS path from DESKTOP-CLIENT01. IPv4 implicit-deny logging was enabled and verified with a controlled TCP/65000 test whose FortiGate traffic logs showed `action="deny"` and `policyid=0`. Dynamic RPC coverage, IPv6 implicit-deny logging, and the cause of the earlier intermittent DNS timeout remain unverified.
