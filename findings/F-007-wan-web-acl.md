# F-007: WAN Web ACL Configuration

## Overview

| Field      | Details                            |
|------------|------------------------------------|
| Finding ID | F-007                              |
| Component  | WAN Access Control List            |
| Device     | HSGQ-X200DWU                       |
| Firmware   | V2.0.0R01-6527                     |
| Severity   | Undetermined                       |
| Status     | Observed — Reachability Unverified |

## Description

During router administration interface inspection, an enabled WAN ACL entry associated with the web service was observed.

The displayed source IP value was `0.0.0.0`.

## Evidence

Observed configuration:

| Property  | Value     |
|-----------|-----------|
| Interface | WAN       |
| Source IP | `0.0.0.0` |
| Service   | web       |
| State     | Enabled   |

The firmware's interpretation of `0.0.0.0` in this ACL entry has not been independently verified.

## Security Considerations

An enabled WAN web-management ACL entry deserves review because it may affect access to the router's administrative interface.

However, this configuration alone does not prove that the management interface is reachable from the public Internet.

Firewall rules, NAT, provider-side filtering and other access-control settings may restrict connectivity.

## Impact

Potentially broader WAN management access, depending on the ACL semantics and the effective network configuration.

> [!NOTE]
> No successful remote connection has been demonstrated.

## Recommendations

- Confirm the meaning of `0.0.0.0` in the vendor documentation.
- Review whether WAN web management is necessary.
- Restrict management access to trusted networks.
- Prefer HTTPS over HTTP.
- Keep the WAN management feature disabled when it is not required.

## Conclusion

An enabled WAN web ACL entry was observed. Its effective reachability and security impact remain unverified.

## Disclaimer

This finding is based on read-only inspection of an authorized device. No external access attempts were performed.
