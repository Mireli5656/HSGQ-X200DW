# F-012: SSH Cryptographic Algorithm Inventory

## Overview

| Field        | Details                                          |
|--------------|--------------------------------------------------|
| Finding ID   | F-012                                            |
| Device Model | HSGQ-X200DWU                                     |
| Firmware     | V2.0.0R01-6527                                   |
| SSH Server   | Dropbear 2019.78                                 |
| Port         | TCP/22                                           |
| Status       | Informational — Cryptographic Hardening Recommended |

## Method

```sh
nmap -p22 --script=ssh2-enum-algos 192.168.1.1
```

## Observed Algorithms

| Category     | Algorithms |
|--------------|------------|
| Key Exchange | `curve25519-sha256`, `curve25519-sha256@libssh.org`, `ecdh-sha2-nistp521`, `ecdh-sha2-nistp384`, `ecdh-sha2-nistp256`, `diffie-hellman-group14-sha256`, `diffie-hellman-group14-sha1`, `kexguess2@matt.ucc.asn.au` |
| Host Key     | `ssh-rsa` |
| Encryption   | `aes128-ctr`, `aes256-ctr`, `aes128-cbc`, `aes256-cbc`, `3des-ctr`, `3des-cbc` |
| MAC          | `hmac-sha1-96`, `hmac-sha1`, `hmac-sha2-256` |
| Compression  | `none` |

> [!NOTE]
> `kexguess2@matt.ucc.asn.au` is a Dropbear protocol extension, not a key exchange algorithm.

## Security Observations

The server offers modern algorithms alongside legacy options:

- `diffie-hellman-group14-sha1`
- `ssh-rsa` (SHA-1 signatures), the only host key algorithm advertised
- CBC encryption modes
- 3DES encryption modes
- HMAC-SHA1 variants

## Security Impact

Legacy cryptographic compatibility increases the attack surface and may permit weaker negotiation choices.

The scan does not establish that a weak algorithm was actually negotiated or that the SSH service is exploitable.

## Recommendations

- Review vendor firmware updates.
- Prefer modern key exchange and encryption algorithms.
- Disable legacy algorithms where supported by the vendor.
- Avoid changing embedded router SSH configuration manually.

## Limitations

> [!NOTE]
> This was a non-authenticated algorithm enumeration. No login attempts or configuration modifications were performed.
