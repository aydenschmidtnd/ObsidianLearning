# Phase 5 — Embedded Linux and Systems

**Weeks 34–45 · ~144 hrs** · [[Study Plan]]

The longest phase, and the most negotiable one. See "Is this phase for me?" below before committing twelve weeks.

## The question this phase answers

*What changes when the target has an MMU, an OS, and a network stack?*

## Is this phase for me?

[[Things to Research (embedded)]] makes the case for it strongly:

> *"Embedded Linux, unless you really don't want to do that kind of work. Over half of my career was embedded Linux."*

That is real advice from someone whose career it shaped. But it's also the single biggest time investment in this plan, and it's the one phase that may have nothing to do with current work.

**Decide at the Phase 4 review, not now.** Three honest options:

1. **Do it in full** — if the product roadmap includes a Linux-class device, or if broadening beyond MCU work is the goal
2. **Compress to ~6 weeks** — Linux systems programming and networking only, skipping the distro-building material
3. **Move to [[Electives]]** — if MCU work is the trajectory, that time buys a lot more depth in Phases 3 and 4

Option 2 is the reasonable default. Networking and Linux fundamentals pay off even in pure MCU work; Yocto does not.

## Objectives

### Linux systems programming

- [ ] Processes, threads, fork/exec, signals
- [ ] File descriptors, `select`/`poll`/`epoll`
- [ ] Memory: virtual memory, `mmap`, paging — the MMU concepts absent from MCU work
- [ ] IPC: pipes, shared memory, message queues
- [ ] `/proc`, `/sys`, and how userspace actually reaches hardware
- [ ] Character device drivers, conceptually — the kernel/userspace boundary

### Networking, hands-on

[[Things to Research (embedded)]] is specific about the approach:

> *"Systems programming on Linux, including implementation of some toy protocols on both TCP and UDP. Make sure you really know the TCP/IP stack, including ethernet and ARP. Learn about wireshark."*

- [ ] Sockets: TCP and UDP, written from scratch
- [ ] **Implement toy protocols over both** — the exercise that makes the difference concrete
- [ ] The stack end to end: Ethernet framing, ARP, IP, TCP/UDP
- [ ] **Wireshark** — capture and read my own traffic, byte by byte
- [ ] **Buffer overruns** — the class of bug the note singles out. Write a vulnerable program, exploit it, then fix it. Understanding this from the attacker's side is what makes the defense stick.

### System services

- [ ] **systemd** — unit files, dependencies, targets
- [ ] **journald** — structured logging and reading it
- [ ] From [[Things to Research (embedded)]]: *"Create services that automatically start at boot-time, and that will automatically restart if you kill them."* Do exactly that.

### Build and distribution

- [ ] Cross-compilation, sysroots, toolchain files
- [ ] **Linux From Scratch** — the note recommends it as the precursor to Yocto, and explicitly says *"I wouldn't suggest getting into Yocto right yet"*
- [ ] Yocto only afterward, and only if actually needed
- [ ] Filesystems: ext4, FAT, journaling, and what wears out flash

### C++

- [ ] Modern C++ for embedded: RAII, references, `constexpr`, templates used sparingly
- [ ] What to avoid on constrained targets: exceptions, RTTI, unpredictable allocation
- [ ] From [[Things to Research (embedded)]]: *"try to do half of your work in C++, particularly for embedded Linux stuff"*

## Deliverable

**A working Linux-side system:**

1. A daemon that starts at boot via systemd, logs to journald, and restarts when killed
2. A toy protocol implemented over both TCP and UDP, with Wireshark captures explaining the difference
3. A cross-compiled C++ host tool that talks to the MCU project from Phase 2 over serial
4. Linux From Scratch completed at least once, written up

Item 3 is the one that ties the plan together — the MCU work and the Linux work become one system.

## The IoT sidequest

[[Things to Research (embedded)]] suggests it as a security forcing-function:

> *"Create a free AWS account and write a simple IOT app... Using AWS will also force you into the world of security and certificates, if you haven't been there yet."*

Worth a week if certificates and TLS are unfamiliar territory. Skip if they aren't.

## Self-check

From [[Interview questions 2]]: #42 (host OSes used).

Most of this phase is not covered by the question banks — they're MCU-focused. The deliverables *are* the assessment here.

## Exit check

- [ ] Service survives a kill and a reboot
- [ ] Can read a Wireshark capture of my own protocol and explain every field
- [ ] Wrote and then fixed a buffer overrun, and can explain the mechanism
- [ ] Host tool talks to the MCU reliably
