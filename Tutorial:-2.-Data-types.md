# Cool Tutorial
## 2. Data Types
Here, you will learn about the standard data types avaliable to you in *Cool*.
****
### Number
The `Number` type currently only supports integers. It supports the following operations:
  - `+`: standard addition (unary supported)
  - `-`: standard subtraction (unary supported)
  - `*`: standard multiplication
  - `/`: integer division
  - `%`: Modulus - calculates the remainder of a division
```
// Addition
x = 3 + 4
// x = 7

// Unary addition
x = +6
// x = 6

// Subtraction
x = 4 - 3
// x = 1

// Unary subtraction
x = -3
// x = -3

// Multiplication
x = 4 * 3
// x = 12

// Division
x = 4 / 3
// x = 1 (i.e. 1.333... rounded down)
x = 12 / 3
// x = 4

// Modulus
x = 4 % 3
// x = 1 (i.e. remainder of 4 / 3)
x = 12 % 3
// x = 0
```
### String
*Cool* has no character type, but it does have a `String` type which is defined using speech marks.
```
text = "Hello, world!"
```
The `String` type has these operations:
  - `+`: Concatenation (works with a `Number` and other types too)
  - `*`: Multiplication (must be with a `Number`) - duplicates the `String` the specified number of times
```
// Concatenation
x = "Hello," + " world!"
// x = "Hello, world!"
x = "One " + 1
// x = "One 1"

// Multiplication
x = "knock " * 2
// x = "knock knock "
```
The `String` type also has some standard methods, including `length` and `charAt`.
```
text = "Hello"

// String.length
lengthOfText = text.length()
// lengthOfText = 5

// String.charAt
secondChar = text.charAt(1) // zero indexing
// secondChar = "e"
```
All objects have a `toString` method, which is called the object is being concatenated with a string. It is also called when anything is printed to the console using `Console.print` (which will be covered in a later section of the tutorial - **5. Standard library**).
### Boolean
A `Boolean` in *Cool* can either be `yes` (equivalent to `true` in other languages) or `no` (equivalent to `false`). Here are the boolean operations of *Cool*:
  - `and`: Logical conjunction
  - `or`: Logical disjunction
  - `!`: Negation (a.k.a. not)
```
// And
bool = yes and no
// bool = no

// Or
bool = yes or no
// bool = yes

// Not
bool = !yes
// bool = no
```
*Cool* has several comparison operators which evaluate to a `Boolean`. The following operators can be used with all *Cool* objects:
  - `==`: whether two objects are equal
  - `!=`: whether two objects are not equal
```
// Double equals
bool = 2 == 3
// bool = no

// Not equal
bool = "hi" != "bye"
// bool = yes
```
There are also four more comparison operators (`>`, `<`, `>=` and `<=`) which can be used to compare the 'sizes' of two objects. These can only be used with certain types of objects (`Number`, `String` and `Array`). For `String` and `Array` objects, these comparison operations will use the length of the object.
```
// Checking whether the length is greater than or equal to 4
bool = "hello" >= 4
// bool = yes

// Checking whether the length of the array is less than the length of the string
bool = [1, 2, 3] < "hi"
// bool = no
```
### Undefined
The `Undefined` object is perhaps the most unique thing about *Cool*. It allows code to be quite concise as variables never need to be initialised before being used. Here is an example of this.
```
while counter < 10 {
    counter += 1
}
```
The variable `counter` was not initialised before the *while* loop, and yet the loop was still repeated ten times as expected.

This is because the `Undefined` object is very flexible when it comes to doing operations on it. In the above example, when `1` was added to `counter` for the first time, *Cool* recognised that `counter` was supposed to be a `Number` and initialised it as `0` before adding the `1`. The same happens when an `Undefined` object is added to a `String`.

All variables and object properties in *Cool* are `Undefined` by default.

Another interesting feature of `Undefined` is how it affects size comparison operations. When an `Undefined` object is compared with *any other valid* type of object using `>`, `<`, `>=` or `<=`, it always evaluates to `yes`.
```
bool = undefined > 8
// bool = yes

bool = 4 >= undefined
// bool = yes

// Comparing undefined with itself

bool = undefined > undefined
// bool = no

bool = undefined >= undefined
// bool = yes
```
This is also shown in the example with the *while* loop - in the first loop, `counter` is `Undefined` so the result of the comparison is `yes`.
### Casting
All object types can be cast to a `String` using `toString` as explained earlier. There is currently no way to cast a `String` to a `Number` but there really should be.