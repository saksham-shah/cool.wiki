# Cool Tutorial
## 1. Basics
This page will take you through the basics of *Cool*, from assigning and referencing variables to operators and standard control flow statements.
****
### Assigning variables
Assigning variables in *Cool* is incredibly easy.
```
x = 42
```
That's it. You don't need to initialise the variable beforehand. *Cool* is a weakly typed language so you also don't need to declare a type. Variables can also be reassigned if needed (even to other data types).
```
x = 42
x = 7
x = "Hello world"
```
Assignments are an expression and they evaluate to the value that they are assigning.
```
x = y = z = 0
// x = 0, y = 0, z = 0
```
### References
Variables can be referred to using their identifier.
```
x = 42

// Set y to 42 as well
y = x
```
### Operators
*Cool* has several operators:
  - *Arithmetic*: `+`, `-`, `*`, `/` and `%`
  - *Comparison*: `==`, `!=`, `>`,`<`, `>=` and `<=`
  - *Logic*: `and`, `or` and `!`

*NOTE: Not all of these operators are compatible with all of the standard data types of Cool. More on that in the next section -* **2. Data types**.

Using these operators is quite  straightforward and like any other language.
```
// Set x to 7
x = 3 + 4
```
Most operators are used between two objects (such as the `+` above being used between the numbers `3` and `4`). In some cases, unary operations are also valid.
```
x = -3
```
*Cool* also has several assignment operators, acting as shorthand for standard arithmetic operations.
```
x += 1

// Equivalent to:
x = x + 1
```
There are assignment operators for each of the five arithmetic operators.
### Control flow
*Cool* has two control flow expressions.
#### If-else
*If-else* expressions in *Cool* are fairly standard.
```
if condition {
    // true branch
} else {
    // false branch
}
```
The *else* is optional - if no false branch is defined and the condition evaluates to false, the if-else expressions will evaluate to `Undefined`.
```
// Here, no else branch is defined
if counter > 0 {
    counter -= 1
}
```
If a branch is only one expression long, the curly brackets can be omitted. The above expressions can be written more concisely as shown below.
```
if counter > 0 counter -= 1

// Or, perhaps more readably:
if (counter > 0) counter -= 1
```
This also applies to the false branch.
```
if (mark > 50) result = "Pass" else result = "Fail"
```
In *Cool*, *if-else* is an expression. This means it evaluates to a value. It will evaluate to the result of the branch that is executed.
```
// Evaluates to "Pass" or "Fail"
result = if (mark > 50) "Pass" else "Fail"
```
 If curly brackets are used, it will evaluate to the last expression in the block.
```
result = if (mark > 50) {
    passes += 1
    // Evaluates to "Pass" as this is the last expression in the block
    "Pass"
} else {
    fails += 1
    // Similarly, evaluates to "Fail"
    "Fail"
}
```
#### While
Just like *if-else* expressions, *while* expressions in *Cool* are also very simple.
```
while condition {
    // Code to be looped
}
```
Again, if the body of the expression is only one expression long, the curly brackets are not necessary.
```
while counter > 0 counter -= 1

// Again, more readably:
while (counter > 0) counter -= 1
```
*While* expressions evaluate to an `Array` of evaluations from each loop. This will be explained in a later section of this tutorial - **3. Arrays**.
### Comments
Single line comments are created by typing `//` before the code you want *Cool* to ignore.
```
// This code is executed
x = "hello"

// This code is not executed
// y = "world"
```
Multi-line comments start with `/*` and end with `*/`. All text between the `/*` and `*/` will be ignored.
```
/*

This entire section will not be executed

x = "hello"
y = "world"

*/
```
If there is no `*/` after the `/*`, all text after the `/*` in the whole file will be ignored.
```
/*

Everything from here to the end of this file will be ignored.
```