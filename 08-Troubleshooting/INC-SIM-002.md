
# INC-SIM-002 — Incorrect IPv4 Subnet Mask

## 1. Incident Overview

| Property | Details |
|---|---|
| Incident ID | INC-SIM-002 |
| Date | 2026-12-08 |
| Related laboratory | LAB-003 |
| Category | Network connectivity |
| Environment | Simulated enterprise network |
| Affected department | Administration |
| Affected device | PC-03 |
| Priority | Medium |
| Support level | Level 1 / Level 2 |
| Status | Resolved (simulation) |
| Assessment | 25.5/30 (85%) |

## 2. User Report

The user reported that communication with a colleague within the Administration department was still possible.

However, resources located in other departments were no longer accessible.

The user had already restarted the workstation without resolving the issue.

Other users within the same department were not affected.

## 3. Incident Scope and Impact

- One affected workstation.
- Local network connectivity remained available.
- Remote network connectivity was unavailable.
- Other workstations were operating normally.
- No general infrastructure outage was reported.

The symptoms suggested a workstation-specific configuration issue rather than a global network failure.

## 4. Expected Network Configuration

| Parameter | Expected value |
|---|---|
| Device | PC-03 |
| IPv4 address | 192.168.150.130 |
| Subnet mask | 255.255.255.192 |
| CIDR prefix | /26 |
| Network address | 192.168.150.128 |
| Broadcast address | 192.168.150.191 |
| Default gateway | 192.168.150.129 |
| Address assignment | Static |

## 5. Initial Diagnostic Approach

The initial troubleshooting strategy consisted of:

1. Checking the workstation IPv4 configuration.
2. Comparing the configuration with the addressing plan.
3. Testing communication within the local subnet.
4. Testing communication with the default gateway.
5. Testing connectivity to remote networks.
6. Using traceroute to investigate the forwarding path.
7. Performing additional targeted tests if necessary.

The initial hypothesis was a missing or incorrect default gateway.

Additional investigation identified the subnet mask as the actual cause within the simulation.

## 6. Diagnostic Commands and Results

### 6.1 IPv4 Configuration

Command:

```powershell
ipconfig /all
```

Simulated output:

```text
FastEthernet0 Connection:

DHCP Enabled.............: No
IPv4 Address.............: 192.168.150.130
Subnet Mask..............: 255.255.255.0
Default Gateway..........: 192.168.150.129
DNS Server...............: 0.0.0.0
```

The IPv4 address and default gateway were correct.

The subnet mask did not match the approved addressing plan.

### 6.2 Local Connectivity

```powershell
ping 192.168.150.131
```

Result:

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

Local workstation connectivity was operational.

### 6.3 Default Gateway Connectivity

```powershell
ping 192.168.150.129
```

Result:

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

The local router interface was reachable.

### 6.4 Remote Network Connectivity

```powershell
ping 192.168.150.2
```

Result:

- Packets sent: 4
- Packets received: 0
- Packet loss: 100%

Communication with the IT department failed.

### 6.5 Routing Path Analysis

```powershell
tracert 192.168.150.2
```

The simulated traceroute returned request timeouts.

No successful routed path was observed.

## 7. Root Cause Analysis

The workstation was configured with an incorrect subnet mask.

| Parameter | Incorrect | Expected |
|---|---|---|
| Subnet mask | 255.255.255.0 | 255.255.255.192 |
| CIDR | /24 | /26 |
| Perceived network | 192.168.150.0 | 192.168.150.128 |
| Perceived broadcast | 192.168.150.255 | 192.168.150.191 |

With the incorrect /24 mask, PC-03 considered destinations throughout the parent network to be directly reachable.

Consequently, when attempting to reach PC-01, the workstation generated an ARP request for the remote destination instead of resolving the MAC address of its default gateway.

ARP broadcasts do not normally cross router boundaries.

The scenario assumes that no Proxy ARP response is provided.

As a result, address resolution failed and the workstation could not establish communication with the remote destination.

Local communication remained operational because PC-04 and the default gateway were considered local under both subnet masks.

### 7.1 Incorrect Forwarding Behavior

