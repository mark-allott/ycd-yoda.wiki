# Design
The basic design for the assembly language would be to take the described commands in the [manual.md](https://github.com/mark-allott/ycd-yoda/blob/main/manual.md) document and break them down into the component parts: i.e. the instruction name and the base op-code for the command itself. This leads to the following table of values:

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

From this table, I decided to create a record type called `YodaCommand`, which would allow me to define various additional parameters to support an assembler program.