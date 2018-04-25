/****************************************************************************/
SBC 6-bit and 5-bit Instruction Set Architecture for 18 bit and for
20 bit FPGA memory architectures
/****************************************************************************/

Registers in the processor
PC = Program Counter
SLOT = Instruction Slot pointer - log2(data path), typically 2 bits
RA = Top of stack and RA register
RB = Next in stack and RB register
RC = Lowest stack register
RX = Index register
RY = Index Register
RK = Prefix register
RI = IRQ return address register
cf = carry flag, boolean
ef = extend flag, boolean, indicated last opcode was EXT otherwise 0
pf = prefix flag, indicated last opcode was PFX otherwise 0
irqf = IRQ flag, set when IRQ has been accepted and jumped to. cleared with
         IRQ opcode which also loads return address

/****************************************************************************/
Every opcode word fetch the processor checks the IRQ inputs bits.  If one of
the bits is set and irqf is not already set and a prefix is not in action then
irqf is set and the program control jumps to address 0x0.  The return address
is put in RI.  When RI is read the irqf flag is cleared.

/****************************************************************************/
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

/****************************************************************************/
Floating Point is FP20 and FP18 depending on architecture
FP16 is 1 sign bit, 5 exponent bits and 10 (+1) mantissa bits
FP18 is 1 sign bit, 6 exponent bits and 11 (+1) mantissa bits
FP20 is 1 sign bit, 7 exponent bits and 12 (+1) mantissa bits
FP32 is 1 sign bit, 8 exponent bits and 23 (+1) mantissa bits

//////////////////////////////////////////////////////////////////////////////
/****************************************************************************/
OPCODE   HEX CODE          DESCRIPTION
/****************************************************************************/
PFX      0x00 ..0x0f       Prefix RK
/----------------------------------------------------------------------------/
RA' = unchanged
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = (pf == 1) ? ((RK <<< 4) | ($inst & $mask)) : $signed($inst & $mask);
PC' = $next_address
SLOT' = $next_address
pf' = 1
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
PSH      0x10              Push to stack
/----------------------------------------------------------------------------/
RA' = RK
RB' = RA
RC' = RB
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
POP      0x11              Pop stack item
/----------------------------------------------------------------------------/
RA' = RB
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
SWP      0x12              Swap Stack
/----------------------------------------------------------------------------/
RA' = RB
RB' = RA
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
DUP      0x13              Duplicate Stack
/----------------------------------------------------------------------------/
RA' = unchanged
RB' = RA
RC' = RB
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
JMP      0x14              Jump to RK
/----------------------------------------------------------------------------/
RA' = unchanged
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = 0
{PC', SLOT'} = RK
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
JPZ      0x15              Jump if RA==0 to RK
/----------------------------------------------------------------------------/
RA' = (RA == 0) ? RB : RA
RB' = (RA == 0) ? RC : RB
RC' = unchanged
RX' = unchanged
RK' = 0
{PC', SLOT'} = (RA == 0) ? RK : $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
JSR      0x16              Jump to subroutine
/----------------------------------------------------------------------------/
RA' = $next_address
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = 0
{PC', SLOT'} = RA
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
NOP      0x17              No-Operation
/----------------------------------------------------------------------------/
RA' = unchanged
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = unchanged
PC' = $next_address
SLOT' = $next_address
pf' = unchanged
cf' = unchanged
ef' = unchanged
irqf' = unchanged

/****************************************************************************/
IRQ      0x18              push IRQ return address
/----------------------------------------------------------------------------/
RA' = RI
RB' = RA
RC' = RB
RX' = unchanged
RK' = 0
RI' = unchanged
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = 0

/****************************************************************************/
ZEQ      0x19              Test for RA == 0
/----------------------------------------------------------------------------/
RA' = (RA == 0) ? 1 : 0
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

After EXT opcode (only exists in 5 bit opcode set) the following 5 bit opcode
is the ALU opcode.  In the 6 bit opcode set the ALU are functions 0x30->0x3f
and do not need an EXT opcode to precede them.

/****************************************************************************/
EXT      0x1F              Extend Opcode (not needed for ISA6)
/----------------------------------------------------------------------------/
RA' = unchanged
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = unchanged
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = if ISA5 then 1 else n/a
irqf' = unchanged

