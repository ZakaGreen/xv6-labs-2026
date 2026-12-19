[English](README.md) · [Slovenčina](README.sk.md) · [Русский](README.ru.md)

# xv6 — learning what happens underneath

My operating-systems lab work at **FEI STU**, based on the **xv6 RISC-V teaching operating system**.

Pointers and structures in C became much easier for me to understand once I studied how memory works. These labs let me explore related ideas inside a small operating system: processes, system calls, virtual memory, locks and file systems.

I work on most labs on [GitLab](https://gitlab.com/ilushkalubotin/xv6-xliubotin-2026) and manually copy the branches to GitHub. I published my local work on `cow` directly to GitHub.

## Find a lab

Each of the eight labs has its own branch. Select a branch below to see its code and commit history.

| Branch | Area |
| --- | --- |
| [util](https://github.com/ZakaGreen/xv6-labs-2026/tree/util) | User-space utilities, processes and pipes. |
| [syscall](https://github.com/ZakaGreen/xv6-labs-2026/tree/syscall) | System-call exercises, including interposition and sandbox-related tasks. |
| [pgtbl](https://github.com/ZakaGreen/xv6-labs-2026/tree/pgtbl) | Page-table and process-memory exercises. |
| [traps](https://github.com/ZakaGreen/xv6-labs-2026/tree/traps) | Kernel backtraces, `sigalarm` and `sigreturn`. |
| [cow](https://github.com/ZakaGreen/xv6-labs-2026/tree/cow) | **In progress.** Copy-on-write for `fork`: sharing physical pages and tracking references to them. |
| [lock](https://github.com/ZakaGreen/xv6-labs-2026/tree/lock) | **In progress.** Per-CPU lists of free pages and a reader–writer spinlock. |
| [fs](https://github.com/ZakaGreen/xv6-labs-2026/tree/fs) | Large files with doubly indirect blocks and symbolic links. |
| [mmap](https://github.com/ZakaGreen/xv6-labs-2026/tree/mmap) | Mapping files into memory with `mmap` and `munmap`, and loading pages on demand. |

The `main` branch contains this guide and the code from `util`. The lab branches keep their original commits.

## Explore locally

```bash
git clone https://github.com/ZakaGreen/xv6-labs-2026.git
cd xv6-labs-2026
git switch util
make qemu
```

Building requires a suitable RISC-V toolchain and QEMU with RISC-V support. See the original [upstream README](README) for the toolchain references. Follow the relevant assignment when selecting a lab branch or running its checks. Lab builds and grading were not rerun as part of this portfolio import.

## Where the code comes from

xv6 itself is the work of its upstream authors at MIT and its contributors. My contribution is the FEI STU coursework recorded in the student commits.

The original [LICENSE](LICENSE), upstream README and history are preserved.

[Back to my profile](https://github.com/ZakaGreen)
