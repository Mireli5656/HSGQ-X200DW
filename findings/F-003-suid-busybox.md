# F-003: SUID Bit Set on BusyBox Binary

## Overview

| Field      | Details        |
|------------|----------------|
| Finding ID | F-003          |
| Component  | BusyBox        |
| Device     | HSGQ-X200DWU   |
| Firmware   | V2.0.0R01-6527 |
| Severity   | Undetermined   |
| Status     | Observed       |

## Description

During read-only filesystem inspection, the BusyBox executable was found with the SUID permission bit enabled.

## Evidence

Observed metadata:

| Property    | Value          |
|-------------|----------------|
| Path        | `/bin/busybox` |
| Owner       | `root`         |
| Permissions | `-rwsr-xr-x`   |
| SUID        | Enabled        |

The system inspection also identified BusyBox as version `1.22.1`.

## Security Considerations

SUID allows an executable to run with the file owner's effective user ID.

Because this binary is owned by `root`, its SUID setting deserves security review.

However, this configuration alone does not prove that privilege escalation is possible.

## Impact

Potential security implications depend on the BusyBox build, enabled applets and execution restrictions.

> [!NOTE]
> No privilege escalation has been demonstrated.

## Recommendations

- Review whether SUID is required.
- Apply least-privilege principles.
- Use a vendor-supported firmware update where available.
- Review the BusyBox build and configuration.

## Conclusion

The SUID bit on `/bin/busybox` was observed. Further verification is required before classifying this as a vulnerability.

## Disclaimer

This finding is based on read-only inspection of an authorized device.
