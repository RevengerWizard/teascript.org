---
title: Statements
number: "3."
weight: 400
---

Statements are the building blocks of a Teascript program.

Unlike expressions, which always produce a value, statements direct the flow of execution; declaring variables, choosing between alternatives, repeating work, and leaving functions.
A program is a sequence of statements, run in order from the first to the last, and this chapter covers the forms that the language offers.

## Blocks and Scope

A block is a sequence of statements enclosed in curly braces `{` `}`.

Blocks define scope; any variable declared inside a block is local to it, and ceases to exist once the block is left.

```tea
{
    var x = 10
    print(x)    // ok, "10"
}
print(x)    // error, "x is not defined"
```

Blocks are not only used to group statements.

They are also the body of every control flow construct and every function in Teascript, and they can also stand alone, as shown above, simply to introduce a new scope.

## Variable Declarations

Unlike in some other languages, variables in Teascript must be explicitly declared before they are used.

There are two kinds of declarations, `var` and `const`, and both introduce a new name into the current scope.

### var

A `var` declaration introduces a mutable binding.

The variable may be assigned a new value at any point after its declaration:

```tea
var x = 10
x = 20  // ok
```

The initializer may be omitted, in which case the variable is bound to `nil` until it is assigned:

```tea
var x
print(x)    // nil
x = 10
print(x)    // 10
```

### const

A `const` declaration binds a name to a value that cannot be re-assigned after its initialization.

Attempting to do so is an error:

```tea
const y = 10
y = 20  // error, "cannot assign to a constant"
```

<!--Unlike `var`, a `const` must always have an initializer.-->

A constant without any value assigned doesn't really have any meaningful use, since you won't be able to re-assign it later.

Note that `const` protects the _binding_, not the value. A constant that refers to a list can no longer be made to refer to another one, but the list itself can still be modified.

## Name Resolution

Teascript resolves names at compile-time, before any code is executed.

This has some consequences that are worth understanding early on.

### Globals

Global names, such as `print` and `typeof`, are made available before any user code is loaded.

They are **not** declared in any source file; the host environment registers them into the runtime prior to execution. The globals of a standard environment are the subject of the chapter on core functions.

### Module-Level Resolution

Names declared at the top level of a file, outside any function or block, are _module-level_ names.

They are resolved at compile time, within the file that declares them. Using a name before it has been declared is therefore a compile error, not a runtime one:

```tea
print(x)    // error, "x is not defined"
var x = 10
```

Forward references to module-level names are not permitted within the same file. If a name is referenced before its declaration appears in the source, the compiler rejects the program. The same applies to `const`, which must also be declared exactly once.

### Local Resolution

Names declared inside a function or a nested block are _local_ to that scope.

A local name shadows any module-level or global name with the same spelling for as long as its scope lasts:

```tea
var x = "module"

{
    var x = "local"
    print(x)    // "local"
}

print(x)    // "module"
```

The search for a name always goes from the innermost enclosing scope outwards; local first, then the enclosing blocks, then the module level, and finally globals. The first match is the one that is used.

## Multi-Variable Declaration

A single `var` or `const` can declare several variables at once.

Without initializers, every variable is bound to `nil`:

```tea
var a, b, c
```

With initializers, each variable takes its own value, written after it:

```tea
var a = 1, b = 2, c = 3
```

Initializers cannot be mixed.

Either every variable in the declaration has one, or none of them does; a partially initialized declaration is an error, so that it is never unclear which variables are `nil` on purpose.

### Multiple Assignment

A multi-variable declaration can also take its values from a single expression on the right-hand side, which must evaluate to a list.

The items are unpacked into the variables by position; the first variable receives the first item, the second variable the second and so on. This is the natural way of receiving the results of a function that returns several values, as described in the chapter on functions:

```tea
var a, b, c = [10, 20, 30]
print(a)    // 10
print(c)    // 30
```

Unpacking is strict.

The list must contain **exactly** as many items as there are variables. A list with fewer items leaves variables without a value, and a list with more items would silently discard some, so both cases are errors, as it is a value that is not a list at all:

```tea
var a, b = [1, 2, 3]    // error, too many items
var c, d = [1]          // error, too few items
var e, f = 42           // error, not a list
```

As with any declaration, `const` can be used in place of `var`, and the variables cannot be re-assigned:

```tea
const lo, hi = [0, 100]
```

### Rest Declarations

Sometimes only the first few items of a list are of interest, and the others are to be kept together.

A _rest_ variable, written as `...name` at the end of the list of variables, takes care of it. It receives a new list with all the items that the other variables did not take:

```tea
var first, ...rest = [1, 2, 3, 4]
print(first)    // 1
print(rest)     // [2, 3, 4]
```

The rest variable is always a list, and it is empty when nothing is left:

```tea
var head, second, ...others = [1, 2]
print(others)   // []
```

There can only be **one** rest variable, and it must be the last one, exactly as for a variadic parameter of a function. The list must still have enough items to give a value to every other variable. With a rest variable, however, there is no limit on how many more it may have. It works with `const` in the same way.

