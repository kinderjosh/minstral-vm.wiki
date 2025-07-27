## Section Headers

Section header directives are used to denote the start of a section.

| Header | Description |
| --- | --- |
| TEXT | Text section. |
| DATA | Data section. |

## System

The system instructions modify the state of the program.

| Instruction | Description |
| --- | --- |
| HLT | Halt the processor. |

## Data Transfer

The data transfer instructions move data between memory and registers.

| Instruction | Description |
| --- | --- |
| LDA | Load from memory. |
| STA | Store into memory. |
| DAT | Define data label. |

## Arithmetic

The arithmetic instructions perform signed 64-bit integer computations.

| Instruction | Description |
| --- | --- |
| ADD | Integer add. |
| SUB | Integer subtract. |
| MUL | Integer multiply. |
| DIV | Integer divide. |
| MOD | Integer modulo. |
| NEG | Integer negate. |
| CMP | Integer comparison. |
| INC | Integer increment. |
| DEC | Integer decrement. |

## Logical

The logical instructions perform bitwise logical operations.

| Instruction | Description |
| --- | --- |
| AND | Bitwise logical AND. |
| OR | Bitwise logical OR. |
| XOR | Bitwise logical XOR. |
| NOT | Bitwise logical NOT. |

## Shift

The shift instructions perform arithmetic bit shifts.

| Instruction | Description |
| --- | --- |
| SHL | Shift arithmetic left. |
| SHR | Shift arithmetic right. |

## Control Transfer

The control transfer instructions provide branching, conditional branching and looping operations to control program flow.

| Instruction | Description |
| --- | --- |
| JMP | Jump unconditionally. |
| BRZ | Branch if the accumulator is 0. |
| BRP | Branch if the accumulator is positive or 0. |
| BRN | Branch if the accumulator is negative. |
| BEQ | Branch if equal. |
| BNE | Branch if not equal. |
| BLT | Branch if less than. |
| BLE | Branch if less than or equal. |
| BGT | Branch if greater than. |
| BGE | Branch if greater than or equal. |
| CSR | Call subroutine. |
| DSR | Define subroutine. |

## I/O

The I/O instructions provide operations for printing and receiving input to and from the console.

| Instruction | Description |
| --- | --- |
| PRC | Print character. |
| PRI | Print integer. |
| RDC | Read character. |
| RDI | Read integer. |

## Miscellaneous

The miscellaneous instructions have no use.

| Instruction | Description |
| --- | --- |
| NOP | No operation. |