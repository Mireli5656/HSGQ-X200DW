# F-021: FTP Service Running Through Root-Configured inetd

## Overview

| Field               | Details                                   |
|---------------------|-------------------------------------------|
| Finding ID          | F-021                                     |
| Affected Components | GNU Inetutils FTPd, `inetd`               |
| Device              | HSGQ-X200DWU                              |
| Firmware            | V2.0.0R01-6527                            |
| Severity            | Medium (Preliminary Hardening Assessment) |
| Status              | Observed                                  |

## Description

The router provides an FTP service through `inetd`. The service configuration specifies `root` as the account used to launch the FTP daemon.

## Evidence

### Service Configuration (`/etc/inetd.conf`)

```text
ftp stream tcp nowait root /bin/ftpd
```

### Nmap Service Identification

```text
21/tcp open  ftp  GNU Inetutils FTPd 1.4.1
```

### FTP Banner

```text
220 RTK_GW FTP server (GNU inetutils 1.4.1) ready.
```

### Binary Metadata

```text
-rwxrwxr-x    1 root     0            63152 May 27  2026 /bin/ftpd
```

## Security Impact

Launching a network-facing FTP daemon with root privileges increases the potential impact of a service compromise.

Traditional FTP also does not provide transport encryption by default, so credentials and transferred data may be exposed when used over an untrusted network.

## Recommendations

The firmware vendor should:

- Disable FTP if it is not required.
- Prefer encrypted file-transfer mechanisms.
- Ensure the daemon drops privileges to the authenticated user after login.
- Restrict access to trusted management interfaces.
- Review authentication and filesystem access controls.

## Limitations

- No login attempt was performed.
- No credentials were tested or collected.
- No file transfer was performed.
- WAN accessibility was not established.
- The configuration documents the launch account; actual daemon runtime credentials were not independently observed.

## Conclusion

FTP is available on TCP port `21` and is configured to launch through `inetd` as root. This is a service-hardening concern, not proof of an exploitable vulnerability.
