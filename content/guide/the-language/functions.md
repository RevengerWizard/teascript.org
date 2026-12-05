---
title: Functions
number: "4."
weight: 500
---

Functions are the primary unit of abstraction in Teascript.

A function groups a sequence of statements into a reusable operation, optionally accepting inputs and producing a result. Functions are also ordinary values; they can be stored in variables, passed as arguments, and returned from other functions.

This chapter describes every way of writing a function, how arguments reach it, how it returns, and what it means for a function to be a value that remembers where it was created.

## Declaring Functions

A function is declared with the `function` keyword, followed by a name, a parameter list in parentheses, and a body block:

```tea
function greet(name)
{
    print("Hello, " + name)
}

greet("world")  // Hello, world
```

It is important to understand what this statement really is.

A function declaration is not a separate kind of entity; it is a _variable declaration_ in disguise. It creates a new variable called `greet` in the current scope, and stores it in a function value. Nothing else is going on.

The declaration above does exactly what the following does, and, when only the name matters, the two can be read as the same thing:

```tea
var greet = (name) => print("Hello, " + name)
```

Everything that the chapter on statements says about variables therefore applies to function names.

A function declared at the top of a file is a module-level name.

Furthermore, a function declared inside another function, or inside a block, is local to it, and ceases to exist what that scope ends. And since names are resolved when the file is compiled, a function must be declared before the code that uses it.

A function can call itself by name, which is how recursion is written:

```tea
function factorial(n)
{
    if n <= 1 { return 1 }
    return n * factorial(n - 1)
}

print(factorial(5))     // 120
```

A function that reaches the end of its body without a `return` statement always returns `nil` implicitly.

### Functions in Attributes

A function can also be declared straight into an attribute of an existing object, by giving the declaration a dotted name:

```tea
function engine.update(dt)
{
    print("updating, ${dt}")
}
```

This declaration does not create any new variable.

The name before the dot, `engine`, must already exist, and the function becomes the value of its attribute `update`, exactly as if the assignment `engine.update = ...` had been written.

It is useful whenever the attributes of an object are the way in which it is customized, such as a module provided by a host application that expects scripts to fill in its callbacks, a case that the chapter on calling Teascript from C describes:

```tea
function engine.init()
{
    print("starting up")
}

function engine.draw()
{
    // ...
}
```

The same form works with any object that accepts the assignment of attributes, instances included:

```tea
class Handlers {}

var handlers = Handlers.new()

function handlers.on_start()
{
    print("started")
}

handlers.on_start()     // started
```

Note that the result is an ordinary function stored in an attribute.

It is not a method of a class, and it is not specific to the object in any way, so it is declared once and for that object only. When behavior must be shared by every instance of a kind, the right tool is a class, as described in the chapter on object-oriented programming.

## Arguments

When a function is called, its arguments are passed positionally; the first argument goes to the first parameter, the second to the second, and so on. The parameters are local variables of the function, initialized with the arguments.

It's important to know that positional parameters are strict; every one of them must be received as argument, and a call that leaves any of them out is an error, raised before the body of the function runs. A function that wants to be called with fewer has to say so, with default or variadic parameters, which are described below:

```tea
function add(a, b)
{
    return a + b
}

print(add(1, 2))    // 3
add(1)              // error: the argument for b is missing
```

Because the check happens at the call, the error points at the mistake itself, and a missing argument cannot go unnoticed until it is used.

Arguments are passed by value, but the values of most types are references. A number, a boolean or a string cannot be modified, and so the function works with its own copy, while a list or a map is shared with the caller, and any change that the function makes to it is visible outside:

```tea
function append_twice(list, value)
{
    list.add(value, value)
}

var items = [1]
append_twice(items, 7)
print(items)    // [1, 7, 7]
```

Assigning to a parameter, in constrast, only rebinds the local name and never affects the variable of the caller.

### Default Arguments

A parameter can be given a default value, used when the caller does not supply the corresponding argument.

Defaults are written as `param=expr` inside the parameter list:

```tea
function greet(name, greeting="Hello")
{
    print(greeting + ", " + name)
}

greet("Alice")          // Hello, Alice
greet("Alice", "Hi")    // Hi, Alice
```

