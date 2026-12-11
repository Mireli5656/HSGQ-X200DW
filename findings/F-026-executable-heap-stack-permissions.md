# F-026: Executable Heap and Stack Memory Permissions

## Overview

| Field               | Details                                   |
|----------------------|--------------------------------------------|
| Finding ID           | F-026                                     |
| Affected Components  | `mini_upnpd`, `wscd`                      |
| Device               | HSGQ-X200DWU                              |
| Firmware             | V2.0.0R01-6527                            |
| Severity             | Medium (Preliminary Hardening Assessment) |
| Status               | Observed                                  |

## Description

Inspection of process memory mappings revealed writable and executable (`rwxp`) heap and stack regions in both processes.

Writable and executable memory regions weaken memory-execution protections and may increase the impact of certain memory-corruption vulnerabilities.

## Evidence

### `mini_upnpd`

Relevant entries from `/proc/1488/maps`:

```text
00400000-0040b000 r-xp ... /bin/mini_upnpd
0041a000-0041b000 rw-p ... /bin/mini_upnpd
0041b000-0043c000 rwxp ... [heap]
7f94c000-7f96d000 rwxp ... [stack]
```

### `wscd`

Relevant entries from `/proc/1465/maps`:

```text
00400000-00439000 r-xp ... /bin/wscd
00448000-00449000 rw-p ... /bin/wscd
00449000-00480000 rwxp ... [heap]
7f95c000-7f97d000 rwxp ... [stack]
```

## Security Impact

Executable writable memory regions reduce the effectiveness of memory-execution protections.

If a separate memory-corruption vulnerability exists, these permissions could increase its potential impact.

However, these mappings do not independently demonstrate code execution or a remotely exploitable vulnerability.

## Recommendations

The firmware vendor should:

- Investigate why executable permissions are required for heap and stack mappings.
- Apply non-executable memory protections wherever compatible.
- Review compiler and linker hardening options.
- Use non-executable stack and heap configurations where supported.
- Review the MIPS toolchain and vendor-specific runtime requirements.

## Limitations

- No memory corruption was attempted.
- No code execution testing was performed.
- No exploit was developed or executed.
- The observed mappings alone do not establish that NX protection is globally disabled.

## Conclusion

Both inspected processes contain writable and executable heap and stack mappings. This is an observed memory-protection hardening concern.
