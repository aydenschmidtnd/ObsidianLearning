# How I Learn

> [!summary] The whole method in one line
> **Build → get stuck → look up just enough → build → write the note → make cards → review.**
> A project decides what I learn. Everything else supports it.

---

## The loop

1. **Project** — work on the current [[Study Plan]] deliverable until I hit something I don't understand.
2. **Look it up** — *one* resource, only as much as I need to get unstuck.
3. **Build** — use it immediately, same session.
4. **Note** — write the topic note in my own words, as if teaching it. Link it to related topics.
5. **Cards** — 2–5 small Anki cards from that note.
6. **Review** — 15 min of Anki, every day.

---

## What each tool is for

| Tool | Its one job | Not for |
|---|---|---|
| **Projects** | Deciding what to learn next | — |
| **Videos / books / online** | Looking up what the project needs | Binge-watching "just in case" |
| **Obsidian** | Explaining it in my own words + linking ideas | Copying what the video said |
| **Anki** | Keeping what I already understand | Learning something new |

---

## Why this works

> [!info] What the research says
> A major review of study techniques (Dunlosky et al., 2013) found two clear winners:
> - **Practice testing** — pulling answers out of memory → *Anki*
> - **Spaced practice** — spreading study over time → *Anki's schedule*
>
> **Re-reading and highlighting** rated *low*. Watching videos is the same trap.

> [!info] Tutorial hell
> Endless courses feel productive but leave me unable to build alone.
> The way out: **learn only what the current project needs, then use it right away** (just-in-time, not just-in-case).

---

## When I feel frozen

> [!warning] The urge to "find the best approach" is avoidance, not a gap in the plan.
> The big decision is already made in [[Study Plan]]. The next step is the next unchecked task, starting with [[Phase 0 - Baseline]].

- [ ] **Measure output, not input.** "Watched 3 hrs of RTOS videos" doesn't count. "Two tasks switching on the board + wrote the note" does.
- [ ] **One resource at a time.** Anything else goes in `Planning/Research Ideas`. A decent resource I finish beats the best one I don't.
- [ ] **Make the first step tiny.** Not "learn the vector table" — "open the startup file and find the reset handler."
- [ ] **Never read without coding** against it the same session.
- [ ] **Accept gaps.** Nobody knows all of embedded. Know the core deeply (memory, stack, interrupts, peripherals, concurrency); learn the rest when a project needs it.

---

## My week (12 hrs)

| When | What |
|---|---|
| **Daily** · 15 min | Anki reviews — even on days I do nothing else |
| **4 weekday sessions** · 2 hrs | 1 hr reading one resource → 1 hr coding against it |
| **End of each session** · 10 min | Obsidian note in my own words + 2–5 cards |
| **Weekend** · 3.5 hrs | Project work, following wherever I get stuck |

---

## Rules for good Anki cards

> [!tip] From Wozniak's *20 Rules of Formulating Knowledge*
> 1. **Understand first, memorize second.** Never make a card for something I don't get yet.
> 2. **One small fact per card.** Many simple cards beat a few complex ones.

| ❌ Too big | ✅ Split up |
|---|---|
| Explain everything that happens before `main()` | What does startup code do with `.bss`? → *Zeroes it* |
| | Where does `.data` get its initial values from? → *Copied from flash* |

---

## Sources

- [Dunlosky et al. (2013), Improving Students' Learning With Effective Learning Techniques](https://www.psychologicalscience.org/publications/journals/pspi/learning-techniques.html)
- [Strengthening the Student Toolbox (Dunlosky, American Educator)](https://www.aft.org/ae/fall2013/dunlosky)
- [Effective learning: Twenty rules of formulating knowledge (SuperMemo)](https://www.supermemo.com/en/blog/twenty-rules-of-formulating-knowledge)
- [Project-Based Learning vs Tutorials (Frontend Mentor)](https://www.frontendmentor.io/articles/project-based-learning-vs-tutorials)
- [Escaping Tutorial Hell (DEV Community)](https://dev.to/chrisbenjamin/escaping-tutorial-hell-ncd)
- [Just-in-Case vs. Just-in-Time Learning (Graham Mann)](https://grahammann.net/blog/just-in-case-vs-just-in-time-learning)
