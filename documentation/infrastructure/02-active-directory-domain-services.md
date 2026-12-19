# Step 2: Active Directory Domain Services (AD DS)

## 1. Objective

After establishing the Windows Server 2025 virtual machine, the next step was to configure Active Directory Domain Services (AD DS).

The objective was to build a centralized identity management environment where users, computers, groups, and authentication could be managed from a Windows Server.

## 2. Server Details

| Setting | Configuration |
|---|---|
| Server hostname | LAB-DC01 |
| Operating system | Windows Server 2025 |
| Server IP (Host-only) | 192.168.109.10 |
| Domain name | corp.lab |
| Primary role | Active Directory Domain Controller |
| DNS | Configured on the domain infrastructure |

## 3. Active Directory Domain

The lab domain established was:

`corp.lab`

This domain became the central authentication and identity management environment for the homelab.

The domain controller provided centralized management of:

- Domain user accounts.
- Computer accounts.
- Organizational Units (OUs).
- Security groups.
- Group Policy.
- Domain authentication.

## 4. Active Directory and DNS

DNS was configured as part of the domain infrastructure.

The domain controller's host-only IP address was:

`192.168.109.10`

The server's DNS configuration used this address.

DNS is essential to Active Directory because domain clients rely on DNS records to locate domain controllers and other domain services.

## 5. Enterprise Relevance

Active Directory is widely used in enterprise Windows environments to centrally manage identities and access.

It helps administrators:

- Manage employee accounts.
- Organize users and computers.
- Assign permissions through security groups.
- Enforce security policies.
- Centralize authentication and administration.

## 6. Lab Outcome

The `corp.lab` Active Directory domain was established using the Windows Server infrastructure.

This provided the foundation for subsequent exercises involving:

- Organizational Units.
- User and group administration.
- Windows 10 domain joining.
- Group Policy configuration.
- Departmental access management.

## 7. Evidence to Include

Add genuine screenshots from the original lab work showing:

1. Server Manager with Active Directory Domain Services installed.
2. Active Directory Users and Computers displaying the `corp.lab` domain.
3. DNS Manager showing the domain DNS configuration.
4. Server hostname and network configuration.

Only include screenshots that are available and verify the described configuration.

## 8. Verification Notes

The Master Project Record confirms that the `corp.lab` domain and DNS were configured.

The exact installation method, individual promotion wizard settings, DNS forwarder configuration, and original command history have not yet been recovered. These details should be added only after checking the original evidence.

## 9. Conclusion

Active Directory Domain Services established centralized identity management for the cybersecurity homelab.

The next step was to organize domain users and computers using Organizational Units, create user accounts and security groups, and prepare the environment for Windows client administration.
