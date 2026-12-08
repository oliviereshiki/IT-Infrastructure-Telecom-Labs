
# IT Infrastructure & Telecom Labs

## About this project

This repository documents my hands-on technical laboratories
in IT infrastructure, networking, telecommunications,
system administration and cybersecurity.

As a qualified telecommunications technician (Swiss ES/HF)
and Apple Certified Support Professional, I am refreshing
and expanding my technical skills through practical
laboratories and professional troubleshooting scenarios.

## Objectives

- Strengthen networking and telecommunications skills.
- Develop practical IT infrastructure competencies.
- Strengthen system and network administration skills.
- Develop virtualization and cybersecurity competencies.
- Improve troubleshooting and incident management.
- Develop scripting and automation skills.
- Document technical configurations and procedures.
- Prepare for IT Support Level 1 and Level 2 positions.
- Prepare for System, Network and IT Infrastructure Administrator roles.

## Training Progress

| Metric | Result |
|---|---|
| Planned laboratories | 20 |
| Technically validated laboratories | 3 |
| Laboratory progress | 15% |
| Documented actual incidents | 3 |
| Resolved actual incidents | 2 |
| Resolved incidents under monitoring | 1 |
| Documented simulated incidents | 2 |
| Total recorded training time | 13 h 22 min |
| Total training sessions | 11 |
| Latest laboratory assessment score | 77.8% |
| Latest incident assessment score | 85% |
| Next laboratory | LAB-004 |

AI-assisted documentation time is excluded from
the recorded training time.

Laboratory progress is calculated by the number of
technically validated laboratories.

Assessment scores represent internal training evaluations,
not external certifications.

[View the detailed training log](TRAINING-LOG.md)

## Technical Environment

| Technology | Purpose |
|---|---|
| Windows 11 | Host operating system |
| Ubuntu Server 26.04.1 LTS | Linux server administration |
| PowerShell | Administration and automation |
| Bash | Linux command-line administration |
| Oracle VirtualBox | Virtualization |
| OpenSSH | Secure remote administration |
| Cisco Packet Tracer | Network simulation |
| Cisco IOS | Network device administration |
| Wireshark | Network traffic analysis |
| Git and GitHub | Version control and documentation |
| Visual Studio Code | Technical documentation |

## Learning Roadmap

| ID | Laboratory | Status |
|---|---|---|
| [LAB-001](00-LAB-Setup/LAB-001.md) | Technical Environment Setup | Technically validated |
| [LAB-002](01-Networking/LAB-002.md) | TCP/IP and IPv4 Fundamentals | Technically validated |
| [LAB-003](01-Networking/LAB-003.md) | IPv4 Subnetting & CIDR | Technically validated |
| LAB-004 | Network analysis with Wireshark | Planned |
| LAB-005 | Cisco IOS fundamentals | Planned |
| LAB-006 | VLANs and trunking | Planned |
| LAB-007 | Inter-VLAN routing | Planned |
| LAB-008 | DHCP, DNS and NAT | Planned |
| LAB-009 | pfSense installation | Planned |
| LAB-010 | Firewall configuration | Planned |
| LAB-011 | Ubiquiti UniFi | Planned |
| LAB-012 | Wireless networking | Planned |
| LAB-013 | Asterisk installation | Planned |
| LAB-014 | SIP protocol | Planned |
| LAB-015 | IP PBX configuration | Planned |
| LAB-016 | SIP and RTP traffic analysis | Planned |
| LAB-017 | Quality of Service (QoS) | Planned |
| LAB-018 | Linux and Windows administration | Planned |
| LAB-019 | macOS administration and support | Planned |
| LAB-020 | Professional infrastructure scenario | Planned |

## Featured Laboratories

### LAB-003 - IPv4 Subnetting and CIDR

**Technical validation date:** December 8, 2026

**Training duration:** 6 h 12 min

**Overall assessment score:** 188.25/242 (77.8%)

**Final examination score:** 36/50 (72%)

**Incident assessment score:** 25.5/30 (85%)

This laboratory focuses on IPv4 subnetting, network
addressing design, Cisco router configuration and
structured inter-subnet connectivity troubleshooting.

#### Key Achievements

**IPv4 Addressing and Network Design**

