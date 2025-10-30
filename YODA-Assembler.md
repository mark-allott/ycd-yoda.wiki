# Design
## Assembler basics
Let's start out with a quick definition: the assembler program's responsibility is relatively simple - take a text-based input that represents the human-readable code for the program and convert that into a machine-readable equivalent which the system can understand and ultimately execute. Sounds simple enough! Right?

What starts out as a seemingly simple enough scenario can rapidly expand into a plethora of additional requirements. An assembly language is not just made up of the processor commands - it also needs the supporting elements around it. Here's a simple example: when referring to processor commands, a number of them shall require values for parameters that the processor needs to understand _what_ needs to act upon _what_. In addition to that, consideration must also be made for the type and range that the parameters shall accept.

For YODA, all parameters are byte-based. This means all values are unsigned and within the range of 0-255. This gives a starting point for accepting numerical values, but what about expressing them? When dealing with the values, it might be useful to express them in number bases such as decimal, hexadecimal, or binary. If that is the case, then rules need to be set out as to how to interpret these values. Additionally, a parameter might need to represent a character (if we're trying to show something on a display etc.) - if that is the case, how does that need to be formatted? Furthermore, thought must be put into how the assembly language is constructed. Does it allow for expression of constant values or symbolic representation of values? Does it allow for segregated sections in the code that represent definitions for constant expressions, areas of code and perhaps areas that can be denoted as "data". If so, then should the language allow the definition of "labels" that define a certain portion of the code?

From the above simplified descriptions, it can be seen that what starts out as a seemingly simple task rapidly becomes much more complicated! Planning how the assembler converts / interprets the source code into its machine code equivalent really matters. Decisions made now will have a ripple effect as more and more of the code for the assembler program is developed, so it is a good idea to plan carefully up-front and not just dive in at the deep end, hoping that you can swim! Normally, that's then when you find out that, unbeknownst to you, someone decided that you _need_ to wear a pair of concrete boots and you're rapidly sinking instead...

## Assembly Language format
One of the simpler plans I could think of for the format of the assembly language itself around the segregation of the source code into 3 main elements:
1. Constants - this section defines symbols which have a defined value that can be used later in the source
1. Program code - this section contains the actual executable code for the program itself
1. Data - this section contains any messages, storage areas, etc. that will be required by the program itself.

There should also need to be a way of informing an interpreter within the assembler what kind of section of the code it is looking at. To do this, my decision was to wrap the section marker (referred to as a directive from now on), with square brackets to mark it as something other than a normal word. This results in the source code looking similar to the following:
```
[constants]
...
[program]
...
[data]
...
```

The next decision was based around what else might be needed. No-one I know likes to see just a whole load of code with no breaks or explanations. Therefore, lines of "code" that are comprised solely of whitespace would be permitted and ignored by the interpreter. As the interpreter is dealing with only simple program elements and there would be no concept of functions, loops etc. that are found in higher level languages, all whitespace at the leading and trailing edges of the line of code, unless part of a data element, would be internally discarded, leaving only the "important bits" behind.

Similarly, a method of adding comments to the code would be needed, as this might assist any future developer, or help you remember what you were thinking about when you put the program together. To identify text as a comment, a prefix character of the semicolon would be used, similar to the following:
```
; this is a comment occupying a whole line of the code
[const]  ; this is an inline comment
```

Another useful element to have is the concept of a symbolic marker, or **label**, within the code that can be referenced elsewhere. This label could then be used within processor commands to provide an easy way to direct program flow, or to access data at a specific memory location. Convention for creating a label is to create a symbolic name, starting with an alphabetic character, or the underscore symbol, followed by one or more alphanumeric characters, or the underscore symbol and place a colon character as a suffix to indicate the end of the symbolic name. In addition to this, I also specified that the minimum length of the label is a single character and the maximum is 32 characters. Symbol names would also be case-sensitive, which means the programmer will need to exercise caution when using them, or risk getting a syntax error because `label:` and `Label:` are different entities! As labels are only really useful if they are being used to actually identify a piece of code or data, definition of labels is only permissible within the `[Program]` or `[Data]` directives.

Up to present, we have the concept of directives, blank space, comments and labels. What we now need to think about is how to express values within the code. These values will all represent individual bytes, or a series of bytes within the assembled code. That being the case, numerical values are relatively easy to sort out: acceptable values can be expressed in decimal, hexadecimal and binary notations. Single characters again are relatively simple, as are groups of characters. However, that isn't the end of the story:
* decimal numbers shall be represented by 1 to 3 decimal numbers
* hexadecimal numbers shall be represented by the prefix `0x` or `0X` with one or two digits in the range 0-9 and a-f (case insensitive)
* binary numbers shall be represented by the prefix `0b` or `0B`, followed by a series of 0 or 1 digits comprised of a group of between 1-8 digits, or a group of 1 or 2 4-digit groups, which could be separated with the underscore character `_`
* checking of the numeric value for the symbol (especially for decimals) shall be performed to ensure it is in the range 0-255
* there are no sign identifiers - i.e. there is no concept of positive or negative numbers - all numbers are "unsigned" in the range 0-255. Adding a sign (`+` or `-`) to the number shall result in a syntax error.
* single characters shall be enclosed with the quote character `'`
* groups of characters shall be enclosed with the double-quote character `"`
* for single characters and groups of characters where a "control character" is required, the value is to be an "escape sequence" value of the backslash character followed by a single character, similar to the following examples:
  * the ASCII tab character #9 is to be expressed as `\t`
  * the ASCII newline character #10 is to be expressed as `\n`
  * the ASCII carriage return character #13 is to be expressed as `\r`

With those initial decisions made, I then thought about what might also be needed to assist the programmer. Firstly, I decided that the order of these statements was not to be set in stone. Programmers all have their own very distinctive styles and preferences as to how they like to arrange everything within their code. That being the case, a specific ordering of directives wasn't to be important. Again, there may be a need to define program elements, followed by data, followed by more program elements, etc. Therefore, having more than a single type of directive should also be permitted. It may also be the case that a specified block of program code, or a data block needs to occupy a specific area of memory. To support this, the directives might also accept a parameter to define this behaviour. Taking each element in turn, here's what I decided would be the format for the assembly language:

### Constants
For this, I thought simplicity would be key. Firstly, the directive for defining constants should be identified in one of two ways - `[constants]` and `[const]`. Why? Well, that's simply down to preferences. I like to be able to have a shortcut version of some commands, hence the shorter option! Similarly, the directive would be case-insensitive, so it could be all uppercase, lowercase, or a mix of cases. What really matters is the explicit nature of the directive - informing the interpreter that what it should expect to see next is a list of names and their associated values. Next, the directive itself does not need to reserve / occupy any specific memory area as the constant values defined are only ever used internally by the interpreter to assist in writing the program. That being the case, a `[const]` directive would accept no parameters. If one _is_ supplied, then this should be identified as a syntax error within the source and reported to the programmer who then needs to fix it. The directive **would** however be permitted to have an inline comment present on the same line of the code (as shown in an example above.)

Keeping with the theme of simplicity, what wasn't needed was a fully-fledged commercial-grade interpreter/assembler that would allow macros or mathematics as part of the definitions. Adding this functionality would be nice, obviously, but would add multiple layers of complexity that are just not needed at this point in time! That means all definitions for constants would be of the simple format of `a = b`, where a is the symbol or constant name and b would be the value - and yes, that value could also be another symbol value, provided that somewhere down the chain there exists an explicit definition for the constant. Next, the decision needed to be made of exactly what the constant value could be expressed as. Obviously, it needs to accept a number value, in one of the three accepted number bases; it also needs to support a definition for a character value as well. When defining constant values, checks need to be made to ensure that all symbols end up with a value and that there are no circular references of symbols either. If these situations occur, then an error needs to be displayed.

Additional rules were also applied to the definition of constants / symbols:
1. The first character must be alphabetical, or the underscore symbol.
1. The total length of the constant/symbol name must NOT exceed 32 characters.
1. Any commands for the processor are classified as "reserved words" and as such cannot be used for a definition.
1. Once a constant has been defined, it cannot be redefined. Any attempt to change the value shall be reported as a syntax error within the code.
1. All symbols are case-sensitive. Therefore, care must be taken when using them elsewhere in the program, otherwise errors may be encountered if the case does not match.

### Program
For the assembler, this is the business-end of the process. This directive informs the assembler that what follows is the physical program that will be executed by the processor. In keeping with having a little flexibility, I decided that the source code should be identified using one of three directive names: `[program]`, `[prog]` and `[code]` - again what would be used would all be down to personal preferences. Similarly, the directives are case-insensitive, so they can be all upper-, lower- or mixed-case, it is up to the programmer to decide their own preferences.

Where this differs from the `[constants]` directive is that this can accept a single parameter which informs the assembler that what follows should be placed at the specified memory location. The parameter itself can be either a numeric value (following rules for that), or a symbolic name. As the programmer may wish to place several blocks of code in very specific locations, it is permissible to have multiple directives within the source, possibly interleaved within other directives such as `[constants]` or `[data]`. If the directive contains more than one parameter, then this will generate a syntax error and be reported to the programmer to allow them to correct the problem.

When iterating through the code in the directive, the assembler expects to see some, or all, of the following:
* processor-specific commands, with or without parameters, with or without inline comments (which are always interpreted as being the last element on the line)
* blank lines
* full-line comments
* label definitions
* parameters will match one of the following types:
  * immediate / literal value / symbol
  * a direct addressing mode, indicated by wrapping the immediate/symbol value in square brackets: `[direct]`
  * an indirect addressing mode, indicated by wrapping the immediate/symbol value in double square brackets: `[[indirect]]`

If the assembler sees another directive appear in the source, then the appropriate steps are taken to halt processing the text as code and swaps into processing the new directive.

### Data
Lastly, the `[data]` directive is used to define any data-related bytes to be added to the program. There is no alias for the directive, it being quite a simple directive - what follows is data! It does follow the same case-insensitive rules as the other directives and also shares functionality with the program directive, allowing a single parameter to be used to state exactly where the data is to be located. Any additional parameters shall result in a syntax error and be reported to the programmer to resolve.

When defining data to be stored, the directive allows the following types to be stored:
* A numeric value (decimal, hex, binary)
* A symbolic value (must eventually be a numeric value)
* A character literal, using the definition `'c'`, plus select escape-character sequences for control characters
* A string literal, using the definition `"text"`, also allows escape-character sequences for control characters

The directive also allows for multiple values to be placed onto a single line, which can be separated either by whitespace, commas, or a combination of both. If any unsupported elements are discovered (or you're trying to sneak in some program code in the data area) then the assembler shall report a syntax error and it will need to be corrected.

## Processor Commands
The basic design for the assembly language would be to take the described commands in the [manual.md](https://github.com/YorkCodeDojo/yoda/blob/main/manual.md) document and break them down into the component parts: i.e. the instruction name and the base op-code for the command itself. This leads to the following table of values:

|Base OpCode|Instruction Name|
|-----|-----|
|0x00|halt|
|0x01|wait|
|0x02|return|
|0x02|ret|
|0x03|noop|
|0x04|sif|
|0x05|cif|
|0x10|savetofile|
|0x20|loadfromfile|
|0x30|write|
|0x40|add|
|0x50|sub|
|0x60|inc|
|0x70|dec|
|0x80|jumpifzero|
|0x90|jumpwithreturn|

From this table, I decided to create a record type called `YodaCommand`, which would allow me to define various additional properties to support an assembler program. Examples of which are the base op-code for the command, how many parameters an op-code requires and the type of parameter it requires.

## Command Parameters
Thinking about the types of parameters lead me back to the manual, where it lists that the system was capable of 3 different addressing modes for command parameters:
1. Immediate (or literal) - these values are taken as-is and their actual values are used. For a byte-based system such as YODA, this would be decimal/hexadecimal/binary numbers of the range 0-255, or ASCII 8-bit characters - i.e. no Unicode character set values
1. Direct - these values are essentially pointers to memory locations within the "boot file", thinking of them as the equivalent to the `char*` type from the C/C++ languages. Acceptable values for these would be a decimal/hexadecimal/binary value in the range 0-255.
1. Indirect - these values can be thought of as pointers to a Direct parameter, or an equivalent to the `char**` type from C/C++ - i.e. the value is a pointer to a pointer for a memory location

For some processor commands, such as [`write`](https://github.com/YorkCodeDojo/yoda/blob/main/manual.md#write---opcodes-0x30---0x33), they require 2 parameters, either parameter can use Immediate or Direct values. Once passed through a compiler, this means the command itself occupies 4 different op-codes once compiled to express the command itself and the parameter types it is using to perform the action. In order to accommodate this, it lead me to create the [`ParameterTypes`](https://github.com/mark-allott/ycd-yoda/blob/mark-asm/mark-asm/YodaAssembler/Enums/ParameterTypes.cs) enumeration, decorated with the [FlagsAttribute](https://learn.microsoft.com/en-us/dotnet/api/system.flagsattribute), enabling the enumeration values to "stack" and for one value to represent many differing parameter types that the command can accept within that position.
