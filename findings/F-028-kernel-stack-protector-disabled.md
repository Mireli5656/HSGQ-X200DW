# F-028: Kernel Stack Protector Disabled

## Overview

| Field              | Details                                |
|---------------------|------------------------------------------|
| Finding ID          | F-028                                     |
| Affected Component  | Linux Kernel                              |
| Device              | HSGQ-X200DWU                              |
| Firmware            | V2.0.0R01-6527                            |
| Kernel              | Linux 4.4.140                             |
| Severity            | Medium (Preliminary Hardening Assessment) |
| Status              | Confirmed Configuration Observation       |

## Description

The kernel configuration indicates that Stack Protector support is available in the toolchain but disabled for this kernel build.

Stack Protector is a compiler-based mitigation designed to detect certain stack-buffer-overflow conditions.

## Evidence

Kernel configuration extracted from `/proc/config.gz`:

```text
CONFIG_HAVE_CC_STACKPROTECTOR=y
# CONFIG_CC_STACKPROTECTOR is not set
CONFIG_CC_STACKPROTECTOR_NONE=y
# CONFIG_CC_STACKPROTECTOR_REGULAR is not set
# CONFIG_CC_STACKPROTECTOR_STRONG is not set
```

## Security Impact

Without kernel stack canaries, certain stack-buffer-overflow conditions may be harder to detect.

This removes one defense-in-depth mechanism from the kernel.

It does not establish that the kernel contains a buffer-overflow vulnerability.

## Recommendations

The firmware vendor should:

- Enable `CONFIG_CC_STACKPROTECTOR_REGULAR` or `CONFIG_CC_STACKPROTECTOR_STRONG` where supported.
- Rebuild and validate the kernel with appropriate compiler hardening.
- Verify compatibility with the MIPS architecture and Realtek SDK.

## Limitations

- This finding concerns the kernel build configuration only.
- User-space binaries were not independently checked for stack canaries.
- No buffer-overflow or exploit testing was performed.

## Conclusion

The inspected kernel was built with Stack Protector disabled. This is a confirmed kernel-hardening configuration weakness, not proof of an exploitable vulnerability.
