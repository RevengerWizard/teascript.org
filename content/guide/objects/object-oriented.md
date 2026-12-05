---
title: Object-Oriented Programming
number: "9."
weight: 2400
---

Teascript supports object-oriented programming through classes.

A class is used to describe a kind of _object_; the data each instance holds and the functions that operate on it.

This chapter explains how to define classes, create instances, write methods, customize the behavior of operators and of other language constructs, and organize classes into hierarchies by inheritance.

Teascript is a multi-paradigm language, and classes are a tool rather than a requirement. Many programs are expressed more clearly as a collection of functions operating on plain lists, maps and simple values, as the chapters on data structure and modules have shown.

A class is worth introducing when data and operations on it genuinely belong together.

## Classes

A class is declared with the `class` keyword, followed by a name and a body enclosed in curly braces. The body contains the methods of the class:

```tea
class Point
{
    new(x, y)
    {
        self.x = x
        self.y = y
    }

    function tostring()
    {
        return "(${self.x}, ${self.y})"
    }
}
```

The declaration itself introduces a new name in the current scope. That name refers to the class itself, which is a value like any other; it can be stored in variables, passed to functions and returned from them.

Inside a method, the name `self` refers to the instance on which the method was called. An instance has no declared fields. A field comes into existence when a value is first assigned to `self.name`, and from then on it can be read and written both inside the methods and from outside:

```tea
var p = Point.new(3, 4)
print(p.x)  // 3
p.x = 10
print(p)    // (10, 4)
```

## Instantiating

An instance is created by calling the `new` method of the class. The arguments of the call are passed on to the _constructor_, this special method `new`, and is declared without the `function` keyword. The constructor initializes the fields of the new instance, and does not need to return anything; the call to `Point.new` always evaluates to the new instance.

The parameters of a constructor follow the same rules as those of any function; positional parameters first, then parameters with default values, then an optional variadic parameter.

```tea
class Circle
{
    new(radius = 1)
    {
        self.radius = radius
    }
}

var unit = Circle.new()
var big = Circle.new(10)
```

## Methods

A method is declared inside the class body with the `function` keyword. It is called through an instance, which becomes the value of `self` in the body:

```tea
class Rectangle
{
    new(width, height)
    {
        self.width = width
        self.height = height
    }

    function area()
    {
        return self.width * self.height
    }

    function scale(factor)
    {
        self.width *= factor
        self.height *= factor
    }
}

var r = Rectangle.new(3, 4)
print(r.area())     // 12
r.scale(2)
print(r.area())     // 48
```

A method obtained without calling it remains attached to its instance, so it can be stored and called later:

```tea
var area = r.area
print(area())       // 48
```

A _static_ method belongs to the class and not to its instances. It is declared with the `static` keyword, followed by the name, and it is called through the class directly, since it has no `self`:

```tea
class MathUtils
{
    static clamp(x, lo, hi)
    {
        if x < lo { return lo }
        if x > hi { return hi }
        return x
    }
}

print(MathUtils.clamp(15, 0, 10))   // 10
```

## Operator Overloading

A class can define the behavior of the language operators for its instances. The declaration consists of the keyword `operator`, the operator itself, a parameter list and a body:

```tea
operator + (a, b)
{
    // ...
}
```

A binary operator method receives both operands as explicit parameters, with no `self`. Since either operand may be the instance, the method can examine the types of both and handle mixed cases. The `-` operator serves as both subtraction and negation; in the unary case the second parameter is always `nil`, which the method can test to tell the two apart:

```tea
operator - (a, b)
{
    if b == nil { return Vector.new(-a.x, -a.y) }
    return Vector.new(a.x - b.x, a.y - b.y)
}
```

The subscript operators are the exception. `[]` and `[]=` are ordinary instance methods.

`self` is the instance being indexed, and the parameters are the index and, for `[]=`, the value being stored.

The operators available for overloading are the following:

| Operators | Category |
| --- | --- |
| `+` `-` `*` `/` `%` `**` | Arithmetic, and unary `-` |
| `==` `<` `>` `<=` `>=` | Comparison |
| `&` `\|` `^` `~` `<<` `>>` | Bitwise |
| `[]` `[]=` | Subscript read and write |

