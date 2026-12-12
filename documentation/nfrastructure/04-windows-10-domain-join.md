# Step 4: Windows 10 Domain Join and Verification

## 1. Objective

The objective was to integrate a Windows 10 endpoint into the `corp.lab` Active Directory domain and verify centralized authentication through the domain controller.

## 2. Client Configuration

| Setting | Observed Configuration |
|---|---|
| Computer Name | DESKTOP-CLIENT01 |
| Operating System | Windows 10 |
| Domain | corp.lab |
| Logged-in Account | corp\hr.test |
| Domain Controller | LAB-DC01 |

## 3. Network Configuration

The Windows 10 virtual machine used two network adapters.

### NAT Adapter — Ethernet0

| Setting | Value |
|---|---|
| IPv4 Address | 192.168.92.132 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.92.2 |
| DHCP | Enabled |

### Host-only Adapter — Ethernet1

| Setting | Value |
|---|---|
| IPv4 Address | 192.168.109.20 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.109.10 |
| DHCP | Disabled |

The host-only adapter provided connectivity to the Active Directory domain controller.

## 4. Domain Authentication Verification

The following commands were executed in Windows Command Prompt.

### Identify the computer

```cmd
hostname
```

Observed output:

```text
DESKTOP-CLIENT01
```

### Identify the logged-in domain account

```cmd
whoami
```

Observed output:

```text
corp\hr.test
```

### Check the authentication server

```cmd
echo %logonserver%
```

Observed output:

```text
\\LAB-DC01
```

### Discover the Active Directory domain controller

```cmd
nltest /dsgetdc:corp.lab
```

Observed results:

- Domain Controller: LAB-DC01.corp.lab
- Domain Controller IP: 192.168.109.10
- Domain Name: corp.lab
- Forest Name: corp.lab
- AD Site: Default-First-Site-Name
- Command completed successfully.

## 5. Verification Results

| Verification | Result |
|---|---|
| Computer hostname | Verified |
| Domain user authentication | Verified |
| Logon server identification | Verified |
| Domain controller discovery | Successful |
| Domain controller IP resolution | Verified |

## 6. Enterprise Relevance

Joining endpoints to Active Directory allows organizations to centrally manage:

- Domain user authentication.
- Computer accounts.
- Group Policy enforcement.
- Centralized identity administration.
- Access to domain resources.

## 7. Evidence

Original screenshots to include:

1. Windows 10 login screen showing HR Test.
2. Hostname and whoami command output.
3. ipconfig /all network configuration.
4. echo %logonserver% output.
5. nltest /dsgetdc:corp.lab output.

## 8. Outcome

The Windows 10 client was confirmed to be joined to the `corp.lab` domain and successfully communicating with `LAB-DC01`.

The domain authentication and domain controller discovery tests completed successfully.

## 9. Verification Notes

The available screenshots verify current domain membership, authentication context, network configuration, and domain controller discovery.

The original domain-join wizard steps and date of the initial join were not independently recovered.
