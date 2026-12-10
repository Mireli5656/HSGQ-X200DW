# F-004: Unusual UID 0 Account Configuration

## Overview

| Field      | Details             |
|------------|---------------------|
| Finding ID | F-004               |
| Component  | Linux User Accounts |
| Device     | HSGQ-X200DWU        |
| Firmware   | V2.0.0R01-6527      |
| Severity   | Undetermined        |
| Status     | Observed            |

## Description

During read-only inspection of the system account database, multiple accounts were observed with UID `0`.

The accounts included:

- `root`
- `telecomadmin`
- `admintelecom`

## Security Considerations

On Linux systems, UID `0` represents the superuser identity.

Additional accounts assigned UID `0` may have root-equivalent privileges when used for processes or authenticated sessions.

The presence of these entries does not establish that each account can log in or obtain an interactive shell.

## Impact

Potentially broader administrative access than necessary, depending on account authentication and login restrictions.

> [!NOTE]
> No unauthorized login or privilege escalation has been demonstrated.

## Recommendations

- Review why multiple accounts use UID `0`.
- Apply unique, least-privilege user identities.
- Disable unnecessary administrative accounts through vendor-supported configuration.
- Review authentication and shell restrictions.

## Conclusion

Multiple UID `0` account entries were observed. Their necessity and effective access restrictions require further verification.

## Disclaimer

This finding is based on read-only inspection of an authorized device. Password hashes and authentication secrets are intentionally excluded.
