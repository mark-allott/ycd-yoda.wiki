# Introduction
This repo is a clone of the original hosted on the [YorkCodeDojo](https://github.com/YorkCodeDojo/yoda) GitHub page.

The premise of the various exercises are to create "boot files" for a fictitious computer / processor that the "City of York" have created for their space-race endeavours. Details of the computer / processor are detailed within the supplied [manual](https://github.com/YorkCodeDojo/yoda/blob/main/manual.md) and we, as the outsourced programming supplier, are meant to supply the required boot files for the exercises.

# Implementation
The basic layout for the various branches I created to perform the tasks are as follows:

<img width="863" height="375" alt="yoda-branches" src="https://github.com/user-attachments/assets/72050ec3-eaf4-45b5-b660-3b3788c401c7" />

## First steps
On the evening itself, the team I was in took the approach that as it were based in 1951, then the various nice programming languages we have today are "out of bounds". Therefore, the best approach would be to use the old "pencil and paper" approach, coupled with the use of various *nix command-line utilities (I know, Unix wasn't around back then either, but we were only willing to stretch the point _so far_!). The branch `mark-henry` details the steps taken and the [solution.md](https://github.com/mark-allott/ycd-yoda/blob/mark-henry/Mark-Henry-Manual-Method/Solution.md) file in that branch shows what took place on the night of 10-Sep-2025.

## Alternate implementation
The next branch created was the `mark-csharp` branch and this details the same set of exercises (1 through 8), but using the C# language and framework net9.0. Work for this was performed after the evening and details pushed up to my personal repo, followed by a [PR into the YorkCodeDojo repo](https://github.com/YorkCodeDojo/yoda/pull/4)

##  Extended tasks
As an exercise in taking the existing program(s) and refactoring them to support additional features, the new branch layout is as follows:

<img alt="YODA feature branches" src="./yoda-feature-branches.png">

### YODA assembler program
The final task (exercise 9) and what appears to me to be "one to take home" after the meeting, is to design an "assembly language format" that will make the programming of the system much, much easier. The starting point for this would be to make use of the details supplied in the [manual](https://github.com/YorkCodeDojo/yoda/blob/main/manual.md), then create a suitable text-based format for the assembly language. Details of my approach can be seen on the [dedicated YODA Assembler page](./YODA-Assembler) and the C# solution can be found in the [`mark-asm`](https://github.com/mark-allott/ycd-yoda/tree/mark-asm/mark-asm) branch.

### Abstract Virtual Machine
As an extended refactoring task, I wondered whether the virtual machine class itself could be made into an abstract class, providing a basic framework for the system, in manner similar to a computer motherboard supplying basic input/output facilities, sockets for expansion etc. The _only_ concession I gave myself for the "motherboard" approach was that the equivalent of the motherboard's [ZIF](https://en.wikipedia.org/wiki/Zero_insertion_force) socket for housing the CPU would be an open standard. Therefore, a CPU from _any company_ designing for the standard socket could be easily installed and the whole system would benefit from the capabilities supported by the installed CPU.

To facilitate this, the first step would be to create, in code, an equivalent of the "motherboard" itself. My efforts in this approach can be found in the branch called [`feature/abstract-vm`](https://github.com/mark-allott/ycd-yoda/tree/feature/abstract-vm/YODA). The first step was to create a new abstract class ([AbstractVirtualMachine.cs](https://github.com/mark-allott/ycd-yoda/blob/feature/abstract-vm/YODA/VirtualProcessors/AbstractVirtualMachine.cs)) that would act as the base class for all processors. This base class provides the basics for the CPU itself, similar to what a motherboard for a computer system would provide:
*  A basic BIOS-style implementation:
    *  Bootstrap the program
    *  Support file I/O
    *  Support messaging to the console:
        *  Display to the console
        *  Display to the error console
*  Provide memory for the program to run
*  Provide an instruction pointer
*  Provide a common method to write to memory
*  Provide support to update the "screen"

 Within the abstract class there is a declaration for an abstract method called `Execute` which is called as part of the `Run` method. Before `Execute` is called, `Run` ensures that system memory has been loaded with the required "program" and the instruction pointer is set to the first memory location. Anyone implementing a virtual CPU then needs to override the `Execute` method to interpret the values held in the system's memory and perform steps as required.

 As the first step to ensuring this new approach works as expected, the existing [VirtualMachine.cs](https://github.com/mark-allott/ycd-yoda/blob/feature/abstract-vm/YODA/VirtualProcessors/VirtualMachine.cs) processor class used to run the programs on the evening of the CodeDojo was updated to inherit from the new abstract class. The "programs" that were written during the evening were then run again, using this new virtual machine. The results were identical :)


### Alternative Virtual CPU
Now that the abstract virtual machine idea is working as expected, the next stage is to make more use of the abstraction and develop a whole new virtual CPU. In keeping with the [York](https://en.wikipedia.org/wiki/York) theme, coupled with the fact that CPUs are generally given codenames, I decided to use one of the roads that passes through / around York itself. Therefore, a little cheesy I know, the new CPU was given the codename of [A19](https://en.wikipedia.org/wiki/A19_road). The new CPU would be a nod to the 8-bit systems used in the personal computers of the early 1980s - think along the lines of the [Zilog Z80](https://en.wikipedia.org/wiki/Zilog_Z80), the [MOS 6502](https://en.wikipedia.org/wiki/MOS_Technology_6502) etc.

This new CPU would feature advancements such as:
*  CPU registers operating on:
    *  Immediate registers
    *  Immediate Memory
    *  Indirect Registers
    *  Indirect Memory
*  CPU flags (indicating zero/non-zero, carry, parity etc.)
*  Bitwise operations:
    *  Or
    *  And
    *  Xor
*  Comparison operations - compares one register against another
*  Stack operations (push / pop registers and values to the stack)
*  Branching operations - all with or without flag-based conditions:
    *  Call - to absolute location
    *  Jump - to absolute location
    *  Jump Relative - jump relative to current instruction pointer
    *  Return - pops an address from the stack and sets the instruction pointer to this new value
*  Set / Clear flags
*  Compound operations (see the [A19 Manual](./A19_Manual.md) for more details on this)

The new A19 CPU would also implement _most_ of the commands from the original CPU, allowing for some backwards-compatibility. This means that the following instructions are implemented, although some will have modifications to parameter types and requirements:
*  Halt/Wait
*  Enabling/Disabling interrupts
*  SaveToFile
*  LoadFromFile
*  Add
*  Subtract (properly implemented)
*  Inc/Dec

The implementation of this new class of CPU can be found in the branch [`feature/a19-cpu`](https://github.com/mark-allott/ycd-yoda/tree/feature/a19-cpu)

### Further Abstraction
With the previous implementations, changes have been made to the way the "processor" interacts with the system, including adding a new "processor", but the system itself has remained largely unchanged - the files all act the same, the memory size is identical, etc. If we were to consider the approach taken for the abstract virtual machine again, then it would be analagous to building your own PC, but the only change you can ever make is to change the processor in the system. That certainly _isn't_ the way I've ever built a PC in the past!

What you tend to do is select a motherboard (let's skip over the fact this tends to lock you into specific CPU vendors for the sake of simplicity); you then add storage to it, insert memory modules, add a graphics card (or two, or more!) This system should now match your _current_ needs. Eventually, you might need more storage, or memory, so you can add these extra items up to the capabilities of the motherboard. You might even be tempted to swap the graphics card for the latest version - whatever the case may be, the overall design of the motherboard allows for this to happen without too much difficulty.

Now, in software terms, we can design a system in a similar manner - describing the motherboard and components in terms of [_interfaces_](https://en.wikipedia.org/wiki/Interface_(computing)#Software_interfaces), we can say that it needs a "cpu", "storage", "display", etc. Using this approach, we can acheive the modularity we want to acheive by stating what we expect of the motherboard and components in a general form, leaving the specifics to classes which implement those interfaces.

Details of the approach I took can be found on the [VM Strategies](./VM%20Strategies.md) page and in the [feature/cpu-strategy](https://github.com/mark-allott/ycd-yoda/tree/feature/cpu-strategy) code branch.