The default expression is evaluated each time it is needed, at the call, and not once when the function is defined. It can therefore refer to variables in scope, and will reflect their current value:

```tea
var default_step = 1

function steps(start, step=default_step)
{
    // ...
}
```

### Variadic Functions

A function can accept any number of extra arguments by ending its parameter list with a variadic parameter, written as `...name`:

```tea
function sum(...values)
{
    var total = 0
    for var v in values
    {
        total += v
    }
    return total
}

print(sum(1, 2, 3))         // 6
print(sum(1, 2, 3, 4, 5))   // 15
print(sum())                // 0
```

Inside the function, the variadic parameter is a list that holds all the arguments that were not taken by other parameters. It is empty if there were none.

### The Order of Parameters

The three kinds of parameters can naturally be combined, but only in a fixed order: positional parameters first, then default parameters, and last the variadic parameter.

Anything else is a compile-time error, as is declaring more than one variadic parameter:

```tea
function log(level, timestamp = now(), ...messages)
{
    // level is required, timestamp has a default, messages catches the rest
}
```

## Returning Values

The `return` statement ends the function immediately, and its expression becomes the value of the call.

A `return` without an expression, or the end of the body, produces `nil`. A function may contain any number of returns, and the early ones are often the clearest way of dealing with special cases before the main part of the work:

```tea
function describe(n)
{
    if n < 0 { return "negative" }
    if n == 0 { return "zero" }
    return "positive"
}
```

Every call evaluates to exactly one different value.

When a function has several results, there is no special construct for them; the function returns a _list_, and the caller unpacks it with a multi-variable declaration, as presented in the chapter on statements:

```tea
function min_max(list)
{
    var min = list[0]
    var max = list[0]
    for var v in list
    {
        if v < min { min = v }
        if v > max { max = v }
    }
    return [min, max]
}

var lo, hi = min_max([3, 1, 4, 1, 5, 9])
print(lo)   // 1
print(hi)   // 9
```

The unpacking follows the rules of any multi-variable declaration. The caller always receives a plain list, and may as well keep it whole, pass it along, or index into it:

```tea
var result = min_max([3, 1, 4, 1, 5, 9])
print(result[0])    // 1
print(result[1])    // 9
```

The same idea is used by the standard library, as in the result of `pcall`, which is described in the chapter on error handling.

## Functions as Values

Since a function name is a variable, and a function is a value, functions can do everything that values do.

They can be assigned to other variables, stored in lists and maps, passed to other functions, and returned from them:

```tea
function double(x) { return x * 2 }
function square(x) { return x * x }

var operations = { double = double, square = square }

print(operations["square"](5))      // 25
```

Notice that the name of a function, written alone, is the function itself, while the name followed by parentheses is the call itself. `double` here is a value that can be passed along, and `double(5)` is the number that results from calling it.

A function that receives other functions as arguments, or return them, is called a _high-order_ function, and they are one of the most useful tools of the language. The methods `map`, `filter` and `reduce` of lists, for instance, are higher-order functions.

We can write our own like this:

```tea
function apply_twice(f, x)
{
    return f(f(x))
}

print(apply_twice(double, 3))   // 12
```

## Closures

Functions in Teascript are to all effects also closures.

A closure is a function defined inside another one, which can refer to the variables of the enclosing scope, even after that scope has finished. The variables that are captured are called _upvalues_, and they live for as long as any function that uses them is kept around.

```tea
function make_counter()
{
    var count = 0
    function increment()
    {
        count += 1
        return count
    }
    return increment
}

var counter = make_counter()
print(counter())    // 1
print(counter())    // 2
print(counter())    // 3
```

Here `increment` captures `count` from `make_counter`.

The call to `make_counter` has long returned, but `count` is still alive, because `counter` needs it. Each call to `make_counter` produces a new closure with its own independent `count`, so two counters created separately do **not** share state:

```tea
var a = make_counter()
var b = make_counter()

print(a())  // 1
print(a())  // 2
print(b())  // 1
```

Upvalues are shared by reference between all the closures that capture the same variable from the same scope.

