The PIC32 family instruction set complies with the MIPS32 Release 2 instruction set architecture.  Refer to "MIPS32 Architecture for Programmers Volume II: The MIPS32 Instruction Set" at www.mips.com for more information.

Instruction | Description                                 | Function
------------|---------------------------------------------|--------------------
ADD         | Integer Add                                 | Rd = Rs + Rt
ADDI        | Integer Add Immediate                       | Rt = Rs + Immed
ADDIU       | Unsigned Integer Add Immediate              | Rt = Rs +u Immed
ADDIUPC     | Unsigned Integer Add Immediate to PC <br> (MIPS16e only) | Rt = PC +u Immed
ADDU        | Unsigned Integer Add                        | Rd = Rs +u Rt
AND         | Logical AND                                 | Rd = Rs & Rt
ANDI        | Logical AND Immediate                       | Rt = Rs & Immed[15:0]
B           | Unconditional Branch <br> (Assembler idiom for: BEQ r0, r0, offset) | PC += (signed)offset
BAL         | Branch and Link <br> (Assembler idiom for: BGEZAL r0, offset) | GPR[31] = PC + 8 <br> PC += (signed)offset
BEQ         | Branch On Equal                             | if Rs == Rt <br> PC += (signed)offset
BEQL        | Branch On Equal Likely                      | if Rs == Rt <br> &nbsp;&nbsp; PC += (signed)offset <br> else <br> &nbsp;&nbsp; Ignore Next Instruction
BGEZ        | Branch on Greater Than or Equal To Zero     | if !Rs[31] <br> &nbsp;&nbsp; PC += (signed)offset
BGEZAL      | Branch on Greater Than or <br> Equal To Zero And Link | GPR[31] = PC + 8 <br> if !Rs[31] <br> &nbsp;&nbsp; PC += (signed)offset
BGEZALL     | Branch on Greater Than or                   | GPR[31] = PC + 8
            | Equal To Zero And Link Likely               | if !Rs[31]
            |                                             | &nbsp;&nbsp; PC += (signed)offset
            |                                             | else
            |                                             | &nbsp;&nbsp; Ignore Next Instruction
BGEZL       | Branch on Greater Than or                   | if !Rs[31]
            | Equal To Zero Likely                        | &nbsp;&nbsp; PC += (signed)offset
            |                                             | else
            |                                             | &nbsp;&nbsp; Ignore Next Instruction
BGTZ        | Branch on Greater Than Zero                 | if !Rs[31] && Rs != 0
            |                                             | &nbsp;&nbsp; PC += (signed)offset
BGTZL       | Branch on Greater Than Zero Likely          | if !Rs[31] && Rs != 0
            |                                             | &nbsp;&nbsp; PC += (signed)offset
            |                                             | else
            |                                             | &nbsp;&nbsp; Ignore Next Instruction
BLEZ        | Branch on Less Than or Equal to Zero        | if Rs[31] &#124;&#124; Rs == 0
            |                                             | &nbsp;&nbsp; PC += (signed)offset
BLEZL       | Branch on Less Than or Equal to Zero Likely | if Rs[31] &#124;&#124; Rs == 0
            |                                             | &nbsp;&nbsp; PC += (signed)offset
            |                                             | else
            |                                             | &nbsp;&nbsp; Ignore Next Instruction
BLTZ        | Branch on Less Than Zero                    | if Rs[31]
            |                                             | &nbsp;&nbsp; PC += (signed)offset
BLTZAL      | Branch on Less Than Zero And Link           | GPR[31] = PC + 8
            |                                             | if Rs[31]
            |                                             | &nbsp;&nbsp; PC += (signed)offset
BLTZALL     | Branch on Less Than Zero And Link Likely    | GPR[31] = PC + 8
            |                                             | if Rs[31]
            |                                             | &nbsp;&nbsp; PC += (signed)offset
            |                                             | else
            |                                             | &nbsp;&nbsp; Ignore Next Instruction
