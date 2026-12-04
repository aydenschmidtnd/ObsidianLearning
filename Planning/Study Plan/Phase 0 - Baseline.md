# Phase 0 — Baseline

**Week 1 · ~12 hrs** · [[Study Plan]]

The point of this week is to stop guessing about what I don't know. One week, no curriculum, just measurement and setup.

## Objectives

- [ ] Produce an honest, written gap assessment
- [ ] Get a working bare-metal toolchain — no vendor IDE crutch
- [ ] Set up the repo structure the next 40 weeks will live in

## Why this week exists

Self-assessment in embedded is unreliable in a specific direction: you feel competent at whatever the HAL has been doing for you. The fastest way to find the floor is to try to do something without the abstraction and watch where it falls apart.

## The assessment

Work through [[Interview questions 2]] and [[Interview questions]] — **not to study them**, to sort them. Three buckets:

1. **Cold** — answer confidently right now
2. **Warm** — know the shape, can't explain the mechanism
3. **Blank** — no idea

Write the results into a note. The *warm* pile is the most valuable output: those are the topics where I think I understand something and don't, which is exactly where bugs come from.

Expect the EE-flavored questions (#26–#41, #47, #61–#70 in [[Interview questions 2]]) to be mostly cold. That's fine and expected — see the skip list in [[Study Plan]]. The software-internals questions are the ones that matter here.

## Toolchain setup

- [ ] Target board in hand (STM32 Nucleo or whatever ships at work)
- [ ] `arm-none-eabi-gcc` toolchain installed, invoked from a Makefile I wrote myself
- [ ] Debugger working — OpenOCD/pyOCD/ST-Link, with GDB attached and breakpoints hitting
- [ ] Logic analyzer or scope on the desk and talking to a host

**Deliberately not using CubeMX or a vendor IDE.** The generated code is the thing Phase 1 is trying to make visible. Generating it defeats the exercise.

## Repo setup

[[Things to Research (embedded)]] makes the case for this directly:

> *"I would suggest you do whole embedded projects and write them up with really nice GIT repos."*

So set it up properly once:

```
embedded-study/
  00-baseline/
  01-bare-metal/
  02-drivers/
  ...
  README.md      ← what I'm doing and why, updated per phase
```

Real commits, real messages, a README per project explaining what it does and what I learned. This is a portfolio as a side effect, but the primary reason is that writing it down is how the learning consolidates.

## Deliverable

**A gap assessment note + a blinky that compiles and flashes from a Makefile I can explain line by line.**

If the Makefile is copy-pasted and opaque, Phase 0 isn't done. Phase 1 opens by taking that blinky apart.

## Exit check

- [ ] Every question in the two banks sorted into cold/warm/blank
- [ ] The warm pile written up as a list of "things I think I know"
- [ ] Toolchain reproducible from scratch — could set it up on a fresh machine
- [ ] Debugger halts on a breakpoint in `main()`
