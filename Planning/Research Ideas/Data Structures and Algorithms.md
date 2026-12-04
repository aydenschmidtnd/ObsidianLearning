1. **Linked Lists**
2. **Circular Buffers**

Algorithms vary a lot depending on the type of embedded project, but I'm not going to waste time yammering about algorithms that aren't commonly used. Overall, the following are fairly common.

1. **Bit Twiddling Tricks** and bitwise algorithms are extremely important across all types of embedded projects.
    
2. **Integer Math Tricks** are very important across all types of embedded projects, especially on processors that don't have a FPU.
    
3. **Fixed-Point Math** is a topic that is rarely listed but is very important to know how to master on processors that doesn't have a FPU. N00bs use slow emulated floating-point math, where as experience embedded developers use fixed point math it situations that demand faster algorithms.
    
4. **Buffering techniques** and circular buffers are extremely common across all types of embedded projects. Buffer pre-allocation, buffer management, zero-copy buffers are important topics to understand in embedded systems.

Enums, structs, unions, pointers, buffers, state machines.

Using unions to represent bitwise buffers is so nice.

Using enumerated types for states, return values, items in arrays, etc. makes stuff so much more elegant and helps the compiler catch stupid errors.

Also (not sure what these count as) interrupts including priorities, masking, etc. and in-built hardware like timers/counters - done right / used well they multiply the power of the micro massively, done wrong they explode and kill everyone.

Just in the past week I delt with code that had doubly linked lists, hash tables, circular buffers, read black binary trees. I'm sure there's more but that's all I can think of.

Digital signal processing

While those are important, there are some other items that are problem just as or more important.

How to debug and break a problem down. Identify if it is HW or FW problem. Debugging techniques (ring buffers, UARTs, persistent logs, GPIO pin levels, FW faults, data structure dumps). Usage and problems with DMAs, DMAs with and without cache coherency. How to read HW documentation and write code to it. _Maybe_ something about processor caches, TLBs, and MMUs, but just at a concept level if the products use higher powered CPUs.