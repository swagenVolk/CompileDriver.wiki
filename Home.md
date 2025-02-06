## # Welcome to the CompileDriver wiki!

Please see test_C_source.cpp for example expressions that have been used for testing. Note the commented out block at then end of this file.  This is the output from the compiler. Most variables in this file were named with an indication of their expected results to allow me to make a quick visual inspection for errors.  A future improvement to regression testing would be to make the testing much more expansive and automated.  

The basic flow is that the FileParser reads through a user's C source file and generates Tokens from the file.  The GeneralParser consumes this stream of Tokens and based on context will use the ExpressionParser to resolve variable declarations and expressions.  

For an explanation of how the interpreter resolves flattened expressions, please look at comments at the top of RunTimeInterpreter.cpp.  There are example C source expressions borrowed from test_C_source.cpp followed by the flattened Token list that the interpreter will read in from the interpreted file.
