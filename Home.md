# SBC 6-bit and 5-bit Instruction Set Architecture for 18 bit and for 20 bit FPGA memory architectures

***

Registers in the processor
* PC = Program Counter
* SLOT = Instruction Slot pointer - log2(data path), typically 2 bits
* RA = Top of stack and RA register
* RB = Next in stack and RB register
* RC = Lowest stack register
* RX = Index register
* RK = Prefix register
* RI = IRQ return address register
* cf = carry flag, boolean
* ef = extend flag, boolean, indicated last opcode was EXT otherwise 0
* pf = prefix flag, indicated last opcode was PFX otherwise 0
* irqf = IRQ flag, set when IRQ has been accepted and jumped to. cleared with IRQ opcode which also loads return address

***

Notes
* $inst is the 5/6-bit opcode in the current word pointed to by SLOT
* $signed() means make a sign extended result
* $float() means return floating point
* $integer() means return integer
* $next_address is the next {PC, SLOT} address
* $mask is 0xf for ISA5 and 0x1f for ISA6
* $msb are the most significant bits
* $lsb are the least significant bits
* Registers with a tick after them e.g. RA' are the value after the opcode is executed.
* Registers or flags with a tilde (~) before mean the bitwise inverse.
* <<< means signed shift left

***

Floating Point is FP20 and FP18 depending on architecture
FP18 is 1 sign bit, 6 exponent bits and 11 (+1) mantissa bits
FP20 is 1 sign bit, 7 exponent bits and 12 (+1) mantissa bits

# OPCODES

## PFX      0x00 ..0x0f       Prefix RK
* RA' = unchanged
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RK' = (pf == 1) ? ((RK <<< 4) | ($inst & $mask)) : $signed($inst & $mask);
* PC' = $next_address
* SLOT' = $next_address
* pf' = 1
* cf' = unchanged
* ef' = 0

## PSH      0x10              Push to stack
* RA' = RK
* RB' = RA
* RC' = RB
* RX' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0

## LDX      0x11              Load RA from $mem(RX+RK)
* RA' = $mem(RX + $signed(RK))
* RB' = RA
* RC' = RB
* RX' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0

## STX      0x12              Store RA to $mem(RX+RK)

* RA' = RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0

## LDA      0x13              Load RA from $mem(RA+RK)
* RA' = $mem(RA + $signed(RK))
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0

## STA      0x14              Store RB to $mem(RA+RK)
* RA' = RC
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0

## SWP      0x15              Swap Stack
* RA' = RB
* RB' = RA
* RC' = unchanged
* RX' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0

## DUP      0x16              Duplicate Stack
* RA' = unchanged
* RB' = RA
* RC' = RB
* RX' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0

## SWX      0x17              Swap RA and RX
* RA' = RX
* RB' = unchanged
* RC' = unchanged
* RX' = RA
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0

## POP      0x18              Pop stack item
* RA' = RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0

## AKA      0x19              Add RK to RA

* RA' = RA + $signed(RK)
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0


## AKX      0x1A              Add RK to RX

*  RA' = unchanged
*  RB' = unchanged
*  RC' = unchanged
*  RX' = RX + $signed(RK)
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## JMP      0x1B              Jump to RK
 
*  RA' = unchanged
*  RB' = unchanged
*  RC' = unchanged
*  RX' = unchanged
*  RK' = unchanged
*  {PC', SLOT'} = RK
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

##  JPZ      0x1C              Jump if RA==0 to RK
*  RA' = (RA == 0) ? RB : RA
*  RB' = (RA == 0) ? RC : RB
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  {PC', SLOT'} = (RA == 0) ? RK : $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## JSR      0x1D              Jump to subroutine
*  RA' = $next_address
*  RB' = unchanged
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  {PC', SLOT'} = RA
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## NOP      0x1E              No-Operation
*  RA' = unchanged
*  RB' = unchanged
*  RC' = unchanged
*  RX' = unchanged
*  RK' = unchanged
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = unchanged
*  cf' = unchanged
*  ef' = unchanged

*  After EXT opcode (only exists in 5 bit opcode set) the following 5 bit opcode
*  is the ALU opcode.  In the 6 bit opcode set the ALU are functions 0x20->0x3f
*  and do not need an EXT opcode to precede them.

