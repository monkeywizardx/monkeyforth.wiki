### Special Operators
Special Operators are code that doesn't work quite the same as primitives or words.
The complete list is as follows:

* `do .. loop`

This is the looping command. It requires two numbers to be on the stack. The amount of times it loops is equal to the top 
of the stack minus the second element of the stack. Code to be executed must be placed between `do` and `loop`.

* `if .. else .. then`

The if operator. It takes the top element of the stack. If the top element is 0, then it executes the code between `else` and `then`. Otherwise, it executes the code between `if` and `else`.

* `." .. "`

Writes the string between `."` and `"`.

* `s" .. "`

Pushes the string between `s"` and `"` to the stack.

* `! <variable>`

Sets `<variable>` to the number on top of the stack. This is also how you define a new variable.

* `@ <variable>`

Pushes the value of `<variable>` to the top of the stack.

* `bye`

Exits the interpreter, printing 'Bye.' to the screen.

* `: <name> .. ;`

Creates a new word called `<name>` that executes the code between `<name>` and `;`.
