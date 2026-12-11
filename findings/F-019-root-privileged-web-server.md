# F-019: Root-Privileged Web Administration Service

## Overview

| Field              | Details                              |
|--------------------|--------------------------------------|
| Finding ID         | F-019                                |
| Affected Component | Boa Web Server                       |
| Device             | HSGQ-X200DWU                         |
| Firmware           | V2.0.0R01-6527                       |
| Severity           | Medium (Preliminary Hardening Assessment) |
| Status             | Observed                             |

## Description

The router's web administration interface is served by the Boa web server. Process inspection shows that Boa runs with root privileges.

## Evidence

### Process Information

```text
2383 root     29064 S <  /bin/boa
```

### Executable Metadata

```text
-rwxrwxr-x    1 root     0           866880 May 27  2026 /bin/boa
```

### Listening Sockets

```text
tcp   0   0 :::80    :::*   LISTEN   2383/boa
tcp   0   0 :::443   :::*   LISTEN   2383/boa
```

### Process Security Information

```text
Name:    boa
Uid:     0   0   0   0
Gid:     0   0   0   0
CapEff:  0000003fffffffff
```

## Security Impact

Running a network-facing administration service as root increases the potential impact of a successful compromise.

A vulnerability in the web server or its application could potentially affect the router with the privileges held by the process.

This observation does not establish that Boa contains an exploitable vulnerability.

## Recommendations

The firmware vendor should:

- Run the web service under a dedicated unprivileged account where feasible.
- Drop unnecessary Linux capabilities.
- Separate privileged system operations from web request handling.
- Apply process isolation and other available security controls.
- Restrict administration access to trusted management interfaces.

## Limitations

- No exploitation was attempted.
- No WAN-side accessibility was established.
- Ports `80` and `443` were observed listening, but this alone does not prove public Internet exposure.

## Conclusion

Boa runs as root with a broad effective capability set. This is an observed privilege-separation hardening concern.