BLTZL       | Branch on Less Than Zero Likely             | if Rs[31]
            |                                             | &nbsp;&nbsp; PC += (signed)offset
            |                                             | else
            |                                             | &nbsp;&nbsp; Ignore Next Instruction
BNE         | Branch on Not Equal                         | if Rs != Rt
            |                                             | &nbsp;&nbsp; PC += (signed)offset
BNEL        | Branch on Not Equal Likely                  | if Rs != Rt
            |                                             | &nbsp;&nbsp; PC += (signed)offset
            |                                             | else
            |                                             | &nbsp;&nbsp; Ignore Next Instruction
BREAK       | Breakpoint Break Exception                  | 
CLO         | Count Leading Ones                          | Rd = NumLeadingOnes(Rs)
CLZ         | Count Leading Zeroes                        | Rd = NumLeadingZeroes(Rs)
COP0        | Coprocessor 0 Operation                     | See Software User's Manual
DERET       | Return from Debug Exception                 | PC = DEPC
            |                                             | Exit Debug Mode
DI          | Atomically Disable Interrupts               | Rt = Status; Status.IE = 0
DIV         | Divide                                      | LO = (signed)Rs / (signed)Rt
            |                                             | HI = (signed)Rs % (signed)Rt
DIVU        | Unsigned Divide                             | LO = (uns)Rs / (uns)Rt
            |                                             | HI = (uns)Rs % (uns)Rt
EHB         | Execution Hazard Barrier                    | Stop instruction execution
            |                                             | until execution hazards
            |                                             | are cleared
EI          | Atomically Enable Interrupts                | Rt = Status; StatusIE = 1
ERET        | Return from Exception                       | if SR[2]
            |                                             | &nbsp;&nbsp; PC = ErrorEPC
            |                                             | &nbsp;&nbsp; SR[2] = 0
            |                                             | else
            |                                             | &nbsp;&nbsp; PC = EPC
            |                                             | &nbsp;&nbsp; SR[1] = 0
            |                                             | LL = 0
EXT         | Extract Bit Field                           | Rt = ExtractField(Rs, pos, size)
INS         | Insert Bit Field                            | Rt = InsertField(Rs, Rt, pos, size)
J           | Unconditional Jump                          | PC = PC[31:28] &#124;&#124; offset<<2
JAL         | Jump and Link                               | GPR[31] = PC + 8
            |                                             | PC = PC[31:28] &#124;&#124; offset<<2
JALR        | Jump and Link Register                      | Rd = PC + 8
            |                                             | PC = Rs
JALR.HB     | Jump and Link Register with Hazard Barrier  | Like JALR, but also clears
            |                                             | execution and instruction hazards
JALRC       | Jump and Link Register Compact - do not     | Rd = PC + 2
            | execute instruction in jump delay slot      | PC = Rs
            | (MIPS16e only)                              | 
JR          | Jump Register                               | PC = Rs
JR.HB       | Jump Register with Hazard Barrier           | Like JR, but also clears execution
            |                                             | and instruction hazards
JRC         | Jump Register Compact - do not execute      | PC = Rs
            | instruction in jump delay slot              |  
            | (MIPS16e only)                              | 
LB          | Load Byte                                   | Rt = (byte)Mem[Rs+offset]
LBU         | Unsigned Load Byte                          | Rt = (ubyte))Mem[Rs+offset]
LH          | Load Halfword                               | Rt = (half)Mem[Rs+offset]
LHU         | Unsigned Load Halfword                      | Rt = (uhalf)Mem[Rs+offset]
LL          | Load Linked Word                            | Rt = Mem[Rs+offset]
            |                                             | LL = 1
            |                                             | LLAdr = Rs + offset
