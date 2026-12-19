# Windows Security Event Logging and Validation

## 1. Overview

This document covers the configuration review and validation of Windows Security event logging in the `corp.lab` Active Directory environment.

The objective was to verify that Windows generates security events associated with authentication, account lockouts, privilege assignment, and process creation.

**Lab Environment:**
- Domain Controller: `LAB-DC01`
- Active Directory Domain: `corp.lab`
- Domain-joined Windows Client: `DESKTOP-CLIENT01`
- Windows Security Log: Event Viewer → Windows Logs → Security

## 2. Windows Security Event IDs

The following security events were reviewed.

| Event ID | Description | Security Relevance |
|---|---|---|
| 4624 | An account was successfully logged on | Successful authentication monitoring |
| 4625 | An account failed to log on | Failed authentication monitoring |
| 4672 | Special privileges assigned to a new logon | Privileged account monitoring |
| 4688 | A new process has been created | Process execution monitoring |
| 4740 | A user account was locked out | Account lockout monitoring |

## 3. Event Log Inspection

Windows Security events were inspected using Event Viewer.

**Navigation:**

`Event Viewer → Windows Logs → Security`

The Security log was filtered using the following Event IDs:

```text
4624, 4625, 4672, 4688
```

Event ID 4740 was separately verified on the Domain Controller during the account lockout test.

## 4. Event Validation and Observations

### 4.1 Event ID 4624 — Successful Logon

**Description:** Records when an account successfully logs on.

A successful logon event was inspected on the Windows client.

**Verified event details:**

| Field | Value |
|---|---|
| Event ID | 4624 |
| Target Account | `CORP\Administrator` |
| Target Domain | `CORP` |
| Logon Type | 11 — CachedInteractive |
| Logon Process | CredPro |
| Authentication Package | Negotiate |
| Workstation | `DESKTOP-CLIENT0` |
| Process Name | `C:\Windows\System32\consent.exe` |
| Computer | `DESKTOP-CLIENT01.corp.lab` |

The event XML confirmed that the target account was `Administrator`.

The Subject account was `SYSTEM`, which is distinct from the account recorded under TargetUserName.

**Additional observation:** A separate Event ID 4624 record showed a service logon with Logon Type 5. This demonstrated that successful logon events can represent different logon types.

### 4.2 Event ID 4625 — Failed Logon

**Description:** Records an unsuccessful logon attempt.

A failed interactive logon was inspected on the Windows client.

**Verified event details from the inspected record:**

| Field | Value |
|---|---|
| Event ID | 4625 |
| Attempted Account | `Administrator` |
| Logon Type | 2 — Interactive |
| Account SID | NULL SID |
| Failure Reason | Unknown user name or bad password |
| Computer | `DESKTOP-CLIENT01.corp.lab` |

The inspected records included different account-domain values (`CORP` and `DESKTOP-CLIENT0`). These are retained as observed rather than treated as a single identical event.

This event is useful for identifying unsuccessful authentication attempts and investigating possible password-related issues.

### 4.3 Event ID 4672 — Special Privileges Assigned

**Description:** Records when special privileges are assigned to a new logon session.

**Verified event details:**

| Field | Value |
|---|---|
| Event ID | 4672 |
| Account | `CORP\Administrator` |
| Task Category | Special Logon |
| Computer | `DESKTOP-CLIENT01.corp.lab` |

The event displayed privileges including:

- SeSecurityPrivilege
- SeTakeOwnershipPrivilege
- SeLoadDriverPrivilege
- SeBackupPrivilege
- SeRestorePrivilege
- SeDebugPrivilege
- SeSystemEnvironmentPrivilege
- SeImpersonatePrivilege

This event provides useful telemetry for investigating privileged account activity.

### 4.4 Event ID 4688 — Process Creation

**Description:** Records when a new process is created.

Two process creation examples were inspected.

**Example 1:**

| Field | Value |
|---|---|
| Event ID | 4688 |
| Creator Account | SYSTEM |
| Target Account | `CORP\hr.test` |
| New Process | `C:\Windows\System32\RuntimeBroker.exe` |
| Computer | `DESKTOP-CLIENT01.corp.lab` |

**Example 2:**

