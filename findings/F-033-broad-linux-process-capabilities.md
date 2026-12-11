# F-033: Broad Linux Process Capability Sets

## Overview

| Field               | Details                                   |
|----------------------|---------------------------------------------|
| Finding ID           | F-033                                     |
| Affected Components  | `mini_upnpd`, `wscd`                      |
| Device               | HSGQ-X200DWU                              |
| Firmware             | V2.0.0R01-6527                            |
| Severity             | Medium (Preliminary Hardening Assessment) |
| Status               | Observed                                  |

## Description

Inspection of Linux process status files revealed that both `mini_upnpd` and `wscd` have broad permitted, effective and bounding capability sets.

The capability masks are identical.

## Evidence

### `/proc/1488/status` — `mini_upnpd`

```text
CapInh:  0000000000000000
CapPrm:  0000003fffffffff
CapEff:  0000003fffffffff
CapBnd:  0000003fffffffff
CapAmb:  0000000000000000
```

### `/proc/1465/status` — `wscd`

```text
CapInh:  0000000000000000
CapPrm:  0000003fffffffff
CapEff:  0000003fffffffff
CapBnd:  0000003fffffffff
CapAmb:  0000000000000000
```

Both processes also run with UID `0` and GID `0`.

### Capability Interpretation

| Field    | Meaning                          |
|----------|-----------------------------------|
| `CapInh` | No inheritable capabilities       |
| `CapPrm` | Broad permitted capability set    |
| `CapEff` | Broad effective capability set    |
| `CapBnd` | Broad capability bounding set     |
| `CapAmb` | No ambient capabilities           |

The capability decoding utilities `capsh`, `getcap` and `getpcaps` were not available on the router.

## Security Impact

A broad effective capability set gives these processes more operating-system privileges than a narrowly restricted service would normally require.

If a process is compromised, unnecessary capabilities could increase the potential impact.

The exact practical impact depends on the capabilities required by the firmware and the operations available to each daemon.

## Recommendations

The firmware vendor should:

- Identify the capabilities required by each daemon.
- Remove unnecessary permitted and effective capabilities.
- Reduce capability bounding sets.
- Use dedicated service accounts where feasible.
- Apply least-privilege process isolation.

## Limitations

- Capability names have not been independently decoded.
- No capability-abuse or privilege-escalation testing was performed.
- No service compromise was attempted.
- The numeric mask alone does not establish an exploitable vulnerability.

## Conclusion

Both inspected processes retain broad capability masks. This is an observed least-privilege hardening concern.
