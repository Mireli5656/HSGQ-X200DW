# F-022: Telnet Remote Administration Service

## Overview

| Field              | Details                                   |
|--------------------|-------------------------------------------|
| Finding ID         | F-022                                     |
| Affected Component | BusyBox `telnetd`                         |
| Device             | HSGQ-X200DWU                              |
| Firmware           | V2.0.0R01-6527                            |
| Severity           | Medium (Preliminary Hardening Assessment) |
| Status             | Observed                                  |

## Description

The router provides a Telnet remote administration service through `inetd`.

Telnet does not encrypt its communication by default, making it unsuitable for administration over untrusted networks.

## Evidence

### Service Configuration (`/etc/inetd.conf`)

```text
telnet stream tcp nowait root /bin/telnetd
```

### Nmap Service Discovery

```text
23/tcp open  telnet
```

### Process Information

```text
3029 root      2468 S    /bin/telnetd
```

### Binary Information

```text
/bin/telnetd -> busybox
BusyBox v1.22.1
```

## Security Impact

- Telnet traffic is not encrypted by default.
- Authentication information and session data may be exposed to network observers.
- The service is configured to launch with root privileges.
- A compromised Telnet service could have a significant impact because of its privileged execution context.

## Recommendations

The firmware vendor should:

- Disable Telnet in production firmware.
- Use SSH for remote administration.
- Restrict management access to trusted LAN interfaces.
- Avoid running management services with unnecessary privileges.

## Limitations

- No dedicated authentication testing was performed.
- No network traffic was captured.
- No WAN-side exposure was established.
- No authentication bypass or exploitation was attempted.

## Conclusion

Telnet is enabled on TCP port `23` and configured through `inetd` with root privileges. Its lack of transport encryption represents a security-hardening concern.
