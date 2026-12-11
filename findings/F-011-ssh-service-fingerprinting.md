# F-011: SSH Service Fingerprinting

## Overview

| Field        | Details        |
|--------------|----------------|
| Finding ID   | F-011          |
| Device Model | HSGQ-X200DWU   |
| Firmware     | V2.0.0R01-6527 |
| Hostname     | `RTK_GW`       |
| Status       | Informational — Vendor Patch Verification Required |

## Method

Nmap SSH banner detection:

```sh
nmap -sV -p22 --script=banner 192.168.1.1
```

## Evidence

```text
22/tcp open  ssh  Dropbear sshd 2019.78 (protocol 2.0)
SSH-2.0-dropbear_2019.78
```

## Observations

- SSH listens on TCP port `22`.
- The server identifies itself as Dropbear 2019.78.
- SSH protocol version 2.0 is advertised.
- The service is reachable from the local network.

## Security Considerations

- The detected software version should be checked against vendor firmware updates.
- SSH version disclosure is informational by itself.
- Authentication security and permitted access methods have not been assessed.

## Limitations

> [!NOTE]
> No authentication attempts, brute-force testing or configuration changes were performed.
