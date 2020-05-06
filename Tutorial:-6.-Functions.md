# Cool Tutorial
## 6. Functions
Here, you will see how *Cool* functions work, including how they are defined and called.
****
### Defining
There are two main ways to create a `Function`.
#### `function` keyword
The standard way to create a `Function` is using the `function` keyword.
```
sum = function (a, b) {
    a + b
}

result = sum(3, 4)
// result = 7
```
As shown above, the `function` keyword is followed by the parameters of the function and then the function body.

Like with *if-else* and *while* expressions, if the body of the function is only one expression, the curly brackets are not needed.
```
sum = function (a, b) a + b
```
Note that there is no `return` keyword. This is explained below.
#### Arrow notation
The cooler way to create a function is using the arrow (`=>`) notation.
```
sum = (a, b) => {
    a + b
}
```
The same curly bracket omission rule applies here.
```
sum = (a, b) => a + b
```
When using the arrow notation, if the function only has one parameter, the brackets around the parameter can also be omitted.
```
double = number => number * 2

eight = double(4)
// eight = 8
```
#### As a definition
In the above examples, the created functions can only be called *below* their creation. Functions can also be created as a *definition*, on their own line, and this way they will even be usable above their creation.

In a function definition, the name of the `Function` must be given after the `function` keyword. Arrow notation cannot be used for function definitions.
```
result = sum(3, 4)
// result = 7

function sum (a, b) {
    a + b
}
```
### Returning a value
There is no `return` keyword in *Cool*. Functions simply return the result of the last evaluation in the function body. In the example above, the last (and only) evaluation is `a + b` so this is returned. Let's have a look at another example.
```
numberToWord = number => {
    if number == 1 "one"
    else "many"
}

word = numberToWord(1)
// word = "one"

word = numberToWord(2)
// word = "many"
```
In this example, the function body is an *if-else* expression which evaluates to `"one"` or `"many"` depending on the value of `number`.
### Calling
From the examples on this page, you can probably tell how to call a function. You type a reference to the `Function` object, followed by the arguments you are passing into it, enclosed in brackets. The arguments correspond to the parameters of the function.
```
// Calling Console.print
Console.print("hi")
// OUTPUT: hi
```
### This
Inside a function body, the `this` keyword refers to the object that the function is being called on.
```
object = {
    name: "Good name",
    printName: () => {
        Console.print(this.name)
    }
}

object.printName()
// OUTPUT: Good name
```
The `this` keyword is not exclusive to functions. It is just not very well supported outside functions right now, so you are better off not messing around with it in the global scope.
### Arguments array
Whenever a function is called, a variable called `arguments` is automatically created. It is an array of the arguments passed into the function.
```
sum = () => {
    total
    arguments.forEach(number => total += number)

    // Return the total
    total
}

result = sum(1, 2, 3)
// result = 6
```