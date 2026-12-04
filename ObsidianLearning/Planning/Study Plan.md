# Embedded Mastery Study Plan

> **Goal:** become materially better at the firmware work in front of me, not to pass an interview.
> **Started:** 2026-09-20 · **Budget:** 10–15 hrs/week (planning at 12) · **Horizon:** ~40 weeks
> **Background:** EE degree, 1.5 years writing embedded software (medical devices).

---

## The bet this plan makes

Two claims from my own notes drive the whole structure.

From [[Things to Research (embedded)]]:

> *"Its much more important to truly understand how uCs work... how call frames are generated, how stacks work, learn assembly, know how registers are used, understand what is actually happening when an ISR triggers, what is an RTOS doing to manage contexts, how vector tables work... the language is just a tool at the end of the day, its the technology that really sets you apart."*

And from the same note, on safety-critical work specifically:

> *"The true art to embedded software lies in the architecture, lock-less operation, single requirement functions, high cohesion, high modularity, exceptional fault handling, impeccable naming conventions, bi-directional traceability."*

So: **machine internals first, architecture second, everything else is downstream.** Fancy algorithms are explicitly *not* the bottleneck in this domain.

## What I am deliberately skipping

An EE background already covers a chunk of the raw topic list, and pretending otherwise wastes months. Cut from the core track, moved to [[Electives]]:

- **Electromagnetics** — Maxwell, Biot-Savart, transmission lines, matching networks. Already have this.
- **PCB design, soldering, RF theory** — real skills, but not what is limiting me as a *firmware* engineer right now.
- **Ohm's law, logic families, AC/DC, ESD, A/D, op-amps, comparators** — the whole EE half of [[Interview questions 2]]. Free points.
- **DSP** — genuinely interesting, but elective until a project demands it.
- **Heavy DS&A** — [[Data Structures and Algorithms]] says it plainly: in safety-critical embedded, keep it simple. Circular buffers and linked lists earn their place in Phase 2; red-black trees do not.

Skipping these is the plan working, not the plan cheating. Revisit if a project pulls one back in.

## Target hardware

ARM Cortex-M (STM32) unless the day job puts a different part in front of me — **if it does, use that one.** Every hour spent on the chip I ship is worth two on a hobby chip. The plan is written to be MCU-agnostic; only the datasheet changes.

---

## Weekly rhythm

12 hours, split roughly:

| Block | Hours | What |
|---|---|---|
| Weekday sessions ×4 | 8 | 1h reading/theory + 1h hands-on, paired |
| Weekend block | 3.5 | Uninterrupted project work — the deep-focus slot |
| Recall | 0.5 | Spaced self-quiz from the phase's question set |

**The rule that matters:** never read a chapter without writing code against it the same session. Theory that never touched a debugger evaporates.

### Recall protocol

Each phase note ends with self-check questions pulled from [[Interview questions]] and [[Interview questions 2]]. These are *not* interview prep here — they are a cheap, honest test of whether the reading stuck.

- Answer out loud or in writing, from memory, before looking anything up.
- Anything I can't answer cleanly → it goes back into the current week.
- Re-quiz each phase's set at +1 week, +1 month, +3 months.

---

## Phases

| # | Phase | Weeks | Deliverable |
|---|---|---|---|
| 0 | [[Phase 0 - Baseline]] | 1 | Honest gap assessment + working toolchain |
| 1 | [[Phase 1 - C and the Machine]] | 2–9 | Bare-metal blinky with hand-written startup + linker script |
| 2 | [[Phase 2 - Peripherals and Drivers]] | 10–17 | Driver library: UART+DMA+ring buffer, SPI, I2C |
| 3 | [[Phase 3 - Architecture and Verification]] | 18–25 | Statechart-driven app, fully unit-tested, MISRA-clean |
| 4 | [[Phase 4 - RTOS and Concurrency]] | 26–33 | Multi-task app + measured context-switch time |
| 5 | [[Phase 5 - Embedded Linux and Systems]] | 34–45 | Linux service + toy protocol + C++ host tool |

Running the whole time: [[Debugging Thread]] — the skill [[Data Structures and Algorithms]] rates above data structures themselves.

Parked until wanted: [[Electives]]

---

## Books

From [[Books to read for embedded software and other resources]], sequenced against the phases:

| Book | Read during | Why then |
|---|---|---|
| **Making Embedded Systems** — Elecia White | Phase 0–1 | The approachable orientation text. Start here. |
| **Practical UML Statecharts in C/C++** — Miro Samek | Phase 3 | The centerpiece. His free MSP430 YouTube course pairs with Phase 1. |
| **Embedded Systems: World Class Designs** — Jack Ganssle | Phase 3–4 | Explicitly "after a couple projects under your belt." Phase 3 is that moment. |
| *Making Embedded Systems* reread | Phase 4 | Different book once the internals are real. |

Samek's YouTube course is worth starting in **Phase 1**, not Phase 3 — the early lessons are effectively a guided tour of exactly the MCU internals Phase 1 covers.

---

## Progress

- [ ] Phase 0 — Baseline
- [ ] Phase 1 — C and the Machine
- [ ] Phase 2 — Peripherals and Drivers
- [ ] Phase 3 — Architecture and Verification
- [ ] Phase 4 — RTOS and Concurrency
- [ ] Phase 5 — Embedded Linux and Systems

## Review checkpoints

At the end of each phase, before moving on:

1. **Did the deliverable actually get built and does it run?** Not "mostly." Runs.
2. **Can I answer the phase's self-check questions cold?**
3. **Has anything at work changed what the next phase should be?** The plan serves the job, not the other way around. Reorder freely.
4. **Is the pace honest?** If a phase took 1.5× its budget, that's data — adjust the remaining schedule rather than silently falling behind.

---

## The original list

[[Subjects]] is the raw topic checklist this plan draws from. It stays as-is — tick items there as phases cover them.

[[Subjects - Original Snapshot 2026-09-20]] is a frozen copy of that list as it stood the day this plan was written, before anything was phased, cut, or deferred. Left unedited on purpose: it's the honest record of what the scope looked like at the start, and worth re-reading at the end to see how much of it actually mattered.
