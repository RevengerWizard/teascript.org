---
title: Core Functions
number: "17."
weight: 4100
---

Some functions are needed by almost every program; one to print value, one to convert a string to a number, one to report an error.

Teascript provides them as _global_ functions. They are registered in every state before any user code runs, so they need no `import`, and we have already been using several of them since the first page of this Guide.

This chapter is a tour of these functions, grouped by what they are used for, rather than a catalog. It concentrates on how they behave in practice and on the details that are easy to miss. The complete list, with the precise signature of each function, is provided in the [Teascript API reference](/api/tea/).

## Output and Input

The function `print` writes its arguments to the standard output, separated by tags and followed by a newline. Each argument is converted to text in the same way as `tostring` does, so instances that define a `tostring` method print as that method describes them.

Any number of arguments, including none, is accepted:

```tea
print("x", 10, true, nil)   // x    10    true    nil
print()                     // just a newline
```

The function always returns `nil`.

When more control is needed, such as writing without the final newline, or writing to the standard error stream, the `io` module is the right tool, as will be seen in its own chapter.

The function `input` is its counterpart for reading.

It optionally takes a prompt, which is written first, and then reads one line from the standard input and returns it without the terminating newline. When there is nothing left to read, because the input has ended, it returns `nil`.

An empty line is the empty string, so the two cases can be told apart:

```tea
var name = input("Name: ")
if name == nil
{
    print("no input")
}
else
{
    print("Hello,", name)
}
```

```console
$ tea hello.tea
Name: Tea
Hello,	Tea
```

Since the prompt is written without a newline, the program does not need to flush the output explicitly before waiting for the answer.

## Types and Conversions

The function `typeof` returns the name of the type of a value, as a simple string.

We met it in the first chapter, and it is the way to ask what kind of value a variable holds at a given moment:

```tea
print(typeof(42))       // number
print(typeof("tea"))    // string
print(typeof([1, 2]))   // list
```

For instances of classes, the `is` operator is usually the better question, since it also recognizes the superclasses of an object, which a plain type cannot express.

### tostring

The function `tostring` converts any value into a string.

For numbers, booleans, `nil`, ranges and the other built-in types the result is what `print` would show, and for instances is calls their `tostring` meta method, if they have one:

```tea
print(tostring(nil))        // nil
print(tostring(1..4))       // 1..4
print(tostring(print))      // <function>
```

Since Teascript never converts values to strings implicitly, this is how a number joins a string by concatenation, although interpolation with `${...}` is usually shorter and more readable.

### tonumber

The function `tonumber` goes the other way.

It converts a string to a number, and, true to the style of the language, signals failure by returning `nil` rather than raising errors, so the result must be tested before it is used:

```tea
print(tonumber("42"))       // 42
print(tonumber("3.5"))      // 3.5
print(tonumber("tea"))      // nil
```

This lends itself to the `or` idiom of the previous chapters for supplying a default:

```tea
var port = tonumber(text) or 8080
```

An optional second argument gives the _base_ of the number, between 2 and 36, for strings that are not written in decimal.

Digits above 9 are the letters, in either case. In this form the first argument must be a string, and a base outside the allowed range is an error:

```tea
print(tonumber("ff", 16))       // 255
print(tonumber("1010", 2))      // 10
print(tonumber("zz", 36))       // 1295
```

### The Classes Number, Bool and Function

The names `Number`, `Bool` and `Function` are also global, and they denote the built-in classes of their respective values.

Their main use is with the `is` operator, as in `x is Number`.
Two of them can also create values with `new`, which behaves live a conversion; `Number.new` is the same as `tonumber`, and `Bool.new` reduces any value to `true` or `false` according to its truthiness:

```tea
print(Number.new("12"))     // 12
print(Bool.new(0))          // false
print(Bool.new(nil))        // false
print(Bool.new("x"))        // true
```

Calling `Function.new` is an error, since functions cannot be created this way. A function is made with a declaration or a lambda.

## Errors

The functions that raise and catch errors, `error`, `assert` and `pcall`, are the subject of the chapter on error handling, and are not repeated here.

In short: `error` raises any value, `assert` raises when a condition is falsy and otherwise returns its argument, and `pcall` calls a function in protected mode and gives back a list with a success flag and a result.

## Loading Code

A Teascript program can create code while it is running.

The functions of this group take source text, or the contents of a file, and turn it into a function that can be called later, or run it on the spot.

The function `loadstring` compiles a string and returns the result as a function, without running it.

Calling the resulting function executes the code. An optional second argument names the chunk, which is the text that appears in error messages in place of a file name:

```tea
var greet = loadstring("print('hello from a string')", "<greet>")
greet()     // hello from a string
```

If the string is not valid code, `loadstring` raises an error with the syntax error as its message.

Since the code often comes from outside, the call is usually protected, as the calculator at the end of the chapter on error handling showed.

The function `loadfile` does the same but for the contents of a file, whose path is given as the first argument. It accepts a second argument, a mode string with the same meaning as in the C API, which decides whether source text, precompiled bytecode or both are accepted.

