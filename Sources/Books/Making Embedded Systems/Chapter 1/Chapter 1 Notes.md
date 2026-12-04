**INTRODUCTION**

**Page 2:**
Embedded systems are hard and difficult due to the various different challenges you face. This can include memory, price, timing, safety, etc.

Embedded systems implement cross-compilers. This means the compiler compiles code that is meant for a different system than it was compiled on. For example compiling code on your windows PC for a microcontroller.

**Page 3:**
*Debugging:* Along with cross-compilers, MCUs also need a cross-debugger. This debugger works on your laptop or PC and communicates with whatever processor you're working with through an interface usually called JTAG. 

If code is not executed out of flash, adding a breakpoint for the debugger would modify the program in order to stop executing. If you execute out of flash, which is the vast majority or all cases, you set a hardware breakpoint in a register that is then compared to each code address and stops when they are equal.

**Page 4:**
*Debugging:* Debugging also changes the timing of your program which can lead to annoying bugs. There are usually a limited amount of hardware breakpoints available to a microprocessor (usually 2). The device that communicates between your computer and microcontroller is usually called a hardware debugger, programmer, debug probe, in-circuit emulator (ICE) or JTAG adapter. These may be the same thing or different devices, based on your abuse of definitions.

Usually most debugging is done using printf or using some unused comm port. This too can change the timing and create bugs that only occur during or not during debugging.

**Page 5:**
There are certain resource constraints you must consider when designing an embedded system. 
i) RAM
ii) Flash (code memory)
iii) Speed
iv) Power consumption
v) I/O Peripherals

There are certain tradeoffs you can make such as trading more code space for more speed or vice versa.  You can write some communication protocol if you don't have it and trade some code memory for it as well as taking up your speed resources.

You must also take into consideration manufacturing whenever you are working on an embedded system.

**Page 6:**
You must remember that project goals will continuously shift and you must be flexible. You need to determine what amount of resources you can afford to complete the project and design for flexibility so if something changes it is easily fixable.

Since we need to be flexible, there are some software concepts we can use to help us. 

*Modularity:* Separating the functionality of our system into subsystems and hide the data each subsystem uses.
*Encapsulation:* Creating interfaces between each subsystem so they don't need to know about how the other works.

This lets us change one part of software and have the confidence that it won't impact another part of the software.

**Page 7:**
As you write code, spend time thinking about how you will be testing that code. Provide good documentation for your code.  Remember when documenting, write what your code is doing, NOT how it does it (unless it is done in a fancy way that is hard to understand). 

You have a limited amount of time, do not preoptimize your code, get your code to work and if it needs to be downsized or run faster you can do that later. It is not worth optimizing code that will not be run that much relative to everything else so act accordingly.

**Page 8:** PROTOTYPES AND MAKER BOARDS
Off-the shelf development boards can be nice, but they may not be what you need. It could consume too much power, be too expensive, not have certain features you require. It could be any number of reasons, but many times you will need to get custom hardware. This gives you an advantage though of having more control over the software to be more deterministic and fast.  

The disadvantages come with the added complexity of figuring out how to program your custom hardware as it may not be as well documented. 

**Page 10:** 
Development boards are great for prototyping and for a simplified development environment, but you may need to use custom hardware for faster, cheaper, or smaller products.  

Here are some good extra readings:
1) Design patterns: elements of reusable object-oriented software by Erich Gamma.
2) Head First Design Patterns by Eric Freeman.
3) Prototype to Product: A Practical Guide for Getting to Market by Alan Cohen


**SUMMARY:**
An embedded system is kind of like a specialized computer for a certain application. Like a microwave. These embedded systems use cross-compilers and cross-debuggers in order to both generate the code and be able to debug the hardware. In an embedded environment you will have resource constraints and you will need to be able to build to those constraints and make tradeoffs. Remember your project goals and design to be flexible, you don't want to be stuck if change is not easy. 

When writing code, think about the testable of your code and document well so you and others can understand what your code is doing in the future. Do NOT preoptimize your code. Many cases will require you to use custom hardware instead of off-the shelf development boards so you will need to know how to best work with them.