- Binary and decimal IPv4 conversions.
- Subnet mask and CIDR analysis.
- Network and broadcast address calculations.
- Usable host range determination.
- Fixed Length Subnet Masking (FLSM).
- Variable Length Subnet Masking (VLSM).
- Departmental IPv4 addressing plans.
- Subnet boundary and overlap verification.

**Cisco Networking**

- Cisco 2911 router configuration.
- Deployment of three Cisco 2960 switches.
- Configuration of six simulated workstations.
- Implementation of three routed IPv4 networks.
- Static IPv4 addressing and gateway configuration.
- Cisco IOS interface administration.
- Connected and local route verification.
- Running and startup configuration management.

**Network Validation and Diagnostics**

- Local subnet connectivity testing.
- Default gateway connectivity testing.
- Inter-subnet routing validation.
- ARP cache analysis.
- ICMP and TTL analysis.
- Traceroute path verification.
- Layer 2 and Layer 3 forwarding analysis.

**IT Support and Incident Management**

- Incorrect subnet mask troubleshooting.
- Local and remote destination classification.
- ARP resolution failure analysis.
- Targeted corrective actions.
- Post-resolution validation methodology.
- Professional user communication.
- Structured incident documentation.

#### Technical Validation Summary

| Metric | Result |
|---|---|
| Configured router interfaces | 3/3 |
| Configured workstations | 6/6 |
| Verified connected and local routes | 6/6 |
| Successful connectivity tests | 15/15 |
| Connectivity tests supported by command output or screenshots | 12 |
| Additional operator-confirmed connectivity tests | 3 |
| ICMP replies verified in the first 12 tests | 48/48 |
| Packet loss in the first 12 tests | 0% |
| Simulated troubleshooting assessment | 85% |

All infrastructure configurations were implemented
in Cisco Packet Tracer.

The troubleshooting incident was simulated separately
without modifying the validated laboratory project.

[View the complete LAB-003 report](01-Networking/LAB-003.md)

