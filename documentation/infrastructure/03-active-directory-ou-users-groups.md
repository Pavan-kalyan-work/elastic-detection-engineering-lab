# Step 3: Active Directory Organizational Units, Users and Security Groups

## 1. Objective

This stage focused on organizing the `corp.lab` Active Directory environment by creating Organizational Units (OUs), domain user accounts, and departmental security groups.

The purpose was to establish a structured identity management environment and prepare for centralized access control.

## 2. Organizational Unit Structure

The following custom OU hierarchy was observed in Active Directory Users and Computers:

```text
corp.lab
└── Corp
    ├── Computers
    ├── Groups
    ├── Servers
    ├── Services Accounts
    └── Users
```

The domain also contained standard Active Directory containers and the Domain Controllers OU.

## 3. Domain User Accounts

The following user display names were visible under `Corp/Users`:

| Display Name | Purpose |
|---|---|
| HR Test | HR access testing |
| kalyan LabAdmin | Lab administration and IT access testing |
| lockout Test | Account lockout testing |
| SOC Analyst | SOC access testing |
| SOC LabTest | SOC lab testing |

These are the display names observed in Active Directory. They are not necessarily the corresponding login names.

## 4. Departmental Security Groups

Three departmental security groups were configured:

| Security Group | Description |
|---|---|
| GG_IT_Support | IT Support personnel |
| GG_HR_Staff | HR department security |
| GG_Security_Analyst | Security Operations team |

## 5. Group Membership

The Members tab of each security group's properties was inspected.

| Security Group | Verified Member |
|---|---|
| GG_IT_Support | kalyan LabAdmin |
| GG_HR_Staff | HR Test |
| GG_Security_Analyst | SOC Analyst |

The screenshots confirmed the displayed membership of these three accounts.

## 6. Identity and Access Management Concepts

This configuration demonstrated several important enterprise IAM concepts:

- Organizational Units provide logical organization of domain objects.
- User accounts represent individual identities.
- Security groups simplify permission assignment and administration.
- Departmental group membership provides a foundation for role-based access control.
- Centralized Active Directory administration supports consistent identity management.

## 7. Evidence

Screenshots captured from Active Directory Users and Computers:

1. `01-ad-ou-structure.png` — Shows the Corp OU hierarchy.
2. `02-ad-domain-users.png` — Shows the five user accounts.
3. `03-it-support-group-members.png` — Shows the IT group membership.
4. `04-hr-group-members.png` — Shows the HR group membership.
5. `05-security-analyst-group-members.png` — Shows the SOC group membership.

Use the original screenshots as evidence and retain their genuine contents.

## 8. Outcome

The `corp.lab` domain was organized into departmental and infrastructure-related OUs, with user accounts and security groups configured.

These groups subsequently formed the basis for departmental SMB share permissions and access validation exercises.

## 9. Verification Notes

The OU hierarchy, displayed user names, security group names, and the three listed group memberships were visually verified using Active Directory Users and Computers.

The screenshots do not establish the complete membership of every group or the exact login names of all displayed users.
