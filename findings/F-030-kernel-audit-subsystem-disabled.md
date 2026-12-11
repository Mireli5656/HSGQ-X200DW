# F-030: Kernel Audit Subsystem Disabled

## Overview

| Field              | Details                             |
|---------------------|----------------------------------------|
| Finding ID          | F-030                                   |
| Affected Component  | Linux Kernel                            |
| Device              | HSGQ-X200DWU                            |
| Firmware            | V2.0.0R01-6527                          |
| Kernel              | Linux 4.4.140                           |
| Severity            | Informational                           |
| Status              | Confirmed Configuration Observation     |

## Description

The inspected kernel configuration indicates that the Linux Audit subsystem is disabled.

The Audit subsystem provides infrastructure for recording security-relevant system events and supporting security monitoring.

## Evidence

Kernel configuration extracted from `/proc/config.gz`:

```text
# CONFIG_AUDIT is not set
```

## Security Impact

With kernel Audit disabled, the system lacks this kernel-level auditing facility.

This can reduce visibility into security-relevant events and make forensic investigation more difficult.

It does not mean that the router has no logging mechanisms at all. Vendor-specific logging may still be available.

## Recommendations

The firmware vendor should:

- Evaluate enabling `CONFIG_AUDIT`.
- Provide security-relevant event logging.
- Protect logs against unauthorized modification.
- Ensure logs can be retained and reviewed by administrators.

## Limitations

- No audit events were generated or tested.
- Other logging mechanisms were not comprehensively assessed.
- No claim is made that all system logging is disabled.

## Conclusion

The Linux Audit subsystem is disabled in the inspected kernel configuration. This is an observability and security-monitoring limitation, not a confirmed vulnerability.