Overloading `==` also provides `!=`, as its negation. Compound assignments are not overloaded separately; `a += b` is evaluated as `a = a + b`, where `a` is evaluated only once. In particular, `v[0] += 5` calls `[]`, then `+`, then `[]=`, so defining the three operators is all that is needed.

The following class implements a two-dimensional vector:

```tea
class Vector
{
    new(x = 0, y = 0)
    {
        self.x = x
        self.y = y
    }

    operator + (a, b)
    {
        return Vector.new(a.x + b.x, a.y + b.y)
    }

    operator - (a, b)
    {
        if b == nil { return Vector.new(-a.x, -a.y) }
        return Vector.new(a.x - b.x, a.y - b.y)
    }

    operator * (a, b)
    {
        if b is Number { return Vector.new(a.x * b, a.y * b) }
        return Vector.new(a.x * b.x, a.y * b.y)
    }

    operator == (a, b)
    {
        return a.x == b.x and a.y == b.y
    }

    operator [] (index)
    {
        if index == 0 { return self.x }
        return self.y
    }

    operator []= (index, value)
    {
        if index == 0 { self.x = value }
        else { self.y = value }
    }

    function tostring()
    {
        return "(${self.x}, ${self.y})"
    }
}

var v = Vector.new(1, 2)
var w = Vector.new(10, 20)

print(v + w)        // (11, 22)
print(-v)           // (-1, -2)
print(v * 3)        // (3, 6)
print(v == w)       // false
print(v != w)       // true

v[0] = 5
v[0] += 12
print(v)            // (17, 2)
```

Operator overloading is best kept for types that are numeric or collection-like in nature, where the operator has an obvious visual meaning. Giving unexpected meaning to `+` can make programs harder to read than a well named method would.

## Meta Methods

Some methods have special names, and the language calls them on our behalf when a particular construct is applied to an instance. We call them _meta methods_. They are declared like any other method, with the exception of getters and setters, which have a special syntax of their own.

### get / set

A _getter_ is a method that is run when a field is read, and a _setter_ is one run when a field is assigned. Together they define a computed property, which at the point of use is indistinguishable from an ordinary field.

A getter is written as a name followed by a block, without a parameter list. A setter is written as a name, an equals sign and a parameter list; it also receives the assigned value as its only argument:

```tea
class Temperature
{
    new(celsius)
    {
        self.celsius = celsius
    }

    fahrenheit
    {
        return self.celsius * 9 / 5 + 32
    }

    fahrenheit=(value)
    {
        self.celsius = (value - 32) * 5 / 9
    }
}

var t = Temperature.new(100)
print(t.fahrenheit)     // 212
t.fahrenheit = 32
print(t.celsius)        // 0
```

### getattr / setattr

When a name is read from an instance and is neither a field nor a method, the language calls the `getattr` method, if the class defines one, with the name of the attribute being accessed as a string. Its result is the value of the expression. This allows an object to answer for names that are not known in advance:

```tea
class Settings
{
    new(values)
    {
        self.values = values
    }

    function getattr(name)
    {
        return self.values.get(name)
    }
}

var s = Settings.new({ color = "green" })
print(s.color)      // green
print(s.size)       // nil
```

The `setattr` method is the counterpart for assignment. It receives the attribute name and the value, and takes the place of the default action of storing a field.

Note that it is consulted for every assignment to a name that is not a setter, including the assignments to `self` made by the class itself, so a class that defines it must be prepared to handle all of them.

Both methods hide which fields an object really has, and should be reserved for cases such as proxies and wrappers around external data which otherwise would be unaccessible from Teascript.

### call

A class that defines a `call` method makes its instances callable. An instance is then used with the ordinary call syntax, and the arguments are passed on to the method:

```tea
class Multiplier
{
    new(factor)
    {
        self.factor = factor
    }

    function call(...args)
    {
        var factor = self.factor
        return args.map((x) => x * factor)
    }
}

var triple = Multiplier.new(3)
print(triple(2, 4, 6))  // [6, 12, 18]
```

