# F-024: UPnP Daemon Configuration Provenance

## Overview

| Field              | Details                |
|--------------------|------------------------|
| Finding ID         | F-024                  |
| Affected Component | `mini_upnpd`           |
| Device             | HSGQ-X200DWU           |
| Firmware           | V2.0.0R01-6527         |
| Severity           | Informational          |
| Status             | Investigation Required |

## Description

The `mini_upnpd` process command line references a configuration file located at `/tmp/wscd_config`.

However, the file was not found during the filesystem inspection. The daemon remains active despite the referenced path being absent at the time of inspection.

## Evidence

### Process Command Line

```text
/bin/mini_upnpd -wsc /tmp/wscd_config
```

### Process Executable

```text
/proc/1488/exe -> /bin/mini_upnpd
```

### Configuration File Search

```sh
find /etc /var/config /tmp -maxdepth 3 -type f | grep -iE 'upnp|wsc'
```

Observed result:

```text
/etc/wscd.conf
```

The expected `/tmp/wscd_config` file was not present in the search results.

### Additional Observations

- `mini_upnpd` runs as UID `0`.
- The process has two open IPv4 UDP sockets.
- Searches of inspected startup and configuration directories did not identify a clear startup reference to `mini_upnpd`.

## Security Impact

The configuration source and startup mechanism are not fully understood.

This creates an auditability and configuration-provenance gap. It is not evidence that the daemon is using an unsafe configuration or that configuration validation is bypassed.

## Recommendations

The firmware vendor should:

- Document the daemon's configuration-generation process.
- Ensure configuration files have restrictive permissions.
- Make startup dependencies and configuration paths auditable.
- Avoid relying on undocumented temporary configuration files.

## Limitations

- No configuration files were modified.
- No daemon restart was performed.
- No configuration injection or manipulation was attempted.
- The file could be generated dynamically or supplied through another mechanism.

## Conclusion

The daemon references `/tmp/wscd_config`, but that file was not present during inspection. Its configuration provenance remains unresolved.
