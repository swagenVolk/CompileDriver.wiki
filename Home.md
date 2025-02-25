# Welcome to the CompileDriver wiki!

The CompileDriver is an abridged C compiler and interpreter. This is a C++ practice project while I search for my next job.  I previously wrote a similar compiler and interpreter that enabled customers to extend my tools without their needing to understand the tools' underlying mechanics and also keeping their extensions local to their projects. This implementation adds support for the prefix and postfix operators [++,--] as well as the ternary operators [?,:].

## What is a compiler?
The probability that you have used an application on your computer or smartphone that was written by one or more software developers using a compiler is right around 100%. A compiler enables software developers to write code in a high-level English or other human language without having to know the underlying details of the machine language of the processor the application runs on. Also, different chip architectures speak different machine languages. Most likely your laptop or desktop computer has a CPU from either Intel or AMD that uses the x86 instruction set architecture (ISA), or machine language. Your smartphone most likely has an ARM chip that has a different ISA from x86. With a compiler, a developer could write code in C++ and with one setting, generate machine code for the x86 ISA. With a different setting, the compiler could generate machine code for the ARM ISA. 

Even within the same application, developers will write code that varies in complexity across different files and code blocks. There are rules and some formality required when writing software, and a compiler has a pretty open ended job dealing with all the different ways different developers write their code. This is what makes writing a compiler interesting to me, and it's great mental exercise as well. 

## Work Flow
The basic flow is that the FileParser reads through a user's C source file and generates Tokens from the file.  The GeneralParser consumes this stream of Tokens and based on context will use the ExpressionParser to resolve variable declarations and expressions. The ExpressionParser turns the user's source expression into a parse tree that represents the precedence of operations. The precedence of an operation is based on the use of parentheses and also operator precedence in the user's expression.  The higher the precedence of an operation, the deeper in the parse tree that operation lives. 

Assuming no errors, the parse tree expression needs to be written out to the interpreted file. Instead of attempting to write a tree to the interpreted file, the parse tree gets recursively flattened into a stream of Tokens and then written out to the interpreted file as a stream of byte code objects. Please reference the [OpCodes.h](https://github.com/swagenVolk/CompileDriver/blob/main/OpCodes.h) file for more detail on these byte code objects and their structure. The stream of Tokens is also resolved to a single result Token at compile time for type checking. This is because many operations can occur which change the data type before the result is assigned to a user defined variable, and it's better to catch this kind of error earlier at compile time than execution|interpretation time.

The interpreter will read the interpreted file and resolve relevant expressions and constructs such as [if], [else if] and [else] blocks.

## Documentation
[Operators And Precedence](https://github.com/swagenVolk/CompileDriver/blob/main/doc/Operators_Precedence.txt) shows the order in which operators are processed inside a sub-expression. It is a useful aid when reviewing output files that show details of how the compiler and interpreter handle expressions internally. 

[ParseTreePrimer.txt](https://github.com/swagenVolk/CompileDriver/blob/main/doc/ParseTreePrimer.txt) details parse trees the compiler uses for internal representation of an expression. Parse trees are used for determining and preserving the order of operations in an expression as dictated by the source code. Additionally, parse tree examples are shown in log files named illustrate_*.out in the testCSrcFiles directory. Note that expressions that are part of variable declaration statements (e.g. int16 sumNumber = 12 + 3;) are not logged to keep the output minimized to on an expression of interest. 

## Example Test Source and Log Files
Please see the [testCSrcFiles](https://github.com/swagenVolk/CompileDriver/tree/main/testCSrcFiles) directory for example \*.c source files that have been used for testing, and their corresponding \*.out files. Output files with names starting with \"illustrate_\" contain output from the compiler & interpreter for some \"under the hood\" details. The contents of the illustrate_\*.c file are small and get copied over to the corresponding illustrate_\*.out file for reference. The [illustrate_literals1.out](https://github.com/swagenVolk/CompileDriver/blob/main/testCSrcFiles/illustrate_literals1.out) file is the simplest example and is the best to start with. In [shallow_test.c](https://github.com/swagenVolk/CompileDriver/blob/main/testCSrcFiles/shallow_test.c) ([log](https://github.com/swagenVolk/CompileDriver/blob/main/testCSrcFiles/shallow_test.out)) most variables in this file were named with an indication of their expected results to allow me to make a quick visual inspection for errors.  

## Recently Added
Much needed improvement on displaying the compiled parse tree in the illustrate_*.out files

Example C files and their corresponding captured output to show more detailed info on how the compiler and interpreter work under the hood.

Support for [if],[else if] and [else] blocks was recently added and initial testing has been done with [if_blocks_test.c](https://github.com/swagenVolk/CompileDriver/blob/main/testCSrcFiles/if_blocks_test.c).

## Coming Soon
Fine tuning the compiled parse trees displayed in the illustrate_*.out files

More testing for the [if],[else if] and [else] blocks.

Support for [for], [while] blocks, the break statement and scopes will be added in the near future. 

I don't intend to add support for the [switch] statement or structs as the aim of this project is to practice C++ on a topic that is interesting to me. I don't think I'll displace any commercial C compilers, especially since the resulting object files are not machine code but are instead interpreted.

## Coming Later
System print() function to enable better flow visibility and improved regression testing. This will allow for pattern matching on strings like "FAILURE" in output files, enabling better testing automation.

Arrays - at least 1-dimensional, but it would be interesting to support higher dimensions for the user while the internal representation would probably still be 1-dimensional.

## Data Types
**bool**     - Boolean variable that holds either [true] or [false]

**uint8**    - Unsigned 8-bit integer with value range [0..255] or [0x0..0xFF]

**uint16**   - Unsigned 16-bit integer with value range [0..65535] or [0x0..0xFFFF]

**uint32**   - Unsigned 32-bit integer with value range [0..4294967295] or [0x0..0xFFFFFFFF]

**uint64**   - Unsigned 64-bit integer with value range [0..2^64-1 (18446744073709551615)] or [0x0..0xFFFFFFFFFFFFFFFF]

**int8**     - Signed 8-bit integer with value range [-128..127]

**int16**    - Signed 16-bit integer with value range [-32768..32767]

**int32**    - Signed 32-bit integer with value range [-2147483648..2147483647]

**int64**    - Signed 64-bit integer with value range [-(2^63)..((2^63)-1)]

**double**   - Signed floating point number. Not supported yet.

**string**   - Holds a string of characters, e.g. string shouSugiBanDescr = "Japanese art of wood burning for preservation and aesthetics";

**datetime** - String value that is interpreted as a date and time. Not supported yet.

## Reserved Words
**break**  - Break statement causes execution to jump out of the most immediate containing for or while loop.

**else**   - Logic construct without any conditional. If an else statement is reached, the corresponding code block is executed.

**false**  - Used by bool variables or expressions that resolve to a boolean value

**for**    - Loop construct with 3 parts in the definition: Initialization, conditional check, alteration done at end of each loop iteration

**if**     - Logic construct with conditional in definition. If conditional is true, the corresponding code block is executed.

**return** - Used to return flow control from a function or procedure back to the caller.

**true**   - Used by bool variables or expressions that resolve to a boolean value

**void**   - Indicates a function or procedure has no value to return to the caller.

**while**  - Loop construct with conditional expression in definition. Loop continues until conditional is false or a break statement is executed

## My Environment
Linux (Ubuntu 24.04.2 LTS)

VSCodium version 1.97.2
