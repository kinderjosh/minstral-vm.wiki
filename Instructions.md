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
| REF | Load a pointer. |
| LDD | Load and dereference. |
| STD | Dereference and store. |
| PUSH | Push onto stack. |
| POP | Pop from stack. |
| DRP | Pop and discard. |
| SWP | Swap with the accumulator. |
| RES | Reserve data. |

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

## Status

The status instructions set the accumulator according to the status flags.

| Instruction | Description |
| --- | --- |
| SEZ | Set if zero. |
| SEP | Set if positive or zero. |
| SEN | Set if negative. |
| SEQ | Set if equal. |
| SNE | Set if not equal. |
| SLT | Set if less than. |
| SLE | Set if less than or equal. |
| SGT | Set if greater than. |
| SGE | Set if greater than or equal. |

## I/O

The I/O instructions provide operations for printing and receiving input to and from the console.

| Instruction | Description |
| --- | --- |
| OPC | Output character. |
| OPI | Output integer. |
| OPS | Output string. |
| IPC | Input character. |
| IPI | Input integer. |
| IPS | Input string. |

## Miscellaneous

The miscellaneous instructions have no use.

| Instruction | Description |
| --- | --- |
| NOP | No operation. |