The default admits only source text, which is the sensible choice for files that the program did not produce itself.

For the common case of running a piece of code immediately, `eval` takes a string and executes it:

```tea
eval("print(6 * 7)")    // 42
```

Compared with `loadstring`, `eval` is shorter, but the code can run only once, and its result is not kept. Loading first is also better when the same code is to run many times, since it is compiled once.

### Saving Bytecode

The function `dump` is the reverse of loading.

It takes a Teascript function and returns its compiled bytecode as a string. Since strings can hold arbitrary bytes, the result can be written to a file, sent over a network, or stored, and `loadstring` accepts it again, which skips compilation entirely:

```tea
import io

var chunk = loadstring("print('compiled once')", "<demo>")
var code = dump(chunk)

var out = io.open("demo.teac", "wb")
out.write(code)
out.close()

var again = loadstring(code)
again()     // compiled once
```

An optional second argument, the string `"s"` or `true`, asks for a _stripped_ dump, without the debugging information, such as line numbers.

The result is smaller, at the cost of less informative messages. A program that loads bytecode produced by somebody else should remember that is is just as much code as source text is, and treat it with the same care.

## Attributes by Name

The dot syntax requires the name of an attribute to be written in the program.

Sometimes the name is only known at runtime, because it comes from a configuration file, a user, or another data structure. Four functions give access to attributes through a name held in a string.

- `hasattr(object, name)` tells whether an object has an attribute with that name, and returns a boolean. It looks for attributes of instances and for the names exported by modules. Methods are not attributes, and are not reported.
- `getattr(object, name)` reads the attribute, exactly like `object.name` does. Properties run their getters, a method is returned bound to its object, and an error is raised when there is nothing with that name.
- `setattr(object, name, value)` assigns it, exactly like `object.name = value`, so setters are honored.
- `delattr(object, name)` removes an attribute.

Since `getattr` and `setattr` follow the same rules and semantics as the dot syntax, a class that defines the respectively named meta methods sees these calls as well. Call `hasattr` first when it is not known that the attribute exists:

```tea
class Point
{
    new(x, y)
    {
        self.x = x
        self.y = y
    }
}

var p = Point.new(3, 4)

print(hasattr(p, "x"))      // true
print(getattr(p, "y"))      // 4

setattr(p, "x", 10)
print(p.x)                  // 10

delattr(p, "x")
print(hasattr(p, "x"))      // false
```

These functions are the kind of tool that should be used sparingly.

Code that dynamically accesses attributes by name is harder to read and to check than code that names them, and for data that is really a collection of named values a map is almost always the better choice.

## Comparing Without Overloads

The `==` operator can be overloaded by classes, which means that, for instances, it can run arbitrary code.

The function `rawequal` compares two values as the operator does by default, without ever invoking an overloaded version. For values that are not instances the result is the same; for instances it tells whether they are the very same object:

```tea
class Always
{
    operator == (a, b) { return true }
}

var a = Always.new()
var b = Always.new()

print(a == b)           // true
print(rawequal(a, b))   // false
print(rawequal(a, a))   // true
```

It is mostly useful inside the implementation of the overloaded operator itself, where `==` would call the operator again, and in data structures that need to know whether two references designate the very same object.

## Memory

Memory in Teascript is managed by a garbage collector, which runs by itself when it is needed. There is rarely a reason to interfere, but the function `gc` forces a complete collection and returns the approximate number of kilobytes that were freed:

```tea
var freed = gc()
print("freed about ${freed} KB")
```

A useful moment is right after the program has dropped a large amount of data, and before it starts a task in which a pause would be unwelcome. It is also handy when measuring; calling `gc` before taking a measurement removes the garbage left over by earlier steps.

## An Example

The following program applies a list of textual settings to an object.

The values arrive as strings, as they would from a file or from the command line, and need to be converted to the type of the setting they replace. It uses `hasattr` to reject unknown names, `getattr` and `typeof` to find out what the current value is, `tonumber` for the conversion, and `setattr` to store the result:

```tea
class Config
{
    new()
    {
        self.width = 80
        self.height = 24
        self.title = "untitled"
    }
}

var cfg = Config.new()

var updates = [["width", "120"], ["title", "Tea"], ["colour", "red"], ["height", "tall"]]

for var key, text in updates
{
    if not hasattr(cfg, key)
    {
        print("unknown setting: ${key}")
        continue
    }

    var value = text
    if typeof(getattr(cfg, key)) == "number"
    {
        value = tonumber(text)
        if value == nil
        {
            print("${key} must be a number, not '${text}'")
            continue
        }
    }

    setattr(cfg, key, value)
}

print(cfg.width, cfg.height, cfg.title)
```

```console
$ tea config.tea
unknown setting: colour
height must be a number, not 'tall'
120	24	Tea
```

The program never needs to know the names of the attributes it handles, so new settings can be added to `Config` without touching the loop. The failures are reported as ordinary values, with `nil` from `tonumber` and `false` from `hasttr`, and no error needs to be raised at all.

The next chapter describes the modules of the standard library, which, unlike these functions, must be brought in with `import`.