A separate event showed the target account as `UMFD-3` (Font Driver Host).

These records confirmed that Windows process creation auditing was generating events.

Process creation events can support investigations into suspicious executable launches, command execution, and parent-child process relationships.

### 4.5 Event ID 4740 — Account Lockout

**Description:** Records when a domain user account is locked out.

This event was verified on the Domain Controller during the account lockout hardening test.

**Verified event details:**

| Field | Value |
|---|---|
| Event ID | 4740 |
| Locked Account | `CORP\hr.test` |
| Caller Computer | `DESKTOP-CLIENT0` |
| Domain Controller | `LAB-DC01` |

The account lockout test was performed after configuring the Default Domain Policy with:

| Setting | Configured Value |
|---|---|
| Account Lockout Threshold | 5 attempts |
| Account Lockout Duration | 10 minutes |
| Reset Account Lockout Counter After | 10 minutes |

The Windows client displayed an account-lockout message.

The Domain Controller recorded Event ID 4740, and PowerShell confirmed the locked-out status.

The account was subsequently unlocked, and successful sign-in was confirmed.

## 5. Advanced Audit Policy Configuration

The custom GPO `Lab-Client-Advanced-Audit-Policy` was reviewed under:

`Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → System Audit Policies`

The inspected configuration included:

| Audit Category | Selected Configuration |
|---|---|
| Account Logon | Credential validation and Kerberos auditing |
| Account Management | User and security group management auditing |
| Detailed Tracking | Process creation and termination auditing |
| Logon/Logoff | Logon, logoff, account lockout and special logon auditing |
| Policy Change | Audit policy and authentication policy changes |
| Privilege Use | Selected privilege-use auditing |
| System | System integrity and security-state auditing |

Not all subcategories were configured. Some were explicitly left Not Configured.

Individual event-generation testing for every audit subcategory was not completed.

## 6. PowerShell Event Inspection

Windows Security events can also be queried using PowerShell.

**Query Event ID 4624:**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
} -MaxEvents 10
```

**Query Event ID 4625:**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 10
```

**Query Event ID 4672:**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4672
} -MaxEvents 10
```

**Query Event ID 4688:**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
} -MaxEvents 10
```

**Query Event ID 4740 on the Domain Controller:**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4740
} -MaxEvents 10
```

These commands provide an additional method of inspecting Security log records.

## 7. Security Monitoring Relevance

The validated events provide useful telemetry for security monitoring and investigation.

| Event ID | Potential Investigation Use |
|---|---|
| 4624 | Review successful authentication activity |
| 4625 | Investigate repeated failed logons |
| 4672 | Review privileged logon sessions |
| 4688 | Investigate process execution activity |
| 4740 | Investigate account lockouts |

These events can be used as inputs for SIEM monitoring, correlation, and detection engineering.

## 8. Evidence and Validation

The following evidence was collected:

- Event Viewer screenshots showing filtered Security events.
- Event ID 4624 General and XML details.
- Event ID 4625 failure details.
- Event ID 4672 privilege assignment details.
- Event ID 4688 process creation details.
- Domain Controller Event ID 4740 account lockout record.
- PowerShell output confirming account lockout status.
- Advanced Audit Policy configuration screenshots.

## 9. Validation Summary

| Event ID | Validation Result | System |
|---|---|---|
| 4624 | Successful logon event inspected | Windows 10 Client |
| 4625 | Failed logon event inspected | Windows 10 Client |
| 4672 | Special privilege assignment inspected | Windows 10 Client |
| 4688 | Process creation events inspected | Windows 10 Client |
| 4740 | Account lockout event verified | Windows Server 2025 DC |

**Documentation note:** Event generation was verified through Windows Event Viewer. This does not by itself establish that every event was successfully ingested into Elastic Stack. SIEM ingestion and detection validation are documented separately.

## 10. Conclusion

Windows Security auditing was reviewed and validated in the Active Directory lab environment.

The collected evidence demonstrates successful and failed authentication logging, privileged logon auditing, process creation monitoring, and domain account lockout logging.

These Windows security events form an important foundation for the next stage of the homelab: centralized log monitoring and SOC detection engineering using Elastic Stack.
