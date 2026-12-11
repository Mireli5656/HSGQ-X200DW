# F-009: Network Service Fingerprinting

## Overview

| Field                  | Details                                       |
|------------------------|-----------------------------------------------|
| Finding ID             | F-009                                         |
| Device Model           | HSGQ-X200DWU                                  |
| Firmware               | V2.0.0R01-6527                                |
| Operating System       | Linux                                         |
| Hostname (per Nmap)    | `RTK_GW`                                      |
| Status                 | Informational — Further Verification Required |

## Method

Nmap service version detection:

```sh
nmap -sV --version-light -p 21,22,23,53,80,443 -T3 192.168.1.1
```

## Observed Services

| Port    | Service | Detected Version         |
|---------|---------|--------------------------|
| 21/tcp  | FTP     | GNU Inetutils FTPd 1.4.1 |
| 22/tcp  | SSH     | Dropbear 2019.78         |
| 23/tcp  | Telnet  | Unknown                  |
| 53/tcp  | DNS     | dnsmasq 2.45             |
| 80/tcp  | HTTP    | Unknown                  |
| 443/tcp | HTTPS   | Unknown                  |

## Additional Observations

- HTTP and HTTPS redirect requests to `/admin/login.asp`.
- HTTP response includes `X-Frame-Options: SAMEORIGIN`.
- Nmap identified the operating system family as Linux.
- The router responded successfully to the scan.

## Security Considerations

- FTP and Telnet require further configuration review.
- Detected software versions should be compared with vendor security updates.
- Open ports on the LAN do not establish exposure to the public internet.
- Version detection does not establish exploitability.

## Limitations

> [!NOTE]
> This was a limited TCP service-identification scan. No authentication bypass, exploitation, or intrusive testing was performed.
