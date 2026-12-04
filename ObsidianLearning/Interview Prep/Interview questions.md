Each question links to its own question note in `Interview Prep/Questions`. Questions 1–8 keep their numbers because the [[Study Plan]] phase notes refer to them. Duplicates are merged — questions that also appear in [[Interview questions 2]] share one note.

## General

- **1.** [[Q - Race conditions|What is a race condition? What causes it and how to avoid it?]]
- **2.** [[Q - Startup code before main|What happens in a startup code?]] *(also in [[Interview questions 2]])*
- **3.** [[Q - How interrupts work and ISR rules|How does a CPU handle an interrupt? What to remember when writing an ISR?]] *(also in [[Interview questions 2]])*
- **4.** [[Q - Interrupt latency|What is an interrupt latency? How can it be measured?]]
- **5.** [[Q - Software interrupts|What is a software interrupt?]]
- **6.** [[Q - Breakpoints vs watchpoints|What is the difference between a breakpoint and watchpoint?]]
- **7.** [[Q - Board bring-up|What is meant by board bringup activity?]]
- **8.** [[Q - Using a logic analyzer|Explain a scenario where you have used a logic analyzer.]]
- [[Q - UART SPI and I2C|Explain how the SPI works.]] *(also in [[Interview questions 2]])*
- [[Q - How DMA works|How does a DMA work?]] *(also in [[Interview questions 2]])*
- [[Q - Semaphore vs mutex|What is a Semaphore? How is it different from Mutex? What is a mutex and why should you use them?]]
- [[Q - Collecting data in parallel and in sync|How to collect data in parallel and in sync?]]
- [[Q - Volatile - when and why|When and why to use keyword volatile?]] *(also in [[Interview questions 2]])*
- [[Q - Minimizing MCU power consumption|What are some ways to minimize MCU power consumption?]]
- [[Q - RTOS benefits and when to use one|What are the benefits of RTOS? Should we always use an RTOS? What are the pros and cons of using a real-time OS on a mid-range micro-controller?]]
- [[Q - Endianness|What are Little and Big Endian?]] *(also in [[Interview questions 2]])*

## System Design

