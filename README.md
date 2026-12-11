# HSGQ-X200DWU — Router Security Research

## Firmware & Security Analysis

## Overview

This repository documents security research and technical analysis of the HSGQ-X200DWU optical network router.

The project focuses on firmware architecture, Linux system configuration, network services, access control, filesystem permissions, firewall behavior and cryptographic configurations.

The objective is to identify security weaknesses, document potential risks and improve understanding of embedded router security.

## Device Information

| Property     | Value                    |
|--------------|--------------------------|
| Device       | HSGQ-X200DWU             |
| Firmware     | V2.0.0R01-6527           |
| Build Date   | 2026-05-27               |
| Architecture | MIPS                     |
| Kernel       | Linux 4.4.140            |
| BusyBox      | 1.22.1                   |
| Web Server   | Boa                      |
| SSH Server   | Dropbear 2019.78         |
| DNS Service  | dnsmasq 2.45             |
| FTP Server   | GNU Inetutils FTPd 1.4.1 |

## Network Service Discovery

Initial Nmap scanning identified the following TCP services on the local network:

| Port   | Service | Detected Software        |
|--------|---------|--------------------------|
| 21/tcp | FTP     | GNU Inetutils FTPd 1.4.1 |
| 22/tcp | SSH     | Dropbear 2019.78         |
| 23/tcp | Telnet  | Version unidentified     |
| 53/tcp | DNS     | dnsmasq 2.45             |
| 80/tcp | HTTP    | Version unidentified     |
| 443/tcp| HTTPS   | Version unidentified     |

HTTP and HTTPS requests redirect to `/admin/login.asp`.

> [!NOTE]
> These observations establish LAN-side service availability, not public Internet exposure.

## Research Areas

- Linux process privileges
- Account and UID configuration
- Filesystem permissions and SUID binaries
- Network service inventory
- WAN access control
- Firewall rules and packet marking
- FTP service identification
- SSH service fingerprinting
- SSH cryptographic algorithm inventory
- Firmware architecture and management interfaces

## Findings

| ID | Finding | Status |
|----|---------|--------|
| [F-001](findings/F-001.md) | Boa Process Privileges | Documented |
| [F-002](findings/F-002.md) | Authentication File Permissions | Documented |
| [F-003](findings/F-003.md) | SUID BusyBox Binary | Documented |
| [F-004](findings/F-004.md) | Unusual UID Configuration | Documented |
| [F-005](findings/F-005.md) | Privileged Processes | Documented |
| [F-006](findings/F-006.md) | Network Service Inventory | Documented |
| [F-007](findings/F-007.md) | WAN Web ACL | Documented |
| [F-008](findings/F-008.md) | Firewall Packet Marking | Documented |
| [F-009](findings/F-009.md) | Network Service Fingerprinting | Documented |
| [F-010](findings/F-010.md) | FTP Service Banner Disclosure | Documented |
| [F-011](findings/F-011.md) | SSH Service Fingerprinting | Documented |
| [F-012](findings/F-012.md) | SSH Cryptographic Algorithms | Documented |

Detailed reports are available in the [`findings/`](findings/) directory. The system snapshot is in [`audits/`](audits/2026-12-11-read-only-audit.md).

## SSH Cryptographic Observations

The SSH service advertises both modern and legacy algorithms.

| Modern                | Legacy                        |
|-----------------------|-------------------------------|
| `curve25519-sha256`   | `diffie-hellman-group14-sha1` |
| `ecdh-sha2-nistp256`  | `ssh-rsa`                     |
| `aes128-ctr`          | `aes128-cbc`                  |
| `aes256-ctr`          | `aes256-cbc`                  |
| `hmac-sha2-256`       | `3des-cbc`                    |
|                       | `hmac-sha1`                   |

These findings indicate potential cryptographic hardening opportunities. They do not independently establish an exploitable vulnerability.

## Methodology

- Nmap service discovery and fingerprinting
- SSH algorithm enumeration
- Read-only Linux system inspection
- Process and network socket inventory
- Filesystem permission analysis
- Firewall rule inspection
- Firmware configuration review

All observations are documented with evidence, impact considerations and limitations.

## Scope and Safety

This research is limited to a router owned or authorized for testing. The project prioritizes:

- Read-only inspection
- Non-invasive network discovery
- Configuration analysis
- Responsible documentation

No unauthorized access, destructive testing, credential extraction or exploitation is claimed.

Sensitive information such as passwords, password hashes, MAC addresses, serial numbers and ISP provisioning credentials is intentionally excluded.

## Important Limitations

> [!IMPORTANT]
> An observed configuration or software version is not automatically a confirmed security vulnerability.

- Open LAN ports do not prove WAN exposure.
- Software version disclosure does not prove exploitability.
- SUID binaries do not automatically indicate privilege escalation.
- UID `0` account entries do not prove that remote login is possible.
- Firewall rules require further behavioral verification.

## Research Status

**Ongoing.** Additional read-only analysis and firmware security research are planned.

## Disclaimer

This repository is intended for educational purposes, defensive security research and responsible disclosure.

All testing should be performed only on devices owned by the researcher or with explicit authorization.
