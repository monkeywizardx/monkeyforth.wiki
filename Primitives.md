### Primitives
The total list of primitives (functions that are implemented in Python, that work similarly to other functions):

#### IO Primitives
IO primitives are primitives that display parts of the stack or take input.
* ```.s```

Non-destructively displays the entire stack. It's most useful in a REPL enviroment. 

* ```.```

Displays the top of the stack, removing it from the stack.

* ```emit```

Displays the top of the stack as the associated ascii value.
#### Math Primitives
Math primitives act as mathematical functions. `-` is actually implemented in PyForth itself.
* ```*```
* ```+```
* ```/```
* ```^```
* `mod`

All the math primitives act exactly as would be expected.
#### Comparison Primitives
Comparison primitives are ones that generate a boolean value. If it's false, it generates a 0, otherwise, it generates a 1.

* ```=```
* ```>```
* ```<```
* ```>=```
* ```<=```

They all act exactly as they would in any other language.