- [[Q - Design a vending machine|Design a vending machine.]]
- [[Q - Design a VR game controller|Design Oculus game controller.]]
- [[Q - Design VR glasses|Design VR glass.]]
- [[Q - Design a stylus like Apple Pencil|Design apple pencil.]]
- [[Q - Design an audio mixer|Design Audio Mixer.]] *(asked at Facebook Reality Labs)*
- [[Q - Design a microkernel that loads and runs a file|Design a microkernel-based system which can load a file and start execution.]] *(asked at Facebook Reality Labs)*
- [[Q - Design a telemetry service|Design Telemetry Service.]] *(asked at Facebook for an Embedded Software Engineering role)*
- [[Q - Design a host-to-device chunked protocol|Design a protocol to send data from the host to the device x bytes at a time.]] *(asked at Facebook)*
- [[Q - Design a throwable 360 camera|Design a throwable Panoramic Ball Camera that Shoots 360-Degree Photos.]]
- [[Q - Design a smart garden watering system|Design a smart garden watering system with multiple zones. Optimize for performance and cost. Would you use a cloud-connected system?]] · [worked answer (video)](https://vimeo.com/716335512/0e7e023093)
- [[Q - Design a traffic light controller|Design a Traffic Light Controller.]]

## Embedded C

- [[Q - Multiply 256-bit numbers on a 32-bit CPU|Describe how to multiply two 256-bit numbers using any 32-bit processor without FPU or special instructions. Two or more methods?]] *(also in [[Interview questions 2]])*
- [[Q - memmove vs memcpy|When do you use memmove() instead of memcpy() in C? Describe why.]] *(also in [[Interview questions 2]])*
- [[Q - malloc in embedded|When is the best time to malloc() large blocks of memory in embedded processors? Describe an alternate approach if malloc() isn't available or you desire not to use it, and describe some things you will need to do to ensure it safely works.]] *(also in [[Interview questions 2]])*
- [[Q - Design a circular queue|Design a circular queue for an embedded system. Applications of the circular queue in Camera and AR applications.]]
- [[Q - malloc problems in multithreaded code|What are the potential problems using malloc in multithreaded settings assuming no data race nor hardware issue?]]
- [[Q - Implement malloc with an implicit free list|malloc - implicit linked list-based implementation.]]
- [[Q - Stack growth direction|How do we find out if the stack is growing upward or downward?]] *(also in [[Interview questions 2]])*
- [[Q - Implement a DMA driver|Implement a DMA driver.]]
- [[Q - Implement a memory pool allocator|Implement Memory pool allocator in C without using built-in malloc() and free() functions.]]
- [[Q - Implement aligned malloc|Implement an aligned malloc function using the built-in malloc function.]]
- [[Q - Size of flexible array members|How to find the size of flexible array members?]]
- [[Q - Implement an efficient memset|How to implement an efficient memset API?]]
- [[Q - Apply a callback to each array element|Apply a caller-provided function for each entry in an array.]]
- [[Q - Linked lists|Linked lists — rarely asked, but prepare in case.]]

## Bit Manipulation

- [[Q - Max of two numbers without branching|Find the maximum of two numbers without using any if-else statements, branching, or direct comparisons.]] · [worked answer (video)](https://vimeo.com/716335780/c9be352c90)
- [[Q - Count leading zeros without CLZ|Implement a Count Leading Zero (CLZ) bit algorithm, but don't use the assembler instruction. What optimizations to make it faster? What are some uses of CLZ?]] *(also in [[Interview questions 2]])*
- [[Q - Swap highest bit of each nibble|Write a function that swaps the highest bits in each nibble of the byte.]]
- [[Q - Find an 8-bit pattern in a bitstream|Given an 8-bit pattern, find the pattern in the bitstream and return the bit offset.]]
- [[Q - Integer sizes on 32-bit and 64-bit machines|What are the size of the integer variable on 32bit and 64bit machines?]]
- [[Q - Convert big endian to little endian|Write a function to convert Big Endian to Little Endian System.]]
- [[Q - Read a 128-bit timestamp on a 64-bit CPU|How to read a 128-bit timestamp on 64-bit architecture?]]
- [[Q - Set and clear a specific bit|How do I make sure bit 14 is set, or clear? (Bit fiddling matters — embedded uses a lot of masking.)]]

## Computer Architecture (MCU)

- [[Q - Microcontroller vs microprocessor|When building an embedded system, how will you decide when to use a microcontroller and when to use a microprocessor?]]
- [[Q - Measure a bus signal's frequency with an MCU|How is a microcontroller used to determine the high-voltage level frequency on a bus?]]
- [[Q - Code that causes a TLB miss per instruction|Write a code that causes TLB misses for each instruction.]]
- [[Q - Dhrystone MIPS|Dhrystone MIPS (Million Instructions per Second) — what is it? How is it measured for current CPUs?]]

## Real-Time OS

- [[Q - Most important real-time metrics|Which real-time software metrics are the most important, according to you?]]
- [[Q - Event-driven vs shared-state concurrency|How do event-driven real-time systems overcome the bottlenecks of systems with shared concurrency systems?]]
- [[Q - Test-and-set and locking|How do test-and-set instructions work and their usage in the locking mechanism for synchronization?]]
- [[Q - Task or function call|When is something important enough to become a task, and when should it just be a function call?]]
- [[Q - Choosing task priorities|How would you decide on priorities? How can priorities destroy everything?]]
- [[Q - Avoiding deadlock|How do you avoid deadlock?]]
- [[Q - RAM usage with multiple tasks|How is RAM affected by using multiple tasks? How can you optimize RAM usage by task?]]

## Communications

- [[Q - Choosing between I2C SPI and UART|If this sensor can be configured for either I2C or SPI, which would you choose, and why? Think about speed, IO pins required, board modifications. When is UART preferable?]]
- [[Q - Full vs half duplex|What's duplex? Full/half?]]

## Bluetooth

- [[Q - Bluetooth protocol layers|Know the lingo — what are the layers?]]
- [[Q - Bluetooth connection roles and modes|What are the connection parts and modes?]]
- [[Q - BLE HCI vs profile implementation|If you're in BLE, understand the difference between the HCI and the profile implementation.]]
- [[Q - Common Bluetooth profiles|Know the names of a few BT/BLE profiles, like GATT, A2DP, HID, HFP and HSP.]]

## More questions elsewhere

- [Reddit r/embedded — more obscure interview questions](https://old.reddit.com/r/embedded/comments/bqoqpr/what_are_some_more_obscure_interview_questions/eo6t7gc/)
- [LeetCode — embedded interview process at Microsoft and Amazon](https://leetcode.com/discuss/interview-experience/974067/nda-microsoft-amazon-senior-software-engineer-embedded-software-india-offers)