## Control Flow

Teascript provides a small and conventional set of control flow structures; `if` and `switch` for selection and choosing, and `while`, `do while` and `for` for repeating.

### Truthiness

The condition of an `if`, a loop, or any operator that tests a value, may be a value of any type.

The rule that decides whether it counts as _true_ is simple; only three values are _falsy_, `nil`, `false` and the number `0`. Every other value is _truthy_, including the empty string, and empty lists and maps:

```tea
if 0 { print("zero is truthy") }
if "" { print("so is the empty string") }
if nil { print("never printed") }
```

### if / else

An `if` statement evaluates a condition and executes its block if the condition is truthy.

It can be followed by an optional `else` branch, which runs when the condition is falsy:

```tea
if x > 0
{
    print("positive")
}
else
{
    print("non-positive")
}
```

Chains of `else if` test several conditions in sequence, and the first one that holds is the only one that runs:

```tea
if x > 0
{
    print("positive")
}
else if x < 0
{
    print("negative")
}
else
{
    print("zero")
}
```

### switch

When a single value is compared against many alternatives, a chain of `else if` becomes tedious, and `switch` is the clearer choice.

It evaluates its expression once, and runs the block of the first `case` whose value is equal to it, with the same comparison as the `==` operator:

```tea
switch day
case "sat"
{
    print("weekend")
}
case "sun"
{
    print("weekend, too")
}
default
{
    print("weekday")
}
```

A `case` can list several values, separated by commas, and the block runs if any of them matches.

This avoids repeating the same block for each one:

```tea
switch day
case "sat", "sun"
{
    print("weekend")
}
case "mon", "tue", "wed", "thu", "fri"
{
    print("weekday")
}
default
{
    print("not a day")
}
```

The optional `default` block runs when no case matches, and when it is absent nothing happens.

Only one block is ever executed; after it finishes the `switch` is over, and execution does not fall through into the next case, so no explicit `break` is needed.

### while / do while

A `while` statement creates a loop that executes its body repeatedly, for as long as its condition is truthy.

The condition is tested before each iteration, so the body may never run at all:

```tea
var i = 0
while i < 10
{
    print(i)
    i += 1
}
```

A `do while` loop is similar, but tests the condition right after the body. The body therefore always runs at least once, whatever the condition:

```tea
var i = 0
do
{
    print(i)
    i += 1
}
while i < 10
```

### Generic for

The `for` statements has two variants.

The first, the _generic_ `for`, is the one familiar from C. It is composed of three parts, an initializer, a condition and an increment, separated by semicolons:

```tea
for var i = 0; i < 10; i += 1
{
    print(i)
}
```

The initializer runs once, before the loop begins, and the variable that it declares belongs to the loop.

Before each iteration the condition is checked, and the loop ends as soon as it is falsy. The increment runs at the end of each iteration, after the body. It is the most flexible form of loop, and the right one when the counting is irregular, or when it does not move by a fixed step.

### Iterative for

The second variant, the _iterative_ `for`, visits all the values produced by an _iterable_ object, which makes it the usual way of traversing ranges, lists and maps:

```tea
var list = [1, 2, 3]
for var item in list
{
   print(item)
}
```

Any object that follows the _iterator protocol_ can be traversed in this way.

The built-in collections do, and so can classes and functions of your own, as explained in the Iterators chapter.

A loop may declare several variables.

The values that the iterator produces are then lists, which are unpacked into the variables by the rules of multi-variable declarations, including the requirement that the number of items matches the number of variables exactly:

```tea
var ages = { ada = 36, grace = 45 }

for var name, age in ages
{
    print("${name}: ${age}")
}
```

## break / continue / return

The statements `break`, `continue` and `return` alter the normal flow of execution within loops and functions.

The `break` statement leaves the innermost enclosing loop immediately:

```tea
for var i = 0; i < 10; i += 1
{
    if i == 5 { break }
    print(i)
}
// prints 0 through 4
```

The `continue` statement skips the rest of the current iteration, and goes on with the next one:

```tea
for var i = 0; i < 10; i += 1
{
    if i % 2 == 0 { continue }
    print(i)
}
// prints 1, 3, 5, 7, 9
```

In a generic `for`, `continue` still runs the increment before the condition is tested again.

Using `break` or `continue` outside of a loop is a compile-time error.

The `return` statement exits the current function, optionally producing a value. Without an expression, it returns `nil`. Using `return` at the module level, outside of any function, is a compile-time error.

```tea
function double(x)
{
    return x * 2
}
```

The details on how functions return values, including several at once, are covered in the chapter on functions.

## import / from / export

Three more statements, `import`, `from` and `export`, connect a file with the rest of a program. They declare names too, and, like any other declaration, are resolved when the file is compiled:

```tea
import math
from "geometry" import area

export function perimeter(radius)
{
    return 2 * math.pi * radius
}
```

They are described in full in the chapter on [The Module System](/guide/objects/module-system).

<!--
The next chapter, [Functions](/guide/language/functions), shows how to give a name to a sequence of statements and use it again.
-->
