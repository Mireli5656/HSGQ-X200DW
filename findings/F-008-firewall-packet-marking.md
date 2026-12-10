# F-008: Firewall Packet-Marking Behavior

## Overview

| Field      | Details                                      |
|------------|----------------------------------------------|
| Finding ID | F-008                                        |
| Component  | Linux Netfilter / iptables                   |
| Device     | HSGQ-X200DWU                                 |
| Firmware   | V2.0.0R01-6527                               |
| Severity   | Undetermined                                 |
| Status     | Observed — Effective Reachability Unverified |

## Description

During read-only inspection of the router's firewall configuration, a packet-marking rule for TCP traffic targeting destination port `80` was observed in the `mangle` table.

The rule applies to traffic arriving through interfaces that do not match the `br+` interface pattern.

A corresponding `ACCEPT` condition for packets carrying the mark `0x400000` was also observed in the `aclblock` chain.

## Evidence

Observed configuration:

| Property                  | Value                                  |
|---------------------------|----------------------------------------|
| Table                     | `mangle`                               |
| Chain                     | `PREROUTING`                           |
| Referenced chain          | `aclblock`                             |
| Protocol                  | TCP                                    |
| Destination port          | `80`                                   |
| Packet mark               | `0x400000`                             |
| Filter-chain condition    | `ACCEPT` for matching packet mark      |
| MARK rule packet counter  | `0` at the time of inspection          |

## Security Considerations

The configuration indicates that matching non-bridge TCP traffic targeting port `80` can receive a packet mark that corresponds to an `ACCEPT` condition in the `aclblock` chain.

However, this does not establish that the traffic ultimately reaches the web server. Other firewall rules, chain ordering, routing decisions and interface behavior may affect the final result.

The zero packet counter also means no matching packets were recorded by that rule in the observed snapshot.

## Impact

Potentially relevant to WAN HTTP access-control behavior. Effective reachability and security impact remain unverified.

> [!NOTE]
> No firewall bypass or unauthorized access has been demonstrated.

## Recommendations

- Review the packet-marking logic and its intended purpose.
- Confirm the expected behavior with vendor documentation.
- Apply restrictive WAN management policies.
- Review firewall rule ordering and counters.
- Avoid changing production firewall rules without vendor guidance.

## Conclusion

A TCP/80 packet-marking rule and a corresponding `ACCEPT` condition were observed. Their combined effective behavior requires further verification.

## Disclaimer

This finding is based on read-only inspection of an authorized device. No firewall modifications, external connection attempts or exploitation were performed.
