# Step 1: Windows Server 2025 Installation and Network Configuration
## 1. Overview

This section documents the initial Windows Server 2025 deployment for the cybersecurity homelab.

The server was deployed as a VMware virtual machine and later became the foundation for the lab's Active Directory domain infrastructure.

**Server details**

| Item | Configuration |
|---|---|
| Operating System | Windows Server 2025 |
| Hostname | LAB-DC01 |
| Virtualization | VMware Workstation |
| Domain configured later | corp.lab |
| Server role | Domain Controller |

## 2. Network Architecture

The server used two VMware network connections.

### Host-only network

| Setting | Value |
|---|---|
| VMware adapter | VMnet1 |
| Network type | Host-only |
| Subnet | 192.168.109.0/24 |
| LAB-DC01 IP | 192.168.109.10 |

The host-only network provided communication between the virtual machines inside the cybersecurity lab.

### NAT network

| Setting | Value |
|---|---|
| Network type | NAT |
| Recorded IP | 192.168.92.133 |
| Subnet mask | 255.255.255.0 |
| Gateway | 192.168.92.2 |
| Address assignment | DHCP |

The NAT connection provided external network access. The recorded NAT address was dynamically assigned through DHCP.

## 3. DNS Configuration

The server's DNS configuration pointed to:

`192.168.109.10`

This is the host-only IP address of LAB-DC01, which subsequently hosted the lab's domain DNS service.

## 4. Lab IP Address Plan

| Virtual Machine | Host-only IP |
|---|---|
| Windows Server 2025 | 192.168.109.10 |
| Windows 10 Client | 192.168.109.20 |
| Ubuntu SOC Server | 192.168.109.30 |
| Kali Linux | 192.168.109.40 |

## 5. Why This Architecture?

The two network connections served separate purposes:

- Host-only networking supported communication between lab machines.
- NAT networking provided external connectivity.
- The dedicated host-only subnet provided an organized addressing scheme for the lab.

This setup provided the foundation for domain administration and controlled security testing.

## 6. Evidence

Screenshots to include:

- VMware virtual machine configuration.
- Windows Server desktop or Server Manager.
- Network adapter configuration.
- IP address and DNS configuration.

## 7. Outcome

Windows Server 2025 was established as the central infrastructure server for the cybersecurity homelab.

The next stage involved configuring Active Directory Domain Services and establishing the `corp.lab` domain.

## 8. Verification Notes

The network values above are recovered from the previous lab records. Exact Windows Server edition, VM resource allocation, and installation date have not yet been verified.
