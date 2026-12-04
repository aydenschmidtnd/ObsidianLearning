V:
	Overflow bit.

SCG1:
	System clock generator 1. When set turns off SMCLK.

SCG0:
	System clock generator 0. When set, turns off DCO dc generator, if DCOCLK is not used for MCLK or SMCLK.

OSCOFF:
	Oscillator Off. When set, turns off the LFXT1 crystal oscillator, when LFXT1CLK is not used for MCLK or SMCLK.

GIE:
	General interrupt enable. When set, enables maskable interrupts. When reset, all maskable interrupts are disabled.

N:
	Negative bit. Set when the result of a byte or word operation is negative and cleared when the result is not negative.

Z:
	Zero bit. Set when result of a byte or word operation is 0 and cleared when the result is not 0.

C:
	Carry bit. Set when the result of a byte or word operation produced a carry and cleared when no carry occurred.