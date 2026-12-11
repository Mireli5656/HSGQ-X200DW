# F-010: FTP Service Banner Disclosure

## Overview

| Field        | Details        |
|--------------|----------------|
| Finding ID   | F-010          |
| Device Model | HSGQ-X200DWU   |
| Firmware     | V2.0.0R01-6527 |
| Hostname     | `RTK_GW`       |
| Status       | Informational — FTP Authentication and Encryption Unverified |

## Method

Nmap FTP banner detection:

```sh
nmap -sV -p21 --script=banner 192.168.1.1
```

## Evidence

```text
21/tcp open  ftp  GNU Inetutils FTPd 1.4.1
220 RTK_GW FTP server (GNU inetutils 1.4.1) ready.
```

## Observations

- FTP is listening on TCP port `21`.
- The server identifies itself as GNU Inetutils FTPd 1.4.1.
- The service exposes its software version through the FTP greeting.
- The hostname `RTK_GW` is disclosed.

## Security Impact

Version disclosure provides information that may assist software inventory and vulnerability assessment.

This observation alone does not establish unauthorized access or an exploitable vulnerability.

## Limitations

> [!NOTE]
> No authentication attempts, file transfers or configuration changes were performed.