LUI         | Load Upper Immediate                        | Rt = immediate << 16
LW          | Load Word                                   | Rt = Mem[Rs+offset]
LWPC        | Load Word, PC relative                      | Rt = Mem[PC+offset]
LWL         | Load Word Left                              | See Architecture Reference Manual
LWR         | Load Word Right                             | See Architecture Reference Manual
MADD        | Multiply-Add                                | HI &#124; LO += (signed)Rs * (signed)Rt
MADDU       | Multiply-Add Unsigned                       | HI &#124; LO += (uns)Rs * (uns)Rt
MFC0        | Move From Coprocessor 0                     | Rt = CPR[0, Rd, sel]
MFHI        | Move From HI                                | Rd = HI
MFLO        | Move From LO                                | Rd = LO
MOVN        | Move Conditional on Not Zero                | if Rt != 0 then
            |                                             | &nbsp;&nbsp; Rd = Rs
MOVZ        | Move Conditional on Zero                    | if Rt = 0 then
            |                                             | &nbsp;&nbsp; Rd = Rs
MSUB        | Multiply-Subtract                           | HI &#124; LO -= (signed)Rs * (signed)Rt
MSUBU       | Multiply-Subtract Unsigned                  | HI &#124; LO -= (uns)Rs * (uns)Rt
MTC0        | Move To Coprocessor 0                       | CPR[0, n, Sel] = Rt
MTHI        | Move To HI                                  | HI = Rs
MTLO        | Move To LO                                  | LO = Rs
MUL         | Multiply with register write                | HI &#124; LO = Unpredictable
            |                                             | Rd = ((signed)Rs * (signed)Rt) [31:0]
MULT        | Integer Multiply                            | HI &#124; LO = (signed)Rs * (signed)Rd
MULTU       | Unsigned Multiply                           | HI &#124; LO = (uns)Rs * (uns)Rd
NOP         | No Operation                                | 
            | (Assembler idiom for: SLL r0, r0, r0)       | 
