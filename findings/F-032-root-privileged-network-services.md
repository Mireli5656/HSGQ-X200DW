# F-032: Root-Privileged Network Services Without Privilege Separation

## Overview

| Field               | Details                                   |
|----------------------|---------------------------------------------|
| Finding ID           | F-032                                     |
| Affected Components  | `mini_upnpd`, `wscd`, `boa`, `inetd`       |
| Device               | HSGQ-X200DWU                              |
| Firmware             | V2.0.0R01-6527                            |
| Severity             | Medium (Preliminary Hardening Assessment) |
| Status               | Observed                                  |

## Description

Process inspection revealed that four network-related services run with root privileges.

All four processes also have the same broad effective Linux capability mask.

## Evidence

Process security information collected from `/proc/<PID>/status`:

| Process      | PID  | UID | GID | CapEff             |
|--------------|------|-----|-----|---------------------|
| `mini_upnpd` | 1488 | 0   | 0   | `0000003fffffffff`  |
| `wscd`       | 1465 | 0   | 0   | `0000003fffffffff`  |
| `boa`        | 2383 | 0   | 0   | `0000003fffffffff`  |
| `inetd`      | 557  | 0   | 0   | `0000003fffffffff`  |

Additional capability information for `mini_upnpd` and `wscd`:

```text
CapInh:  0000000000000000
CapPrm:  0000003fffffffff
CapEff:  0000003fffffffff
CapBnd:  0000003fffffffff
CapAmb:  0000000000000000
```

## Security Impact

Running multiple network-facing services as root increases the potential impact of a successful compromise.

A vulnerability in one of these services could have broader consequences when the affected process retains extensive privileges.

The available evidence does not establish that any of these services is exploitable.

## Recommendations

The firmware vendor should:

- Apply the principle of least privilege.
- Use dedicated unprivileged accounts for services where possible.
- Drop unnecessary Linux capabilities.
- Separate privileged operations from network request processing.
- Apply process isolation and system-call restrictions where supported.

## Limitations

- No privilege-escalation testing was performed.
- No service compromise was attempted.
- Capability utility programs (`capsh`, `getcap`, `getpcaps`) were unavailable.
- The exact capability names were not independently decoded.
- This finding consolidates observed process configurations; it does not establish a vulnerability.

## Conclusion

Four inspected network-related processes run as root with identical broad effective capability masks. This represents a privilege-separation hardening concern.
