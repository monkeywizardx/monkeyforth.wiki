### Primitives
The total list of primitives (functions that are implemented in Python, that work similarly to other functions):

#### IO Primitives
IO primitives are primitives that display parts of the stack or take input.
* ```.s```

Non-destructively displays the entire stack. It's most useful in a REPL enviroment. 

* ```.```

Displays the top of the stack, removing it from the stack.

* ```emit```

Displays the top of the stack as an ASCII char. This removes the top of the stack.

* ```input```

Takes user input and pushes it to the top of the stack.

* `eval`

Runs the top of the stack as pyforth code.

#### Math Primitives
Math primitives act as mathematical functions. Both `*` and `-` are actually implemented in PyForth itself.
* ```+```
* ```/```
* ```^```
* `mod`

All the math primitives act exactly as would be expected, (`+` adds, `/` divides, `^` exponents, `mod` does modulus.).

#### Comparison Primitives
Comparison primitives are ones that generate a boolean value. If it's false, it generates a 0, otherwise, it generates a 1.

* ```=```
* ```>```
* ```<```
* ```>=```
* ```<=```

They all act exactly as they would in any other language.

#### Misc Primitives.

These are other primitives, which don't fit in the other category.
* `rnd`

`rnd` generates an integer between the the top of the stack (the minimum) and the second element of the stack (the maximum).