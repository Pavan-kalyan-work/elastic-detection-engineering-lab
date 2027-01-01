# Elastic Stack SOC Detection Engineering Lab

## SOC Detection Pipeline Architecture

---
Windows Endpoint
│
▼
Elastic Agent
│
▼
Fleet Server
│
▼
Elasticsearch
│
▼
Kibana (Detection Engine)
│
▼
Security Alerts
---

> Hands-on SOC Detection Engineering case study built using Elastic Stack.  
> Demonstrates telemetry validation, behavior-based detection development, alert debugging, dataset analysis, and infrastructure troubleshooting in a simulated enterprise environment.

## Overview

Designed and implemented an end-to-end SOC Detection Engineering lab using the Elastic Stack to simulate enterprise-grade endpoint monitoring.

The project focuses on structured telemetry validation, behavior-based detection logic, alert debugging, dataset-level analysis, and infrastructure troubleshooting.

## Technical Skills Demonstrated

- Elastic Stack (Elasticsearch, Kibana, Fleet, Elastic Defend)
- Windows Event Log Analysis
- ECS Field Validation
- Detection Rule Development
- MITRE ATT&CK Mapping
- Alert Time-Window Debugging
- Dataset Troubleshooting
- Linux Network Configuration (Netplan)

## Lab Environment

- Ubuntu Server hosting Elasticsearch, Kibana, Fleet
- Windows 10 endpoint with Elastic Agent
- Elastic Defend enabled
- Custom detection rules deployed and validated

---
### Enterprise Infrastructure Environment

The lab was expanded to include an enterprise-style Windows Active Directory environment integrated with the SOC monitoring infrastructure.

Additional components:

- Windows Server 2025 — Domain Controller (`LAB-DC01`)
- Active Directory Domain Services — `corp.lab`
- Windows 10 — Domain-joined endpoint (`DESKTOP-CLIENT01`)
- DNS — Active Directory name resolution and service discovery
- Group Policy — Centralized endpoint configuration and security hardening
- SMB — Departmental file shares and access control
- Security Groups — Role-based departmental access management
- VMware virtual networking — NAT and Host-only network configurations

The infrastructure provides a foundation for practicing enterprise IAM, endpoint administration, security policy enforcement, and centralized monitoring.

---

## Key Engineering Achievements

- Built behavior-based detection (Office spawning PowerShell)
- Mapped detections to MITRE ATT&CK techniques
- Enabled and validated PowerShell Script Block Logging (Event ID 4104)
- Debugged time-window related false-negative alerts
- Resolved dataset misalignment (process vs library events)
- Conducted controlled detection simulation testing
- Troubleshot Ubuntu Netplan & NetworkManager conflict affecting telemetry ingestion

---

## Enterprise Infrastructure & IAM Achievements

Expanded the SOC lab with a Windows Server-based Active Directory environment.

Key implementation and validation activities:

- Installed and configured Windows Server 2025 as an Active Directory Domain Controller.
- Created and configured the `corp.lab` Active Directory domain.
- Organized domain objects using Organizational Units (OUs).
- Created domain users and departmental security groups.
- Joined a Windows 10 endpoint to the Active Directory domain.
- Configured and validated Group Policy Objects (GPOs).
- Implemented logon notice and removable USB storage write restrictions.
- Configured Windows security and advanced audit policies.
- Implemented account lockout policies and verified Event ID 4740.
- Created departmental SMB shares with appropriate share and NTFS permissions.
- Validated authorized and unauthorized departmental access.
- Configured and tested Active Directory DNS name resolution.
- Validated Domain Controller discovery using `nltest`.
- Documented NAT and Host-only network configurations.

These activities established the enterprise infrastructure foundation for future network security, IAM, and SOC detection engineering exercises.

---

## Detection Techniques Covered

- T1059.001 – PowerShell
- T1204 – User Execution
- T1566 – Phishing
- Parent-child process analysis
- Behavior-based detection engineering

---

## Documentation Structure

Detailed documentation is available in the `documentation/` folder:

1. Project Overview  
2. Lab Architecture  
3. Telemetry Validation  
4. Logging Maturity  
5. Detection Engineering  
6. Alert Validation & Debugging  
7. Dataset Analysis  
8. Simulation & Testing  
9. Infrastructure Troubleshooting
---
## Enterprise Infrastructure Documentation

