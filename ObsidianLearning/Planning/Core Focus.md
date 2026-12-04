# Core Focus

> [!summary] The 80/20 of embedded skill
> For bare-metal / RTOS firmware on medical devices (mechanical ventilation), **9 topics, 4 habits and 1 project** deliver most of the skill gain.
> Everything else is **just-in-time** — learn it when a project or the job asks for it.

---

## The vital 20% — topics

| # | Topic | Why it's high-leverage | Folder |
|---|---|---|---|
| 1 | **C at the machine level** — pointers, `volatile`, integer promotion, bit manipulation, struct layout & alignment, fixed-point | Every line touches it; most "mystery" bugs are C semantics | `01 Software Engineering/C Programming` |
| 2 | **The MCU from reset** — memory map, startup code, linker script, registers, navigating the reference manual | The jump from copying HAL examples to *understanding the chip* | `02 Embedded Systems/Boot & Memory` · `MCU Cores & Assembly` |
| 3 | **Interrupts & concurrency** — ISRs, priorities, shared data, race conditions, critical sections → RTOS tasks, queues, mutexes, priority inversion | Where most hard firmware bugs live | `02 Embedded Systems/Interrupts & Exceptions` · `RTOS & Concurrency` |
| 4 | **Debugging with instruments** — debugger stepping, HardFault decoding, scope, logic analyzer | Multiplies your speed at everything else | `02 Embedded Systems/Debugging` |
| 5 | **Core peripherals & DMA** — GPIO, timers, UART, SPI, I2C, ADC, DMA, ring buffers | These cover most drivers you'll ever write | `02 Embedded Systems/Peripherals & Drivers` |
| 6 | **State machines & event-driven design** | Ventilator modes, alarms and fault handling *are* state machines | `01 Software Engineering/Software Architecture & Design` |
| 7 | **Defensive design** — watchdogs, safe states, CRCs, asserts, checking every input | What separates medical firmware from hobby firmware | `02 Embedded Systems/Fault Handling & Reliability` |
| 8 | **Domain basics** — PID + simple filtering; pressure, flow, volume, compliance | Makes requirements make sense; lets you talk to clinical & systems engineers | `06 Control Systems` · `04 Medical Devices/Respiratory Physiology` |
| 9 | **IEC 62304 & ISO 14971 at working level** — safety classes, traceability, risk controls | Enough to work inside the process, not to become a regulatory expert | `04 Medical Devices/Regulations & Standards` · `Risk Management` |

---

## The 80% — learn just-in-time

> [!note] Not unimportant — just a lower return per hour right now.

Embedded Linux · deep C++ / Python · SQL · TCP/IP · deep cryptography · PCB design · deep analog · EMC · DSP beyond basic filters · advanced data structures & algorithms (ring buffer, queue and linked list are enough for now)

---

## The 20% of methods

- [ ] **One real project on a real board, at register level.** The strongest signal from working engineers.
- [ ] **Debugger or scope open every session.** Watch it run — don't just read the code.
- [ ] **Get feedback.** Ask for code reviews at work and review others' code. Experience without feedback barely improves skill.
- [ ] **5-minute daily work log** → weekly: turn it into topic notes + a few Anki cards.

---

## The one project — mini ventilator-style controller

A Cortex-M board with a small fan standing in for the blower. Build it in stages:

| Stage | Build | Vital topics covered |
|---|---|---|
| 1 | Read a pressure sensor over ADC or I2C, using DMA | 1 · 2 · 5 |
| 2 | Run a PID loop at a fixed rate (timer interrupt, later an RTOS task) driving the fan with PWM | 3 · 8 |
| 3 | Operating modes and alarms as a state machine | 6 |
| 4 | Watchdog, safe state, event log in flash | 7 |
| 5 | Debug it throughout with the debugger and a logic analyzer | 4 |
| 6 | Write a mini requirements → test trace for it | 9 |

- [ ] Stage 1 — sensor + DMA
- [ ] Stage 2 — PID + PWM
- [ ] Stage 3 — state machine
- [ ] Stage 4 — watchdog, safe state, logging
- [ ] Stage 5 — instrumented debugging
- [ ] Stage 6 — requirements → test trace

---

## Why this list

Drawn from research across 50+ sources on how working embedded and electrical engineers improve:

- **Real projects** and job problems drive learning — theory alone doesn't ([Ganssle](https://www.ganssle.com/startinges.htm)).
- **Going down a level** — registers, disassembly, datasheets and app notes — is what experts share ([Hymel](https://shawnhymel.com/3100/10-things-i-wish-i-knew-before-learning-embedded-systems/)).
- **Debugging with real tools** is where understanding clicks.
- **Feedback** — reviews and mentors — is what turns experience into skill; reviews should catch about half your defects ([Koopman](https://betterembsw.blogspot.com/2011/01/peer-reviews-and-5050-rule.html)).
- **Self-testing and spacing** are the best-supported study techniques ([Dunlosky et al.](https://www.aft.org/ae/fall2013/dunlosky)).

See also [[How I Learn]].