If two inner functions capture the same variable, the changes made by one are seen by others:

```tea
function make_pair()
{
    var shared = 0
    function get() { return shared }
    function set(v) { shared = v }
    return [get, set]
}

var get, set = make_pair()

print(get())    // 0
set(42)
print(get())    // 42
```

This is also an important distinction; a closure captures the variable itself, not its value at the time of capture, and so it always sees the current value, never a snapshot.

Closures are the way in which Teascript functions keep private state, with no need for a class. They are also the means by which iterators are written, as seen in the chapter dedicated to them.

## Lambdas

For short functions that are just one single statement, Teascript provides _lambda_ expressions, anonymous functions that are written inline.

A lambda is a parameter list, followed by an arrow `=>`, and either a single expression or a block:

```tea
var double = (x) => x * 2
var add = (a, b) => a + b

print(double(5))    // 10
print(add(3, 4))    // 7
```

When the body is a single expression, its value is returned implicitly.

When more than one statement is needed, or explicit control flow, the body is a block, and `return` is used as in any function:

```tea
var clamp = (x, lo, hi) => {
    if x < lo { return lo }
    if x > hi { return hi }
    return x
}
```

The parameters of a lambda follow the same rules as those of a declared function; positional first, defaults second, optional variadic last:

```tea
var greet = (name, greeting = "Hello") => greeting + ", " + name

var sum = (...values) => {
    var total = 0
    for var v in values { total += v }
    return total
}
```

A lambda is a closure in exactly the same way as a declared function, capturing the upvalues of its scope by reference. Lambdas are the natural choice when a function is handed to another one, as it avoids naming something that is used only once:

```tea
var numbers = [3, 1, 4, 1, 5, 9]
var evens = numbers.filter((x) => x % 2 == 0)
var doubled = numbers.map((x) => x * 2)
```

A lambda whose body is itself a lambda is a function that returns a function, which is the key to the technique used in the next section

## An Example

We conclude with a small toolkit of higher-order functions, in the style of functional programming.

Each of them takes functions and produces a new one, and none of them has a state of its own other than what it captures.

The function `compose` chains any number of functions, so that the result of each one is fed to the next.
The function `curry` turns a function of two arguments into a function of one argument that returns another function of one argument, which allows the first argument to be fixed beforehand.

And `memoize` wraps a function of one argument with a cache, so that it never computes the same result twice:

```tea
// functional.tea
function compose(...funcs)
{
    return (x) => {
        for var f in funcs
        {
            x = f(x)
        }
        return x
    }
}

function curry(f)
{
    return (a) => (b) => f(a, b)
}

function memoize(f)
{
    var cache = {}
    return (n) => {
        if n in cache { return cache[n] }
        var result = f(n)
        cache[n] = result
        return result
    }
}

var times = curry((a, b) => a * b)
var plus = curry((a, b) => a + b)

var step = compose(times(2), plus(1))
print(step(5))      // 11

var evens = [1, 2, 3, 4, 5, 6].filter((n) => n % 2 == 0)
print(evens.map(step).reduce((acc, n) => acc + n))      // 27

var fib
fib = memoize((n) => n < 2 ? n : fib(n - 1) + fib(n - 2))
print(fib(50))      // 12586269025
```

```console
$ tea functional.tea
11
27
12586269025
```

Several of the ideas of this chapter are at work here. `times(2)` and `plus(1)` are functions created by calling another function, and each of them remembers its own first argument as an upvalue.

`compose` gathers its arguments with a variadic parameter, and returns a lambda that keeps the list. The list is then traversed in order, which is why `step(5)` first doubles the number and then adds one.
And `memoize` keeps its `cache` private, since no one else can reach the map, but every call of the function it returns can.

The last lines show the reason for the odd declaration of `fib`.

The lambda refers to the name `fib`, which has to exist when the lambda is compiled, so the variable is declared first and assigned afterwards. Because of the cache, the recursion that would take billions of calls without it finishes immediately, as each value of `fib` is computed once and found in the map for every later request.

<!--
The next chapter, [Error Handling](/guide/language/error-handling), describes what happens when a function cannot do what it was asked to.
-->
