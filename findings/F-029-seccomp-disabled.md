# F-029: Seccomp Disabled in Kernel Configuration

## Overview

| Field              | Details                             |
|---------------------|----------------------------------------|
| Finding ID          | F-029                                   |
| Affected Component  | Linux Kernel                            |
| Device              | HSGQ-X200DWU                            |
| Firmware            | V2.0.0R01-6527                          |
| Kernel              | Linux 4.4.140                           |
| Severity            | Low (Hardening Concern)                 |
| Status              | Confirmed Configuration Observation     |

## Description

The router's kernel configuration shows that Seccomp support is disabled.

Seccomp is a Linux security mechanism that allows processes to restrict the system calls they can make.

## Evidence

Kernel configuration extracted from `/proc/config.gz`:

```text
# CONFIG_SECCOMP is not set
CONFIG_HAVE_ARCH_SECCOMP_FILTER=y
```

Process inspection also showed no `Seccomp` field in the inspected process status outputs.

## Security Impact

Without kernel Seccomp support, services cannot use Seccomp-based system-call filtering to restrict their available kernel interfaces.

This reduces one possible layer of process isolation.

It does not mean that all other security controls are disabled.

## Recommendations

The firmware vendor should:

- Enable `CONFIG_SECCOMP`.
- Enable `CONFIG_SECCOMP_FILTER` where supported.
- Apply restrictive system-call policies to network-facing services.
- Validate compatibility with the MIPS platform and firmware components.

## Limitations

- No system-call filtering tests were performed.
- No process isolation bypass was attempted.
- Other security mechanisms, including firewall rules and Linux capabilities, were assessed separately.

## Conclusion

Seccomp is disabled in the inspected kernel configuration. This is a confirmed hardening limitation, not a confirmed vulnerability.
