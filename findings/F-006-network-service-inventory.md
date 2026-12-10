# F-006: Network Service Inventory

## Overview

| Field      | Details          |
|------------|------------------|
| Finding ID | F-006            |
| Component  | Network Services |
| Device     | HSGQ-X200DWU     |
| Firmware   | V2.0.0R01-6527   |
| Severity   | Informational    |
| Status     | Observed         |

## Description

During read-only inspection, multiple TCP and UDP listening sockets were identified on the router.

## Evidence

Observed listening ports:

### TCP

| Port  | Common Association |
|-------|--------------------|
| 21    | FTP                |
| 22    | SSH                |
| 23    | Telnet             |
| 53    | DNS                |
| 80    | HTTP               |
| 443   | HTTPS              |
| 52881 | Unknown            |

### UDP

| Port  | Common Association |
|-------|--------------------|
| 53    | DNS                |
| 67    | DHCP               |
| 69    | TFTP               |
| 1900  | UPnP               |
| 59584 | Unknown            |

> [!NOTE]
> Port associations are based on common conventions. A port number alone does not confirm the actual service or its configuration.

## Security Considerations

Unnecessary network services can increase the device's attack surface.

A listening socket does not automatically mean that the service is accessible from the Internet. Firewall rules, routing and network configuration affect reachability.

## Impact

The observed services identify areas that may require configuration review.

No unauthorized access or remote exploitability has been demonstrated.

## Recommendations

- Disable unnecessary services using supported settings.
- Restrict management services to trusted networks.
- Prefer encrypted management protocols.
- Review firewall and access-control policies.
- Verify service ownership and purpose through vendor documentation.

## Conclusion

Multiple TCP and UDP listeners were observed. Their necessity and effective network exposure require further verification.

## Disclaimer

This inventory was collected through read-only inspection of an authorized device. No external scanning or service exploitation was performed.
