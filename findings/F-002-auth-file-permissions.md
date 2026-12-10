# F-002: World-Readable Boa Authentication Files

## Overview

| Field      | Details        |
|------------|----------------|
| Finding ID | F-002          |
| Component  | Boa Web Server |
| Device     | HSGQ-X200DWU   |
| Firmware   | V2.0.0R01-6527 |
| Severity   | Undetermined   |
| Status     | Observed       |

## Description

During read-only inspection, two Boa-related authentication files were found with permissions set to `644`.

Files:

- `/var/boaSuper.passwd`
- `/var/boaUser.passwd`

## Evidence

Observed file metadata:

| Property   | Value  |
|------------|--------|
| Owner      | `root` |
| Permission | `644`  |
| Access     | Owner: read/write; Group: read; Others: read |

> [!NOTE]
> The file contents are intentionally excluded from this report.

## Security Considerations

The `644` permission allows local users to read these files.

If they contain reusable authentication secrets, this could create a local information-disclosure risk.

The actual contents, authentication mechanism and exploitability have not been independently verified.

## Impact

Potential exposure of authentication-related information to local users.

No credential disclosure or unauthorized access has been demonstrated.

## Recommendations

- Restrict authentication-file permissions.
- Use the minimum permissions required by the web server.
- Avoid storing plaintext credentials.
- Review how authentication data is stored and accessed.

## Conclusion

World-readable permissions were observed on two Boa-related authentication files. This is a potential security concern requiring further verification.

## Disclaimer

This finding is based on read-only inspection of an authorized device. No credentials or sensitive file contents are published.
