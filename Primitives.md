### Primitives
The total list of primitives (functions that are implemented in Python, that work similarly to other functions):

#### Vision Primitives
IO primitives are primitives that display parts of the stack or take input.
* .s
.s non-destructively displays the entire stack. It's most useful in a REPL enviroment. 
* .
. displays the top of the stack, removing it from the stack.
* emit
emit displays the top of the stack as an ASCII char. This removes the top of the stack.
* input
input takes user input and pushes it to the top of the stack.
#### Math Primitives
Math primitives act as mathematical functions. Both * and - are actually implemented in PyForth itself.
* +
* /
* ^
All the math primitives act exactly as would be expected, (+ adds, / divides, ^ exponents).
#### Comparison Primitives
Comparison primitives are ones that generate a boolean value. If it's false, it generates a 0, otherwise, it generates a 1.
* =
* >
* <
* >=
* <=
They all act exactly as they would in any other language.
