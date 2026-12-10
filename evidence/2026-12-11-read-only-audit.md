# Read-Only System Audit — 2026-12-11

## Device

| Property     | Value          |
|--------------|----------------|
| Model        | HSGQ-X200DWU   |
| Firmware     | V2.0.0R01-6527 |
| Kernel       | Linux 4.4.140  |
| Architecture | MIPS           |
| BusyBox      | 1.22.1         |

## 1. Process Inspection

The BusyBox `ps` implementation does not support the `aux` or `-ef` options.

Process information was inspected through `/proc/*/status`. The observed `Uid` fields contained four zero values for the listed processes.

Notable user-space processes included:

- `boa`
- `inetd`
- `telnetd`
- `dnsmasq`
- `udhcpd`
- `mini_upnpd`
- `wscd`
- `cwmpClient`
- `tr142_app`
- `omci_app`
- `lanNetInfo`

Kernel threads also appeared with UID `0`, which is expected.

**Assessment:** Multiple user-space services run with root privileges. This is a hardening concern, not proof of an exploitable vulnerability.

## 2. Listening Network Services

### TCP

| Address   | Port    | Process   |
|-----------|---------|-----------|
| `0.0.0.0` | `52881` | `wscd`    |
| `0.0.0.0` | `53`    | `dnsmasq` |
| `::`      | `80`    | `boa`     |
| `::`      | `443`   | `boa`     |
| `::`      | `53`    | `dnsmasq` |
| `::`      | `21`    | `inetd`   |
| `::`      | `22`    | `inetd`   |
| `::`      | `23`    | `inetd`   |

### UDP

| Address       | Port    | Process      |
|---------------|---------|--------------|
| `0.0.0.0`     | `53`    | `dnsmasq`    |
| `0.0.0.0`     | `67`    | `udhcpd`     |
| `0.0.0.0`     | `1900`  | `mini_upnpd` |
| `192.168.1.1` | `56831` | `mini_upnpd` |
| `::`          | `53`    | `dnsmasq`    |
| `::`          | `69`    | `inetd`      |

**Assessment:** Process-to-port associations were confirmed for all listed TCP and UDP entries.

Wildcard listeners do not independently prove public Internet accessibility. Firewall behavior and IPv6 dual-stack configuration have not been fully verified.

## 3. Firewall Inspection

The following `mangle`-table rule was observed:

| Property            | Value                       |
|---------------------|-----------------------------|
| Chain               | `PREROUTING` → `aclblock`   |
| Protocol            | TCP                         |
| Destination port    | `80`                        |
| Interface condition | `!br+`                      |
| Packet mark         | `0x400000`                  |

A corresponding mark-based `ACCEPT` condition exists in the filter-table `aclblock` chain.

Observed counters:

| Rule                   | Packets | Bytes |
|------------------------|---------|-------|
| TCP/80 MARK rule       | 0       | 0     |
| Mark-based ACCEPT rule | 0       | 0     |

**Assessment:** The rules are configured, but the observed counters do not demonstrate that matching traffic passed through them. No firewall bypass has been established.

## 4. Raw Socket Observation

A raw socket entry associated with `omci_app` was observed using IP protocol number `255`.

This is not a TCP or UDP port. Its presence alone does not demonstrate a security vulnerability.

## 5. Filesystem and Flash Layout

Observed mount configuration:

| Mount point   | Filesystem | Mode       |
|---------------|------------|------------|
| `/`           | SquashFS   | Read-only  |
| `/var`        | RAMFS      | Read/write |
| `/var/config` | UBIFS      | Read/write |

The MTD partition table contained entries named `boot`, `env`, `env2`, `static_conf`, `ubi_device`, `ubi_Config`, `ubi_k0`, `ubi_r0`, `ubi_k1` and `ubi_r1`.


## 6. Sensitive Data Handling

Authentication hashes, passwords, subscriber identifiers, device identifiers and private configuration values are intentionally excluded.

> [!WARNING]
> Raw `/etc/passwd` output and authentication files must not be committed to this repository.

## 7. Overall Assessment

This snapshot provides additional evidence for findings **F-005**, **F-006** and **F-008**.

It does not establish remote exploitability, public exposure or successful privilege escalation.

All observations were collected through read-only inspection of an authorized device.
