### Raza Abbas Shah (`@AceOfH34rts`)

Cybersecurity student focused on **binary program analysis (`pwn`)**, **reverse engineering**, **allocator internals**, and **Linux systems security**.

```text
$ whoami
raza :: ctf pwn player & low-level systems student
arch   : x86-64 / Linux ELF
focus  : memory safety, ptmalloc2 internals, dynamic linking, ptrace & seccomp-bpf
```

---

### Featured Systems & Binary Security Projects

| Repository | Language | Overview | CI |
| :--- | :---: | :--- | :---: |
| **[utrace](https://github.com/AceOfH34rts/utrace)** | `C17` | Lightweight x86-64 `ptrace` crash triager, `/proc/<pid>/maps` register resolver, stack telescope, De Bruijn offset engine & syscall inspector | [![CI](https://github.com/AceOfH34rts/utrace/actions/workflows/ci.yml/badge.svg)](https://github.com/AceOfH34rts/utrace/actions/workflows/ci.yml) |
| **[heaplens](https://github.com/AceOfH34rts/heaplens)** | `C17` | Clean-room `ptmalloc2`-inspired dynamic allocator modeling `tcache`, `glibc >= 2.32` Safe-Linking (`PROTECT_PTR`), `tcache->key` checks & coalescing with ASCII visualizations | [![CI](https://github.com/AceOfH34rts/heaplens/actions/workflows/ci.yml/badge.svg)](https://github.com/AceOfH34rts/heaplens/actions/workflows/ci.yml) |
| **[elfscout](https://github.com/AceOfH34rts/elfscout)** | `Python` | Zero-dependency ELF32/ELF64 binary security auditor evaluating `RELRO`, Stack Canaries, `NX`, `PIE`, `FORTIFY`, Intel CET (`IBT`/`SHSTK`) & symbol surfaces | [![CI](https://github.com/AceOfH34rts/elfscout/actions/workflows/ci.yml/badge.svg)](https://github.com/AceOfH34rts/elfscout/actions/workflows/ci.yml) |
| **[binary-security-labs](https://github.com/AceOfH34rts/binary-security-labs)** | `C17` | Reproducible x86-64 Linux internals labs: System V ABI & `%fs:0x28` TLS canaries, `Partial` vs `Full RELRO` page boundaries, live `glibc` heap introspection & `seccomp-BPF` | [![CI](https://github.com/AceOfH34rts/binary-security-labs/actions/workflows/ci.yml/badge.svg)](https://github.com/AceOfH34rts/binary-security-labs/actions/workflows/ci.yml) |

---

### Core Stack & Tooling

- **Languages:** `C` (C17), `Python`, `x86-64 Assembly`, `Bash`, `GNU Make`
- **Binary Analysis & Debugging:** `GDB` + `pwndbg`, `Ghidra`, `radare2`, `pwntools`, `patchelf`, `seccomp-tools`, `ROPgadget`
- **Research Interests:** Userland allocator state machines (`ptmalloc2`), ELF loader & relocation hardening (`RELRO`, Intel CET), syscall sandboxing (`seccomp-BPF`), and automated crash triage
