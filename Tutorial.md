Haumea is a simple language, with only a few constructs. This tutorial will teach you all of them.

# Data types
Currently, the only data type supported by Haumea is the _Integer_, which is represented by a C long integer. Since this is the only data type, you do not need to declare the types of variables, parameters, and functions.

# Statements
In Haumea, statements are not separated by anything, the parser is smart enough to know when one statement ends and another begins

# Variables
Haumea does not currently have global variables, only function local variables. You declare a variable using the `variable` statement like so:
```
variable x
variable foo
```
You can only declare one variable per variable statement.

You can use the value of the variable by just using the variable's name.

You can set the value of a variable by using the `set ... to ...` statement:
```
set x to 5
set foo to x
```

You can also change the value of a variable by using the `change ... by ...` statement:
```
change x by 1
change foo by -9
```
`change x by y` is exactly the same as `x += y` in C-like languages.

# Conditionals
Haumea has just one statement for working with conditionals, the if statement. The if statement works like this:
```
if <cond> then <if-clause>
else <else-clause>
```
`<cond>` is an expression, and both `<if-clause>` and `<else-clause>` are statements. The else part is optional.

For example:
```
if n = 1 then return 5
else do
  foo()
  return 0
end

if bar() then do
  baz()
  foo()
end
```

# Blocks
To combine multiple statements into one, Haumea provides the `do ... end` statement. It works like so:
```
do
  <statement-1>
  <statement-2>
  <statement-3>
  ...
  <statement-n>
end
```
The `do .. end` statement wraps around a group of statements and makes them one statement. This is mainly used for `if ... then ... else ...` and functions to allow multiple statements even though they only work with single statements.

# Expressions
Haumea has a rich set of operators which are summarized in the following table, along with their precedence.

Precedence | Operators
--- | ---
0 | Literal numbers, variables, `( ... )`
1 | - (Negation)
2 | * (Multiplication), / (Division)
3 | + (Addition), - (Subtraction)
4 | > (Greater than), < (Less than), >= (Greater than or equal), <= (Less than or equal), = (Equals)
5 | and (Logical AND), or (Logical OR)

Precedence 0 is the highest, and 5 is the lowest. E.g, `5 * 2 + 3 >= 6 - 5 or 4 = 6` is parsed as
```
         (or)
        /   \_____
      (>=)        \
      /  \_        \
    (*)    \      (=)
    / \    (-)    / \
   +   5   / \   4   6
  / \     6   5
 2   3
```

# Functions
## Definitions
You can declare a function with the `to` keyword like so:
```
to <name> [with (<param-1>, ... <param-n>) <statement>
```
where `<name>` is just any identifier (A string that matches the RE /a-zA-Z_/), <param-n> is also an identifier that is a parameter to the function, and <statement> is the statement that is run when the function is executed. The parameter list (`with (<param-1>, ... <param-n>)`) is optional, and if it is omitted the function is assumed to take zero parameters. Some example function definitions:
```
to add_one with (n) return n + 1

to foo do
    display(1)
    display(2)
    display(3)
end
```
You can return a value from the function by using the `return` statement, e.g `return n * 2`

The function named "main" is special, as it is run when the program starts.

## Calling
A function is called by writing its name followed by the parameters passed to the function inside parenthesis. E.g `foo(1, 2)` or `bar()`
They can be called as both a statement and as part of an expression, e.g you can do both `foo()` stand alone and `foo() + 1`.

# IO
Currently there is no way to accept input in a Haumea program, but you can output a number using the `display(n)` built in function.

# Loops
Haumea has 3 different kinds of loops.

## Forever loops
Forever loops just loop forever. For example:
```
forever do
  display(1)
  display(2)
end
```
will print 1 and 2 to your terminal forever (or until you stop it)

## While loops
While loops will loop while the condition is true. For example:
```
while foo() bar()
```
Will keep calling bar() as long as foo() returns a truthy value (any number other than 0, but normally 1)

## For each loops
A for each loop loops over a range of numbers, assigning a variable to each number in turn. For example:
```
for each x in 0 to 10 by 2 do
  display(x)
end
```
The **by** clause is optional, so can also write a for each loop like the following:
```
for each y in 1 to 5 do
  display(y)
end
```
The range of numbers looped over is _inclusive_ on the lower bound (the first number), but _exclusive_ on the upper bound (the second number). E.g, the code fragment above would display
```
1
2
3
4
``` 
NOT
```
1
2
3
4
5
```
If you want that second result (inclusive), you may use **through** rather than **to**:
```
for each z in 1 through 5 do
  display(z)
end
```
This will result in 1 to 5, _including_ 5 itself!

# Comments
Haumea currently has just one kind of comment, block comments. You write them by placing your comment in between `/*` and `*/`, `/* like so */`. You can also nest them:
```
/* This is
/* my nested
/* comment */
that is */
cool */
```