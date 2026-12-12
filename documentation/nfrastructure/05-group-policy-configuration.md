# Group Policy Configuration and Security Hardening

## 1. Overview

This document describes the Group Policy Objects (GPOs) configured and reviewed in the `corp.lab` Active Directory environment.

The objective was to centrally manage Windows endpoint configurations and implement baseline security controls through Group Policy.

**Environment:**
- Domain Controller: `LAB-DC01`
- Active Directory Domain: `corp.lab`
- Domain-joined Windows Client: `DESKTOP-CLIENT01`
- Client Organizational Unit: `OU=Computers,OU=Corp`

## 2. Group Policy Objects

A total of seven GPOs were identified in Group Policy Management.

| No. | Group Policy Object | Type |
|---|---|---|
| 1 | Default Domain Controllers Policy | Default |
| 2 | Default Domain Policy | Default |
| 3 | Lab-Client-Advanced-Audit-Policy | Custom |
| 4 | Lab-Client-Logon-Notice | Custom |
| 5 | Lab-Client-USB-Storage-Restriction | Custom |
| 6 | Lab-Client-Windows-Firewall-Hardening | Custom |
| 7 | Lab-Client-Windows-Security-Hardening | Custom |

## 3. Default Group Policy Objects

### 3.1 Default Domain Controllers Policy

- Type: Default GPO
- Purpose: Provides policy settings applicable to domain controllers through its link to the Domain Controllers OU.
- Configuration review: Individual policy settings have not yet been confirmed in the available evidence.

No unverified settings are attributed to this policy.

### 3.2 Default Domain Policy

- Type: Default GPO
- Purpose: Provides domain-level policy settings.
- Reviewed section: Account Lockout Policy.

**Account Lockout Configuration**

| Setting | Configured Value |
|---|---|
| Account Lockout Threshold | 5 invalid logon attempts |
| Account Lockout Duration | 10 minutes |
| Reset Account Lockout Counter After | 10 minutes |

The configuration was verified using PowerShell:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

The output confirmed the account lockout values.

**Account Lockout Validation**

A controlled test was performed using the domain account `hr.test`.

The account was locked after repeated invalid password attempts.

Verification included:

- Windows client displayed an account-lockout message.
- Domain Controller Security Event Log recorded Event ID `4740`.
- The affected account was identified as `CORP\hr.test`.
- Caller Computer Name was displayed as `DESKTOP-CLIENT0`.
- PowerShell confirmed the account's locked-out status.

```powershell
Get-ADUser hr.test -Properties LockedOut,badPwdCount
```

The account was subsequently unlocked, and successful sign-in was confirmed.

## 4. Custom Group Policy Configurations

### 4.1 Lab-Client-Logon-Notice

**Purpose:** Display an authorized-access warning when users sign in to the domain-joined Windows client.

**Configuration Path:**

`Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options`

**Configured Settings:**

| Policy | Configuration |
|---|---|
| Interactive logon: Message title | `CORP.LAB - Authorized Access Only` |
| Interactive logon: Message text | Configured |

**Message Text:**

> Welcome to the CORP.LAB environment.  
> This computer is managed by the IT department.  
> Unauthorized access is prohibited.  
> All activities may be monitored.

The GPO was confirmed in the Windows client’s applied Group Policy results.

### 4.2 Lab-Client-USB-Storage-Restriction

**Purpose:** Restrict write access to removable storage devices.

**Configuration Path:**

`Computer Configuration → Policies → Administrative Templates → System → Removable Storage Access`

**Configured Settings:**

| Policy | Configuration |
|---|---|
| Removable Disks: Deny write access | Enabled |
| Removable Disks: Deny read access | Not Configured |
| Removable Disks: Deny execute access | Not Configured |
| All Removable Storage classes: Deny all access | Not Configured |

**Security Impact:**

This policy restricts write operations to removable disks.

It does not completely block USB storage devices because read and execute restrictions were not enabled.

The GPO was confirmed in the client's applied Group Policy results. The restriction had also been tested previously.

### 4.3 Lab-Client-Advanced-Audit-Policy

**Purpose:** Configure advanced Windows audit policies to generate security-related events for monitoring and investigation.

**Configuration Path:**

`Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → System Audit Policies`

**Reviewed Audit Categories and Settings:**

**System**

| Audit Policy | Setting |
|---|---|
| Audit Other System Events | Success and Failure |
| Audit Security State Change | Success |
| Audit Security System Extension | Success and Failure |
| Audit System Integrity | Success and Failure |
| Audit IPsec Driver | Not Configured |

**Account Logon**

| Audit Policy | Setting |
|---|---|
| Audit Credential Validation | Success and Failure |
| Audit Kerberos Authentication Service | Success and Failure |
| Audit Kerberos Service Ticket Operations | Success and Failure |
| Audit Other Account Logon Events | Success |

**Account Management**

| Audit Policy | Setting |
|---|---|
| Audit Application Group Management | Not Configured |
| Audit Computer Account Management | Success |
| Audit Distribution Group Management | Not Configured |
| Audit Other Account Management Events | Success |
| Audit Security Group Management | Success |
| Audit User Account Management | Success and Failure |

**Detailed Tracking**

| Audit Policy | Setting |
|---|---|
| Audit DPAPI Activity | Not Configured |
| Audit PNP Activity | Not Configured |
| Audit Process Creation | Success |
| Audit Process Termination | Success |
| Audit RPC Events | Not Configured |
| Audit Token Right Adjusted | Not Configured |

**Directory Service Access**

The four displayed subcategories were Not Configured:

- Detailed Directory Service Replication
- Directory Service Access
- Directory Service Changes
- Directory Service Replication

**Logon/Logoff**

