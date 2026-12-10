# F-001: Boa Web Server Runs with Root Privileges

## Overview

| Field      | Details        |
|------------|----------------|
| Finding ID | F-001          |
| Component  | Boa Web Server |
| Device     | HSGQ-X200DWU   |
| Firmware   | V2.0.0R01-6527 |
| Severity   | Undetermined   |
| Status     | Observed       |

## Description

During read-only firmware inspection, the Boa web server process was observed running with UID `0` (root).

The executable was also found to be owned by `root`.

## Evidence

Observed process information:

```text
Process:        boa
PID:            2538 (at the time of inspection)
Effective UID:  0
Executable:     /bin/boa
File owner:     root
```

## Security Considerations

Running a network-facing web server with root privileges increases the potential impact of a web-server security flaw.

However, root execution alone does not establish a vulnerability. Further assessment would require verification of the server's security boundaries and configuration.

## Impact

Potentially increased impact if an independent vulnerability allows execution within the Boa process.

> [!NOTE]
> No unauthorized access or code execution has been demonstrated.

## Recommendations

- Run the web server with a dedicated unprivileged account where supported.
- Apply least-privilege principles.
- Restrict access to management interfaces.
- Keep firmware and web-server components updated.

## Conclusion

Root-level execution of the Boa process was observed. This is a security-hardening concern, not a confirmed exploitable vulnerability.

## Disclaimer

This observation was collected through read-only inspection of an authorized device.
