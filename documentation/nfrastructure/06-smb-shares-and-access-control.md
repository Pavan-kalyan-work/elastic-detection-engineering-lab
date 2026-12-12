# SMB Shares and Access Control

## 1. Overview

This document covers the configuration and validation of departmental file shares in the `corp.lab` Active Directory environment.

The objective was to implement department-based access control using Active Directory security groups, SMB share permissions, and NTFS folder permissions.

**Environment:**
- Domain Controller: `LAB-DC01`
- Domain: `corp.lab`
- Domain-joined client: `DESKTOP-CLIENT01`
- Operating System: Windows Server 2025

## 2. Departmental SMB Shares

Three departmental SMB shares were configured on the domain controller.

| Share Name | Folder Path | Department |
|---|---|---|
| IT-Shared | `C:\IT-Shared` | IT |
| HR-Shared | `C:\HR-Shared` | HR |
| SOC-Shared | `C:\SOC-Shared` | SOC |

The shares were verified using PowerShell:

```powershell
Get-SmbShare | Format-Table Name,Path,Description -AutoSize
```

The output confirmed the existence of all three departmental shares.

## 3. Active Directory Security Groups

Dedicated security groups were used to manage departmental access.

| Security Group | Department |
|---|---|
| `GG_IT_Support` | IT |
| `GG_HR_Staff` | HR |
| `GG_Security_Analyst` | SOC |

Users were assigned to their respective departmental groups.

This approach allows permissions to be managed centrally through Active Directory rather than assigning individual user permissions directly to every shared folder.

## 4. SMB Share Permissions

SMB share permissions were inspected using:

```powershell
'IT-Shared','HR-Shared','SOC-Shared' | ForEach-Object {
    Get-SmbShareAccess -Name $_ |
    Select-Object @{Name='Share';Expression={$_.Name}},
                  AccountName,AccessControlType,AccessRight
} | Format-Table -AutoSize
```

### Verified SMB Permissions

| Share | Account / Group | Access Type | Permission |
|---|---|---|---|
| IT-Shared | `CORP\GG_IT_Support` | Allow | Change |
| IT-Shared | `CORP\Domain Admins` | Allow | Full |
| HR-Shared | `CORP\GG_HR_Staff` | Allow | Change |
| HR-Shared | `CORP\Domain Admins` | Allow | Full |
| SOC-Shared | `CORP\GG_Security_Analyst` | Allow | Change |
| SOC-Shared | `CORP\Domain Admins` | Allow | Full |

### Permission Explanation

- **Change:** Allows users to read, create, modify, and delete files, subject to the underlying NTFS permissions.
- **Full:** Provides full share-level access, including the ability to change permissions.

Each department has Change access through its dedicated security group, while Domain Admins have Full access to all three shares.

## 5. NTFS Folder Permissions

NTFS permissions were inspected using PowerShell:

```powershell
$paths = @(
    'C:\IT-Shared',
    'C:\HR-Shared',
    'C:\SOC-Shared'
)

foreach ($path in $paths) {
    Write-Host "`n===== $path =====" -ForegroundColor Cyan

    (Get-Acl $path).Access |
    Format-Table IdentityReference,FileSystemRights,
                 AccessControlType,IsInherited -AutoSize
}
```

### 5.1 IT Shared Folder

Path: `C:\IT-Shared`

| Identity | NTFS Permission | Access | Inherited |
|---|---|---|---|
| `NT AUTHORITY\SYSTEM` | FullControl | Allow | No |
| `BUILTIN\Administrators` | FullControl | Allow | No |
| `CORP\Domain Admins` | FullControl | Allow | No |
| `CORP\GG_IT_Support` | Modify, Synchronize | Allow | No |

### 5.2 HR Shared Folder

Path: `C:\HR-Shared`

| Identity | NTFS Permission | Access | Inherited |
|---|---|---|---|
| `NT AUTHORITY\SYSTEM` | FullControl | Allow | No |
| `BUILTIN\Administrators` | FullControl | Allow | No |
| `CORP\Domain Admins` | FullControl | Allow | No |
| `CORP\GG_HR_Staff` | Modify, Synchronize | Allow | No |

### 5.3 SOC Shared Folder

Path: `C:\SOC-Shared`

| Identity | NTFS Permission | Access | Inherited |
|---|---|---|---|
| `NT AUTHORITY\SYSTEM` | FullControl | Allow | No |
| `BUILTIN\Administrators` | FullControl | Allow | No |
| `CORP\Domain Admins` | FullControl | Allow | No |
| `CORP\GG_Security_Analyst` | Modify, Synchronize | Allow | No |

### NTFS Permission Observations

- Each departmental security group has Modify access to its corresponding folder.
- SYSTEM, local Administrators, and Domain Admins have Full Control.
- All displayed permission entries have `IsInherited = False`.
- The departmental folder permissions are explicitly configured rather than inherited from their parent folders.

## 6. SMB and NTFS Permission Comparison

The configured permissions were consistent across the two access-control layers.

| Department | SMB Share Permission | NTFS Permission |
|---|---|---|
| IT | Change | Modify |
| HR | Change | Modify |
| SOC | Change | Modify |

**Important:** Effective access to a network share depends on the combination of SMB share permissions and NTFS permissions. The more restrictive applicable permission limits the user's effective access.

## 7. Departmental Access Validation

Access-control testing was previously performed using departmental user accounts.

| User | Department | Intended Access |
|---|---|---|
| Kalyan LabAdmin | IT | IT-Shared |
| HR Test (`hr.test`) | HR | HR-Shared |
| SOC Analyst | SOC | SOC-Shared |

The recorded tests included authorized and unauthorized access attempts across departmental shares.

Expected access model:

| User | IT-Shared | HR-Shared | SOC-Shared |
|---|---|---|---|
| IT user | Allowed | Denied | Denied |
| HR user | Denied | Allowed | Denied |
| SOC user | Denied | Denied | Allowed |

Authorized and denied departmental access tests were previously reported as successful.

## 8. Security Outcomes

The implementation established the following controls:

- Departmental file sharing through SMB.
- Centralized access management using Active Directory security groups.
- Separate departmental file-sharing locations.
- SMB share-level access restrictions.
- NTFS folder-level access restrictions.
- Administrative Full Control permissions.
- Explicit folder ACLs for departmental access.
- Authorized and unauthorized access validation.

## 9. Evidence and Validation

The following commands were used to inspect and validate the configuration:

**SMB Share Inventory**

```powershell
Get-SmbShare | Format-Table Name,Path,Description -AutoSize
```

**SMB Share Permissions**

```powershell
Get-SmbShareAccess -Name IT-Shared
Get-SmbShareAccess -Name HR-Shared
Get-SmbShareAccess -Name SOC-Shared
```

**NTFS Folder Permissions**

```powershell
(Get-Acl 'C:\IT-Shared').Access
(Get-Acl 'C:\HR-Shared').Access
(Get-Acl 'C:\SOC-Shared').Access
```

Evidence collected:
- SMB share inventory output.
- SMB share permission output.
- NTFS folder permission output.
- Previous departmental authorized and denied access tests.

## 10. Conclusion

Departmental file-sharing access was implemented using Active Directory security groups, SMB share permissions, and NTFS permissions.

The configuration demonstrates how enterprise environments can separate departmental resources and manage access through centralized identity and access management controls.
