# Phase 1 — C and the Machine

**Weeks 2–9 · ~96 hrs** · [[Study Plan]]

The foundation phase. Everything after this assumes it.

## The question this phase answers

*What actually happens between power-on and the first line of `main()`, and what does the compiler actually emit for the C I write?*

An EE background makes the hardware side legible and the software side magic. This phase kills the magic.

## Objectives

### C, precisely

- [ ] Pointers — pointer-to-const vs const-pointer, function pointers, pointer arithmetic, aliasing
- [ ] Structs, unions, enums — and *why* unions over bitfields for register overlays, why enums over `#define`
- [ ] `volatile` — exactly when, exactly why, and why it is **not** a concurrency primitive
- [ ] Alignment, padding, endianness
- [ ] Integer promotion and the implicit-conversion traps that MISRA exists to catch
- [ ] `memcpy` vs `memmove`, `strlen` safety, `strncpy`'s sharp edge

[[Data Structures and Algorithms]] on why the type system matters here:

> *"Using unions to represent bitwise buffers is so nice. Using enumerated types for states, return values, items in arrays, etc. makes stuff so much more elegant and helps the compiler catch stupid errors."*

That last clause is the real argument: types are a free verification tool in a domain where verification is expensive.

### The machine

- [ ] **Registers** — general purpose, special purpose, what the ABI reserves
- [ ] **The stack** — how a call frame is built, prologue/epilogue, which direction it grows and why, what a stack overflow does on an MCU with no MMU
- [ ] **Startup** — reset vector → `C_Init` → `main()`, in full
- [ ] **Copy tables** — how `.data` gets from flash to RAM, why `.bss` gets zeroed
- [ ] **Linker scripts** — sections, memory regions, symbols the startup code consumes
- [ ] **Vector tables** — layout, where they live in the memory map, how to relocate one
- [ ] **ISR mechanics** — what the hardware pushes automatically, what the compiler adds, why that determines the ISR rules
- [ ] **Assembly** — read ARM Thumb fluently; write a little. Not to write asm for a living, but to read what the compiler did.

### Toolchain

- [ ] Compiler stages, and what optimization levels actually change
- [ ] Linkers, relocation, symbol resolution
- [ ] Map files — how to read one to answer "why is my binary this big"

## Approach

**Take the blinky apart.** Week by week, replace generated or library code with code I wrote and understand:

1. Weeks 2–3: C semantics, with `godbolt.org` open constantly — write C, read the asm, explain the difference
2. Weeks 4–5: Write the startup code. Hand-write the vector table, the `.data` copy loop, the `.bss` zero loop.
3. Weeks 6–7: Write the linker script. Deliberately break it and read the failures.
4. Weeks 8–9: Single-step from reset vector to `main()` in the debugger, in disassembly view, narrating every instruction.

That last exercise is the single highest-value thing in this phase. Do it more than once.

## Resources

- **Making Embedded Systems** (White) — from [[Books to read for embedded software and other resources]]; read alongside, chapters on C and hardware interfaces
- **Samek's MSP430 YouTube course** — start it now, not in Phase 3. The early lessons are a guided version of exactly this phase.
- The **reference manual and the ARM Architecture Reference Manual** for the target. Reading these *is* the skill.

## Deliverable

**A bare-metal blinky with zero vendor code: my startup file, my linker script, my Makefile, my register definitions.**

README explains the boot sequence in my own words. If I can't write that explanation, the phase isn't done.

## Self-check

From [[Interview questions 2]]: #1 (endianness), #3 (volatile), #6 (vector table location), #7 (stack direction), #15 (4-byte alignment), #18 (before `main()`), #19 (how `printf` works), #20 (SRAM/DRAM/EEPROM/FRAM/...), #21 (pointer + function-pointer declarations), #23 (`memmove` vs `memcpy`), #24 (`strlen` safety), #25 (`malloc` timing and alternatives), #77 (assembler), #78 (Duff's device).

From [[Interview questions]]: #2 (startup code), #3 (how a CPU handles an interrupt).

## Exit check

- [ ] Can explain every line of my startup file and linker script without notes
- [ ] Can single-step reset → `main()` and narrate it
- [ ] Can read compiler output for a nontrivial function and explain the register allocation
- [ ] Self-check questions answered cold
