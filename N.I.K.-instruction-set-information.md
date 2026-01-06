N.I.K. Computer = Nik's Instructable Kilobyte Computer

N.I.K.'s list of components:
* 128 16-bit words of Random Access Memory ("RAM")
* 384 words of ROM, totaling exactly 8192 bits (a "kilobyte") of memory (despite this computer not using 8-bit bytes...)
* 16 input levers ("input")
* A 16-bit output register ("output")
* Program counter register ("Counter")
* An A-register ("A") which holds 1 word.
* A B-register ("B") which holds 1 word.
* Arithmetic and Logic Unit ("ALU") which can perform arithmetic or logical operations on A and B:
1. * 	Add
1. * 	Subtract
1. * 	XOR
1. * 	AND
1. * 	decided against OR and right-shift due to hardware complications

The instruction set utilizes different operation sub-types, and different read/write modes, that can be combined in any way. However only some instruction types actually read or write any data, and only some operation types actually have any sub-types.

A single computer instruction is composed of an initial 16-bit operation code, followed by zero, one, or two 16-bit operands. The quantity of operands is variable depending on which operation code was specified. These operands hold extra data that can be copied as data, or utilized as memory addresses.

This means that how many computer clock cycles an instruction takes to execute is dependent on which sub-modes of instruction you're processing.
For this reason, only delta timing values are provided (**ehh, they're not provided yet, because the computer isn't done yet**)for each type and sub-type of instruction, rather than absolute values for every possible instruction you could write. To find the absolute timing for an instruction, add all the deltas together.


***

Below is a list of the operation types, and their binary representations.

`-` denotes bits that will be ignored by the computer for this operation  
`x` denotes variable bits depending which read/write modes are combined into 1 final instruction  
`+` denotes variable bits that specify the instruction sub-type being described in the current paragraph  
```
000000--------- = halt (stop system clock until user resumes, or resets)

111111--------- = Reset (all counters, registers, memory, will be reset to 0, and computer will continue processing)

000111--------- = Nothing (no operation will be performed whatsoever)

100000xxxxxxxxx = Copy (copies data from specified read method, and overwrites that data to specified write method)

100001xxxxxxxxx = CopyZero (Conditional copy operation if ALU output is 0)

100010xxxxxxxxx = CopyOverflow (conditional copy operation if ALU overflow is on)

0100++---------- = mode (This mode sticks until changed again, or system reset) (It is initialized to add)  
   |00			 = add		(add A and B)  
   |01			 = subtract	(subtract A from B)  
   |10			 = and		(AND A and B)  
   |11			 = xor		(XOR A and B)  
					
110000xxxxx----- = OR (will OR A and B, save result to spesified write method)
```

Below is a list of all the read/write modes
```
xxxxxxxxxxx++xxx = Read method (i.e. do you want to read data directly, or treat that data as a memory location for the REAL data you wish to read)
          |00    = direct   (read register is the desired data already)
          |01    = unused   (behaves exactly like "direct")
          |10    = memory   (read register points to a memory address holding the desired data)
          |11    = proxy    (read register points to a memory address holding a memory address holding the data)

xxxxxxxxxxxxx+++ = Read register (which system register to read data from)
            |000 = A
            |001 = B
            |010 = counter (the current execution address of this instruction, not operands)
            |011 = output
            |100 = operand (word of memory immediately following the current instruction)
            |101 = nowhere (the number 0)
            |110 = ALU
            |111 = input


xxxxxx++xxxxxxx = Write methods (same as read methods)
     |00        = direct    (write location is the desired destination (if write location is operand, nothing will be written, because overwriting your instruction's operand is stupid, and this was difficult to implement))
     |01        = unused    (behaves as duplicate of "direct")
     |10        = memory    (this will READ from the specified register, and use it as a memory address for where you want to actually write)
     |11        = proxy     (read from register, use it as a memory address for a memory address for write location)

xxxxxxxx+++xxxxx = Write register
       |000         = A
       |001         = B
       |010         = counter
       |011         = output
       |100         = operand (if read register was also operand, this will look for a 2nd operand)
       |101-111     = nowhere (no operation performed (can be used for timings) (unless write method isn't direct, then this is treated as a read, and behaves as the number 0))
```