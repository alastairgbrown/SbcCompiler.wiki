# SBC 6-bit and 5-bit Instruction Set Architecture for 18 bit and for 20 bit FPGA memory architectures

Registers in the processor
* PC = Program Counter
* SLOT = Instruction Slot pointer - log2(data path), typically 2 bits
* RA = Top of stack and RA register
* RB = Next in stack and RB register
* RC = Lowest stack register
* RX = Index register
* RY = Index Register
* RK = Prefix register
* RI = IRQ return address register
* cf = carry flag, boolean
* ef = extend flag, boolean, indicated last opcode was EXT otherwise 0
* pf = prefix flag, indicated last opcode was PFX otherwise 0
* irqf = IRQ flag, set when IRQ has been accepted and jumped to. cleared with IRQ opcode which also loads return address

***
NOTES :

Every opcode word fetch the processor checks the IRQ inputs bits.  If one of
the bits is set and irqf is not already set and a prefix is not in action then
irqf is set and the program control jumps to address 0x0.  The return address
is put in RI.  When RI is read the irqf flag is cleared.

***

$inst is the 5/6-bit opcode in the current word pointed to by SLOT
$signed() means make a sign extended result
$float() means return floating point
$integer() means return integer
$next_address is the next {PC, SLOT} address
$mask is 0xf for ISA5 and 0x1f for ISA6
$msb are the most significant bits
$lsb are the least significant bits

Registers with a tick after them e.g. RA' are the value after the opcode is
executed.
Registers or flags with a tilde (~) before mean the bitwise inverse.
<<< means signed shift left

***
Floating Point is FP20 and FP18 depending on architecture
FP16 is 1 sign bit, 5 exponent bits and 10 (+1) mantissa bits
FP18 is 1 sign bit, 6 exponent bits and 11 (+1) mantissa bits
FP20 is 1 sign bit, 7 exponent bits and 12 (+1) mantissa bits
FP32 is 1 sign bit, 8 exponent bits and 23 (+1) mantissa bits

# OPCODES

## PFX      0x00 ..0x0f       Prefix RK
* RA' = unchanged
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = (pf == 1) ? ((RK <<< 4) | ($inst & $mask)) : $signed($inst & $mask);
* PC' = $next_address
* SLOT' = $next_address
* pf' = 1
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## PSH      0x10              Push to stack
* RA' = RK
* RB' = RA
* RC' = RB
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## POP      0x11              Pop stack item
* RA' = RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## SWP      0x12              Swap Stack
* RA' = RB
* RB' = RA
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## DUP      0x13              Duplicate Stack
* RA' = unchanged
* RB' = RA
* RC' = RB
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## JMP      0x14              Jump to RK
* RA' = unchanged
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* {PC', SLOT'} = RK
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## JPZ      0x15              Jump if RA==0 to RK
* RA' = (RA == 0) ? RB : RA
* RB' = (RA == 0) ? RC : RB
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* {PC', SLOT'} = (RA == 0) ? RK : $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## JSR      0x16              Jump to subroutine
* RA' = $next_address
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* {PC', SLOT'} = RA
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## NOP      0x17              No-Operation
* RA' = unchanged
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = unchanged
* PC' = $next_address
* SLOT' = $next_address
* pf' = unchanged
* cf' = unchanged
* ef' = unchanged
* irqf' = unchanged

## RTI      0x18              Return from Interrupt
* RA' = unchanged
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* RI' = unchanged
* {PC', SLOT'} = RI
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = 0

## ZEQ      0x19              Test for RA == 0
* RA' = (RA == 0) ? 1 : 0
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

***
After EXT opcode (only exists in 5 bit opcode set) the following 5 bit opcode
is the ALU opcode.  In the 6 bit opcode set the ALU are functions 0x30->0x3f
and do not need an EXT opcode to precede them.

## EXT      0x1F              Extend Opcode (not needed for ISA6)
* RA' = unchanged
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = unchanged
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = if ISA5 then 1 else n/a
* irqf' = unchanged
***

