# Electives

**Parked, not abandoned** · [[Study Plan]]

Topics from [[Subjects]] deliberately cut from the core track, with the reason and the trigger that would pull them back in.

The point of this note is to make the cuts *decisions* rather than drift. Each of these is genuinely worth knowing; none is what's limiting me right now.

---

## Already covered by the EE degree

**Electromagnetics** — Maxwell's equations, right-hand rules, Biot-Savart, transmission lines, matching networks.

**Analog and components** — Ohm's law, logic voltages and families, AC/DC, A/D and D/A, op-amps, comparators, pull-ups.

**Lab equipment fundamentals** — multimeter, function generator, spectrum analyzer.

**ESD, lockout-tagout, shop practice.**

> **Trigger to revisit:** high-speed digital design work, or signal-integrity problems that firmware can't explain. Transmission-line effects become firmware's problem sooner than expected at high clock rates.

---

## Hardware skills — real, but not the bottleneck

**PCB design** — schematic capture, layout, parts procurement, Gerbers.

**Soldering** — THT and SMT.

**RF theory and design.**

[[Things to Research (embedded)]] recommends Robert Feranec and Eric Bogatin on YouTube, and suggests eventually designing and bringing up an MCU board from scratch.

> **Trigger:** designing a personal project board, or wanting to do board bring-up end to end. This is the *most likely* elective to get promoted — designing a board and writing firmware for it is a genuinely excellent Phase 3+ capstone.

---

## Digital Signal Processing

Sampling and Nyquist, DFT/FFT, Z-transform, FIR and IIR design, noise reduction, real-time processing.

Cut because it's a field, not a topic — doing it properly costs months, and nothing currently demands it. The EE background means the math won't be foreign when the time comes.

> **Trigger:** any project involving sensor filtering, audio, or waveform analysis. In medical devices this is *plausible* — signal conditioning on a physiological sensor would promote this fast. If that happens, DSP becomes a phase, not an elective.

---

## Heavy data structures and algorithms

Red-black trees, graphs, advanced hash tables, general algorithm study.

Cut on the direct advice of [[Data Structures and Algorithms]]:

> *"in Safety Critical Embedded Systems, there is not a lot of call for complex data structures or algorithms, its highly recommend to keep it as simple as possible."*

The same note lists what actually gets used across a career: circular and double buffers, semaphores and mutexes, binary and linear search, CRCs and hashes. All of that is already in [[Phase 2 - Peripherals and Drivers]] and [[Phase 4 - RTOS and Concurrency]].

The caveat from that note is worth keeping in view, though:

> *"you can't keep things that simple and maintainable without a thorough grounding in CS to be able to understand the pros and cons in any situation."*

So: know they exist, know the tradeoffs, don't grind LeetCode.

> **Trigger:** interview prep for a company that screens algorithmically, or a genuine performance problem that needs a better structure.

---

## Deferred within the core track

**Computer architecture depth** — superscalar, branch prediction, cache coherence protocols, GPU architecture, pipeline hazards.

Phases 1 and 2 cover what's needed at the MCU level. The deeper material matters on application processors.

> **Trigger:** moving to Cortex-A class parts, or [[Phase 5 - Embedded Linux and Systems]] going ahead in full.

**Filesystems in depth** — FAT/ext4 internals, journaling, wear leveling.

> **Trigger:** any project with onboard storage.

**Encryption and security** — AES, SHA, key storage, secure boot.

> **Trigger:** connected-device work, or the AWS IoT sidequest in Phase 5. Increasingly non-optional for medical devices — this one has a real chance of becoming mandatory rather than elective.

**Python OOP** — from [[Subjects]]. Useful for test harnesses and tooling; learn it opportunistically when a script needs it rather than as study.

---

## Review

Re-read this note at every phase boundary. The triggers are the point: an elective that's been triggered and ignored is just a gap with paperwork.