```mermaid
flowchart LR
    PC[PC-03]
    SW[SW-02]
    R[R-01]
    DEST[PC-01 - Remote network]

    PC -->|ARP request for remote host| SW
    SW -->|Local broadcast| R
    R -.->|Broadcast not forwarded| DEST
```

### 7.2 Correct Forwarding Behavior

```mermaid
flowchart LR
    PC[PC-03]
    SW2[SW-02]
    R[R-01]
    SW1[SW-01]
    DEST[PC-01]

    PC -->|Frame addressed to gateway| SW2
    SW2 --> R
    R -->|IPv4 forwarding| SW1
    SW1 --> DEST
```

## 8. Corrective Action

The proposed corrective action was to update the workstation subnet mask through its network interface configuration.

| Parameter | Corrected configuration |
|---|---|
| IPv4 address | 192.168.150.130 |
| Subnet mask | 255.255.255.192 |
| Default gateway | 192.168.150.129 |

Only the incorrect subnet mask required modification.

No router configuration changes were necessary.

## 9. Post-Resolution Validation

The following results were assumed successful as part of the incident simulation.

| Validation | Result |
|---|---|
| IPv4 configuration verification | PASS |
| Local workstation connectivity | PASS |
| Default gateway connectivity | PASS |
| IT network connectivity | PASS |
| VoIP network connectivity | PASS |
| Traceroute to remote workstation | PASS |
| Authorized resource accessibility | PASS |
| User confirmation | Confirmed in simulation |

Recommended validation commands:

```powershell
ipconfig /all
ping 192.168.150.131
ping 192.168.150.129
ping 192.168.150.2
ping 192.168.150.194
tracert 192.168.150.2
```

Successful ICMP tests establish network reachability but do not independently prove application availability.

Application-specific testing should be performed when required.

## 10. User Communication

Example of a professional resolution message:

> Thank you for your patience.
>
> The connectivity issue was caused by an incorrect network configuration on your workstation.
>
> The configuration has been corrected and network connectivity has been restored.
>
> Please confirm that you can access the resources required for your work.
>
> Is there anything else I can assist you with?

The incident should be closed after appropriate validation and user confirmation.

## 11. Preventive Recommendations

- Maintain an accurate IPv4 addressing plan.
- Verify static network configurations before deployment.
- Document subnet masks and default gateways.
- Compare workstation configurations with approved network parameters.
- Consider centralized DHCP configuration where appropriate.
- Perform targeted connectivity tests after network changes.

## 12. Assessment Results

| Competency | Score | Maximum |
|---|---:|---:|
| Initial diagnosis | 9 | 10 |
| Root cause identification | 7.5 | 10 |
| Resolution and validation | 9 | 10 |
| **Total** | **25.5** | **30** |

Overall assessment: **85%**

### Demonstrated Strengths

- Logical troubleshooting methodology.
- Identification of incorrect IPv4 parameters.
- Efficient and targeted connectivity testing.
- Appropriate corrective action.
- Professional user communication.
- Incident documentation.

### Areas for Improvement

- Systematic verification of subnet masks.
- Detailed explanation of ARP resolution failures.
- Distinction between local and remote destinations.
- Retesting the originally affected destination.
- Application-level service validation.

## 13. Limitations

This incident was a theoretical troubleshooting simulation based on the LAB-003 network topology.

Diagnostic outputs and post-resolution results were provided as part of the training scenario.

No actual configuration changes were applied to the validated Packet Tracer project.

No production network or real user workstation was affected.

No ARP packet capture was performed to independently verify the simulated failure mechanism.

## 14. Conclusion

The incident demonstrated how an incorrect subnet mask can prevent inter-subnet communication while preserving local network connectivity.

The proposed resolution restored the expected IPv4 configuration and addressed the identified cause within the simulation.

The exercise reinforced structured troubleshooting, IPv4 subnetting, ARP behavior and professional support practices.

---

**Author:** Olivier Eshiki

**Resolution date:** 2026-12-08

**Related laboratory:** [LAB-003 — IPv4 Subnetting and CIDR](../01-Networking/LAB-003.md)
