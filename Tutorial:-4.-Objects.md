# Cool Tutorial
## 4. Objects
This page will tell you how objects work in *Cool*.
****
### Defining
Everything is an `Object` in *Cool*, from numbers and strings to functions and classes. However, you can define an `Object` literal - i.e. an `Object` with no additional functionality - using curly brackets (`{` and `}`).
```
// Empty object
object = {}

object = {
    name: "Cool",
    coolness: "Very",
    rating: 11
}

// object.name = "Cool", object.coolness = "Very", object.rating = 11
```
An shown in the code above, properties of the object are defined by typing the property name, followed by a colon and then the value of the property (which can be any expression). Multiple properties can be defined, separated by commas.
```
success = yes

result = {
    message: if success "Success!" else "Failure..."
}

// result.message = "Success!"
```
The colon can also be omitted if a variable of the same name as the property has already been defined.
```
mark = 80

result = {
    mark,
    pass: mark > 50
}

// Equivalent to
result = {
    mark: mark,
    pass: mark > 50
}

// result.mark = 80, result.pass = yes
```
### Accessing properties
#### Dot notation
As you may have notices from the above examples, properties of an object can be accessed by typing a dot (`.`) followed by the property name.
```
person = {
    name: "Person"
}

coolName = person.name
// coolName = "Person"
```
Methods of an object are accessed in the same way, which is how the various `String` and `Array` methods were called in previous sections of this tutorial.
```
letter = "hello".charAt(4)
// letter = "o"
```
#### Square bracket notation
Another way to access object properties is by using square brackets ('[' and ']'). When this notation is used, the expression between the brackets is evaluated and used as the property name.
```
person = {
    name: "Person"
}

coolName = person["name"]

// Equivalent to
coolName = person.name

// coolName = "Person"
```
### Setting properties
Properties are assigned in exactly the same way as they are referenced.
```
object = {}

object.greeting = "hello"
object["na" + "me"] = "Cool Object"

// object.greeting = "hello", object.name = "Cool Object"
```