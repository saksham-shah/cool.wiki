# Cool Tutorial
## 5. Standard library
In this part of the tutorial, you will learn about the *Cool* standard library and the classes and functions it has.
****
### Console
The `Console` class contains methods for interacting with the user through the console. It currently has two static methods.
#### print
`Console.print` can be called to output to the console. It can take any number of arguments. All of the arguments are converted to a `String` and joined with a space (`" "`).
```
Console.print("hello")
// OUTPUT: hello

Console.print(1, 2, 3)
// OUTPUT: 1 2 3
```
#### input
`Console.input` is used to take an input from the user through the console. It takes no arguments and returns a `String` (the user's input).
```
Console.print("Please enter your name:")
name = Console.input()

// OUTPUT: Please enter your name:
//  INPUT: ...
```
### Math
The `Math` class will have methods relating to maths, such as `pow` and `random`. When decimal numbers are added to *Cool*, there will also be other methods such as `sqrt` and `floor`.

*NOTE: The `Math` class does not yet exist.*
### File
The `File` class will allow you to import other files into your programs, including other *Cool* files which can be run.

*NOTE: The `File` class does not yet exist.*
### Dev
The `Dev` class will consist of methods that help you see the inner workings of *Cool*, showing you the exact memory addresses of objects and counting their references.

*NOTE: The `Dev` class does not yet exist.*
### `extract` keyword
The `extract` keyword is used to take all static properties (including methods) of a `Class` and add them to the current scope as normal variables.
```
extract Console

// All Console static methods can now be used without typing 'Console.'

print("hello")
// OUTPUT: hello
```
The `extract` statement can be anywhere in the file (not necessarily at the top)
```
print("hello")
// OUTPUT: hello

extract Console
```