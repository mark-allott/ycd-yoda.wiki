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

With those initial decisions made, I then thought about what might also be needed to assist the programmer. Firstly, I decided that the order of these statements was not to be set in stone. Programmers all have their own very distinctive styles and preferences as to how they like to arrange everything within their code. That being the case, a specific ordering of directives wasn't to be important. Again, there may be a need to define program elements, followed by data, followed by more program elements, etc. Therefore, having more than a single type of directive should also be permitted. It may also be the case that a specified block of program code, or a data block needs to occupy a specific area of memory. To support this, the directives might also accept a parameter to define this behaviour. Taking each element in turn, here's what I decided would be the format for the assembly language.

## Assembly Language
### Directives
Declaring directives gives the assembler a clue as to what the text following it is meant to represent. Therefore, the naming of these directives should be: simple, declarative and have some flexibility. Therefore, I decided on the following directive names:
* `[Constants]` - indicates that what follows in the code is to be interpreted as symbolic values, which will not generate any program code or data themselves, but _may_ be used to influence the program code or data. For this, one alias would also exist: `[Const]`
* `[Program]` - indicates what follows should represent physical processor instructions. Two aliases for the directive were also created: `[Prog]` and `[Code]`
* `[Data]` - indicates that what follows is to be treated as data, with no attempt to interpret it as code.

To allow some flexibility for the programmer, detection of directive names themselves is case-insensitive. Directives can therefore be all uppercase, all lowercase, capital-case, or any variation thereof! Detection of the directive itself is simply down to wrapping of the directive name in square brackets like this: `[directive]`. Again, for the sake of flexibility, some directives are given aliases, just in case a developer has a specific preference, dislikes typing long directive names, or some other reasons.

### Constants
When using this directive, one thing has to be remembered by the developer: no program code will be generated by the contents of this directive, nor will it reserve, or occupy any specific memory area. That being the case, a `[constants]` directive accepts no parameters. If one _is_ supplied, then this shall be identified as a syntax error within the source and reported to the programmer. The directive **shall** however be permitted to have an inline comment present on the same line of the code (as shown in an example above.)

Internally, when the assembler sees this directive, what is expected next is a list of key-value pairs, with one definition per line. In trying to keep everything as simple as possible, what _isn't_ needed is a fully-fledged commercial-grade interpreter/assembler that allows defining macros or mathematics support as part of the definitions. Obviously, having these facilities would be very nice indeed, but adding this functionality would add multiple layers of complexity that are just not required. This means all definitions for constants shall be comprised of the simple format of `a = b`, where **a** is the symbol or constant name and **b** would be the value - and yes, that value could also be another symbol value, provided that somewhere down the definition chain an explicit definition for the constant exists. Next, a decision needs to be made as to what exactly the constant value could be expressed as. Obviously, it needs to accept a number value, in one of the three accepted number bases; it also needs to support a definition for a character value as well. When defining constant values, further checks need to be made to ensure that all symbols eventually get assigned a value, within the accepted range and that there are no circular references of symbols either. If any out of range, or circular references occur, then an error needs to be displayed.

Additional rules were also applied to the definition of constants / symbols:
1. A symbol must be at least one character long.
1. The total length of the symbol name must **NOT** exceed 32 characters.
1. The first character must be alphabetical, or the underscore symbol. - i.e. expressed in regex format: `[A-Za-z_]`
1. The second and subsequent characters can be alphanumeric, or the underscore character - i.e. expressed in regex format: `[A-Za-z0-9_]{0,31}` or `\w{0,31}` if ECMAScript options are defined.
1. Any commands for the processor are classified as "reserved words" and as such cannot be used for a symbol definition.
1. Once a constant has been defined, it cannot be redefined. Any attempt to change the value shall be reported as a syntax error within the code.
1. All symbols **_are case-sensitive_**. Therefore, care must be taken when using them elsewhere in the program, otherwise errors may be encountered if the case does not match.

