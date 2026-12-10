# HSGQ-X200DWU

## Security Research & Firmware Audit

Security research and defensive firmware analysis of the **HSGQ-X200DWU** router.

## Device Information

| Property         | Value        |
|------------------|--------------|
| Device Model     | HSGQ-X200DWU |
| Firmware Version | V2.0.0R01-6527 |
| Build Date       | 2026-05-27   |
| Kernel           | Linux 4.4.140 |
| Architecture     | MIPS         |
| BusyBox          | 1.22.1       |

## Research Areas

- Firmware security analysis
- Authentication and access control
- File permissions
- Network services
- Firewall and ACL configuration
- Process privileges
- TR-069 and OMCI management interfaces

## Security Findings

| ID    | Finding                          | Status                |
|-------|----------------------------------|-----------------------|
| F-001 | Boa Web Server Privileges        | Observed              |
| F-002 | Authentication File Permissions  | Potential Concern     |
| F-003 | SUID BusyBox Binary              | Observed              |
| F-004 | Unusual UID Configuration        | Requires Verification |
| F-005 | Privileged System Processes      | Observed              |
| F-006 | Network Service Inventory        | Observed              |
| F-007 | WAN Web ACL Configuration        | Requires Verification |
| F-008 | Firewall Packet-Marking Behavior | Requires Verification |

> [!IMPORTANT]
> Observed configurations are not automatically confirmed security vulnerabilities.

## Methodology

Research is based on read-only inspection of:

- System configuration
- File permissions
- Running processes
- Network listeners
- Firewall rules
- Management interfaces

## Responsible Research

- No unauthorized access.
- No destructive testing.
- No publication of credentials or sensitive identifiers.
- Findings must be supported by reproducible evidence.

## Disclaimer

This repository is intended for educational purposes and defensive security research on devices owned or explicitly authorized for testing.
