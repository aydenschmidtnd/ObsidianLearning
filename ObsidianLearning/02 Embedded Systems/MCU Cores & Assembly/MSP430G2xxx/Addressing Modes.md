# **Register Mode**
Syntax: Rn

This is where registers are explicitly stated in the assembler code.

Example: 
MOV | r10, r11

This moves the contents of r10 to r11

# **Indexed Mode**
Syntax: X(Rn)

This is where the address is stated by an offset of X from R(n). So 2(R2) would be addressing (R2 + 2).

Example:
MOV | 2(R5), 6(R6)

This moves the contents of R5 + 2 to R6 + 6

# **Symbolic Mode**
Syntax: ADDR

MOV | EDE, TONI -> MOV | X(PC), Y(PC)

Example: 

EDE = 0F016h
TONI = 01114h

MOV | EDE, TONI

# **Absolute Mode**
Syntax: &ADDR

Same as symbolic except its an absolute address 

Example:

MOV | &EDE, &TONI

# **Indirect Register Mode**
Syntax: @Rn

Rn is used as a pointer to the operand.

Example:

MOV.B | @R10, 0(R11)

# **Indirect AutoIncrement Mode**
Syntax: @Rn+

For byte operations, Rn is incremented by 1, for word operations by 2.
Auto incrementing of the register contents occurs after the operand is fetched. 

# **Immediate Mode**
Syntax: \#N

This just uses an immediate constant after the pound symbol.