## EXT      0x1F              Extend Opcode (not needed for ISA6)
*  RA' = unchanged
*  RB' = unchanged
*  RC' = unchanged
*  RX' = unchanged
*  RK' = unchanged
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = if ISA5 then 1 else n/a

##  ALU Opcodes are below - all operate in one cycle (after EXT for ISA5)

## ADD      0x00              Signed Add RB to RA with carry out
*  RA' = $signed(RB) + $signed(RA)
*  RB' = RC
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = carry out
*  ef' = 0

## ADC      0x01              Signed Add RB to RA with carry in and out
*  RA' = $signed(RB) + $signed(RA) + cf
*  RB' = RC
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = carry out
*  ef' = 0

## SUB      0x02              Signed Subtract RB from RA with carry out
*  RA' = $signed(RB) + $signed(~RA) + 1
*  RB' = RC
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = carry out
*  ef' = 0

## AND      0x03              Logical bitwise AND of RA and RB
*  RA' = RA & RB
*  RB' = RC
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## IOR      0x04              Logical bitwise OR of RA and RB
*  RA' = RA | RB
*  RB' = RC
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## XOR      0x05              Logical bitwise exclusive or of RA and RB
*  RA' = RA ^ RB
*  RB' = RC
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## MLT      0x06              Full signed multiply of RB and RA
*  RA' = $msb($signed(RB) * $signed(RA)) 
*  RB' = $lsb($signed(RB) * $signed(RA))
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## LSR      0x07              Signed logical bitwise shift right with carry
*  RA' = (RA >> 1)
*  RB' = unchanged
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = $lsb(RA)
*  ef' = 0

## ZEQ      0x08              Test for RA == 0
*  RA' = (RA == 0) ? 1 : 0
*  RB' = unchanged
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## AGB      0x09              Test for RA > RB
*  RA' = (RA > RB) ? 1 : 0
*  RB' = unchanged
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## IRQ      0x0A              push IRQ return address
*  RA' = RI
*  RB' = RA
*  RC' = RB
*  RX' = unchanged
*  RK' = 0
*  RI' = unchanged
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## FPA      0x0B              Float Add
*  RA' = $float(RA + RB)
*  RB' = RC
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  RI' = unchanged
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## FPM      0x0C              Float Multiply
*  RA' = $float(RA * RB)
*  RB' = RC
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  RI' = unchanged
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## FPD      0x0D              Float Multiply
*  RA' = $float(RA / RB)
*  RB' = RC
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  RI' = unchanged
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## I2F      0x0E              Integer To Float
*  RA' = $float(RA)
*  RB' = unchanged
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  RI' = unchanged
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

## F2I      0x0F              Float To Integer
*  RA' = $integer(RA)
*  RB' = unchanged
*  RC' = unchanged
*  RX' = unchanged
*  RK' = 0
*  RI' = unchanged
*  PC' = $next_address
*  SLOT' = $next_address
*  pf' = 0
*  cf' = unchanged
*  ef' = 0

        PFX0 = 0x00,    PSH = 0x10,     LDX = 0x20,      ADD = 0x30,     
        PFX1 = 0x01,    SWP = 0x11,     STX = 0x21,      ADC = 0x31,
        PFX2 = 0x02,    DUP = 0x12,     SWX = 0x22,      SUB = 0x32,
        PFX3 = 0x03,    POP = 0x13,     AKX = 0x23,      AGB = 0x33,
        PFX4 = 0x04,    JMP = 0x14,     LDY = 0x24,      AND = 0x34,
        PFX5 = 0x05,    JPZ = 0x15,     STY = 0x25,      IOR = 0x35,
        PFX6 = 0x06,    JSR = 0x16,     SWY = 0x26,      XOR = 0x36,
        PFX7 = 0x07,    NOP = 0x17,     AKY = 0x27,      MLT = 0x37,
        PFX8 = 0x08,    IRQ = 0x18,     AKA = 0x28,      DIV = 0x38,
        PFX9 = 0x09,    LDA = 0x19,     SHR = 0x29,       
        PFXA = 0x0A,    STA = 0x1A,     SHL = 0x2A,       
        PFXB = 0x0B,                    ZEQ = 0x2B,      FPA = 0x3B,
        PFXC = 0x0C,                    LSR = 0x2C,      FPM = 0x3C,
        PFXD = 0x0D,                                     FPD = 0x3D,
        PFXE = 0x0E,                                     I2F = 0x3E,
        PFXF = 0x0F,                                     F2I = 0x3F,
 