NOR         | Logical NOR                                 | Rd = ~(Rs &#124; Rt)
OR          | Logical OR                                  | Rd = Rs &#124; Rt
ORI         | Logical OR Immediate                        | Rt = Rs &#124; Immed
RDHWR       | Read Hardware Register                      | Allows unprivileged access
            |                                             | to registers enabled by
            |                                             | HWREna register
RDPGPR      | Read GPR from Previous Shadow Set           | Rt = SGPR[SRSCtl.PSS, Rd]
RESTORE     | Restore registers and deallocate stack      | See Architecture Reference Manual
            | frame (MIPS16e only)                        | 
ROTR        | Rotate Word Right                           | Rd = Rt[sa-1..0] &#124;&#124; Rt[31..sa]
ROTRV       | Rotate Word Right Variable                  | Rd = Rt[Rs-1..0] &#124;&#124; Rt[31..Rs]
SAVE        | Save registers and allocate stack frame     | See Architecture Reference Manual
            | (MIPS16e only)                              | 
SB          | Store Byte                                  | (byte)Mem[Rs+offset] = Rt
SC          | Store Conditional Word                      | if LL = 1
            |                                             | &nbsp;&nbsp; mem[Rs+offset] = Rt
            |                                             | Rt = LL
SDBBP       | Software Debug Break Point                  | Trap to SW Debug Handler
SEB         | Sign-Extend Byte                            | Rd = (byte)Rs
SEH         | Sign-Extend Half                            | Rd = (half)Rs
SH          | Store Half                                  | (half)Mem[Rs+offset] = Rt
SLL         | Shift Left Logical                          | Rd = Rt << sa
SLLV        | Shift Left Logical Variable                 | Rd = Rt << Rs[4:0]
SLT         | Set on Less Than                            | if (signed)Rs < (signed)Rt
            |                                             | &nbsp;&nbsp; Rd = 1
            |                                             | else
            |                                             | &nbsp;&nbsp; Rd = 0
SLTI        | Set on Less Than Immediate                  | if (signed)Rs < (signed)Immed
            |                                             | &nbsp;&nbsp; Rt = 1
            |                                             | else
            |                                             | &nbsp;&nbsp; Rt = 0
SLTIU       | Set on Less Than Immediate Unsigned         | if (uns)Rs < (uns)Immed
            |                                             | &nbsp;&nbsp; Rt = 1
            |                                             | else
            |                                             | &nbsp;&nbsp; Rt = 0
SLTU        | Set on Less Than Unsigned                   | if (uns)Rs < (uns)Immed
            |                                             | &nbsp;&nbsp; Rd = 1
            |                                             | else
            |                                             | &nbsp;&nbsp; Rd = 0
SRA         | Shift Right Arithmetic                      | Rd = (signed)Rt >> sa
SRAV        | Shift Right Arithmetic Variable             | Rd = (signed)Rt >> Rs[4:0]
SRL         | Shift Right Logical                         | Rd = (uns)Rt >> sa
SRLV        | Shift Right Logical Variable                | Rd = (uns)Rt >> Rs[4:0]
SSNOP       | Superscalar Inhibit No Operation            | NOP
SUB         | Integer Subtract                            | Rt = (signed)Rs - (signed)Rd
SUBU        | Unsigned Subtract                           | Rt = (uns)Rs - (uns)Rd
SW          | Store Word                                  | Mem[Rs+offset] = Rt
SWL         | Store Word Left                             | See Architecture Reference Manual
SWR         | Store Word Right                            | See Architecture Reference Manual
SYNC        | Synchronize                                 | See Software User's Manual
SYSCALL     | System Call                                 | SystemCallException
TEQ         | Trap if Equal                               | if Rs == Rt
            |                                             | &nbsp;&nbsp; TrapException
TEQI        | Trap if Equal Immediate                     | if Rs == (signed)Immed
            |                                             | &nbsp;&nbsp; TrapException
TGE         | Trap if Greater Than or Equal               | if (signed)Rs >= (signed)Rt
            |                                             | &nbsp;&nbsp; TrapException
TGEI        | Trap if Greater Than or Equal Immediate     | if (signed)Rs >= (signed)Immed
            |                                             | &nbsp;&nbsp; TrapException
TGEIU       | Trap if Greater Than or                     | if (uns)Rs >= (uns)Immed
            | Equal Immediate Unsigned                    | &nbsp;&nbsp; TrapException
TGEU        | Trap if Greater Than or Equal Unsigned      | if (uns)Rs >= (uns)Rt
            |                                             | &nbsp;&nbsp; TrapException
TLT         | Trap if Less Than                           | if (signed)Rs < (signed)Rt
            |                                             | &nbsp;&nbsp; TrapException
TLTI        | Trap if Less Than Immediate                 | if (signed)Rs < (signed)Immed
            |                                             | &nbsp;&nbsp; TrapException
TLTIU       | Trap if Less Than Immediate Unsigned        | if (uns)Rs < (uns)Immed
            |                                             | &nbsp;&nbsp; TrapException
TLTU        | Trap if Less Than Unsigned                  | if (uns)Rs < (uns)Rt
            |                                             | &nbsp;&nbsp; TrapException
TNE         | Trap if Not Equal                           | if Rs != Rt
            |                                             | &nbsp;&nbsp; TrapException
TNEI        | Trap if Not Equal Immediate                 | if Rs != (signed)Immed
            |                                             | &nbsp;&nbsp; TrapException
WAIT        | Wait for Interrupts                         | Stall until interrupt occurs
WRPGPR      | Write to GPR in Previous Shadow Set         | SGPR[SRSCtl.PSS, Rd] = Rt
WSBH        | Word Swap Bytes Within Halfwords            | Rd = Rt23..16 &#124;&#124; Rt31..24 &#124;&#124; Rt7..0 &#124;&#124; Rt15..8
XOR         | Exclusive OR                                | Rd = Rs ^ Rt
XORI        | Exclusive OR Immediate                      | Rt = Rs ^ (uns)Immed
ZEB         | Zero-extend byte (MIPS16e only)             | Rt = (ubyte) Rs
ZEH         | Zero-extend half (MIPS16e only)             | Rt = (uhalf) Rs