### contains

The `in` operator, applied to an instance, calls its `contains` method with the value on the left of the operator. The method should return a boolean:

```tea
class Interval
{
    new(low, high)
    {
        self.low = low
        self.high = high
    }

    function contains(value)
    {
        return value >= self.low and value < self.high
    }
}

var hours = Interval.new(9, 17)
print(12 in hours)      // true
print(20 in hours)      // false
```

### tostring

The `tostring` method defines how an instance is converted to text. It is used by the functions that need a string representation of a value, such as `print` and `tostring` global functions, and it was already put to use by the classes of this chapter. It must return a string.

Another meta method, `iter`, which lets an instance take part in a `for` loop, is the subject of the next chapter.

## Inheritance

A class can be based on another one, from which it inherits all the methods.

We declare this by following the name of the new class with a colon and the name of its _superclass_:

```tea
class Animal
{
    new(name)
    {
        self.name = name
    }

    function speak()
    {
        print("${self.name} makes a sound")
    }
}

class Dog : Animal
{
    new(name)
    {
        super(name)
    }

    function speak()
    {
        print("${self.name} barks")
    }
}

var d = Dog.new("Rex")
d.speak()       // Rex barks
print(d is Dog)     // true
print(d is Animal)  // true
```

Teascript supports single inheritance; a class has at most one superclass. A subclass may _override_ an inherited method by declaring a method with the same name, and an instance of the subclass counts as an instance of every class above it, as the `is` operator shows. A subclass that declares no constructor uses the one it inherits.

Inside a subclass, the keyword `super` refers to the superclass. The call `super(args)` is shorthand for `super.new(args)`; it runs the constructor of the superclass on the current instance.

It should come first in the constructor, so that the fields that the superclass sets up are in place **before** the subclass adds its own. In any other method, `super.name(args)` calls the method `name` of the superclass directly, bypassing the override that is currently running:

```tea
class Cat : Animal
{
    function speak()
    {
        super.speak()
        print("...but also purrs")
    }
}

var c = Cat.new("Miso")
c.speak()
// Miso makes a sound
// ...but also purrs
```

Inheritance fits when there is a genuine _is-a_ relationship between types, and the subclass extends the behavior of its parent, rather than replacing most of it. A class that overrides nearly every method it inherits suggests that composition, in which an object holds another one and delegates to it selectively, would have been the better choice.

## An Example

To conclude, we use several of the features of this chapter together. The base class `Shape` stores a name and defines the common behavior; a default `area`, a `tostring` that is built on top of it, and a `<` operator that compares shapes by area. The subclasses only supply what really differs:

```tea
class Shape
{
    new(name)
    {
        self.name = name
    }

    function area()
    {
        return 0
    }

    function tostring()
    {
        return "${self.name} (area ${self.area()})"
    }

    operator < (a, b)
    {
        return a.area() < b.area()
    }
}

class Rectangle : Shape
{
    new(width, height)
    {
        super("rectangle")
        self.width = width
        self.height = height
    }
 
    function area()
    {
        return self.width * self.height
    }
}
 
class Square : Rectangle
{
    new(side)
    {
        super(side, side)
        self.name = "square"
    }
}

class Triangle : Shape
{
    new(base, height)
    {
        super("triangle")
        self.base = base
        self.height = height
    }
 
    function area()
    {
        return self.base * self.height / 2
    }
}

var shapes = [Rectangle.new(3, 4), Triangle.new(6, 3), Square.new(2)]
shapes.sort((a, b) => a < b)

for var shape in shapes
{
    print(shape)
}
```

```console
$ tea shapes.tea
square (area 4)
triangle (area 9)
rectangle (area 12)
```

The list holds three different classes, yet the program treats them uniformly; `sort` only relies on the `<` operator, and `print` on `tostring`, which in turn calls whichever `area` the instance provides. Adding a new kind of shape requires nothing more than a new subclass.

The next chapter, [Iterators](/guide/objects/iterators), describes how to make instances of our own classes work with the `for` statement.