[View the Cisco IOS and workstation command reference](01-Networking/LAB-003.md#appendix-a--command-reference)

[View the simulated subnet mask incident](08-Troubleshooting/INC-SIM-002.md)

---

### LAB-002 - TCP/IP and IPv4 Fundamentals

**Technical validation date:** November 30, 2026

**Practical training duration:** 55 min

**Assessment score:** 38.5/45 (85.6%)

This laboratory focuses on fundamental networking
concepts, Windows network diagnostics and structured
IT support troubleshooting.

#### Key Achievements

**Networking Fundamentals**

- OSI and TCP/IP reference models.
- Data encapsulation.
- IPv4 configuration and prefix analysis.
- Physical and virtual network interface identification.
- ARP and MAC address resolution.
- IPv4 routing table analysis.
- Longest Prefix Match.
- Route and interface metrics.

**Network Diagnostics**

- Progressive ICMP connectivity testing.
- DNS resolution and resolver comparison.
- ARP cache and neighbour state analysis.
- Traceroute and IP TTL analysis.
- TCP service connectivity testing.
- HTTP and HTTPS port validation.

**IT Support and Incident Management**

- DHCP and APIPA troubleshooting.
- DHCP DORA process.
- Simulated professional incident resolution.
- Post-intervention validation methodology.
- Root cause analysis.
- End-user service confirmation methodology.
- Windows networking command reference.

[View the complete LAB-002 report](01-Networking/LAB-002.md)

[View the Windows networking command reference](01-Networking/LAB-002.md#appendix-a--windows-networking-command-reference)

[View the simulated DHCP incident](08-Troubleshooting/INC-SIM-001.md)

---

### LAB-001 - Technical Environment Setup

**Technical validation date:** November 29, 2026

**Training duration:** 6 h 15 min

This laboratory establishes a functional technical
environment for future infrastructure, networking
and telecommunications exercises.

#### Key Achievements

**Virtualization and Infrastructure**

- Hardware virtualization verification.
- VirtualBox installation and configuration.
- Virtual machine provisioning.
- Dynamic virtual disk configuration.
- Ubuntu Server deployment.
- Baseline snapshot creation.

**System Administration**

- Windows administration using PowerShell.
- Linux command-line administration.
- SSH remote access configuration.
- NAT port forwarding.
- Software package management.
- System and kernel log analysis.

**Networking**

- Basic Cisco switched LAN deployment.
- Static IPv4 addressing.
- ICMP connectivity validation.
- ARP table analysis.
- MAC address table verification.
- Cisco IOS configuration.
- Network traffic capture with Wireshark.
- Ethernet, IPv4 and ICMP protocol analysis.

**Troubleshooting**

- Windows Installer investigation.
- VirtualBox XML configuration recovery.
- Virtual machine performance investigation.
- IPv4 addressing troubleshooting.
- Structured incident documentation.

**Professional Practices**

- Git repository initialization.
- GitHub publication.
- Technical documentation.
- Training time tracking.
- Security and privacy awareness.

[View the complete LAB-001 report](00-LAB-Setup/LAB-001.md)

## Incident Management

Technical incidents and simulated troubleshooting
scenarios are documented using a structured
professional methodology.

### Actual Technical Incidents

| ID | Incident | Status |
|---|---|---|
| [INC-001](08-Troubleshooting/INC-001.md) | VirtualBox installation issue | Resolved |
| [INC-002](08-Troubleshooting/INC-002.md) | VirtualBox global configuration corruption | Resolved |
| [INC-003](08-Troubleshooting/INC-003.md) | Ubuntu Server startup performance | Resolved - Monitoring |

### Simulated Troubleshooting Scenarios

| ID | Incident | Status |
|---|---|---|
| [INC-SIM-001](08-Troubleshooting/INC-SIM-001.md) | DHCP failure and APIPA address | Resolved - Simulation |
| [INC-SIM-002](08-Troubleshooting/INC-SIM-002.md) | Incorrect IPv4 subnet mask | Resolved - Simulation |

Each incident report documents, where applicable:

- Incident description.
- Technical environment.
- Diagnostic findings.
- Root cause analysis.
- Corrective actions.
- Post-resolution validation.
- Preventive recommendations.
- Skills demonstrated.

Confirmed findings are distinguished from hypotheses.

Simulated incidents are clearly identified and
separated from actual technical incidents.

## Repository Structure

```text
IT-Infrastructure-Telecom-Labs/
|-- 00-LAB-Setup/
|   |-- LAB-001.md
|-- 01-Networking/
|   |-- LAB-002.md
|   |-- LAB-003.md
|-- 02-Cisco/
|-- 03-pfSense/
|-- 04-Ubiquiti/
|-- 05-VoIP-Asterisk/
|-- 06-Cybersecurity/
|-- 07-System-Administration/
|-- 08-Troubleshooting/
|   |-- INC-001.md
|   |-- INC-002.md
|   |-- INC-003.md
|   |-- INC-SIM-001.md
|   |-- INC-SIM-002.md
|-- .gitignore
|-- README.md
|-- TRAINING-LOG.md
```

Some directories are reserved for future laboratories
and will appear on GitHub when documentation is added.

## Methodology

Each laboratory includes, where applicable:

- Technical objectives.
- Theoretical concepts.
- Practical configurations.
- Validation and testing.
- Troubleshooting.
- Technical assessments.
- Technical documentation.
- Lessons learned.

The learning approach emphasizes practical experience,
structured troubleshooting and technical validation.

## Security and Privacy

Laboratory activities are performed in controlled
environments, with limited connectivity tests where required.

Sensitive information, credentials, private keys,
raw network captures and virtual machine disks
are excluded from this repository.

Internal network addresses, MAC addresses, network
names and infrastructure identifiers are anonymized
or omitted where necessary.

Simulated network configurations are explicitly
identified as fictional.

Configuration changes are performed with consideration
for security, operational stability and data protection.

## Professional Portfolio

Additional technical laboratories, professional
qualifications and web development projects are
available on my professional portfolio.

[Visit my professional portfolio](https://oliviereshiki.github.io/)

## Author

Olivier Eshiki

- Telecommunications Technician ES/HF (2020)
- Federal VET Diploma in Electronics (CFC) (2017)
- Apple Certified Support Professional (2026)

## Project started

November 2026

---

This repository is continuously updated as part of
my professional development in IT infrastructure,
networking, telecommunications and system administration.
