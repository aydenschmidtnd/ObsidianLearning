Understand all aspects of the stack:

Hardware: PCB design(know how to write a schematic, know how to lay out a board), parts procurement, know how to read the datasheets, know exactly what parts you need for your boards based on requirements based off datasheets and requirements, probably some RF theory and design thrown in there for good measure for potential high speed design, know how to solder THT and SMT parts(includes resistors, capacitors, inductors, ICs, MCUs and MPUs)

Firmware: Low level driver code, abstraction layers written for the drivers, different communication protocols like SPI, I2C, CAN, SSI, Zigbee, Digimesh, WiFi, Ethernet etc, know about different kinds of RTOS's, bootloaders, OTA(over the air updates)

Software: Filesystems, operating systems like embedded linux and/or regular linux, how to distribute your software, GUI programming using different languages and frameworks, know a bit about web development

General: Know how to use git, DSA, TDD, software design patterns, general computer architecture, general OS knowledge, database, be familiar with different families of microcontrollers(STM8/STM32, ATMEL, NXP, PIC)

Embedded Linux, unless you really don't want to do that kind of work. Over half of my career was embedded Linux.

Systems programming on Linux, including implementation of some toy protocols on both TCP and UDP. Make sure you really know the TCP/IP stack, including ethernet and ARP. Learn about wireshark. Learn about the buffer overrun errors in coding that have caused so many problems.

Also in Linux, learn about systemd and journald. Create services that automatically start at boot-time, and that will automatically restart if you kill them.

I wouldn't suggest getting into Yocto right yet, but Linux from Scratch is a good exercise as a precursor to Yocto.

Edit to add: Yes, learn some C++, and try to do half of your work in C++, particularly for embedded Linux stuff.

Create a free AWS account and write a simple IOT app. I wrote one that would collect a voice sample and used AWS services to convert it to text. Using AWS will also force you into the world of security and certificates, if you haven't been there yet.

I would suggest you do whole embedded projects and write them up with really nice GIT repos. Make your own unit tests, and debug interfaces as thou you were helping a EE do board bring up. You want to show you can deal with the complexities of a whole system and you understand what it takes to get a piece of hardware working. Might even want to learn how to design a Micro containing PCB and bring it up from scratch.

Learn about unit testing! If you code in C check out the unit testing framework Ceedling.
![[Pasted image 20240914194506.png]]

PCB DESIGN:

Robert Feranec and Eric Bogatin on YouTube

It depends on the area, in Safety Critical Embedded Systems, there is not a lot of call for complex data structures or algorithms, its highly recommend to keep it as simple as possible.

That being said, you can't keep things that simple and maintainable without a thorough grounding in CS to be able to understand the pros and cons in any situation.

Throughout my career, the comprehensive list of constructs I've used are:

Buffers - Circular buffers, double buffers. Mutal Exclusion - Sempahores, Counting Semaphores, Mutex Searches - Binary search, linear search

Hashes, CRCs, Enc - CRC8, CRC32, SHA, AES....you should know how they work, but in practice they are all hardware accelerated now unless your on some low power uC (or an older pattern like a 15 year old+ uC arch)...or if they are not HW implemented they are library provided.

That's about it in practice, there has been some call for file system constructs in NVM sub-systems and linked lists in some OS work, but nothing overly complicated.

The true art to embedded software lies in the architecture, lock-less operation, single requirement functions, high cohesion, high modularity, exceptional fault handling, impeccable naming conventions, bi-directional traceability.

With standards like MISRA it becomes quite challenging to implement complex C constructs, but its definitely advantageous to know fundamental 'classic' algorithms and importantly when not to use them!

A strong support function to embedded development is desktop support tools and V&V frameworks, to be a string embedded developer you should definitely have other tools in your box, thats where traditional CS can really shine

Its much more important to truly understand how uCs work I feel, how call frames are generated, how stacks work, learn assembly, know how registers are used, understand what is actually happening when an ISR triggers, what is an RTOS doing to manage contexts, how vector tables work, how superscalar uC architectures work, how linkers work and what happens during C_Init, what is a copy table, know intimately what is going on at the HW level and you will be a much better C programmer, the language is just a tool at the end of the day, its the technology that really sets you apart.

https://www.reddit.com/r/embedded/comments/h7pdem/what_are_some_of_the_most_asked_embedded_systems/

One pursuing such an aim is required to be aware of the basic concepts applicable to every microcontroller or microprocessor. The basic knowledge of data word addressing, addressing modes, interrupts, general purpose registers organisation, cache memory, stacks, timing diagrams, synchronisation, etc prove to be very helpful while coding through assembly language and C on any dedicated embedded system.


Understanding Computer Organization is necessary in order to understand Operating Systems which are used in almost all embedded systems nowadays.

Further you need to understand computer organization if you are going to write low level assembly code.

Also apart from everything [Prakhar Sharma](https://www.quora.com/profile/Prakhar-Sharma-107 "www.quora.com") mentioned, you even need to know about the processor architecture that you are using in your system, specifically the number of cores, shared memory, caches, pipelining, branch prediction logic, etc. if you want to design efficient systems that can compete in the market.