# F-018: WLAN Layer 2 Segmentation and Isolation Review

## Overview

| Field           | Details                                |
|-----------------|----------------------------------------|
| Finding ID      | F-018                                  |
| Device          | HSGQ-X200DWU                           |
| Firmware        | V2.0.0R01-6527                         |
| Build Date      | 2026-05-27                             |
| Platform        | Realtek-based embedded Linux           |
| Assessment Type | Read-only configuration review         |
| Status          | Observed — Further Validation Required |
| Severity        | Informational / Hardening Concern      |

## 1. Executive Summary

A read-only review of the Linux bridge and Ethernet bridge filtering configuration identified limited WLAN Layer 2 segmentation.

Both wireless interfaces (`wlan0` and `wlan1`) are members of the same bridge (`br0`) and are assigned to VLAN 1.

Bridge port isolation is disabled on both WLAN interfaces. Several vendor-defined isolation and filtering chains exist but contain no rules.

An IGMP/MLD filtering mechanism is present and has recorded dropped WLAN-to-WLAN multicast control traffic.

The collected evidence does not establish whether ordinary unicast traffic between wireless clients is permitted or blocked.

No confirmed vulnerability has been established.

## 2. Bridge Architecture

The `br0` bridge contains six member interfaces:

| Interface   | Port Number | Bridge State   | Priority |
|-------------|-------------|----------------|----------|
| `eth0.2.0`  | 1           | 0 (Disabled)   | 32       |
| `eth0.3.0`  | 2           | 0 (Disabled)   | 32       |
| `eth0.4.0`  | 3           | 0 (Disabled)   | 32       |
| `eth0.5.0`  | 4           | 0 (Disabled)   | 32       |
| `wlan0`     | 5           | 3 (Forwarding) | 32       |
| `wlan1`     | 6           | 3 (Forwarding) | 32       |

Linux bridge state reference: `0` Disabled, `1` Listening, `2` Learning, `3` Forwarding, `4` Blocking.

Both WLAN interfaces were observed in the forwarding state.

## 3. VLAN Configuration

Bridge VLAN filtering is enabled:

```text
/sys/class/net/br0/bridge/vlan_filtering = 1
```

Observed VLAN membership:

| Interface  | VLAN | PVID | Egress   |
|------------|------|------|----------|
| `wlan0`    | 1    | Yes  | Untagged |
| `wlan1`    | 1    | Yes  | Untagged |
| `br0`      | 1    | Yes  | Untagged |
| `eth0.2.0` | 1    | Yes  | Untagged |
| `eth0.3.0` | 1    | Yes  | Untagged |
| `eth0.4.0` | 1    | Yes  | Untagged |
| `eth0.5.0` | 1    | Yes  | Untagged |

No separate WLAN VLAN or guest VLAN was observed in this output.

## 4. WLAN Port Isolation

| Parameter         | `wlan0`                 | `wlan1`                 |
|-------------------|-------------------------|-------------------------|
| `isolated`        | `0`                     | `0`                     |
| `hairpin_mode`    | Not available in output | Not available in output |
| `multicast_flood` | Not available in output | Not available in output |

The `isolated=0` value indicates that Linux bridge port isolation is disabled on both wireless interfaces.

This does not independently prove that wireless clients can communicate with each other, because other vendor-specific mechanisms may provide additional restrictions.

## 5. Bridge Filtering Architecture

The main bridge `FORWARD` chain contains the following jumps:

1. `L2_PPTP_PORT_FORWARD_TBL`
2. `ISOLATION_MAP`
3. `macfilter_forward`
4. `wlan_map_block`
5. `map_portmapping`
6. `br_lan_forward`
7. `br_wan_forward`
8. `portmapping`

The following chains were inspected and found empty:

| Chain                      | Rules | Policy |
|----------------------------|-------|--------|
| `ISOLATION_MAP`            | 0     | RETURN |
| `macfilter_forward`        | 0     | RETURN |
| `wlan_map_block`           | 0     | RETURN |
| `L2_PPTP_PORT_FORWARD_TBL` | 0     | RETURN |
| `br_wan_forward`           | 0     | RETURN |
| `portmapping`              | 0     | RETURN |

These results indicate that these particular chains do not currently contain additional filtering rules.

## 6. IGMP/MLD Filtering

The `br_lan_forward` chain contains:

```text
-p IPv4 --ip-proto igmp -j BR_IGMP_MLD_DROP
-p IPv6 --ip6-proto ipv6-icmp --ip6-icmp-type 143/0:255 -j BR_IGMP_MLD_DROP
-p IPv6 --ip6-proto ipv6-icmp --ip6-icmp-type 130:132/0:255 -j BR_IGMP_MLD_DROP
```

The `BR_IGMP_MLD_DROP` chain contains:

```text
-i eth+ -o eth+ -j DROP
-i eth+ -o wlan+ -j DROP
-i wlan+ -o eth+ -j DROP
-i wlan+ -o wlan+ -j DROP
```

Observed counters:

| Traffic Direction   | Packets | Bytes |
|---------------------|---------|-------|
| Ethernet → Ethernet | 0       | 0     |
| Ethernet → WLAN     | 0       | 0     |
| WLAN → Ethernet     | 0       | 0     |
| WLAN → WLAN         | 144     | 9,724 |

The 144 packets matched the WLAN-to-WLAN `DROP` rule.

The counters establish that matching multicast control traffic was dropped. They do not establish that ordinary unicast traffic is filtered.

## 7. Security Assessment

### Observed Hardening Concerns

- Both WLAN bridge ports have isolation disabled.
- Both WLAN interfaces belong to VLAN 1.
- No separate WLAN VLAN was observed.
- The dedicated `ISOLATION_MAP` and `wlan_map_block` chains are empty.
- The inspected MAC filtering chain is empty.

### Existing Protection

- IGMP filtering is configured.
- MLDv2 Listener Report filtering is configured.
- WLAN-to-WLAN multicast control traffic has matched a `DROP` rule.

## Limitations

This assessment is based on configuration inspection and firewall counters only. No client-to-client connectivity test was performed.

The following remain unverified:

- Ordinary WLAN unicast isolation.
- Guest network separation.
- Vendor-specific wireless access-control mechanisms.
- Whether additional filtering exists outside the inspected bridge chains.

## 8. Conclusion

The HSGQ-X200DWU firmware exposes a bridge architecture in which both wireless interfaces participate in the same VLAN 1 bridge.

Linux bridge port isolation is disabled on both WLAN interfaces, while several dedicated vendor isolation chains are empty.

A separate IGMP/MLD filtering mechanism is active and has recorded WLAN-to-WLAN drops.

These observations identify a potential network segmentation hardening concern, but they are insufficient to establish a confirmed security vulnerability.

**Final status:** Observed — Further Validation Required.

| Activity              | Result                              |
|-----------------------|-------------------------------------|
| Testing performed     | Read-only configuration inspection  |
| Exploit testing       | Not performed                       |
| Configuration changes | None                                |

> [!NOTE]
> This report documents observed configuration and runtime counters. It does not claim that the device is exploitable or that client isolation has been conclusively bypassed.
