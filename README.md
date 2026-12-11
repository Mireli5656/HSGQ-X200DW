# HSGQ-X200DWU — Router Security Research

## Firmware & Security Analysis

A read-only security assessment and firmware configuration review of the HSGQ-X200DWU router.

## Overview

This repository documents security research and technical analysis of the HSGQ-X200DWU optical network router.

The project focuses on firmware architecture, Linux system configuration, network services, access control, filesystem permissions, firewall behavior, cryptographic configurations, kernel hardening and memory protection mechanisms.

The objective is to identify security weaknesses, document potential risks and improve understanding of embedded router security.

## Device Information

| Property                | Value                    |
|--------------------------|--------------------------|
| Device                   | HSGQ-X200DWU             |
| Firmware                 | V2.0.0R01-6527           |
| Build Date               | 2026-05-27               |
| Audit Date               | 2026-12-11               |
| Architecture             | MIPS                     |
| Kernel                   | Linux 4.4.140            |
| BusyBox                  | 1.22.1                   |
| Compiler                 | GCC 4.8.5                |
| Web Server               | Boa                      |
| SSH Server               | Dropbear 2019.78         |
| DNS Service              | dnsmasq 2.45             |
| FTP Server               | GNU Inetutils FTPd 1.4.1 |
| Root filesystem          | SquashFS (read-only)     |
| Configuration filesystem | UBIFS                    |
| RAM filesystem           | RAMFS                    |

## Network Service Discovery

Initial Nmap scanning identified the following TCP services on the local network:

| Port    | Service | Detected Software        |
|---------|---------|---------------------------|
| 21/tcp  | FTP     | GNU Inetutils FTPd 1.4.1  |
| 22/tcp  | SSH     | Dropbear 2019.78          |
| 23/tcp  | Telnet  | Version unidentified      |
| 53/tcp  | DNS     | dnsmasq 2.45              |
| 80/tcp  | HTTP    | Version unidentified      |
| 443/tcp | HTTPS   | Version unidentified      |

HTTP and HTTPS requests redirect to `/admin/login.asp`.

> [!NOTE]
> These observations establish LAN-side service availability, not public Internet exposure.

## Research Areas

- Network services and listening ports
- Firewall and traffic filtering
- DNS and DHCP configuration
- UPnP and WPS services
- Linux process privileges and capabilities
- Account and UID configuration
- Filesystem permissions and SUID binaries
- WAN access control
- Firewall rules and packet marking
- FTP, SSH and Telnet service identification
- SSH cryptographic algorithm inventory
- Kernel security configuration
- Memory protection mechanisms
- IPv4 and IPv6 network exposure
- Firmware architecture, management interfaces and configuration provenance

## Security Findings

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
| [F-018](findings/F-018.md) | WLAN Layer 2 Segmentation Review | Observed |
| [F-019](findings/F-019.md) | Root-Privileged Web Administration Service | Observed |
| [F-020](findings/F-020.md) | TLS Private Key File Permissions | Observed |
| [F-021](findings/F-021.md) | Root-Configured FTP Service | Observed |
| [F-022](findings/F-022.md) | Telnet Remote Administration Service | Observed |
| [F-023](findings/F-023.md) | UPnP/SSDP Network Exposure | External Reachability Unconfirmed |
| [F-024](findings/F-024.md) | UPnP Configuration Provenance | Investigation Required |
| [F-026](findings/F-026.md) | Executable Heap and Stack Memory Permissions | Observed |
| [F-027](findings/F-027.md) | Partial User-Space ASLR Configuration | Observed |
| [F-028](findings/F-028.md) | Kernel Stack Protector Disabled | Confirmed Configuration |
| [F-029](findings/F-029.md) | Seccomp Disabled | Confirmed Configuration |
| [F-030](findings/F-030.md) | Kernel Audit Subsystem Disabled | Confirmed Configuration |
| [F-031](findings/F-031.md) | TCP SYN Cookies Disabled | Confirmed Configuration |
| [F-032](findings/F-032.md) | Root-Privileged Network Services | Observed |
| [F-033](findings/F-033.md) | Broad Linux Process Capability Sets | Observed |
| [F-034](findings/F-034.md) | IPv6 Network Service Exposure | External Reachability Unconfirmed |

> [!NOTE]
> F-013–F-017 and F-025 are intentionally absent — no independent finding was assigned those identifiers.

Detailed reports are available in the [`findings/`](findings/) directory. The system snapshot is in [`audits/`](audits/2026-12-11-read-only-audit.md).

## SSH Cryptographic Observations

The SSH service advertises both modern and legacy algorithms.

| Modern               | Legacy                        |
|----------------------|--------------------------------|
| `curve25519-sha256`  | `diffie-hellman-group14-sha1` |
| `ecdh-sha2-nistp256` | `ssh-rsa`                      |
| `aes128-ctr`         | `aes128-cbc`                   |
| `aes256-ctr`         | `aes256-cbc`                   |
| `hmac-sha2-256`      | `3des-cbc`                     |
|                      | `hmac-sha1`                    |

These findings indicate potential cryptographic hardening opportunities. They do not independently establish an exploitable vulnerability.

## Methodology

The assessment used read-only inspection techniques, including:

- Linux `/proc` and `/sys` inspection
- Kernel configuration inspection through `/proc/config.gz`
- Process ownership and capability inspection
- Network socket and interface inspection
- Filesystem permission analysis
- Firewall rule inspection
- Firmware configuration review
- Limited Nmap service discovery and fingerprinting on the local network
- SSH algorithm enumeration
- Binary metadata and version identification

All observations are documented with evidence, impact considerations and limitations. No destructive testing was performed.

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
- Software version disclosure does not prove exploitability; version-based matches require vendor patch verification.
- SUID binaries do not automatically indicate privilege escalation.
- UID `0` account entries do not prove that remote login is possible.
- Firewall rules require further behavioral verification.
- Configuration weaknesses do not automatically establish exploitability.
- No exploitation, credential extraction, privilege escalation or denial-of-service testing was performed.
- Vendor-specific firmware modifications and backported patches may affect vulnerability applicability.
- Findings F-026–F-029 describe related but independent kernel/user-space memory-protection gaps; none has been demonstrated to be exploitable.

## Security Recommendations

The assessment highlights several areas for vendor review:

- Apply least-privilege principles to network services.
- Restrict management services to trusted interfaces.
- Review TLS private key permissions.
- Disable unnecessary legacy services.
- Restrict UPnP access to intended LAN interfaces.
- Review executable memory permissions.
- Enable appropriate kernel hardening mechanisms.
- Improve security logging and process isolation.
- Review IPv6 firewall and service exposure.
- Verify security patches for bundled software components.

## Research Status

**Ongoing.** Additional read-only analysis and firmware security research are planned.

## Responsible Disclosure

This repository is intended for defensive research, firmware security documentation and responsible disclosure.

All observations are based on inspection of a device under the researcher's control. No claim of a remotely exploitable vulnerability is made without sufficient supporting evidence.

## Disclaimer

This project is an independent security research effort and is not affiliated with or endorsed by HSGQ or Realtek.

The findings describe the firmware configuration observed during the assessment. Different firmware builds may behave differently.

All testing should be performed only on devices owned by the researcher or with explicit authorization.
