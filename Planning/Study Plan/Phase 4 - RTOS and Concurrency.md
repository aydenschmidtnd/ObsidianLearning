# Phase 4 — RTOS and Concurrency

**Weeks 26–33 · ~96 hrs** · [[Study Plan]]

## The question this phase answers

*What is the RTOS actually doing on my behalf, and when is it the wrong tool?*

The second half of that question matters as much as the first. From [[Interview questions]], asked directly: **"Should we always use an RTOS?"** The expected answer is no, and being able to say *why* — with the RAM cost and the failure modes at hand — is the mark of someone who understands the tradeoff rather than reaching for the default.

## Objectives

### Context switching, mechanically

- [ ] What a task control block holds
- [ ] Exactly what gets saved and restored on a switch, and by whom (hardware vs. the port layer)
- [ ] `PendSV` and why the switch happens *there* on Cortex-M
- [ ] Per-task stacks: sizing them, and detecting overflow before it corrupts something
- [ ] **Measure the switch time on real hardware** — toggle a GPIO, scope it

[[Subjects]] asks this as an open question: *"What does RTOS do to manage contexts?"* By the end of this phase it should be answerable at the instruction level, not the hand-wave level.

### Scheduling

- [ ] Preemptive vs cooperative
- [ ] Priority-based, round-robin, and the practical hybrid most RTOSes use
- [ ] Rate-monotonic analysis — the actual math for whether a task set is schedulable
- [ ] Hard / firm / soft real-time — the distinction from [[Subjects]], with examples of each
- [ ] Deadlines, jitter, worst-case execution time

### Synchronization

- [ ] **Mutex vs semaphore** — the difference that matters is ownership and priority inheritance, not the counting
- [ ] Counting semaphores, binary semaphores, condition variables
- [ ] **Priority inversion** — cause it deliberately, observe it, fix it with priority inheritance
- [ ] Deadlock: the four conditions, and how to design so one never holds
- [ ] Race conditions — detection and prevention
- [ ] Lock-free techniques and why they're preferred in the "lock-less operation" ideal from [[Things to Research (embedded)]]
- [ ] Queues and mailboxes as the alternative to shared state

### The cost side

- [ ] RAM per task — stacks dominate, and it adds up fast
- [ ] How to optimize task count and stack sizes
- [ ] When a task should just be a function call, from [[Interview questions]]: *"When is something important enough to become a task, and when should it just be a function call? How would you decide on priorities? How can priorities destroy everything?"*
- [ ] Interrupt-to-task handoff patterns

### Alternatives to an RTOS

- [ ] Superloop with cooperative scheduling
- [ ] The event-driven / active-object model from [[Phase 3 - Architecture and Verification]] — Samek's argument is that this often *replaces* the need for a preemptive RTOS
- [ ] Choosing honestly between them for a given product

## Approach

Weeks 26–29: read an RTOS's source. FreeRTOS's port layer for Cortex-M is short and worth reading line by line — with Phase 1's knowledge, it will actually be legible.

Weeks 30–33: build with it, then deliberately break it.

## Deliverable

**A multi-task application plus a measurement writeup:**

1. Several tasks with meaningful priorities, communicating via queues
2. Measured context-switch time, with the scope capture in the repo
3. A deliberately induced priority inversion — demonstrated, measured, then fixed
4. Stack-overflow detection that actually fires when provoked
5. A short written argument for whether this application *should* use an RTOS at all

Item 5 is the real deliverable. The rest is evidence.

## Resources

- **Embedded Systems: World Class Designs** (Ganssle) — reaches full usefulness here, after Phases 1–3
- FreeRTOS source, specifically `port.c` for the target architecture
- Samek, again, on the event-driven alternative

## Self-check

From [[Interview questions]]: #1 (race conditions), semaphore vs mutex, benefits of an RTOS, should we always use one, and the full Real-Time OS section — real-time metrics, RTOS on a mid-range MCU, event-driven vs shared-concurrency bottlenecks, test-and-set instructions.

From [[Interview questions 2]]: #43 (RTOSes used, ever written one from scratch).

From [[Interview questions]] again, on the design side: *"How is RAM affected by using multiple tasks? How can you optimize RAM usage by task?"*

## Exit check

- [ ] Can narrate a context switch instruction by instruction
- [ ] Measured switch time on hardware and can explain the number
- [ ] Caused and fixed a priority inversion
- [ ] Can make the no-RTOS argument convincingly for a real application
- [ ] Self-check questions answered cold
