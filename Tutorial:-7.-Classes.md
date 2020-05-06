# Cool Tutorial
## 7. Classes
On this page, you will learn how to create and use classes in *Cool*.
****
### Defining and creating an instance
#### `class` and `new` keywords
Classes are defined using the `class` keyword, followed by the properties that need to be defined when an instance of this class is created.
```
Car = class (price) {
    // ...
}
```
If the class has no such properties, the brackets can be omitted altogether.
```
Car = class {
    // ...
}
```
An instance of a class is created using the `new` keyword. When an instance is created, the arguments passed into the constructor are assigned to the properties of the object defined when the class was created.
```
Car = class (price) {
    // ...
}

myCar = new Car(100)
// myCar.price = 100
```
#### As a definition
Like functions, classes can also be defined on their own line rather than being assigned to a variable. Again like functions, in this case they must be named and will be usable above the definition.
```
myCar = new Car(100)
// myCar.price = 100

class Car (price) {
    // ...
}
```
### Defining an `init`
Classes can optionally have an `init` expression, which is called whenever an instance of the class is created using `new`. Inside the `init`, `this` will refer to the object that was just created.
```
Car = class (price) {
    init {
        Console.print("New car! Price", this.price)
        this.wheels = 4
    }
}

myCar = new Car(100)
// OUTPUT: New car! Price: 100
```
As with other things in *Cool*, if the `init` is just one expression, you don't have to use curly brackets.
```
Car = class (price) {
    init Console.print("New car! Price", this.price)
}
```
### Static properties
You've met static properties of classes before in **5. Standard Library**, all of the methods in the standard library are static methods of classes like `Console`. Static properties are defined using the `static` keyword inside the class definition.
```
Car = class (price) {
    static wheels = 4
}

// Equivalent to
Car = class (price) {}
Car.wheels = 4
```
Static properties can be anything, including functions (and even other classes).
```
Car = class (price) {
    isVehicle = () => yes
}

result = Car.isVehicle()
// result = yes
```
Note that static properties are not properties of instances of a class, but are properties attached to the `Class` object itself.
```
Car = class (price) {
    static wheels = 4
}

Console.print(Car.wheels)
// OUTPUT: 4

myCar = new Car(100)

Console.print(myCar.wheels)
// OUTPUT: <undefined>
```
### Inheritance
Classes can inherit properties and methods from other classes using the `extends` keyword. By default, all classes inherit from `Object`, including all of the standard classes such as `Number` and `Function`.

Suppose you have a `Vehicle` class.
```
Vehicle = class (price, wheels) {
    init Console.print(`New vehicle with " + wheels + " wheels! Price:", price)

    horn = () => Console.print("HOOOOOOORN!")
}

myVehicle = new Vehicle(100, 4)
// OUTPUT: New vehicle with 4 wheels! Price: 100
```
A `Car` class can be created, inheriting from `Vehicle`.
```
Vehicle = class (price, wheels) {
    init Console.print(`New vehicle with " + wheels + " wheels! Price:", price)

    horn = () => Console.print("HOOOOOOORN!")
}

Car = class (price) extends Vehicle (price, 4) {
    isCar = () => yes
}

myCar = new Car(100)
// OUTPUT: New vehicle with 4 wheels! Price: 100
```
As you can see, when a new instance of `Car` is created, the constructor of `Vehicle` is called with the arguments `price` and `4`. The value of `price` is transferred from the `price` parameter of `Car` straight to the `price` parameter of `Vehicle`.
#### Inheriting properties
When a class inherits from another, instances of that class also inherit all of the properties and methods of the parent class.
```
Vehicle = class (price, wheels) {
    horn = () => Console.print("HOOOOOOORN!")
}

Car = class (price) extends Vehicle (price, 4) {
    isCar = () => yes
}

myCar = new Car(100)

extract Console

print(myCar.isCar())
// OUTPUT: yes

print(myCar.wheels)
// OUTPUT: 4

myCar.horn()
// OUTPUT: HOOOOOOORN!
```
#### Overriding properties
Properties and methods of a parent class can be overridden by the child class, simply by redefining the property in the child class.
```
Vehicle = class (price, wheels) {
    isCar = () => no
}

Car = class (price) extends Vehicle (price, 4) {
    isCar = () => yes
}

myCar = new Car(100)
notACar = new Vehicle(100, 3)

extract Console

print(myCar.isCar())
// OUTPUT: yes

print(notACar.isCar())
// OUTPUT: no
```