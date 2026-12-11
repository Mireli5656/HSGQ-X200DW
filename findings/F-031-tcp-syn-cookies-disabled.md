# F-031: TCP SYN Cookies Disabled

## Overview

| Field              | Details                             |
|---------------------|----------------------------------------|
| Finding ID          | F-031                                   |
| Affected Component  | Linux TCP/IP Stack                      |
| Device              | HSGQ-X200DWU                            |
| Firmware            | V2.0.0R01-6527                          |
| Kernel              | Linux 4.4.140                           |
| Severity            | Low (Hardening Concern)                 |
| Status              | Confirmed Configuration Observation     |

## Description

The router's kernel configuration indicates that TCP SYN Cookies support is disabled.

SYN Cookies are a TCP defense mechanism designed to help protect against TCP SYN backlog exhaustion.

## Evidence

Kernel configuration extracted from `/proc/config.gz`:

```text
# CONFIG_SYN_COOKIES is not set
```

## Security Impact

Without SYN Cookies support, the kernel lacks this additional defense mechanism against certain TCP SYN flooding conditions.

Other network protections may still exist. The absence of SYN Cookies alone does not demonstrate that the router is vulnerable to denial-of-service attacks.

## Recommendations

The firmware vendor should:

- Evaluate enabling `CONFIG_SYN_COOKIES`.
- Review TCP connection backlog protections.
- Validate the configuration under normal router workloads.
- Consider additional rate-limiting and network protection mechanisms.

## Limitations

- No traffic-flooding tests were performed.
- No denial-of-service testing was attempted.
- Other kernel and firewall protections were not exhaustively evaluated.

## Conclusion

TCP SYN Cookies are disabled in the inspected kernel configuration. This is a confirmed hardening limitation, not proof of a denial-of-service vulnerability.