### Program
For the assembler, this is the business-end of the process. This directive informs the assembler that what follows is the physical program that will is ultimately executed by the processor. As the directive may need to specify an exact memory location where any code needs to reside, the directive accepts a _single_ optional parameter to facilitate this. The parameter itself can be either a numeric value (following the rules for those), or a symbolic name. As the programmer may wish to place several blocks of code in very specific locations, it is permissible to have multiple directives within the source, possibly interleaved within other directives such as `[constants]` or `[data]`. If the directive contains more than one parameter, then this shall generate a syntax error and be reported to the programmer to allow them to correct the problem.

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

|Base OpCode|Instruction Name|Parameters |
|-----|-----|----- |
|0x00|halt||
|0x01|wait||
|0x02|return||
|0x02|ret||
|0x03|noop||
|0x04|sif||
|0x05|cif||
|0x10|savetofile|Immediate or Direct, Immediate or Direct, Immediate or Direct|
|0x20|loadfromfile|Immediate or Direct, Immediate or Direct|
|0x30|write|Immediate or Direct, Immediate or Direct|
|0x40|add|Immediate or Direct, Immediate or Direct, Immediate or Direct|
|0x50|sub|Immediate or Direct, Immediate or Direct, Immediate or Direct|
|0x60|inc|Immediate or Direct|
|0x70|dec|Immediate or Direct|
|0x80|jumpifzero|Immediate or Direct, Immediate or Direct|
|0x90|jumpwithreturn|Immediate or Direct|

## Command Parameters
Looking at the manual for the YODA processor, it lists that the system was capable of 3 different addressing modes for command parameters:
1. Immediate (or literal) - these values are taken as-is and their actual values are used. For a byte-based system such as YODA, this would be decimal/hexadecimal/binary numbers of the range 0-255, or ASCII 8-bit characters - i.e. no Unicode character set values
1. Direct - these values are essentially pointers to memory locations within the "boot file", thinking of them as the equivalent to the `char*` type from the C/C++ languages. Acceptable values for these would be a decimal/hexadecimal/binary value in the range 0-255.
1. Indirect - these values can be thought of as pointers to a Direct parameter, or an equivalent to the `char**` type from C/C++ - i.e. the value is a pointer to a pointer for a memory location

