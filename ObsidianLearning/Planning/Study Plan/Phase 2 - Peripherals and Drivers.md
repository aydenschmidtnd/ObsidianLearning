# Phase 2 — Peripherals and Drivers

**Weeks 10–17 · ~96 hrs** · [[Study Plan]]

Phase 1 was the CPU. This phase is everything bolted to it.

## The question this phase answers

*How do I make hardware do what the datasheet says it does, and how do I know it worked?*

## Objectives

### Interrupts, properly

- [ ] Priorities, preemption, sub-priorities
- [ ] Masking — and the deadlocks that careless masking creates
- [ ] Latency: what determines it, how to measure it
- [ ] What is forbidden in an ISR, and the mechanical reason for each rule
- [ ] Sharing data with an ISR correctly — and why `volatile` alone is not enough

[[Data Structures and Algorithms]] on the stakes:

> *"interrupts including priorities, masking, etc. and in-built hardware like timers/counters - done right / used well they multiply the power of the micro massively, done wrong they explode and kill everyone."*

In a medical device that sentence is not hyperbole.

### Timers and counters

- [ ] Prescalers, compare/capture, PWM
- [ ] Input capture for measuring external signals
- [ ] Watchdogs — and what a watchdog reset should and shouldn't hide

### Serial protocols

- [ ] **UART** — framing, baud error, flow control, duplex modes
- [ ] **SPI** — modes, CPOL/CPHA, chip-select discipline, daisy-chaining
- [ ] **I2C** — addressing, clock stretching, arbitration, the bus-lockup recovery dance
- [ ] **The tradeoff** — from [[Interview questions]]: *"If this sensor can be configured for either I2C or SPI, which would you choose, and why? Think about speed, IO pins required, board modifications."* Be able to argue it both ways.
- [ ] CAN conceptually — relevant wherever a device grows past one board

### DMA

- [ ] Transfer modes, circular mode, double buffering
- [ ] **Cache coherency** — the thing that bites on bigger parts, called out specifically in [[Data Structures and Algorithms]]
- [ ] Alignment and burst constraints
- [ ] Failure modes: half-transfer races, overruns, what happens when the CPU touches the buffer mid-transfer

### Buffers and math

- [ ] **Circular buffers** — write one from scratch, lock-free single-producer/single-consumer
- [ ] Why a power-of-two size is faster, and when that actually matters
- [ ] Double buffering, zero-copy, pre-allocation
- [ ] **Fixed-point math** — representation, conversion both ways, overflow behavior, when it beats an FPU
- [ ] **Bit twiddling** — masks, set/clear/toggle/test, CLZ, round-up-to-power-of-2, branchless max

[[Data Structures and Algorithms]] is blunt about why fixed-point is on this list:

> *"N00bs use slow emulated floating-point math, where as experience embedded developers use fixed point math it situations that demand faster algorithms."*

### Integrity

- [ ] **CRC** — how it works, common polynomials, and the endianness/reflection traps that make two "CRC32" implementations disagree
- [ ] ECC conceptually
- [ ] Flash and EEPROM write concerns: endurance, page erase, write-during-power-loss

## Approach

One driver per sprint, each with a logic-analyzer capture committed to the repo as evidence. **Reading the datasheet is the exercise** — resist the urge to find someone else's driver first. Struggling with a reference manual for two hours is the skill being trained; copying a working driver skips it entirely.

## Deliverable

**A driver library written from the reference manual:**

1. UART with DMA RX into a lock-free ring buffer, behind a clean API
2. SPI driver plus a real sensor talking over it
3. I2C driver plus a real sensor, including bus-recovery handling
4. A fixed-point math module with tests

Repo includes captures showing each bus actually working. This is also where the [[Debugging Thread]] starts in earnest.

## Self-check

From [[Interview questions 2]]: #2 (ISR rules), #4 (UART/SPI/I2C + test equipment), #5 (DMA issues), #8 (CLZ), #12 (fixed-point), #13 (pull-up/pull-down), #14 (zero copy), #22 (multiply without multiply), #46 (CRC pitfalls), #55 (round up to power of 2), #56 (SD card protocols), #57 (EEPROM/flash writes), #58 (NOR vs NAND flash), #73 (I2S), #74 (CAN/LIN/FlexRay), #81 (circular buffer sizing).

From [[Interview questions]]: SPI, DMA, "how to collect data in parallel and in sync", "what to remember when writing an ISR", minimizing MCU power consumption.

## Exit check

- [ ] Wrote every driver from the reference manual, not from an example
- [ ] Can explain each bus's waveform on a capture, pointing at individual bits
- [ ] Ring buffer is genuinely safe against the ISR — and I can explain *why*
- [ ] Self-check questions answered cold
