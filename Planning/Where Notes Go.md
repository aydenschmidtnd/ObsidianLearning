# Where Notes Go

Every topic gets **one home**. When it fits two places, file it by the rule below and link to it from the other side.

> [!tip] Not sure? Put it in `Inbox` and file it during the weekly review.

## Boundaries between neighbouring folders

| If it's about… | It goes in | Not in |
|---|---|---|
| General CPU design — pipelines, caches, ISAs in the abstract | `03 Hardware/Computer Architecture` | `02/MCU Cores & Assembly` |
| A specific core — Cortex-M, MSP430 registers, instruction set, reading its assembly | `02 Embedded Systems/MCU Cores & Assembly` | `03/Computer Architecture` |
| Reset → `main()`, linker scripts, memory map, bootloaders, firmware update | `02/Boot & Memory` | `MCU Cores & Assembly` |
| Vector table, NVIC, priorities, latency, ISR rules | `02/Interrupts & Exceptions` | `MCU Cores & Assembly`, `RTOS & Concurrency` |
| Watchdogs, HardFaults, MPU, stack overflow, self-tests, safe states | `02/Fault Handling & Reliability` | `Debugging` |
| Tools and techniques for *finding* bugs — debugger, logic analyzer, scope | `02/Debugging` | `Fault Handling & Reliability` |
| Protocol concepts — framing, signals, timing of UART/SPI/I2C/CAN/BLE | `02/Communication Protocols` | `Peripherals & Drivers` |
| Driver code — registers, DMA, ring buffers, the UART *driver* | `02/Peripherals & Drivers` | `Communication Protocols` |
| General OS theory — processes, virtual memory, file systems | `01 Software Engineering/OS Concepts` | `02/RTOS & Concurrency` |
| RTOS tasks, scheduling, mutexes, race conditions, timing and jitter | `02/RTOS & Concurrency` | `01/OS Concepts` |
| Bare-metal architecture — superloop, cooperative scheduler, event-driven, state machines | `01/Software Architecture & Design` | `02/RTOS & Concurrency` |
| Unit tests, TDD, static analysis of code | `01/Testing & Verification` | `04 Medical Devices` |
| Regulated V&V — IEC 62304 verification, test protocols and reports | `04 Medical Devices` | `01/Testing & Verification` |
| How a sensor or actuator physically works — pressure/flow sensors, blowers, valves | `03 Hardware/Sensors & Actuators` | `02/Peripherals & Drivers` |
| Analog filters, ADC front ends, anti-aliasing | `03/Analog & Mixed Signal` | `06/Signal Processing` |
| Digital filtering, sampling, FFTs | `06 Control Systems/Signal Processing` | `03 Hardware` |
| Control loops — PID, stability, tuning | `06 Control Systems` | `06/Signal Processing` |
| Board-level buses | `02/Communication Protocols` | `05 Networking` |
| Network stacks — TCP/IP, sockets | `05 Networking` | `02/Communication Protocols` |
| Lung mechanics — compliance, resistance, gas exchange | `04/Respiratory Physiology` | `04/Mechanical Ventilation` |
| Ventilation modes, breath delivery, ventilator-specific behaviour | `04/Mechanical Ventilation` | `04/Respiratory Physiology` |
| Alarm design in general — IEC 60601-1-8 priorities, escalation | `04/Alarm Systems` | `04/Mechanical Ventilation` |
| Risk analysis — ISO 14971, FMEA, hazards | `04/Risk Management` | `02/Fault Handling & Reliability` |
| Firmware security mechanisms and medical cybersecurity | `07 Security` | `05 Networking` |
| Signed images, chain of trust, secure update process | `07/Secure Boot & Firmware Updates` | `02/Boot & Memory` |
| How the bootloader starts the app and where images live in flash | `02/Boot & Memory` | `07/Secure Boot & Firmware Updates` |
| Supply rails, battery backup, power-fail switchover (the hardware) | `03/Power & Batteries` | `02/Low Power` |
| Sleep modes, clock gating, reducing firmware power draw | `02/Low Power` | `03/Power & Batteries` |
| Emissions, immunity, IEC 60601-1-2 testing | `03/EMC` | `03/PCB & Signal Integrity` |
| Board layout, grounding, trace impedance | `03/PCB & Signal Integrity` | `03/EMC` |
| Models on microcontrollers — quantization, inference runtimes, memory budgets | `09 AI & Machine Learning/TinyML` | `02 Embedded Systems` |
| Classic filtering and feature extraction (FFT, windowing) feeding a model | `06 Control Systems/Signal Processing` | `09 AI & Machine Learning` |
| The maths behind it all — linear algebra, calculus, statistics | `08 Math & Physics` | `09 AI & Machine Learning` |