# Implementation
## First steps
The essentials for any assembler program boil down to three main steps:
1. Take an input, usually in the form of human-readable text
1. Run the input through an interpreter, or [lexical analyser](https://en.wikipedia.org/wiki/Lexical_analysis) to break the supplied text into its constituent parts, sometimes also known as [tokenisation](https://en.wikipedia.org/wiki/Lexical_analysis#Token). This process converts the text into its syntactical (tokenised) elements for easier manipulation within the assembler
1. Take the tokenised elements and convert them into to an executable format, appropriate to the processor

Breaking the assembler program down like that also lends itself to some design decisions that mean the assembler could be used as a multi-purpose assembler for a variety of languages and/or processors. Step 2 takes the input and produces tokens as its output. Step 3 takes those tokens and converts it, in our specific instance, to bytecode for the YODA processor, which is held in a 256 byte file. Both steps align themselves well with what is called a [strategy pattern](https://en.wikipedia.org/wiki/Strategy_pattern) approach, where the operations can be declared using an interface, describing the operation(s) to be performed, then be implemented in specific classes to handle differing processor commands / output, whilst retaining the same program flow. This means the assembler could quite easily be modified to compile programs for the YODA processor using a different "language", updated processor, or both with minimal changes to the main program.

With that approach decided, it's time to add a little more to the framework by adding interface definitions for some of the structures and operations the program shall be performing. The code for the interfaces is contained in the [Interfaces](https://github.com/mark-allott/ycd-yoda/tree/mark-asm/mark-asm/YodaAssembler/Interfaces) folder of the project. The gist of what I declared in those interfaces is as follows:
* `IToken` is a descriptor for a tokenised version of the source code
* `ITokenByteCode` is a descriptor for an intermediate object that has details of the token and bytecode information.
* `IParser<T>` is a generic interface that can be used to parse an input and provide an enumerable output of type `T`
* `ICompiler` describes an action `Compile` that can be executed over a named file, or an enumeration of string elements, which calls the `IParser<T>.Parse` method and ultimately generates bytecode for either in-memory manipulation, or saving to a file. It also describes a method called `CompileToByteCode` which takes the tokenised source and produces intermediate token/bytecode objects which can be checked by the compiler for veracity.
* `ITokeniserStrategy<T>` describes an interface that an implementer can utilise to provide the tokenisation of source code into `IToken` elements.
* `IYodaTokeniserStrategy` describes a concrete implementation for the `ITokeniserStrategy<T>` interface, which uses the concrete class `YodaToken` as its `IToken` implementer.
* `IByteCodeGeneratorStrategy` describes a method of converting tokens into physical bytecode for the processor.

## Definitions
Now the framework has a little more information to work with, more details need to be added in the form of concerete definitions for various program elements. Firstly, I declared enumerations that shall be used to describe the type of directive, types of parameters and token type being handled. These enumerations can be found within the [Enums](https://github.com/mark-allott/ycd-yoda/tree/mark-asm/mark-asm/YodaAssembler/Enums) folder of the project.

Another concrete definition we need to define is the concept of the processor command itself. This was achieved by using the [YodaCommand](https://github.com/mark-allott/ycd-yoda/blob/mark-asm/mark-asm/YodaAssembler/Records/YodaCommand.cs) record type which describes the basic elements for the processor command, such as the base OpCode, the mnemonic used to identify it within source code and the number and type of parameters the OpCode uses. These values will be used within the compiler to verify the command has the number and type of parameters required, as well as providing the base value for the OpCode itself.

With [YodaCommand](https://github.com/mark-allott/ycd-yoda/blob/mark-asm/mark-asm/YodaAssembler/Records/YodaCommand.cs) defined, the next step was to define the list of commands available to the processor. This was accomplished using the [YodaCommandSet](https://github.com/mark-allott/ycd-yoda/blob/mark-asm/mark-asm/YodaAssembler/Processor/YodaCommandSet.cs) static class, which defines the commands, as per the [manual](https://github.com/YorkCodeDojo/yoda/blob/main/manual.md). It also adds some aliases for the longer command names and constant values for a combination of different parameter types.

## Helpers
As a helper for the compiler, an intermediate record type called [SourceLine](https://github.com/mark-allott/ycd-yoda/blob/mark-asm/mark-asm/YodaAssembler/Records/SourceLine.cs) was generated, which would be used to capture the text of the source code and on which line of the file the source text appeared. This will be helpful for the compilation step as any errors can be reported to the programmer, showing them which line has the problem.

Additional helper extension methods were created to extend the `SourceLine` record, allowing for easier identification during parsing of the text into tokens:
* `IsBlank` - indicates whether the whole line is a blank line
* `IsComment` - indicates whether the entire line is a comment
* `HasComment` - indicates whether the text contains a comment
* `GetComment` - extracts the text for the comment
* `IsDirective` - determines whether the line can be considered a directive
* `GetDirectiveType` - returns the `DirectiveType` value for the text
* `MaskedDirectiveType` - returns the `DirectiveType` value for the text, masked for the lower-nibble values, restricting the return to Unknown, Program, Constants or Data
* `GetDirectiveDetail` - returns the directive, any optional parameter and comments
* `HasLabel` - indicates whether the line contains a symbolic label
* `GetLabel` - extracts the name of the label from the source

## Implementing the compiler
The following implementations are all descend from the [YodaToken](https://github.com/mark-allott/ycd-yoda/blob/mark-asm/mark-asm/YodaAssembler/Records/YodaToken.cs) record type, which implements the `IToken` interface. The constructor for the class itself is "hidden" from general use and all tokens must be generated via their static constructor methods. This helps ensure tokens are created correctly and associated with their appropriate parameters, values etc.:
* `Blank` - creates a token representing a blank element (usually a blank line)
* `Comment` - creates a token that represents a comment - either whole-line or inline
* `Directive` - creates a token that indicates a directive instruction
* `Label` - creates a token that shall represent a location in the bytecode
* `Command` - creates a token representing one of the processor commands
* `Operand` - creates a token that can represent an operand for one of the commands
* `LiteralString` - creates a token representing a series of characters
* `LiteralChar` - creates a token representing a single character
* `LiteralNumber` - creates a token representing a numerical value
* `Symbol` - creates a token representing a symbolic value
* `DirectNumber` - creates a token representing a lookup to a memory location
* `DirectSymbol` - creates a token representing a lookup to a memory location whose value is a symbol
* `IndirectNumber` - creates a token representing a lookup to a lookup to a memory location
* `IndirectSymbol` - creates a token representing a lookup to a lookup to a memory location whose value is a symbol

Additionally, there are specific sub-type implementations of the `YodaToken` record that allow for additional validation to take place. These are explained below:

* `YodaNumericValueToken` - a base record type representing numeric values
  * `YodaBinaryNumberToken` - represents a value expressed in binary format
  * `YodaDecimalNumberToken` - represents a value expressed in decimal format
  * `YodaHexNumberToken` - represents a value expressed in hexdecimal format
* `YodaCommandToken` - a token used to associate a token with the approriate `YodaCommand`
* `YodaCompositeToken` - represents a token that contains another token - such as the direct and indirect numeric values
* `YodaDirectiveToken` - an explicit tokenised form for a directive

The final part of the implementation is to bring everything together with a class named [Yoda](https://github.com/mark-allott/ycd-yoda/blob/mark-asm/mark-asm/YodaAssembler/Processor/Yoda.cs), which brings together the parsing, tokenising and compilation steps. The class itself also splits the compilation step into smaller component steps, making the compiler a [multi-pass compiler](https://en.wikipedia.org/wiki/Multi-pass_compiler). This choice allows the program code to be a little more flexible for the programmer and does not require forward-declaration of symbols etc. This approach takes an iterative approach to generating the final output in that each step feeds more refined output into the next step until all required steps are completed and we have our final bytecode representing the program to be exectuted.

As the `ICompiler` interface exposes two different endpoints for the `Compile` method, each implementation performs its own parsing of the source code supplied to it, resulting in a tokenised version of the code being created first, then passed to a common private method named `InternalCompile`, which accepts the tokenised version of the code as its input. From there, the following steps take place:
1. The environment is reset - ensuring any previous values for symbols and boot file data is cleared
1. All tokens are sorted by ascending line number and ascending sequence within the line
1. The code is checked for any symbol definitions (both symbol and label definitions apply here) and the unique names collated in a list, with all values initially set to "null" values to indicate their unknown state
1. The compiler then performs its "first pass" over the code, resulting in a list of `ITokenByteCode` values being returned and any symbols where the result is known (i.e. constant definitions) are set to their appropriate values. When performing this step, a skeleton of the final bytecode is also created, with a nominal initial memory location allocated to it.
1. The "second pass" takes the tokenised output and verifies that all symbolic values have been assigned a value. Any undefined values halt compilation and result in an error ocurring.
1. The "third pass" now iterates over the tokenised output and replaces any references of the symbols with their appropriate values from the symbol table.
1. The "fourth pass" iterates over the tokenised bytecode. Firstly, all tokens are arranged in ascending start location, then the routine checks that all values will wholly occupy the program code area and that there are no clashes in assigning code / data areas where they could overwrite each other and cause some corruption of the code or unexpected behaviour due to unexpected data values. Any tokens not meeting these constraints results in an error being generated.
1. The final step is to write the generated bytecode into the appropriate memory locations in the bootfile data area.