## LDX      0x20              Load RA from $mem(RX+RK)
* RA' = $mem(RX + $signed(RK))
* RB' = RA
* RC' = RB
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## STX      0x21              Store RA to $mem(RX+RK)
* RA' = RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## PUX      0x22              Push RX
* RA' = RX
* RB' = RA
* RC' = RB
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## POX      0x23              Pop RX
* RA' = RB
* RB' = RC
* RC' = unchanged
* RX' = RA
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## AKX      0x24              Add RK to RX
* RA' = unchanged
* RB' = unchanged
* RC' = unchanged
* RX' = RX + $signed(RK)
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## LDY      0x25              Load RA from $mem(RY+RK)
* RA' = $mem(RY + $signed(RK))
* RB' = RA
* RC' = RB
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## STY      0x26              Store RA to $mem(RY+RK)
* RA' = RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## PUY      0x27              Push RY
* RA' = RY
* RB' = RA
* RC' = RB
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## POY      0x28              Pop RY
* RA' = RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = RA
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## AKY      0x29              Add RK to RY
* RA' = unchanged
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = RY + $signed(RK)
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## LDA      0x2A              Load RA from $mem(RA+RK)
* RA' = $mem(RA + $signed(RK))
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## STA      0x2B              Store RB to $mem(RA+RK)
* RA' = RC
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## AKA      0x2C              Add RK to RA
* RA' = RA + $signed(RK)
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## MFD      0x2D              Move forward data from $mem(RC++) = $mem(RB++); RA--;
* RA' = RA == 0 ? unchanged : RA - 1
* RB' = RA == 0 ? unchanged : RB + 1
* RC' = RA == 0 ? unchanged : RC + 1
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = RA == 0 ? $next_address : unchanged
* SLOT' = RA == 0 ? $next_address : unchanged
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## MBD      0x2E              Move backward data from $mem(RC--) = $mem(RB--); RA--;
* RA' = RA == 0 ? unchanged : RA - 1
* RB' = RA == 0 ? unchanged : RB - 1
* RC' = RA == 0 ? unchanged : RC - 1
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = RA == 0 ? $next_address : unchanged
* SLOT' = RA == 0 ? $next_address : unchanged
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

***
# ALU Opcodes are below - these can be multi-cycle
***

## ADD      0x30              Signed Add RB to RA with carry out
* RA' = $signed(RB) + $signed(RA)
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = carry out
* ef' = 0
* irqf' = unchanged

## SUB      0x31              Signed Subtract RB from RA with carry out
* RA' = $signed(RB) + $signed(~RA) + 1
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = carry out
* ef' = 0
* irqf' = unchanged

## AGB      0x32              Test for RA > RB
* RA' = (RA > RB) ? 1 : 0
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## AND      0x33              Logical bitwise AND of RA and RB
* RA' = RA & RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## IOR      0x34              Logical bitwise OR of RA and RB
* RA' = RA | RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## XOR      0x35              Logical bitwise eclusive or of RA and RB
* RA' = RA ^ RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## MLT      0x36              Full signed multply of RB and RA
* RA' = $msb($signed(RB) * $signed(RA)) 
* RB' = $lsb($signed(RB) * $signed(RA))
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## DIV      0x37              Full signed divide of RB and RA
* RA' = $quot($signed(RB) / $signed(RA)) 
* RB' = $rem($signed(RB) / $signed(RA))
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## SHR      0x38              Full barrel shift right RA >> RB
* RA' = RA >> RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## SHL      0x39              Full barrel shift left RA << RB
* RA' = RA << RB
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## FPA      0x3B              Float Add
* RA' = $float(RA + RB)
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* RI' = unchanged
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## FPM      0x3C              Float Multiply
* RA' = $float(RA * RB)
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* RI' = unchanged
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## FPD      0x3D              Float Divide
* RA' = $float(RA / RB)
* RB' = RC
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* RI' = unchanged
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## I2F      0x3E              Integer To Float
* RA' = $float(RA)
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* RI' = unchanged
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

## F2I      0x3F              Float To Integer
* RA' = $integer(RA)
* RB' = unchanged
* RC' = unchanged
* RX' = unchanged
* RY' = unchanged
* RK' = 0
* RI' = unchanged
* PC' = $next_address
* SLOT' = $next_address
* pf' = 0
* cf' = unchanged
* ef' = 0
* irqf' = unchanged

***
        PFX0 = 0x00,    PSH = 0x10,     LDX = 0x20,      ADD = 0x30,     
        PFX1 = 0x01,    POP = 0x11,     STX = 0x21,      SUB = 0x31,
        PFX2 = 0x02,    SWP = 0x12,     PUX = 0x22,      AGB = 0x32,
        PFX3 = 0x03,    DUP = 0x13,     POX = 0x23,      AND = 0x33,
        PFX4 = 0x04,    JMP = 0x14,     AKX = 0x24,      IOR = 0x34,
        PFX5 = 0x05,    JPZ = 0x15,     LDY = 0x25,      XOR = 0x35,
        PFX6 = 0x06,    JSR = 0x16,     STY = 0x26,      MLT = 0x36,
        PFX7 = 0x07,    NOP = 0x17,     PUY = 0x27,      DIV = 0x37,
        PFX8 = 0x08,    IRQ = 0x18,     POY = 0x28,      SHR = 0x38,
        PFX9 = 0x09,    ZEQ = 0x19,     AKY = 0x29,      SHL = 0x39,
        PFXA = 0x0A,                    LDA = 0x2A,
        PFXB = 0x0B,                    STA = 0x2B,      FPA = 0x3B,
        PFXC = 0x0C,                    AKA = 0x2C,      FPM = 0x3C,
        PFXD = 0x0D,                    MFD = 0x2D,      FPD = 0x3D,
        PFXE = 0x0E,                    MBD = 0x2E,      I2F = 0x3E,
        PFXF = 0x0F,    EXT = 0x1F,                      F2I = 0x3F,
