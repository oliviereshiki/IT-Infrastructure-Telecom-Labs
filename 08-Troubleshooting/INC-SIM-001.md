
# INC-SIM-001 — DHCP Failure and APIPA Address

## 1. Incident Information

| Parameter | Details |
|---|---|
| Incident ID | INC-SIM-001 |
| Date | November 30, 2026 |
| Related laboratory | LAB-002 |
| Category | Network Connectivity |
| Support level | IT Support N1/N2 |
| Priority | Medium |
| Environment | Simulated Windows 11 workstation |
| Status | Resolved — Simulation |

## 2. User Report

The user reported being unable to access the Internet
despite being connected to the Wi-Fi network.

Other users were not experiencing the same issue.

Restarting the workstation did not resolve the problem.

## 3. Initial Diagnostic

The following commands were selected:

```powershell
ipconfig /all
ping -4 8.8.8.8
```

### Simulated Findings

| Parameter | Value |
|---|---|
| DHCP enabled | Yes |
| IPv4 address | 169.254.87.42 |
| Subnet mask | 255.255.0.0 |
| Default gateway | Missing |
| DNS servers | Missing |
| External connectivity | Failed |

The workstation had automatically assigned itself
an APIPA address after failing to obtain a valid
DHCP configuration.

## 4. Potential Causes

The following hypotheses were considered:

- DHCP server temporarily unavailable.
- DHCP address pool exhaustion.
- DHCP relay configuration issue.
- Incorrect VLAN assignment.
- DHCP traffic filtering.
- Temporary client-side connectivity issue.

A static IPv4 configuration was considered unlikely
because DHCP and automatic configuration were enabled.

## 5. Root Cause Analysis

The immediate issue was the absence of a valid
DHCP lease and usable network configuration.

The underlying root cause was not confirmed.

No evidence established that the DHCP address
pool was exhausted.

## 6. Corrective Action

The following commands were selected to release
and renew the DHCP configuration of the affected
network interface:

```powershell
ipconfig /release "Wi-Fi"
ipconfig /renew "Wi-Fi"
```

Targeting the affected interface reduces unnecessary
disruption to other network interfaces.

## 7. Simulated Resolution

| Parameter | Before | After |
|---|---|---|
| IPv4 address | 169.254.87.42 | 192.168.50.42 |
| Prefix length | /16 | /24 |
| Default gateway | Missing | 192.168.50.1 |
| DHCP server | Unavailable to client | 192.168.50.1 |
| DNS servers | Missing | 192.168.50.1, 8.8.8.8 |

A valid IPv4 configuration was obtained following
the simulated DHCP renewal.

## 8. Post-Intervention Validation

The following validation procedure was established:

```powershell
ipconfig /all
ping -4 192.168.50.1
ping -4 8.8.8.8
nslookup www.google.com
Test-NetConnection www.google.com -Port 443
```

Additional validation:

- Open a website in a web browser.
- Confirm service restoration with the end user.
- Document the diagnostic and corrective actions.

### Simulated Validation Results

| Test | Result |
|---|---|
| Valid IPv4 configuration | Successful |
| Default gateway connectivity | Successful |
| External IPv4 connectivity | Successful |
| DNS resolution | Successful |
| TCP port 443 connectivity | Successful |
| Browser functionality | Successful |
| End-user confirmation | Successful |

## 9. Preventive Recommendations

If the incident reoccurs:

- Review DHCP server logs.
- Verify DHCP scope utilisation.
- Check DHCP lease availability.
- Inspect DHCP relay configuration.
- Review relevant network and client event logs.
- Capture DHCP traffic within an authorised environment.
- Escalate to the network administrator if necessary.

## 10. Lessons Learned

- Identify APIPA addresses during initial diagnostics.
- Verify the complete IPv4 configuration.
- Distinguish symptoms from confirmed root causes.
- Validate connectivity progressively.
- Confirm application functionality before ticket closure.
- Document troubleshooting activities and outcomes.

## 11. Conclusion

The simulated incident was resolved by renewing
the DHCP configuration.

The exercise demonstrated a structured approach
to network troubleshooting and incident management.

The underlying cause of the initial DHCP failure
remains unconfirmed.

## 12. Simulation Disclaimer

This incident was entirely simulated for educational
and professional development purposes.

All incident-specific private IP addresses and
validation results are fictional.

No production network configuration was modified
as part of this scenario.

## 13. Related Documentation

[LAB-002 — TCP/IP and IPv4 Fundamentals](../01-Networking/LAB-002.md)
