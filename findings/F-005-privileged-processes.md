# F-005: Privileged System Processes

## Overview

| Field      | Details          |
|------------|------------------|
| Finding ID | F-005            |
| Component  | System Processes |
| Device     | HSGQ-X200DWU     |
| Firmware   | V2.0.0R01-6527   |
| Severity   | Undetermined     |
| Status     | Observed         |

## Description

During read-only system inspection, several system services were observed running with root privileges.

The inspection included the Boa web server and other firmware management components.

## Evidence

The following process information was observed:

| Component  | Observation                        |
|------------|------------------------------------|
| Boa        | Running with UID `0`               |
| TR-069/CWMP | Management process present        |
| TR-142     | Management-related process present |
| OMCI       | Management process present         |

The presence of a process does not establish that it exposes a remotely accessible interface.

## Security Considerations

Running services with root privileges increases the potential impact of a vulnerability affecting those services.

However, privileged execution may be required by certain embedded-router operations.

## Impact

Potentially increased system-wide impact if a privileged service contains an exploitable security flaw.

> [!NOTE]
> No unauthorized access or code execution has been demonstrated.

## Recommendations

- Review service privilege requirements.
- Apply least-privilege principles.
- Restrict management interfaces to trusted networks.
- Keep firmware components updated.
- Review vendor security documentation.

## Conclusion

Multiple management-related processes were observed. Their privilege requirements and security boundaries require further assessment.

## Disclaimer

This finding is based on read-only inspection of an authorized device. No service disruption or exploitation was performed.
