# Guide to Programming the A19 CPU

York Processor Fabricators (_not a real company, as far as I am aware_) is proud to announce the immediate availablity of the A19 class of processor. This new CPU is intended for use in the [YODA launch system](https://github.com/YorkCodeDojo/yoda/blob/main/readme.md) as a plug-in replacement for the existing CPU. It allows the programmer and system to perform more complex instructions than the original processor, whilst still retaining some of the desired functionality of the original!

## Overview
The CPU is an 8-bit processor, with all instructions and parameter values occupying a single byte of 8-bits. Each byte holds a value that is classified as unsigned; no negative values are permitted - therefore all values are considered as positive values in the range 0..255 (0x00..0xFF).

## Internal State
The CPU tracks three internal states, which are not directly accessible to the programmer.
1. The instruction pointer, or `IP`, holds the address of the instruction to execute
1. The stack pointer, or `SP`, holds the address for the bottom of the stack
1. The interrupt flag, or `IF`, which controls whether interrupts will be triggered or not

## CPU Registers
The processor supplies the programmer with 3 internal registers, which can be loaded with either immediate or indirect values
| Name | Function |
| ---: | --- |
| `a` | Accumulator / operand for multi-function opcodes |
| `b` | general purpose / destination address for multi-function opcodes |
| `c` | general purpose / counter for multi-function opcodes |
| _`n`_ | represents an 8-bit value |

## CPU Flags
The processor tracks the result of certain operations and updates the various flags accordingly. The name and function of the flags are as follows:

| Mnemonic | Name | Function |
| ---: | :--- | :--- |
| `z` | Zero | Flag is set if an operation results in the accumulator register having a zero value |
| `nz` | Non-Zero | Flag is set if an operation results in the accumulator having a non-zero value |
| `c` |  Carry | Flag is set if an operation results in an overflow |
| `nc` | No-Carry | Flag is set if an operation does not result in an overflow |
| `pe` | Parity Even | Flag is set if the number of bits set is an even number |
| `po` | Parity Odd | Flag is set if the number of bits set is an odd number
| `m` | Minus | Flag is set if an operation results in an underflow |

**N.B.** the three paired flags of `z`/`nz`, `c`/`nc` and `pe`/`po` operate in a mutually exclusive nature, therefore onyl one of a pair can be set at a time.

## Files
The YODA system has the ability to read/write files to a basic filesystem it maintains. In total, there are 16 files available, numbered from 0 to 15. Files are read and written in a "raw" manner and are all handled identically, with the exception to files 8 to 15, which are saved with a ".txt" file extension.

## Operand / Parameter types
As with the original YODA processor, addressing of values is performed in one of two ways: immediate and direct. Immediate addressing takes the value of the input as-is and performs the required operation on it. Direct addressing takes the value of the input as the memory location to be addressed to extract the value to be used in the operation.

### Operands
The A19 CPU has 4 different operands it can use for operations such as `add`, `subtract`, etc. - these are `a`, `b`, `c` and `[n]`. These operands are used to hold the result of the operations they perform - if using `add` for example: the instruction `add a,a` results in the value of `a` being added to itself and the result stored in `a`. Similarly, `add [n], a` would add the value of `a` to the value stored at address `n` and store the result back in that address.

### Parameters
The A19 CPU has a total of 7 different parameters it can use for operations. These parameters are: `a`, `b`, `c`, `n`, `[b]`, `[c]` and `[n]`, providing 4 immediate and 3 indirect parameters.

## Memory
Due to existing limitations in the YODA system itself, the CPU is only able to address a total of 256 bytes of 8-bits of memory, which is laid out in the following format:

| Address | Function |
| ---:| ----- |
| `0x00` |Start of program|
| .. | Program/data area |
| `0x??` | Bottom of stack |
| `0xF7` | Top of stack |
| `0xF8` | LCD_0 |
| `0xF9` | LCD_1 |
| `0xFA` | LCD_2 |
| `0xFB` | LCD_3 |
| `0xFC` | LCD_4 |
| `0xFD` | LCD Refresh |
| `0xFE` | Interrupt Vector for right arrow |
| `0xFF` | Interrupt Vector for left arrow |

Due to the lack of addressable memory space, the CPU supports loading and saving of files to/from specified memory locations. This would allow a skilled programmer to swap program code / data within the system memory to expand on the overall program length, thereby permitting a program to exist that exceeds the limit of 256 bytes. If you choose to attempt to run programs in this manner, **York Processor Fabricators** does not guarantee the safety of the system and you absolve the company of all liability in the event of unintended consequences, such as [rapid unscheduled dissassembly](https://en.wikipedia.org/wiki/Explosion#Rapid_unscheduled_disassembly)!

## Interrupts
The A19 CPU provides the same interrupt vectors and handling as the original YODA processor. Initially, when YODA starts, interrupt handling is disabled and currently, the only interrupts that are processed happen when the left/right arrow keys are pressed. When a keypress occurs, if interrupt processing is enabled, the CPU halts execution of the program, pushes the current instruction pointer value to the stack and redirects execution to the memory address held in the interrupt vector table:

| Address | Name |
| ---: |---|
| `0xFE` | Right Arrow pressed |
| `0xFF` | Left Arrow pressed  |

When an interrupt routine has completed processing, a `ret` instruction should be used to return program execution to the point prior to handling the interrupt.

**N.B.** care must be exercised when using interrupt processing as values that were in the registers prior to calling the routine could be overwritten as part of the interrupt routine, which could lead to unexpected behaviour when returning to the main program flow. It is _strongly advised_ that programmers use the `push` and `pop` instructions to preserve prior register state when entering and restore values when leaving the interrupt routines.

## Screen memory
The YODA system utilises a series of memory addresses, in the range `0xF8` to `0xFC`, which are mapped to an LCD display which can show up to 5 ASCII characters. The screen itself is updated when memory address `0xFD` is updated and bit 0 of the value is set to 1.

## Bootstrapping
When the system starts, the following steps take place:
*  All CPU registers are set to zero
*  All CPU flags are cleared
*  system memory is initialised to all zeros (equivalent to the `halt` operation)
*  the bootfile is loaded from the YODA I/O area and verified that the file is suitable for loading into system memory
*  system memory is replaced with the contents of the bootfile, starting at memory location `0x00`
*  the instruction pointer is set to `0x00`
*  the stack pointer is set to `0xF7`
*  interrupts are disabled
*  execution of the program then starts.

# Commands
## OpCode `0x00` - halt
When the A19 CPU sees the `halt` command, program execution is halted and the machine exits

## OpCode `0x01` - disable interrupts
On execution of this command, interrupt handling is disabled and no further interrupts shall be processed until re-enabled.

## OpCode `0x02` - no operation
The command has no effect, other than increasing the instruction pointer

## OpCode `0x08` - suspend
The command causes the A19 CPU to enter a "wait state" for a period of 100 milliseconds

## OpCode `0x09` - enable interrupts
The command causes interrupt handling to be enabled. If the system detects the left / right arrow key being pressed, then the CPU will execute code held in the interrupt vector table.

## OpCodes `0x11`-`0x16` - Load From File
The Load From File command requires one operand and one parameter as per the following table:
| Name | Description | Address Mode |
| --- | --- | --- |
| File Number | The number of the file to be read from the file system (range: 0..15) | Immediate |
| Location | Address of the first memory location to write to | Immediate or Direct |

In all instances, the operand that specifies the number of the file to load is stored in the accumulator (register `a`). The parameter used to specify the memory location is as per the following table:

| OpCode | Register | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x11` | `b` | Immediate | 1 byte |
| `0x12` | `c` | Immediate | 1 byte |
| `0x13` | `n` | Immediate | 2 bytes |
| `0x14` | `[b]` | Direct | 1 byte |
| `0x15` | `[c]` | Direct | 1 byte |
| `0x16` | `[n]` | Direct | 2 bytes |

## OpCode `0x19`-`0x1E` - Save To File
The Save To File command requires one operand and two parameters, as per the following table:

| Name | Description | Address Mode |
| --- | --- | --- |
| File Number | The number of the file to write to the file system (range: 0..15) | Immediate |
| Location | Address of the first memory location to write to file | Immediate or Direct |
| Length | The number of bytes to be written | Immediate or Direct |

In all instances, the operand that specifies the number of the file to load is stored in the accumulator (register `a`). The parameters used to specify the memory location and length are as per the following table:

| OpCode | Param 1 (Location) | Address Mode | Param 2 (Length) | Address Mode | Command Length |
| ---: | :---: | --- | :---: | --- | --- |
| `0x19` | `b` | Immediate | `n` | Immediate | 2 bytes |
| `0x1A` | `c` | Immediate | `n` | Immediate | 2 bytes |
| `0x1B` | `n` | Immediate | `n` | Immediate | 3 bytes |
| `0x1C` | `[b]` | Direct | `n` | Immediate | 2 bytes |
| `0x1D` | `[c]` | Direct | `n` | Immediate | 2 bytes |
| `0x1E` | `[n]` | Direct | `n` | Immediate | 3 bytes |

## OpCode `0x20`-`0x26` - Load accumulator
The load command takes a value from the specified parameter and stores it in the accumulator. [CPU Flags](#cpu-flags) are updated appropriately. The parameter used to load the value is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x20` | `a` | Immediate | 1 byte |
| `0x21` | `b` | Immediate | 1 byte |
| `0x22` | `c` | Immediate | 1 byte |
| `0x23` | `n` | Immediate | 2 bytes |
| `0x24` | `[b]` | Direct | 1 byte |
| `0x25` | `[c]` | Direct | 1 byte |
| `0x26` | `[n]` | Direct | 2 bytes |

## OpCode `0x28`-`0x2E` - Load `b` register
The load command takes a value from the specified parameter and stores it in the `b` register. The parameter used to load the value into register `b` is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x28` | `a` | Immediate | 1 byte |
| `0x29` | `b` | Immediate | 1 byte |
| `0x2A` | `c` | Immediate | 1 byte |
| `0x2B` | `n` | Immediate | 2 bytes |
| `0x2C` | `[b]` | Direct | 1 byte |
| `0x2D` | `[c]` | Direct | 1 byte |
| `0x2E` | `[n]` | Direct | 2 bytes |

## OpCode `0x30`-`0x36` - Load `c` register
The load command takes a value from the specified parameter and stores it in the `c` register. The parameter used to load the value into register `c` is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x30` | `a` | Immediate | 1 byte |
| `0x31` | `b` | Immediate | 1 byte |
| `0x32` | `c` | Immediate | 1 byte |
| `0x33` | `n` | Immediate | 2 bytes |
| `0x34` | `[b]` | Direct | 1 byte |
| `0x35` | `[c]` | Direct | 1 byte |
| `0x36` | `[n]` | Direct | 2 bytes |

## OpCode `0x38`-`0x3E` - Load direct memory
This load command uses an additional byte to specify a direct memory location as the operand and stores the specified value into the direct memory location. The parameter used to load the direct memory location is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x38` | `a` | Immediate | 2 bytes |
| `0x39` | `b` | Immediate | 2 bytes |
| `0x3A` | `c` | Immediate | 2 bytes |
| `0x3B` | `n` | Immediate | 3 bytes |
| `0x3C` | `[b]` | Direct | 2 bytes |
| `0x3D` | `[c]` | Direct | 2 bytes |
| `0x3E` | `[n]` | Direct | 3 bytes |

## OpCode `0x40`-`0x46` - Add accumulator
The add command takes the value of the accumulator, adds the specified parameter to it and stores the result in the accumulator. [CPU Flags](#cpu-flags) are updated appropriately. The parameter used to specify which value to add is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x40` | `a` | Immediate | 1 byte |
| `0x41` | `b` | Immediate | 1 byte |
| `0x42` | `c` | Immediate | 1 byte |
| `0x43` | `n` | Immediate | 2 bytes |
| `0x44` | `[b]` | Direct | 1 byte |
| `0x45` | `[c]` | Direct | 1 byte |
| `0x46` | `[n]` | Direct | 2 bytes |

## OpCode `0x48`-`0x4E` - Add `b` register
The add command takes the value of the `b` register, adds the specified parameter to it and stores the result in the `b` register. [CPU Flags](#cpu-flags) are updated appropriately. The parameter to add to the `b` register is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x48` | `a` | Immediate | 1 byte |
| `0x49` | `b` | Immediate | 1 byte |
| `0x4A` | `c` | Immediate | 1 byte |
| `0x4B` | `n` | Immediate | 2 bytes |
| `0x4C` | `[b]` | Direct | 1 byte |
| `0x4D` | `[c]` | Direct | 1 byte |
| `0x4E` | `[n]` | Direct | 2 bytes |

## OpCode `0x50`-`0x56` - Add `c` register
The add command takes the value of the `c` register, adds the specified parameter to it and stores the result in the `c` register. [CPU Flags](#cpu-flags) are updated appropriately. The parameter to add to the `c` register is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x50` | `a` | Immediate | 1 byte |
| `0x51` | `b` | Immediate | 1 byte |
| `0x52` | `c` | Immediate | 1 byte |
| `0x53` | `n` | Immediate | 2 bytes |
| `0x54` | `[b]` | Direct | 1 byte |
| `0x55` | `[c]` | Direct | 1 byte |
| `0x56` | `[n]` | Direct | 2 bytes |

## OpCode `0x58`-`0x5E` - Add direct memory
This add command takes the value from the direct memory location, adds the specified parameter to it and stores the result back into the direct memory location. [CPU Flags](#cpu-flags) are updated appropriately. The parameter to add to the direct memory location is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x58` | `a` | Immediate | 2 bytes |
| `0x59` | `b` | Immediate | 2 bytes |
| `0x5A` | `c` | Immediate | 2 bytes |
| `0x5B` | `n` | Immediate | 3 bytes |
| `0x5C` | `[b]` | Direct | 2 bytes |
| `0x5D` | `[c]` | Direct | 2 bytes |
| `0x5E` | `[n]` | Direct | 3 bytes |

## OpCode `0x60`-`0x66` - Subtract with accumulator
The subtract command takes the value of the accumulator, subtracts the specified parameter from it and stores the result in the accumulator. [CPU Flags](#cpu-flags) are updated appropriately. The parameter used to specify which value to subtract is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x60` | `a` | Immediate | 1 byte |
| `0x61` | `b` | Immediate | 1 byte |
| `0x62` | `c` | Immediate | 1 byte |
| `0x63` | `n` | Immediate | 2 bytes |
| `0x64` | `[b]` | Direct | 1 byte |
| `0x65` | `[c]` | Direct | 1 byte |
| `0x66` | `[n]` | Direct | 2 bytes |

## OpCode `0x68`-`0x6E` - Subtract with `b` register
The subtract command takes the value of the `b` register, subtracts the specified parameter from it and stores the result in the `b` register. [CPU Flags](#cpu-flags) are updated appropriately. The parameter to subtract from the `b` register is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x68` | `a` | Immediate | 1 byte |
| `0x69` | `b` | Immediate | 1 byte |
| `0x6A` | `c` | Immediate | 1 byte |
| `0x6B` | `n` | Immediate | 2 bytes |
| `0x6C` | `[b]` | Direct | 1 byte |
| `0x6D` | `[c]` | Direct | 1 byte |
| `0x6E` | `[n]` | Direct | 2 bytes |

## OpCode `0x70`-`0x76` - Subtract with `c` register
The subtract command takes the value of the `c` register, subtracts the specified parameter from it and stores the result in the `c` register. [CPU Flags](#cpu-flags) are updated appropriately. The parameter to subtract from the `c` register is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x70` | `a` | Immediate | 1 byte |
| `0x71` | `b` | Immediate | 1 byte |
| `0x72` | `c` | Immediate | 1 byte |
| `0x73` | `n` | Immediate | 2 bytes |
| `0x74` | `[b]` | Direct | 1 byte |
| `0x75` | `[c]` | Direct | 1 byte |
| `0x76` | `[n]` | Direct | 2 bytes |

## OpCode `0x78`-`0x7E` - Subtract with direct memory
This subtract command takes the value from the direct memory location, subtracts the value of the specified parameter from it and stores the result back into the direct memory location. [CPU Flags](#cpu-flags) are updated appropriately. The parameter to subtract from the direct memory location is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x78` | `a` | Immediate | 2 bytes |
| `0x79` | `b` | Immediate | 2 bytes |
| `0x7A` | `c` | Immediate | 2 bytes |
| `0x7B` | `n` | Immediate | 3 bytes |
| `0x7C` | `[b]` | Direct | 2 bytes |
| `0x7D` | `[c]` | Direct | 2 bytes |
| `0x7E` | `[n]` | Direct | 3 bytes |

## OpCode `0x80`-`0x86` - And
The and command performs a bitwise [AND](https://en.wikipedia.org/wiki/Bitwise_operation#AND) operation on the accumulator with the specified parameter, with [CPU Flags](#cpu-flags) updated appropriately. The parameter to perform a bitwise AND operation with the accumulator is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x80` | `a` | Immediate | 1 byte |
| `0x81` | `b` | Immediate | 1 byte |
| `0x82` | `c` | Immediate | 1 byte |
| `0x83` | `n` | Immediate | 2 bytes |
| `0x84` | `[b]` | Direct | 1 byte |
| `0x85` | `[c]` | Direct | 1 byte |
| `0x86` | `[n]` | Direct | 2 bytes |

## OpCode `0x88`-`0x8E` - Or
The or command performs a bitwise [OR](https://en.wikipedia.org/wiki/Bitwise_operation#OR) operation on the accumulator with the specified parameter, with [CPU Flags](#cpu-flags) updated appropriately. The parameter to perform a bitwise OR operation with the accumulator is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x88` | `a` | Immediate | 1 byte |
| `0x89` | `b` | Immediate | 1 byte |
| `0x8A` | `c` | Immediate | 1 byte |
| `0x8B` | `n` | Immediate | 2 bytes |
| `0x8C` | `[b]` | Direct | 1 byte |
| `0x8D` | `[c]` | Direct | 1 byte |
| `0x8E` | `[n]` | Direct | 2 bytes |

## OpCode `0x90`-`0x96` - Exclusive-OR (XOR)
The exclusive-or command performs a bitwise [XOR](https://en.wikipedia.org/wiki/Bitwise_operation#XOR) operation on the accumulator with the specified parameter, with [CPU Flags](#cpu-flags) updated appropriately. The parameter to perform a bitwise XOR operation with the accumulator is as per the following table:

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x90` | `a` | Immediate | 1 byte |
| `0x91` | `b` | Immediate | 1 byte |
| `0x92` | `c` | Immediate | 1 byte |
| `0x93` | `n` | Immediate | 2 bytes |
| `0x94` | `[b]` | Direct | 1 byte |
| `0x95` | `[c]` | Direct | 1 byte |
| `0x96` | `[n]` | Direct | 2 bytes |

## OpCode `0x98`-`0x9E` - Compare
The compare command compares the value of the accumlator with the specified parameter. The internal process for the CPU performs the equivalent of an `a - {parameter}` operation, where `{parameter}` represents the value to compare against, as per the table below. During the operation, neither value is actually modified, but [CPU Flags](#cpu-flags) are updated appropriately.

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0x98` | `a` | Immediate | 1 byte |
| `0x99` | `b` | Immediate | 1 byte |
| `0x9A` | `c` | Immediate | 1 byte |
| `0x9B` | `n` | Immediate | 2 bytes |
| `0x9C` | `[b]` | Direct | 1 byte |
| `0x9D` | `[c]` | Direct | 1 byte |
| `0x9E` | `[n]` | Direct | 2 bytes |

## OpCode `0xA0`-`0xA6` - Increment
The increment command adds 1 to the value of the specified parameter and updates [CPU Flags](#cpu-flags) accordingly.

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0xA0` | `a` | Immediate | 1 byte |
| `0xA1` | `b` | Immediate | 1 byte |
| `0xA2` | `c` | Immediate | 1 byte |
| `0xA3` | `n` | Immediate | 2 bytes |
| `0xA4` | `[b]` | Direct | 1 byte |
| `0xA5` | `[c]` | Direct | 1 byte |
| `0xA6` | `[n]` | Direct | 2 bytes |

## OpCode `0xA8`-`0xAE` - Decrement
The decrement command subtracts 1 to the value of the specified parameter and updates [CPU Flags](#cpu-flags) accordingly.

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0xA8` | `a` | Immediate | 1 byte |
| `0xA9` | `b` | Immediate | 1 byte |
| `0xAA` | `c` | Immediate | 1 byte |
| `0xAB` | `n` | Immediate | 2 bytes |
| `0xAC` | `[b]` | Direct | 1 byte |
| `0xAD` | `[c]` | Direct | 1 byte |
| `0xAE` | `[n]` | Direct | 2 bytes |

## OpCode `0xB0`-`0xB6` - Push instruction
The push command takes the value of the specified parameter, places the value on the stack and decrements the stack pointer. The value of the parameter specified (as per the table below) is not modified during this operation.

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0xB0` | `a` | Immediate | 1 byte |
| `0xB1` | `b` | Immediate | 1 byte |
| `0xB2` | `c` | Immediate | 1 byte |
| `0xB3` | `n` | Immediate | 2 bytes |
| `0xB4` | `[b]` | Direct | 1 byte |
| `0xB5` | `[c]` | Direct | 1 byte |
| `0xB6` | `[n]` | Direct | 2 bytes |

## OpCode `0xB8`-`0xBE` - Pop instruction
The pop command takes a value from the stack and stores it in the parameter specified by the table below. The stack pointer is then incremented. In the event of an empty stack and an attempt to pop a value from it, an error condition occurs and the program shall halt.

**N.B.** - There is no option to `pop n` from stack, as this operation is invalid, having no destination to place the value _n_ into.

| OpCode | Parameter | Address Mode | Command Length |
| ---: | :---: | --- | --- |
| `0xB8` | `a` | Immediate | 1 byte |
| `0xB9` | `b` | Immediate | 1 byte |
| `0xBA` | `c` | Immediate | 1 byte |
| `0xBC` | `[b]` | Direct | 1 byte |
| `0xBD` | `[c]` | Direct | 1 byte |
| `0xBE` | `[n]` | Direct | 2 bytes |

## OpCode `0xC0` - Call if Zero
The _call if zero_ command performs a conditional call to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode itself and the second is the address to call if the `Zero` flag is set. First, the CPU calculates the next instruction pointer value, or return address, by adding 2 to the current instruction pointer value. The CPU the performs a check of the [CPU Flags](#cpu-flags) `Zero` state:
*  If the [CPU Flags](#cpu-flags) `Zero` state is set, the CPU pushes the return address onto the stack and sets the instruction pointer to the address for the call. When the code completes, a `ret` instruction, or similar, can be used to return program flow to the next instruction.
*  If [CPU Flags](#cpu-flags) `Zero` state is _not set_, the instruction pointer is set to the "return address", but without calling the routine

## OpCode `0xC1` - Jump if Zero
The _jump if zero_ command performs a conditional jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address to move to if the `Zero` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `Zero` state:
*  If set, the instruction pointer is moved to the memory location specified.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xC2` - Jump Relative if Zero
The _jump relative if zero_ command performs a conditional _relative_ jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address offset to use if the `Zero` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `Zero` state:
*  If set, then the instruction pointer is set to the equivalent of the sum of the instruction pointer, plus the value of the next memory location.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xC3` - Return if Zero
The _return if zero_ command performs a check of the [CPU Flags](#cpu-flags) `Zero` state:
*  If set, the next value of the stack is removed and set as the next instruction pointer value and the stack pointer is incremented
* If _not set_, the instruction pointer is advanced by one and exection continues after the opcode.

**N.B.** Attempting to perform a return when the stack is empty will result in an error condition and the program will halt.

## OpCode `0xC4` - Call if Non-Zero
The _call if non-zero_ command performs a conditional call to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode itself and the second is the address to call if the `NonZero` flag is set. First, the CPU calculates the next instruction pointer value, or return address, by adding 2 to the current instruction pointer value. The CPU the performs a check of the [CPU Flags](#cpu-flags) `NonZero` state:
*  If the [CPU Flags](#cpu-flags) `NonZero` state is set, the CPU pushes the return address onto the stack and sets the instruction pointer to the address for the call. When the code completes, a `ret` instruction, or similar, can be used to return program flow to the next instruction.
*  If [CPU Flags](#cpu-flags) `NonZero` state is _not set_, the instruction pointer is set to the "return address", but without calling the routine

## OpCode `0xC5` - Jump if Non-Zero
The _jump if non-zero_ command performs a conditional jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address to move to if the `NonZero` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `NonZero` state:
*  If set, the instruction pointer is moved to the memory location specified.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xC6` - Jump Relative if Non-Zero
The _jump relative if non-zero_ command performs a conditional _relative_ jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address offset to use if the `NonZero` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `NonZero` state:
*  If set, then the instruction pointer is set to the equivalent of the sum of the instruction pointer, plus the value of the next memory location.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xC7` - Return if Non-Zero
The _return if non-zero_ command performs a check of the [CPU Flags](#cpu-flags) `NonZero` state:
*  If set, the next value of the stack is removed and set as the next instruction pointer value and the stack pointer is incremented
* If _not set_, the instruction pointer is advanced by one and exection continues after the opcode.

**N.B.** Attempting to perform a return when the stack is empty will result in an error condition and the program will halt.

## OpCode `0xC8` - Call if Carry
The _call if carry_ command performs a conditional call to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode itself and the second is the address to call if the `Carry` flag is set. First, the CPU calculates the next instruction pointer value, or return address, by adding 2 to the current instruction pointer value. The CPU the performs a check of the [CPU Flags](#cpu-flags) `Carry` state:
*  If the [CPU Flags](#cpu-flags) `Carry` state is set, the CPU pushes the return address onto the stack and sets the instruction pointer to the address for the call. When the code completes, a `ret` instruction, or similar, can be used to return program flow to the next instruction.
*  If [CPU Flags](#cpu-flags) `Carry` state is _not set_, the instruction pointer is set to the "return address", but without calling the routine

## OpCode `0xC9` - Jump if Carry
The _jump if carry_ command performs a conditional jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address to move to if the `Carry` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `Carry` state:
*  If set, the instruction pointer is moved to the memory location specified.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xCA` - Jump Relative if Carry
The _jump relative if carry_ command performs a conditional _relative_ jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address offset to use if the `Carry` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `Carry` state:
*  If set, then the instruction pointer is set to the equivalent of the sum of the instruction pointer, plus the value of the next memory location.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xCB` - Return if Carry
The _return if carry_ command performs a check of the [CPU Flags](#cpu-flags) `Carry` state:
*  If set, the next value of the stack is removed and set as the next instruction pointer value and the stack pointer is incremented
* If _not set_, the instruction pointer is advanced by one and exection continues after the opcode.

**N.B.** Attempting to perform a return when the stack is empty will result in an error condition and the program will halt.

## OpCode `0xCC` - Call if No-Carry
The _call if no-carry_ command performs a conditional call to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode itself and the second is the address to call if the `NoCarry` flag is set. First, the CPU calculates the next instruction pointer value, or return address, by adding 2 to the current instruction pointer value. The CPU the performs a check of the [CPU Flags](#cpu-flags) `NoCarry` state:
*  If the [CPU Flags](#cpu-flags) `NoCarry` state is set, the CPU pushes the return address onto the stack and sets the instruction pointer to the address for the call. When the code completes, a `ret` instruction, or similar, can be used to return program flow to the next instruction.
*  If [CPU Flags](#cpu-flags) `NoCarry` state is _not set_, the instruction pointer is set to the "return address", but without calling the routine

## OpCode `0xCD` - Jump if No-Carry
The _jump if no-carry_ command performs a conditional jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address to move to if the `NoCarry` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `NoCarry` state:
*  If set, the instruction pointer is moved to the memory location specified.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xCE` - Jump Relative if No-Carry
The _jump relative if no-carry_ command performs a conditional _relative_ jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address offset to use if the `NoCarry` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `NoCarry` state:
*  If set, then the instruction pointer is set to the equivalent of the sum of the instruction pointer, plus the value of the next memory location.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xCF` - Return if No-Carry
The _return if no-carry_ command performs a check of the [CPU Flags](#cpu-flags) `NoCarry` state:
*  If set, the next value of the stack is removed and set as the next instruction pointer value and the stack pointer is incremented
* If _not set_, the instruction pointer is advanced by one and exection continues after the opcode.

**N.B.** Attempting to perform a return when the stack is empty will result in an error condition and the program will halt.

## OpCode `0xD0` - Call if Parity-Even
The _jump if parity-even_ command performs a conditional jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address to move to if the `ParityEven` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `ParityEven` state:
*  If set, the instruction pointer is moved to the memory location specified.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xD1` - Jump if Parity-Even
The _jump if parity-even_ command performs a conditional jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address to move to if the `ParityEven` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `ParityEven` state:
*  If set, the instruction pointer is moved to the memory location specified.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xD2` - Jump Relative if Parity-Even
The _jump relative if parity-even_ command performs a conditional _relative_ jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address offset to use if the `ParityEven` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `ParityEven` state:
*  If set, then the instruction pointer is set to the equivalent of the sum of the instruction pointer, plus the value of the next memory location.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xD3` - Return if Parity-Even
The _return if parity-even_ command performs a check of the [CPU Flags](#cpu-flags) `ParityEven` state:
*  If set, the next value of the stack is removed and set as the next instruction pointer value and the stack pointer is incremented
* If _not set_, the instruction pointer is advanced by one and exection continues after the opcode.

**N.B.** Attempting to perform a return when the stack is empty will result in an error condition and the program will halt.

## OpCode `0xD4` - Call if Parity-Odd
The _jump if parity-odd_ command performs a conditional jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address to move to if the `ParityOdd` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `ParityOdd` state:
*  If set, the instruction pointer is moved to the memory location specified.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xD5` - Jump if Parity-Odd
The _jump if parity-odd_ command performs a conditional jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address to move to if the `ParityOdd` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `ParityOdd` state:
*  If set, the instruction pointer is moved to the memory location specified.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xD6` - Jump Relative if Parity-Odd
The _jump relative if parity-odd_ command performs a conditional _relative_ jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address offset to use if the `ParityOdd` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `ParityOdd` state:
*  If set, then the instruction pointer is set to the equivalent of the sum of the instruction pointer, plus the value of the next memory location.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xD7` - Return if Parity-Odd
The _return if parity-odd_ command performs a check of the [CPU Flags](#cpu-flags) `ParityOdd` state:
*  If set, the next value of the stack is removed and set as the next instruction pointer value and the stack pointer is incremented
* If _not set_, the instruction pointer is advanced by one and exection continues after the opcode.

**N.B.** Attempting to perform a return when the stack is empty will result in an error condition and the program will halt.

## OpCode `0xD8` - Call if Minus
The _call if minus_ command performs a conditional call to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode itself and the second is the address to call if the `Minus` flag is set. First, the CPU calculates the next instruction pointer value, or return address, by adding 2 to the current instruction pointer value. The CPU the performs a check of the [CPU Flags](#cpu-flags) `Minus` state:
*  If the [CPU Flags](#cpu-flags) `Minus` state is set, the CPU pushes the return address onto the stack and sets the instruction pointer to the address for the call. When the code completes, a `ret` instruction, or similar, can be used to return program flow to the next instruction.
*  If [CPU Flags](#cpu-flags) `Minus` state is _not set_, the instruction pointer is set to the "return address", but without calling the routine

## OpCode `0xD9` - Jump if Minus
The _jump if minus_ command performs a conditional jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address to move to if the `Minus` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `Minus` state:
*  If set, the instruction pointer is moved to the memory location specified.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xDA` - Jump Relative if Minus
The _jump relative if minus_ command performs a conditional _relative_ jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address offset to use if the `Minus` flag is set. The CPU then performs a check of the [CPU Flags](#cpu-flags) `Minus` state:
*  If set, then the instruction pointer is set to the equivalent of the sum of the instruction pointer, plus the value of the next memory location.
*  If _not set_, the instruction pointer is advanced by 2 bytes and execution continues with the next instruction.

## OpCode `0xDB` - Return if Minus
The _return if minus_ command performs a check of the [CPU Flags](#cpu-flags) `Minus` state:
*  If set, the next value of the stack is removed and set as the next instruction pointer value and the stack pointer is incremented
* If _not set_, the instruction pointer is advanced by one and exection continues after the opcode.

**N.B.** Attempting to perform a return when the stack is empty will result in an error condition and the program will halt.

## OpCode `0xDC` - Call
The _call_ command performs an unconditional call to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode itself and the second is the address to call.The CPU first calculates the next instruction pointer value, or return address, by adding 2 to the current instruction pointer value. The CPU pushes the return address onto the stack and sets the instruction pointer to the address for the call. When the code segment completes, a `ret` instruction, or similar, can be used to return program flow to the next instruction.

## OpCode `0xDD` - Jump
The _jump_ command performs an unconditional jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the address to move to. The CPU then sets the instruction pointer to the memory location specified and program execution continues.

## OpCode `0xDE` - Jump Relative
The _jump relative_ command performs an unconditional _relative_ jump to another segment of code and requires 2 bytes to operate successfully. The first byte is the opcode and the second is the memory address offset to add to instruction pointer. Program execution then continues at the new instruction pointer value.

## OpCode `0xDF` - Return
The _return_ command removes the next value from the stack and sets the value as the next instruction pointer and the stack pointer is incremented.

**N.B.** Attempting to perform a return when the stack is empty will result in an error condition and the program will halt.

## OpCode `0xE0` - Set Zero Flag
The _set zero flag_ command ensures that the `Zero` [CPU Flags](#cpu-flags) state is set to "on". Performing this operation shall also clear / unset the `NonZero` flag, due to their mutual exclusive nature.

## OpCode `0xE1` - Set Carry Flag
The _set carry flag_ command ensures that the `Carry` [CPU Flags](#cpu-flags) state is set to "on". Performing this operation shall also clear / unset the `NoCarry` flag, due to their mutual exclusive nature.

## OpCode `0xE2` - Set Parity Flag
The _set parity flag_ command ensures that the `ParityEven` [CPU Flags](#cpu-flags) state is set to "on". Performing this operation shall also clear / unset the `ParityOdd` flag, due to their mutual exclusive nature.

## OpCode `0xE3` - Set Minus Flag
The _set minus flag_ command ensures that the `Minus` [CPU Flags](#cpu-flags) state is set to "on".

## OpCode `0xE4` - Clear Zero Flag
The _clear zero flag_ command ensures that the `Zero` _and_ `NonZero` [CPU Flags](#cpu-flags) state is set to "off".

## OpCode `0xE5` - Clear Carry Flag
The _clear carry flag_ command ensures that the `Carry` _and_ `NoCarry` [CPU Flags](#cpu-flags) state is set to "off".

## OpCode `0xE6` - Clear Parity Flag
The _clear parity flag_ command ensures that the `ParityEven` _and_ `ParityOdd` [CPU Flags](#cpu-flags) state is set to "off".

## OpCode `0xE7` - Clear Minus Flag
The _clear minus flag_ command ensures that the `Minus` [CPU Flags](#cpu-flags) state is set to "off".

# Multi-function Commands
The A19 CPU contains a small set of commands that can perform multiple operations with just a single one-byte instruction! These allow programmers to load memory with specific values, or perform a comparison across a range of memory addresses. The register usage for these operations is as follows:

| Register | Function |
| :---: | --- |
| `a` | The value to assign to memory, or check against a memory location |
| `b` | The memory address to be loaded / checked |
| `c` | The counter for repeated operations. The value in register `c` is decremented each time an operation is repeated. Repetition halts when `c` is zero |

When using the multi-function commands:
*  All commands performing a "load" will write directly to memory locations and do not update any of the flag values in doing so. They _will_ however, force a screen update if the instruction writes a value to the screen refresh byte that triggers an update. Similarly, they shall cause the `B` and optionally the `C` register to be incremented/decremented, as per the command requirements.
*  All commands performing a "compare" test the value in the accumulator against the value in the memory location in register `B`, effectively performing the following calculation: `result = A - [B]`, updating the flags as required, but NOT updating the value of the accumulator register itself. The compare commands shall result in the `B` register and optionally the `C` register to be updated accordingly.

## OpCode `0xF0` - Load and Increment
The command loads the value of the accumulator into the memory address held in the `B` register, then increments the value of `B`. In pseudo-code, the following takes place:
```
load [b], a
inc b
```

## OpCode `0xF1` - Load, Increment and Repeat
The command loads the value of the accumulator into the memory address held in the `B` register and repeats for `C` locations. For each iteration, the value of `B` increments and the value of the `C` register is decremented. If the value of `C` is zero, execution halts. In pseudo-code, the following takes place:
```
:loop
load [b], a
inc b
dec c
if c > 0 then jump :loop
```

## OpCode `0xF2` - Compare and Increment
The command tests the value of the accumulator aganst the value in the memory address held in the `B` register, then increments the value of `B`. The comparison performs the equivalent of `result = a - [b]`, updating flags as neccessary, but does NOT affect the value in the accumulator. In pseudo-code, the following takes place:
```
cmp [b]
inc b
```

## OpCode `0xF3` - Compare, Increment and Repeat
The command tests the value of the accumulator aganst the value in the memory address held in the `B` register, increments the value of `B`, decrements the value of register `C` and repeats until `C` is zero, or there is a match. The comparison performs the equivalent of `result = a - [b]`, updating flags as neccessary, but does NOT affect the value in the accumulator, a match is found if `a == [b]`. In pseudo-code, the following takes place:
```
:loop
cmp [b]
inc b
dec c
if c > 0 or NonZero flag is set then jump :loop
```

## OpCode `0xF4` - Load and Decrement
The command loads the value of the accumulator into the memory address held in the `B` register, then decrements the value of `B`. In pseudo-code, the following takes place:
```
load [b], a
dec b
```

## OpCode `0xF5` - Load, Decrement and Repeat
The command loads the value of the accumulator into the memory address held in the `B` register and repeats for `C` locations. For each iteration, the value of `B` decrements and the value of the `C` register is decremented. If the value of `C` is zero, execution halts. In pseudo-code, the following takes place:
```
:loop
load [b], a
dec b
dec c
if c > 0 then jump :loop
```

## OpCode `0xF6` - Compare and Decrement
The command tests the value of the accumulator aganst the value in the memory address held in the `B` register, then decrements the value of `B`. The comparison performs the equivalent of `result = a - [b]`, updating flags as neccessary, but does NOT affect the value in the accumulator. In pseudo-code, the following takes place:
```
cmp [b]
dec b
```

## OpCode `0xF7` - Compare, Decrement and Repeat
The command tests the value of the accumulator aganst the value in the memory address held in the `B` register, decrements the value of `B`, decrements the value of register `C` and repeats until `C` is zero, or there is a match. The comparison performs the equivalent of `result = a - [b]`, updating flags as neccessary, but does NOT affect the value in the accumulator; a match is found if `a == [b]`. In pseudo-code, the following takes place:
```
:loop
cmp [b]
dec b
dec c
if c > 0 or NonZero flag is set then jump :loop
```