The following documents cover the Windows Server, Active Directory, endpoint, network, DNS, and time synchronization implementation.

1. [Windows Server 2025 Setup](documentation/infrastructure/01-windows-server-2025-setup.md)
2. [Active Directory Domain Services](documentation/infrastructure/02-active-directory-domain-services.md)
3. [Active Directory OUs, Users and Groups](documentation/infrastructure/03-active-directory-ou-users-groups.md)
4. [Windows 10 Domain Join](documentation/infrastructure/04-windows-10-domain-join.md)
5. [Group Policy Configuration](documentation/infrastructure/05-group-policy-configuration.md)
6. [SMB Shares and Access Control](documentation/infrastructure/06-smb-shares-and-access-control.md)
7. [Windows Security Event Logging](documentation/infrastructure/07-windows-security-event-logging.md)
8. [Lab Network Architecture](documentation/infrastructure/08-lab-network-architecture.md)
9. [DNS Configuration and Name Resolution](documentation/infrastructure/09-dns-configuration-and-name-resolution.md)
10. [Time Synchronization and NTP Configuration](documentation/infrastructure/10-time-synchronization-and-ntp.md)
11. [FortiGate Firewall and AD Connectivity Validation](documentation/infrastructure/11-fortigate-firewall-and-ad-connectivity-validation.md)
---

---

## Detection Lab Screenshots

### Fleet Agent Healthy

Shows successful Elastic Agent enrollment and active communication with Fleet.

![Fleet Agent Healthy](fleet-agent-healthy.png)

---

### Telemetry Validation in Discover

Validates that endpoint telemetry is successfully ingested into Elasticsearch.

![Telemetry Discover](telemetry-discover-view.png)

---

### Detection Rule Configuration

Behavior-based detection identifying Microsoft Office spawning PowerShell.

![Detection Rule Config](detection-rule-config.png)

---

### Detection Rule Logic

Rule detecting abnormal parent-child process behavior.

![Detection Rule](detection-rule-office-powershell.png.png)
---

### Alert Generation

Demonstrates successful alert triggering during simulation testing.

![Triggered Alert](triggered-alert.png.png)
---

### Alert Investigation View

Alert details including host, user, and process context.

![Alert Details](alert-office-powershell.png)  

---

## Purpose

This project demonstrates practical detection engineering capability, including rule development, operational validation, and troubleshooting beyond standard alert monitoring.

It reflects hands-on SOC-level thinking rather than theoretical study.

## Professional Outcome

This project reflects readiness for:

- SOC Analyst (L1) roles
- Security Monitoring roles
- Entry-level Detection Engineering exposure

It demonstrates the ability to move beyond alert monitoring into structured detection development and troubleshooting.

---

## SOC Investigation Walkthrough

### Scenario

A detection rule was designed to identify suspicious behavior where Microsoft Office applications spawn PowerShell processes.

This behavior is commonly associated with:

- Malicious Office macros
- Phishing payload execution
- Initial access techniques used by adversaries

---

### Investigation Process

1. Confirmed endpoint telemetry ingestion through Fleet.
2. Verified process events in Kibana Discover.
3. Observed parent-child relationship:

   - Parent process: `WINWORD.EXE`
   - Child process: `powershell.exe`

4. Validated ECS fields:

   - `process.name`
   - `process.parent.name`
   - `event.category`

5. Confirmed dataset used by the detection rule:

Dataset
```
logs-endpoint.events.process
```

Index Pattern
```
logs-endpoint.events.*
```

6. Reviewed detection rule schedule and lookback configuration.

---

### Detection Outcome

The rule successfully triggered when PowerShell was executed from an Office process.

Alert context confirmed:

- Host
- User
- Parent process
- Child process
- Timestamp

---

### Analyst Conclusion

This behavior may indicate macro-based malware execution or malicious document activity.

Further investigation steps in a real SOC environment would include:

- Reviewing the PowerShell command line
- Inspecting script block logs (Event ID 4104)
- Checking file hashes and reputation
- Investigating user activity timeline

- ---

## 🧪 SOC Investigation Reports

Hands-on alert investigation scenarios demonstrating SOC analyst workflow, log analysis, and incident reasoning.

- [Suspicious PowerShell Encoded Execution](investigations/01-powershell-encoded-command.md)
- [Brute Force Login Attempt Detection](investigations/02-brute-force-login.md)
