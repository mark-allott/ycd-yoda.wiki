# Abstracting and Strategising the Virtual Machine

## Overview
With the original implementation of the YODA [virtual machine](https://github.com/YorkCodeDojo/yoda/blob/main/YODA/VirtualMachine.cs), all elements of the machine were encapsulated within the one class. This means there's limited scope for updating the underlying virtual machine's operation to extend the functionality without creating a sub-class, or re-writing of the entire class to fulfil the new requirements. One such example of changing the virtual machine in such manner was introduced in the [feature/abstract-vm](https://github.com/mark-allott/ycd-yoda/tree/feature/abstract-vm) branch, where the following class hierarchy was introduced:

```mermaid
graph LR;
ivm[IVirtualMachine]-->avm[AbstractVirtualMachine]
avm-->vm[VirtualMachine]
```

### IVirtualMachine
The main purpose for the interface was to declare some basic methods to get the virtual machine to perform certain actions. These were: run the specified program, either from a filename or specified `byte[]` and execution of said program. The intention here being that the caller would use one of the `Run` methods, which would then call the `Execute`, which could be overridden for different CPUs to yield CPU-specific execution of the program.

### AbstractVirtualMachine
The purpose of the abstraction class was to provide a concrete abstract implemention of the `IVirtualMachine` interface. The class would therefore provide the implementation of both `Run` methods and an _abstract_ implementation of the `Execute` method, which would then need to be overridden in descendant classes to provide the CPU-specific support. Each `Run` method would load the specified program to the system memory, then call the `Execute` method to run it.

In addition to the `IVirtualMachine` implementation, the class also provided the memory, file I/O support, the "LCD Screen" support and methods to be called to provide output to the system console for debug, information and error messages.

### VirtualMachine
This class, descended from the `AbstractVirtualMachine`, just needed to override the `Execute` method in order to deliver the original implementation of the YODA CPU, as described in the original exercises.

### The A19 CPU
Taking the above approach meant that I was able to create a new virtual processor, codenamed the "A19" (see [alternative virtual cpu](https://github.com/mark-allott/ycd-yoda/wiki#alternative-virtual-cpu) for background on the naming, etc.), with its implementation in the [feature/a19-cpu](https://github.com/mark-allott/ycd-yoda/tree/feature/a19-cpu) branch. This allowed me to expand on the capabilities of the CPU - offering such things as internal registers, push/pop values to the stack, conditional branching etc., simply by implementing a descendant class of `AbstractVirtualMachine`.

However, this approach has limitations of its own, in that the CPU is limited to the pre-defined filesystem and screen functions exposed by the abstract class. If we wanted a truly modular approach, then all elements of the system ought to be replaceable, or re-used, as desired.

## A different approach
When looking at the abstract virtual machine concept, the original idea was to have a single interchangeable CPU as the central theme. In that respect, the solution matched the brief - interchangeable CPUs are indeed possible and that's how and why the A19 CPU works. However, if we were to take the _idea_ of the motherboard approach a little more literally, then we need to break apart all aspects of the virtual machine and think in smaller interchangeable modules, in much the same way you would do if you were to build yourself a PC from scratch.

Continuing with that analogy, it follows that the core of the system is the "motherboard", or for our program, it is the virtual machine class itself. Within the class, there needs to be connectors, or sockets, for each sub-module, so we would need to allocate "space" for the following modules as a minimum:
1. A virtual processor
1. A memory manager
1. A storage device / file system
1. A display device
1. A logging system

Splitting up the functionality of the system in such a manner also allows for a clear separation of concerns: whilst the CPU runs the program, it doesn't need to concern itself with the mechanics of managing the memory system, although it _will_ need to access it to read and/or write values. It also doesn't need to concern itself about the how or where files are handled, just that it needs to access them. The CPU doesn't need to know anything about a display - it is simply outside of its area of concern. However, it is something that the memory manager needs to interact with as it provides the trigger mechanism (the control flag memory address) and the memory locations of the 5 "LCD segments". Finally, as a method of providing telemetry about the system running, or for errors, it needs to inform the outside world of events via the logging system. Again, it is not the concern of the CPU how or where the output is sent, just that there is a mechanism to tell the outside world something is happening. For our implementation, because there is no physical display, the logging system is also used by the virtual display to show the output when it refreshes. This approach leads to connections similar to the following diagram taking place inside the virtual machine:

```mermaid
graph
c[<a href="#ivirtualprocessor">Virtual CPU</a>] <--> m[<a href="#imemoryaccess-t">Memory Manager</a>]
c <--> s[<a href="#ifilesystem-t">File System</a>]
c --> l[<a href="#ilogger">Logging</a>]
m --> d[<a href="#ivirtualdisplay-t">Virtual Display</a>]
d --> l
```

With that initial mapping of responsibilities in place, it's now time to think about how we can turn these ideas into abstractions and strategies that the abstractions can make use of.

## Abstractions
When thinking about [abstraction](https://en.wikipedia.org/wiki/Abstraction_(computer_science)) of systems, we can, because the solution will be written using C#, think along the lines of using interfaces to describe the functionality we desire for each module. This permits us to describe the framework, potentially using [generics](https://en.wikipedia.org/wiki/Generic_programming), from which specific implementations can be written that implement the framework in the desired manner.

For most of the interface descriptions, we shall be using the `T` notation to determine the type of the underyling data type we wish to deal with. This allows for the definition of multiple different virtual machines, each of which will implement a specific type of unit it deals with. For the interfaces declared, when generics are used, the use of the [`where`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint) clause has been applied, limiting the type to be descendants of the `struct` type - which "limits" us to the value types such as [`byte`](https://learn.microsoft.com/en-us/dotnet/api/system.byte), [`Int16`/`short`](https://learn.microsoft.com/en-us/dotnet/api/system.int16), etc. That being said, it also includes some oddities like [`Guid`](https://learn.microsoft.com/en-us/dotnet/api/system.guid) and [`boolean`](https://learn.microsoft.com/en-us/dotnet/api/system.boolean) should anyone fancy coding for a virtual machine based around such types!

### <span id="ivirtualmachine-t" />Interface: `IVirtualMachine<in T>`
This shall be used to describe the overall operation of the system. What the virtual machine actually needs to do distills down to 2 distinct operations:
* Boot - loads the system memory with a program
* Run - executes the program loaded into memory

What we actually do here is extend it a _little_ in that `Boot` can be two discrete operations - a default action that requires no parameters and a second action that can use an array expressed as `T[]`, which can be used for testing operation of the VM. Similarly, the `Run` operation can be run in either a synchronous or asynchronous manner - allowing the user of the system the ability to choose their preferred mode of operation.

### <span id="ilogger" /> Interface: `ILogger`
This is probably the simplest functionality to describe: the whole reason for the interface is to provide an endpoint for various sub-systems to send messages that can then be "logged" by one mechanism or another. The logger includes the concept of a "level" for the message and a minimum level that shall be reported. This means the logger can always accept a message, but may _choose_ to display / store / do whatever with the message based upon the level. To facilitate this, the logger exposes 2 methods:
* `Log (level, message)`
* `IsEnabled(level)`

Where the logger sends the messages to be logged is dependant upon the implementation itself.

### <span id="ifilesystem-t" /> Interface: `IFileSystem<T>`
The purpose of the file system interface is to describe the operations available to the system allowing it to interact with the files under the control of the implementations of this interface. The main operations that will need implementing are as follows:

| Method / Property | Description |
| ---: | --- |
| `SaveToFile(int fileNumber, T[] contents)` | saves the `contents` to the specified file |
| `T[] LoadFromFile(int fileNumber)` | loads the specified `fileNumber`, returning the contents |
| `T[] LoadBootFile()` | loads the the "boot file" and returns its contents |
| `WriteBinaryCrashDump(T[] contents)` | saves the `contents` to the binary crash dump file |
| `WriteTextCrashDump(T[] contents, int instructionPointer)` | saves the `contents` as a text representation to the text crash dump file |

The interface also declares async equivalent operations for the above as well, e.g. `SaveToFileAsync(int fileNumber, T[] contents, CancellationToken token)`, so implementations of the interface need to be able to support synchronous and asynchronous operations. The purpose of each method shown above ought to be relatively self-explanatory, but where a `fileNumber` parameter is shown, this corresponds to the details laid out in the original [manual/LoadFromFile](https://github.com/YorkCodeDojo/yoda/blob/main/manual.md#loadfromfile---opcodes-0x20---0x23) operation.

### <span id="imemoryaccess-t" /> Interface: `IMemoryAccess<T>`
The purpose of this interface is to describe how other systems interact with the "memory" under its control. Ideally, no other system should be permitted **direct** access to the memory - every update should be strictly controlled by this sub-system. That being said, there _should_ be methods that allow the bulk reading and writing to memory (to assist `IFileSystem` operations). Details of the methods described by this interface are as follows:

| Method / Property | Description |
| ---: | --- |
| `T ReadFromMemory(int address)` | returns the value at the location `address` |
| `WriteToMemory(int address, T value)` | stores the `value` at the location `address` |
| `WriteToMemory(int address, T[] values)` | writes the `values` in the array into memory addresses starting at location `address` |
| `T[] Memory` | used to access the entire memory store, in a read-only manner |
| `int MemorySize` | yields the total size of the memory being managed |
| `T this[int index]` | an indexer property used as a helper to gain access to a specific memory location `index` |

### <span id="ivirtualdisplay-t" /> Interface: `IVirtualDisplay<in T>`
The purpose of the interface is to describe a virtual display, similar in manner to the one described originally in the [manual / Screen Memory](https://github.com/YorkCodeDojo/yoda/blob/main/manual.md#screen-memory) section. This describes a section of the memory that represents an area used to control the LCD segment display, in a manner similar to, but not exactly like [DMA](https://en.wikipedia.org/wiki/Direct_memory_access) in a personal computer. For our example, the LCD segments would be updated by setting a "control flag" memory address, which should trigger the display to be updated.

To mimic this, the interface describes the following:

| Method / Property | Description |
| ---: | --- |
| `int ControlFlagAddress` | the memory address that is to be used as the trigger for a refresh |
| `Refresh(T controlFlags, T[] displayBuffer)` | the method to update the screen display, based on the value of the control flag and the contents of the display buffer |

### <span id="ivirtualprocessor" /> Interface: `IVirtualProcessor`
The interface for the virtual processor simply describes certain properties available for use. The actual running of programs etc. is described in the two strategy interfaces, permitting the "processor" and its synchronous/asynchronous execution of programs to be separated, yet still provide sufficient detail for inspection during debugging etc. The properties exposed are as follows:

| Method / Property | Description |
| ---: | --- |
| `int InstructionPointer` | the current address being executed |
| `int StackPointer` | the current address of the base of the stack |
| `bool InterruptFlag` | shows whether interrupts are enabled or disabled in the processor |
| `bool Debugging` | indicates whether the processor is running in "debug" mode or not |

## Strategies

### Interface: `IFileNameStrategy`
The interface is used to describe common methods used to provide names to the file system when accessing files under its control.

| Method / Property | Description |
| ---: | --- |
| `string GetFileName(byte fileNumber)` | provides the name for the file indicated by `fileNumber` |
| `string BootFileName` | provides the name of the file that is used to bootstrap the machine |
| `string BinaryCrashDumpFileName` | provides the name of the file used to store the binary dump of the memory when a crash occurs |
| `string TextCrashDumpFileName` | provides the name of the file used to store the text representation of the memory when a crash occurs |

### Interfaces: `IVirtualProcessorStrategy` / `IVirtualProcessorStrategyAsync`
The sole purpose of the interface is to provide the an "entry point" for the virtual processor by which the program that has been bootstrapped into the machine can be executed. The name of the methods are:

| Method / Property | Description |
| ---: | --- |
| `IVirtualProcessorStrategy.Run` | executes the program in a synchronous manner |
| `IVirtualProcessorStrategyAsync.RunAsync(CancellationToken token)` | executes the program in an asynchronous manner, with `CancellationToken` support. |

## Implementation
Now that the abstractions have been defined, it's time to think about implementing the various interfaces. The first to be implemented would be a logger of some description - in our case, the simplest option would be to log to the system console as this provides both a "normal" and "error" channel. The logger itself isn't concerned with how the message "looks", just that it is output somewhere. Therefore, before we start on the logger proper, we need a mechanism to format the messages sent to the logger.

### MessageFormatter
Implemented as a static class, this has one method:

* `FormatMessage(LogLevel level, string message)`

The message itself may be multi-line, so the formatter breaks the message into separate lines, where neccessary, then prefixes each line of the message with the level, resulting in a common format for all lines written to the output destination. The output to the desitination then looks similar to the following:

`[LLLL] MMMM`

where `LLLL` is an abbreviated form of the level and `MMMM` is a line of the message.

If required, the formatter could be extended further to add date and / or time to the output as a discrete method, then injected into the logger as required.

### ConsoleLogger
This implementation of the `ILogger` interface is very simple in its design: output is sent to the system console. Messages that are not regarded as "error" messages are sent to the stdout stream, messages that are "errors" are directed to the errout stream. To allow for variation in the logging format used, a method that returns a formatted string to the logger is injected as part of the constructor and used to format messages sent to the console output.

### DefaultFileNameStrategy
This implementation of the `IFileNameStrategy` is used as the default naming convention for the files, in the same manner as the original exercise. Those rules being:
1. File numbers in the range 0..7 are named exactly the same, e.g. 0 => "0"
1. File numbers in the range 8..15 are named with a ".txt" extension, e.g. 8 => "8.txt"
1. The boot file name is `boot`
1. The binary crash dump filename is `crash_dump`
1. The text-representation of the dump file is `crash_dump.txt`

### ByteVirtualDisplay
This class implements the `IVirtualDisplay<byte>` interface, requiring the passing of an `ILogger` (to be used as the display target), the address of the "control flag" for the display and its initial state.

The `Refresh` method takes values from the caller for the current control flag state and the values held in the display buffer. From those values, the method determines whether a refresh ought to be performed and if so, creates a multi-line message that represents the "LCD display" similar to the following format for a 5-segment display:
```
---------------------
| 0 | 1 | 2 | 3 | 4 |
---------------------
```

### ByteMemoryAccess
This class is an implementation of the `IMemoryAccess<byte>` interface, allowing byte-based access to the memory under its control.

The constructor for the class requires two parameters: the total size of the memory address space and an instance of `IVirtualDisplay<byte>`. This requirement is due to the fact that the memory access class is the "controller" for the virtual display, triggering a refresh of the display if the "control flag" address is written to.

### DefaultFileSystem
This class implements the `IFileSystem<byte>` interface, providing byte-level file access for the system. The class implements two constructors: a default which uses the current working directory and an instance of `DefaultFileNameStrategy` for file naming and a more flexible constructor allowing specification of the filesystem's folder (explicitly or relative-path) and an instance of the naming strategy.

### YodaProcessor
This class implements the functionality of the original [VirtualMachine.cs](https://github.com/YorkCodeDojo/yoda/blob/main/YODA/VirtualMachine.cs) class, by implementing the `IVirtualProcessor`, `IVirtualProcessorStrategy` and `IVirtualProcessorStrategyAsync` interfaces and moving the functionality originally declared into the relevant methods, substituting for the various sub-systems as required.

The constructor for the class requires the programmer to declare up-front whether the processor is to run in "debug" mode. This is then fixed for the duration of the program execution. The constructor also requires instances of the interfaces `ILogger`, `IFileSystem<byte>` and `IMemoryAccess<byte>` to allow the system to operate as expected.

### ByteVirtualMachine
This class implements the `IVirtualMachine<byte>` interface, essentially acting as the "motherboard" for the whole system, bring together the different elements required to run the programs using the specified processor.

The class implements two different public constructors: one for CPUs offering synchronous execution and the other for asynchronous execution. Both constructors require the relevant implementations of `IMemoryAccess<byte>`, `IFileSystem<byte>` and `ILogger` to be defined appropriately.