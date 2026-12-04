---
cssclasses:
  - learning-note
status: example
started: 2026-10-05
topics:
  - "[[DMA]]"
  - "[[Ring Buffer]]"
  - "[[UART Driver]]"
---

> [!example] Example project note
> Shows how a finished project note looks. Copy the idea, not the content. New projects start from `Templates/Project`.

## Goal
Receive UART data over DMA into a ring buffer at 115200 baud without losing a byte.

## The one new thing
DMA in circular mode

## Before: what I think I need to know
- **Q:** How does the CPU know DMA has filled part of the buffer?
  - **My guess:** an interrupt when the buffer is full
  - [x] **Checked answer:** half-transfer and transfer-complete interrupts, plus the UART idle-line interrupt for messages that end mid-buffer (reference manual, DMA chapter)
- **Q:** What happens if the CPU reads slower than data arrives?
  - **My guess:** DMA stops
  - [x] **Checked answer:** in circular mode DMA keeps going and overwrites unread data. The code has to detect the overrun itself.
- **Q:** How do I know how many bytes DMA has written so far?
  - **My guess:** a counter in the UART peripheral
  - [x] **Checked answer:** read the DMA channel's remaining-count register and subtract it from the buffer size

## Stuck log
- 10-06: no data at all → DMA channel mapped to the wrong UART request. Found it in the DMA request table.
- 10-07: last bytes of each message missing → added the idle-line interrupt to flush partial data
- 10-08: occasional lost bytes at full speed → debug printf inside the ISR was too slow. Removed it and measured the ISR at 2 µs on the logic analyzer.

## After
### What broke or surprised me
- Circular DMA never stops on its own. Overruns are silent unless you check for them.
- A printf inside an ISR changed the timing enough to cause the bug I was trying to debug.

### Topic levels
1 used it · 2 can explain it · 3 built from scratch
- [[DMA]] → 2
- [[Ring Buffer]] → 3
- [[UART Driver]] → 2

### Cards made
- Which DMA interrupts let you process a circular buffer in halves?
- How do you find how many bytes DMA has written?
- Why is printf dangerous inside an ISR?

### Review
Showed it to a senior engineer. Feedback: check for overruns explicitly and count them, instead of assuming the reader keeps up.
