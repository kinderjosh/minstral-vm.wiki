## Emulation

Mono VM is a Virtual Machine meaning it isn't a real CPU. It's an emulated CPU that performs tasks based on the values of numbers in two arrays. For example, the number ```1``` corresponds to a ```hlt``` instruction, which stops the VM when it is executed.

## Memory

Mono VM emulates the [Harvard Architecture](https://en.wikipedia.org/wiki/Harvard_architecture) as it uses separate arrays for instruction and data memory. This is done to make memory accessing easier because each instruction would have to be followed by a data number in memory. If the CPU tried retrieving data from an instruction number in memory, it could lead to undefined behavior.

There are ways of countering this, but simply using another array is easier.

## Registers

Currently, Mono VM is extremely minimal and only contains the base registers of a CPU, being the accumulator, memory data register, memory address register, current instruction register and program counter. Only the accumulator can be used by programmers.

The fact that only a single register can be used by programmers is where it gets its name "Mono".