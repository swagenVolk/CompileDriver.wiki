# Welcome to the CompileDriver wiki!

The CompileDriver is an abridged C compiler and interpreter. The intent of this project is to practice C++ while searching for my next job.  I have written a similar compiler and interpreter previously that was used to extend other tools I had created. This implementation adds support for the prefix and postfix operators [++,--] as well as the ternary operators [?,:].

## Work Flow
The basic flow is that the FileParser reads through a user's C source file and generates Tokens from the file.  The GeneralParser consumes this stream of Tokens and based on context will use the ExpressionParser to resolve variable declarations and expressions. The ExpressionParser turns the user's source expression into a parse tree that represents the precedence of operations. The precedence of an operation is based on the use of parentheses and also operator precedence in the user's expression.  The higher the precedence of an operation, the deeper in the parse tree that operation lives. Please see the comment section at the top of ExpressionParser.cpp for how an example expression is compiled and turned into a parse tree.

Assuming no errors, the parse tree expression gets recursively flattened into a stream of Tokens and then written out to the interpreted file as a stream of byte code objects. Please reference the OpCodes.h file for more detail on these byte code objects and their structure. The stream of Tokens is also resolved to a single result Token at compile time for type checking. This is because many operations can occur which change the data type before the result is assigned to a user defined variable, and it's better to catch this kind of error earlier at compile time than execution|interpretation time.

The interpreter will consume the interpreted file and resolve relevant expressions. For an explanation of how the interpreter resolves flattened expressions, please look at comments at the top of RunTimeInterpreter.cpp. There are example C source expressions borrowed from ./testCSrcFiles/shallow_test.c followed by the flattened Token list that the interpreter will read in from the interpreted file and resolve. 

## Recently Added
Support for [if],[else if] and [else] blocks was recently added and initial testing has been done with ./testCSrcFiles/if_blocks_test.c.

## Coming Soon
More testing for the [if],[else if] and [else] blocks.
Example C files and their corresponding captured output to show more detailed info on how the compiler and interpreter work under the hood.
Support for [for], [while] blocks, the break statement and scopes will be added in the near future. 
I don't intend to add support for the [switch] statement or structs as the aim of this project is to practice C++ on a topic that is interesting to me. I don't think I'll displace any commercial C compilers, especially since the resulting object files are not machine code but are instead interpreted.

## Example Test Source
Please see ./testCSrcFiles/shallow_test.c for example expressions that have been used for testing. Note the commented out block at then end of this file.  This is the output from the compiler & interpreter. Most variables in this file were named with an indication of their expected results to allow me to make a quick visual inspection for errors.  A future improvement to regression testing would be to make the testing much more expansive and automated.  

## Data Types

## Operators And Precedence
Please open [opr8rs_and_precedence](https://github.com/swagenVolk/CompileDriver/blob/main/opr8rs_and_precedence.txt) in a new window as a reference when reviewing output files that show details on the inner workings of how the compiler and interpreter handle expressions that are not included in variable declaration statements (e.g. int16 sumNumber = 12 + 3;)