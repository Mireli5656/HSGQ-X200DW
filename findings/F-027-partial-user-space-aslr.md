# F-027: Partial User-Space ASLR Configuration

## Overview

| Field              | Details                 |
|---------------------|--------------------------|
| Finding ID          | F-027                   |
| Affected Component  | Linux Kernel             |
| Device              | HSGQ-X200DWU             |
| Firmware            | V2.0.0R01-6527           |
| Kernel              | Linux 4.4.140            |
| Severity            | Low (Hardening Concern)  |
| Status              | Observed                 |

## Description

The router's kernel exposes the `randomize_va_space` setting with a value of `1`.

This indicates partial user-space Address Space Layout Randomization (ASLR).

## Evidence

```sh
cat /proc/sys/kernel/randomize_va_space
```

```text
1
```

Additional memory protection setting:

```sh
cat /proc/sys/vm/mmap_min_addr
```

```text
4096
```

Kernel configuration:

```text
CONFIG_ARCH_HAS_ELF_RANDOMIZE=y
```

## Security Impact

ASLR makes memory locations less predictable, helping reduce the reliability of certain memory-corruption attacks.

Linux ASLR level `1` enables partial user-space address randomization (stack, shared libraries, mmap base). Level `2` additionally randomizes the heap.

The observed value does not establish whether kernel address-space randomization is enabled.

## Recommendations

The firmware vendor should:

- Evaluate whether full user-space ASLR (`randomize_va_space=2`) is compatible with the firmware.
- Review kernel address-space randomization support separately.
- Preserve compatibility with the router's MIPS architecture and vendor components.

## Limitations

- No exploit testing was performed.
- `randomize_va_space=1` describes user-space ASLR behavior.
- `CONFIG_ARCH_HAS_ELF_RANDOMIZE=y` indicates architecture support, not that kernel ASLR is enabled.
- Kernel ASLR status remains undetermined.

## Conclusion

The router uses partial user-space ASLR. This is a hardening observation, not a confirmed vulnerability.
