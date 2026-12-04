# Phase 3 — Architecture and Verification

**Weeks 18–25 · ~96 hrs** · [[Study Plan]]

The most important phase for medical-device work, and the one most likely to get skipped in favor of more peripherals. Don't skip it.

## The question this phase answers

*How do I structure firmware so it can be reasoned about, tested, and proven — rather than merely made to work?*

## Why this phase is weighted heavily

From [[Things to Research (embedded)]]:

> *"The true art to embedded software lies in the architecture, lock-less operation, single requirement functions, high cohesion, high modularity, exceptional fault handling, impeccable naming conventions, bi-directional traceability."*

Every item in that list is a Phase 3 topic. "Bi-directional traceability" especially — that's requirements ↔ code ↔ tests, and it's the daily texture of IEC 62304 work rather than an abstraction.

## Objectives

### State machines

- [ ] Flat FSMs: state/event/transition tables, and why a table beats a `switch` forest
- [ ] **Hierarchical state machines** — state nesting, entry/exit actions, orthogonal regions
- [ ] Event-driven architecture: active objects, run-to-completion semantics, event queues
- [ ] Why this pattern dominates safety-critical work: every state is enumerated, so every state is reviewable

[[Books to read for embedded software and other resources]] calls Samek *"the final frontier"* and puts it plainly:

> *"You simply shouldn't consider doing any large or significant (medical, automotive, aerospace, etc.) application without his toolkit."*

That is a direct description of the job. **Practical UML Statecharts in C/C++** is the anchor text here.

### Unit testing

- [ ] **Ceedling / Unity / CMock** — the C testing stack named in [[Things to Research (embedded)]]
- [ ] Testing code that talks to hardware: mocking registers, dependency injection, HAL seams
- [ ] Host-side test builds vs on-target tests — what each catches and what each misses
- [ ] Coverage: statement, branch, and MC/DC (the one regulated work asks for)
- [ ] TDD on firmware specifically — writing the test when the hardware doesn't exist yet

### Design discipline

- [ ] Modularity, cohesion, coupling — concretely, in C, with headers as contracts
- [ ] Single-responsibility functions
- [ ] Layering: HAL → driver → service → application, and keeping the arrows pointing one direction
- [ ] Naming conventions that survive review
- [ ] Patterns that actually apply in C: opaque pointers, function tables, callbacks

### Safety and standards

- [ ] **MISRA C** — the rules, and more importantly the *reasoning*. Which catch real bugs, which are ritual.
- [ ] Static analysis wired into the build
- [ ] **Fault handling** — HardFault handlers that produce a usable postmortem, stack canaries, watchdog strategy, defined degraded modes
- [ ] RAM tests and power-on self-test
- [ ] Traceability: requirements → code → test, in both directions

[[Things to Research (embedded)]] names the tension honestly:

> *"With standards like MISRA it becomes quite challenging to implement complex C constructs, but its definitely advantageous to know fundamental 'classic' algorithms and importantly when not to use them!"*

Knowing when *not* to reach for something is the senior skill.

## Deliverable

**A non-trivial application built as a hierarchical state machine, with a full unit test suite and a clean static-analysis run.**

The system-design prompts in [[Interview questions]] make good candidates — a traffic light controller or vending machine is a genuinely good statechart exercise. Better still: something device-shaped, with modes, alarms, and fault states, since that mirrors the real domain.

Requirements for the deliverable:

- Every state and transition documented and traceable to a stated requirement
- Unit tests covering all transitions, running on the host
- A meaningful HardFault handler
- MISRA-checked, with any deviations written down and justified

## Self-check

From [[Interview questions]]: the entire System Design section — vending machine, traffic light controller, telemetry service, host↔device protocol design. Design these as statecharts, not as prose.

From [[Interview questions 2]]: #44 (implementing libc functions yourself), #48 (archiving and documenting a project — a regulated-industry question in disguise), #53 (RAM test from scratch).

## Exit check

- [ ] Can design a hierarchical statechart for a new feature straight from a requirements description
- [ ] Test suite runs on the host in seconds and actually catches deliberately injected bugs
- [ ] Can argue for or against a specific MISRA rule on its merits
- [ ] Fault handler produces something useful on a real fault — verified by causing one