/****************************************************************************/
LDX      0x20              Load RA from $mem(RX+RK)
/----------------------------------------------------------------------------/
RA' = $mem(RX + $signed(RK))
RB' = RA
RC' = RB
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
STX      0x21              Store RA to $mem(RX+RK)
/----------------------------------------------------------------------------/
RA' = RB
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
SWX      0x22              Swap RA and RX
/----------------------------------------------------------------------------/
RA' = RX
RB' = unchanged
RC' = unchanged
RX' = RA
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
AKX      0x23              Add RK to RX
/----------------------------------------------------------------------------/
RA' = unchanged
RB' = unchanged
RC' = unchanged
RX' = RX + $signed(RK)
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
LDY      0x24              Load RA from $mem(RY+RK)
/----------------------------------------------------------------------------/
RA' = $mem(RY + $signed(RK))
RB' = RA
RC' = RB
RX' = unchanged
RY' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
STY      0x25              Store RA to $mem(RY+RK)
/----------------------------------------------------------------------------/
RA' = RB
RB' = RC
RC' = unchanged
RX' = unchanged
RY' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
SWY      0x26              Swap RA and RY
/----------------------------------------------------------------------------/
RA' = RY
RB' = unchanged
RC' = unchanged
RX' = unchanged
RY' = RA
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
AKY      0x27              Add RK to RY
/----------------------------------------------------------------------------/
RA' = unchanged
RB' = unchanged
RC' = unchanged
RX' = unchanged
RY' = RY + $signed(RK)
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
LDA      0x28              Load RA from $mem(RA+RK)
/----------------------------------------------------------------------------/
RA' = $mem(RA + $signed(RK))
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
STA      0x29              Store RB to $mem(RA+RK)
/----------------------------------------------------------------------------/
RA' = RC
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
AKA      0x2A              Add RK to RA
/----------------------------------------------------------------------------/
RA' = RA + $signed(RK)
RB' = unchanged
RC' = unchanged
RX' = unchanged
RY' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
MVD      0x2B              Move data from $mem(RC++) = $mem(RB++); RA--;
/----------------------------------------------------------------------------/
RA' = RA--
RB' = RB++
RC' = RC++
RX' = unchanged
RY' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
ALU Opcodes are below - all operate in one cycle (after EXT for ISA5)
/****************************************************************************/

/****************************************************************************/
ADD      0x30              Signed Add RB to RA with carry out
/----------------------------------------------------------------------------/
RA' = $signed(RB) + $signed(RA)
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = carry out
ef' = 0
irqf' = unchanged

/****************************************************************************/
SUB      0x31              Signed Subtract RB from RA with carry out
/----------------------------------------------------------------------------/
RA' = $signed(RB) + $signed(~RA) + 1
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = carry out
ef' = 0
irqf' = unchanged

/****************************************************************************/
AGB      0x32              Test for RA > RB
/----------------------------------------------------------------------------/
RA' = (RA > RB) ? 1 : 0
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
AND      0x33              Logical bitwise AND of RA and RB
/----------------------------------------------------------------------------/
RA' = RA & RB
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
IOR      0x34              Logical bitwise OR of RA and RB
/----------------------------------------------------------------------------/
RA' = RA | RB
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
XOR      0x35              Logical bitwise eclusive or of RA and RB
/----------------------------------------------------------------------------/
RA' = RA ^ RB
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
MLT      0x36              Full signed multply of RB and RA
/----------------------------------------------------------------------------/
RA' = $msb($signed(RB) * $signed(RA)) 
RB' = $lsb($signed(RB) * $signed(RA))
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
DIV      0x37              Full signed divide of RB and RA
/----------------------------------------------------------------------------/
RA' = $quot($signed(RB) / $signed(RA)) 
RB' = $rem($signed(RB) / $signed(RA))
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
SHR      0x38              Full barrel shift right RA >> RB
/----------------------------------------------------------------------------/
RA' = RA >> RB
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
SHL      0x39              Full barrel shift left RA << RB
/----------------------------------------------------------------------------/
RA' = RA << RB
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
FPA      0x3B              Float Add
/----------------------------------------------------------------------------/
RA' = $float(RA + RB)
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
RI' = unchanged
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
FPM      0x3C              Float Multiply
/----------------------------------------------------------------------------/
RA' = $float(RA * RB)
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
RI' = unchanged
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
FPD      0x3D              Float Divide
/----------------------------------------------------------------------------/
RA' = $float(RA / RB)
RB' = RC
RC' = unchanged
RX' = unchanged
RK' = 0
RI' = unchanged
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
I2F      0x3E              Integer To Float
/----------------------------------------------------------------------------/
RA' = $float(RA)
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = 0
RI' = unchanged
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

/****************************************************************************/
F2I      0x3F              Float To Integer
/----------------------------------------------------------------------------/
RA' = $integer(RA)
RB' = unchanged
RC' = unchanged
RX' = unchanged
RK' = 0
RI' = unchanged
PC' = $next_address
SLOT' = $next_address
pf' = 0
cf' = unchanged
ef' = 0
irqf' = unchanged

//////////////////////////////////////////////////////////////////////////////
ISA5     MSBITS 00 PFX 0x0..0x7
ISA6     MSBITS 00 PFX 0x0..0xF

                           EXT   EXT   EXT
ISA5      01    10    11    00    01    10
ISA6     010   011   100   101   110   111
         ---------------------------------
000      PSH   IRQ   LDX   STA   ADD   SHR
001      POP   ZEQ   STX   AKA   SUB   SHL
010      SWP         SWX   MVD   AGB      
011      DUP         AKX         AND   FPA
100      JMP         LDY         IOR   FPM
101      JPZ         STY         XOR   FPD
110      JSR         AKY         MLT   I2F
111      NOP   EXT*  LDA         DIV   F2I
