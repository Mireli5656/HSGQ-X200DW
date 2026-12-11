# F-020: TLS Private Key File Permissions

## Overview

| Field         | Details                                   |
|---------------|-------------------------------------------|
| Finding ID    | F-020                                     |
| Affected File | `/etc/ssl_key.pem`                        |
| Device        | HSGQ-X200DWU                              |
| Firmware      | V2.0.0R01-6527                            |
| Severity      | Medium (Preliminary Hardening Assessment) |
| Status        | Observed                                  |

## Description

The router's TLS private key file has filesystem permissions that grant read access to the owner, group and other users.

## Evidence

File metadata:

```text
-rwxrwxr-x    1 root     0             1675 May 27  2026 /etc/ssl_key.pem
-rwxrwxr-x    1 root     0             1456 May 27  2026 /etc/ssl_cert.pem
```

The private key file uses permission mode `775`.

| File               | Owner                | Group                | Others        |
|--------------------|----------------------|----------------------|---------------|
| `/etc/ssl_key.pem` | Read, write, execute | Read, write, execute | Read, execute |

## Security Impact

The private key file is more permissive than recommended.

If an untrusted local account or process can access the filesystem, it may be able to read the TLS private key.

Potential consequences include unauthorized use of the key and reduced confidence in the confidentiality of TLS communications.

The actual impact depends on local account access, process isolation and how the key is used.

## Recommendations

The firmware vendor should:

- Restrict private key access to the minimum required account.
- Use restrictive permissions such as `600` where appropriate.
- Avoid granting execute permissions to private key files.
- Review ownership and access controls for TLS materials.

## Limitations

- The private key contents were not inspected or disclosed.
- No key extraction or cryptographic attack was performed.
- No evidence establishes that an unauthorized user has accessed the key.
- The root filesystem is mounted read-only (SquashFS), so the write bits cannot be used to modify the file in place.
- It has not been verified whether this key is shared across devices or used by the HTTPS service.

## Conclusion

The TLS private key has overly permissive filesystem permissions. This is an observed security-hardening concern, not proof of key compromise.
