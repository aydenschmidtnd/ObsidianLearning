# Debugging Thread

**Continuous — all phases · ~1 hr/week** · [[Study Plan]]

Not a phase. A habit that runs from Phase 1 to the end.

## Why this is its own note

[[Data Structures and Algorithms]] ranks this *above* the data structures the note is nominally about:

> *"While those are important, there are some other items that are probably just as or more important. How to debug and break a problem down. Identify if it is HW or FW problem. Debugging techniques (ring buffers, UARTs, persistent logs, GPIO pin levels, FW faults, data structure dumps). Usage and problems with DMAs... How to read HW documentation and write code to it."*

Debugging doesn't fit in a phase because it isn't a topic — it's the thing every phase is secretly teaching. So it gets tracked separately and practiced deliberately.

## The core skill

**Deciding whether a problem is hardware or firmware, quickly.**

This is the division of labor question that defines embedded work, and getting it wrong wastes days — arguing with a EE about firmware when a solder joint is cold, or rewriting a driver when the sensor is dead. An EE background is a real advantage here; the instinct for "is the signal even there" is already trained.

Build the habit of forming that hypothesis *first*, before touching code.

## Technique inventory

Work through these as the phases provide occasions. Each gets used at least once for real.

### Instrumentation

- [ ] **GPIO toggling** — the oscilloscope-visible `printf`. Timing measurement with near-zero overhead.
- [ ] **UART logging** — and understanding exactly how much timing it distorts
- [ ] **Ring-buffer logging** — capture without blocking; dump on fault
- [ ] **Persistent logs** — surviving a reset, which is how you debug a crash you can't reproduce attached
- [ ] **Data structure dumps** — formatted, readable, on demand
- [ ] **Fault handlers that talk** — stacked register dump, faulting address, a stack trace if reachable

### Tools

- [ ] **GDB properly** — watchpoints, conditional breakpoints, scripting, examining raw memory
- [ ] Breakpoint vs watchpoint, and when each is the right instrument
- [ ] **Logic analyzer** — protocol decoders, triggering on a condition
- [ ] **Oscilloscope** — for the analog reality a logic analyzer hides: ringing, slow edges, brownouts
- [ ] **In-circuit debuggers** — SWD, JTAG, and what each pin does
- [ ] Non-intrusive tracing: ITM, SWO, ETM

### Method

- [ ] Binary search on a bug: bisect the code, bisect the git history, bisect the hardware
- [ ] Minimal reproduction — shrink it before explaining it
- [ ] Reading a HardFault: from stacked registers back to the offending line
- [ ] Heisenbugs: when adding a `printf` moves the bug, that *is* the diagnostic
- [ ] Knowing when to stop and read the errata

### The hard ones

- [ ] **DMA bugs** — coherency, half-transfer races, the transfer that overran the buffer
- [ ] **Race conditions** — reproducing on purpose, which is most of the work
- [ ] **Stack overflow** — detecting it before it silently corrupts adjacent memory
- [ ] **Memory corruption** — canaries, guard regions, poisoning freed memory
- [ ] **Board bring-up** — from [[Interview questions]] #7: what the process is, in what order, on a board that has never run code

## Practice

**Keep a bug journal.** One entry per nontrivial bug, at work or in the study projects:

```
Symptom:
First hypothesis:
Was it right:
What actually found it:
What would have found it faster:
```

The last line is the one that compounds. After a year of entries, patterns show up that no book teaches — and the entries themselves become the most personally relevant study material in this whole plan.

## Self-check

From [[Interview questions]]: #4 (interrupt latency and measuring it), #6 (breakpoint vs watchpoint), #7 (board bring-up), #8 (a real logic analyzer scenario).

From [[Interview questions 2]]: #16 (ARM hardware debug protocols), #27 (the full test-equipment sweep — logic probe, multimeter, scope, logic analyzer, function generator, spectrum analyzer), #76 (in-circuit debuggers and programmers).

Question #8 in [[Interview questions]] — *"Explain a scenario where you have used a logic analyzer"* — is worth revisiting each phase. The answer should get better every time.
