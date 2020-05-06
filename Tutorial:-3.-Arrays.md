# Cool Tutorial
## 3. Array
On this page, you will find out about the only data structure built into *Cool* - the `Array`.
****
### Defining
Arrays are defined using square brackets (`[` and `]`).
```
// Empty array
array = []

// Array with 3 items
array = [1, 2, "hi"]
```
As shown above, an array can have items of different data types, including other arrays (allowing for multi-dimensional arrays).
### Accessing items
Items in an array can be referenced using their index. In *Cool*, `Array` indexes start at `0`.
```
primes = [1, 2, 3, 5, 7, 11]
// primes[3] = 5
```
Negative indexing is also allowed (but overflow indexing is not).
```
primes = [1, 2, 3, 5, 7, 11]

// primes[-1] = 11
// primes[6] = ERROR: array index out of range
// primes[-6] = 1
// primes[-7] = ERROR: array index out of range
```
### Altering the `Array`
Items can be added to and removed from an `Array`, and items at specified indexes can also be replaced.
#### Adding items
Items are added to the end of an `Array` using the `+` operator.
```
x = ["red", "green"]
x + "blue"

// x = ["red", "green", "blue"]
```
#### Removing items
An item at a particular index is removed using the `-` operator.
```
x = ["red", "tree", "green", "blue"]
// Remove the item at index [1]
removed = x - 1

// x = ["red", "green", "blue"]
// removed = "tree"
```
Negative indexing works here too, so an item can be popped from the end of an `Array` like this:
```
x = ["red", "green", "blue", "tree"]
x - -1

// x = ["red", "green", "blue"]
```
#### Replacing items
Replacing an item at a specified index is very simple.
```
numbers = [1, 2, 4, 4, 5]
numbers[2] = 3

// numbers = [1, 2, 3, 4, 5]
```
### Methods
The `Array` type has a few standard methods.
#### forEach
`Array.forEach` takes a `Function` (explained in the **6. Functions** section of the tutorial) and calls it for each item in the `Array`, passing each item into the `Function`.
```
array = [1, 2, 3]
// Print each item of the array
array.forEach(Console.print)
```
#### length
This works exactly like `String.length`.
```
array = [1, 2, 3]
length = array.length()
// length = 3
```
#### join
This method calls the `toString` method of each item in the `Array` and concatenates all of the strings into one `String`. It can take an optional delimiter `String`.
```
array = [1, 2, 3]

text = array.join()
// text = "1 2 3"

text = array.join(", ")
// text = "1, 2, 3"
```
The reverse of this method is `String.split`, which splits a `String` into an `Array`. It can also take an optional delimiter.
```
text = "abc"
array = text.split()
// array = ["a", "b", "c"]

text = "a b c"
array = text.split(" ")
// array = ["a", "b", "c"]
```
### While expressions
As mentioned earlier in this tutorial (in **1. Basics**), *while* expressions evaluate to an `Array`. This `Array` consists of the evaluations of the *while* expression from each loop.
```
numbers = while counter < 10 {
    counter += 1
}

// numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```
In each loop of this *while* expression, the final evaluation of the block is the assignment to `counter`, so the value of `counter` is pushed to the `Array`. At the end of the first loop, `counter` is `1`, so the first item of the array is `1`. This continues, with `counter` being incremented each loop and the *while* expression looping ten times.