| Audit Policy | Setting |
|---|---|
| Audit Account Lockout | Success |
| Audit Group Membership | Success |
| Audit Logoff | Success |
| Audit Logon | Success and Failure |
| Audit Other Logon/Logoff Events | Success |
| Audit Special Logon | Success |

Other displayed subcategories were Not Configured.

**Object Access**

The displayed subcategories were Not Configured, including:

- File System
- File Share
- Registry
- Removable Storage
- SAM
- Kernel Object

**Policy Change**

| Audit Policy | Setting |
|---|---|
| Audit Audit Policy Change | Success and Failure |
| Audit Authentication Policy Change | Success and Failure |
| Audit Authorization Policy Change | Success and Failure |
| Audit Filtering Platform Policy Change | Success |
| Audit MPSSVC Rule-Level Policy Change | Success and Failure |
| Audit Other Policy Change Events | Success and Failure |

**Privilege Use**

| Audit Policy | Setting |
|---|---|
| Audit Non Sensitive Privilege Use | Success |
| Audit Other Privilege Use Events | Success and Failure |
| Audit Sensitive Privilege Use | Not Configured |

**Global Object Access Auditing**

| Audit Policy | Setting |
|---|---|
| File System | Not Configured |
| Registry | Not Configured |

The GPO was confirmed in the client's applied Group Policy results.

The settings above were reviewed in Group Policy Management. Individual event-generation testing for every audit subcategory was not completed.

### 4.4 Lab-Client-Windows-Firewall-Hardening

**Purpose:** Enforce Windows Defender Firewall baseline settings across the Domain, Private, and Public network profiles.

**Configured Profiles:**

| Setting | Domain | Private | Public |
|---|---|---|---|
| Firewall State | On | On | On |
| Inbound Connections | Block (Default) | Block (Default) | Block (Default) |
| Outbound Connections | Allow (Default) | Allow (Default) | Allow (Default) |

**Validation on Windows Client**

The GPO was confirmed in the applied Group Policy results.

The effective firewall configuration was checked using:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction
```

The output confirmed that all three firewall profiles were enabled, with inbound traffic blocked by default and outbound traffic allowed by default.

**Inbound Rule Review**

Selected inbound rule categories were reviewed, including:

- Netlogon Service
- Remote Event Log Management
- Windows Management Instrumentation
- Windows Remote Management
- File and Printer Sharing / SMB

The matching rules displayed during the review were disabled. No unnecessary enabling of these rules was performed.

**Outbound Rule Review**

A query of enabled outbound block rules returned zero matching rules at the time of inspection.

The configured default outbound action remained Allow.

**Firewall Logging**

Firewall logging was enabled for both allowed and blocked traffic across all three profiles.

| Setting | Configuration |
|---|---|
| Log Allowed Connections | Enabled |
| Log Dropped Connections | Enabled |
| Maximum Log Size | 4096 KB |
| Log File | `C:\Windows\System32\LogFiles\Firewall\pfirewall.log` |

The firewall log file was confirmed to exist and contain both `ALLOW` and `DROP` records.

Examples observed included DNS traffic, SMB traffic, and dropped LLMNR multicast traffic.

Firewall logging was verified locally on the Windows client. Ingestion of this firewall log into Elastic Stack has not yet been confirmed.

### 4.5 Lab-Client-Windows-Security-Hardening

**Purpose:** Centralized Windows security hardening through Group Policy.

**Verification Status:**

- The GPO was identified in Group Policy Management.
- Its application to the Windows client was confirmed through `gpresult`.
- Its individual policy settings have not yet been sufficiently reviewed in the available evidence.

The specific security settings are therefore not listed here until they can be verified.

## 5. Group Policy Application Verification

The following command was executed on the Windows client:

```cmd
gpresult /r /scope computer
```

The output confirmed the following five custom GPOs under Applied Group Policy Objects:

1. Lab-Client-Logon-Notice
2. Lab-Client-USB-Storage-Restriction
3. Lab-Client-Windows-Security-Hardening
4. Lab-Client-Windows-Firewall-Hardening
5. Lab-Client-Advanced-Audit-Policy

The output also identified the domain controller as:

`LAB-DC01.corp.lab`

The client computer was displayed as:

`DESKTOP-CLIENT0`

The computer's Active Directory location was:

`OU=Computers,OU=Corp`

The two default GPOs were identified separately in Group Policy Management. The above client-side output is specifically evidence of the five custom GPOs listed as applied.

## 6. Security Outcomes

The Group Policy work established and verified the following controls:

- Domain-level account lockout configuration.
- Account lockout event validation through Event ID `4740`.
- Authorized-access logon notice.
- Removable disk write restriction.
- Advanced Windows audit policy configuration.
- Windows Defender Firewall enabled across Domain, Private, and Public profiles.
- Default inbound firewall blocking.
- Firewall allowed and dropped traffic logging.
- Centralized application of five custom GPOs to the Windows client.

## 7. Evidence and Validation Notes

The configuration and validation work was supported by:

- Group Policy Management screenshots.
- Group Policy Editor screenshots.
- `gpresult` output from the Windows client.
- PowerShell Active Directory password policy output.
- PowerShell Windows Firewall profile output.
- Windows Firewall rule inspection.
- Windows Firewall log records.
- Domain Controller Security Event ID `4740`.

**Documentation note:** GPO presence, policy configuration, effective policy application, and individual security-event validation are separate forms of evidence. This document distinguishes them rather than assuming that every configured policy has been individually tested.

## 8. Next Steps

- Complete an individual settings review of `Default Domain Controllers Policy`.
- Inspect the settings inside `Lab-Client-Windows-Security-Hardening`.
- Validate additional audit events generated by the configured audit policies.
- Investigate forwarding Windows Firewall logs into Elastic Stack.
- Continue documenting endpoint security and SOC monitoring integration.

