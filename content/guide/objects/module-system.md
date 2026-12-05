---
title: The Module System
number: "8."
weight: 2300
---

A program that grows beyond a few hundreds lines is easier to manage when it is divided into parts. Teascript provides _modules_ for this purpose. A module is just a Teascript source file, and it can selectively choose which variables to share with the files that import it, while keeping everything else private to itself.

When a file imports a module, the module's code is run, and the importing file gains access to the names the module chose to export. A module is run only once; if several files import it, they all share the same instance.

## Exporting

Every variable declared at the top level of a module is _private_ by default. Other files cannot see it, so a module is free to use helper variables and functions without risking name clashes or exposing its interals.

To make a name available to other modules, we mark it with the `export` keyword. The simplest way is to place the keyword in front of a declaration:

```tea
// geometry.tea
const PI = 3.14159

export function area(radius)
{
    return PI * radius * radius
}

export var unit = "cm"
```

Here, `area` and `unit` are public, while `PI` remains private to the module. The keyword can precede any top-level declaration: `var`, `const`, `function` and `class`.

Alternatively, we can declare everything normally and list the public names in one place with `export {...}`:

```tea
// geometry.tea
const PI = 3.14159

function area(radius)
{
    return PI * radius * radius
}

var unit = "cm"

export { area, unit }
```

The two forms are effectively equivalent, and may be mixed within the same module. The list form has the advantage of showing the whole public surface of a module at a glance. Only names that have already been declared can be listed, and `export` is only allowed at the top level of a file.

## Importing

An import statement states where a module comes from.

There are two kinds of source:
- a **name**, for modules that are part of the language, the standard library, or third-party
- and **string**, for files.

The statement `from` is a variation of both imports, and allows us to specify individual names that we want to import, instead of the whole module. It also allows us to provide an alias to a certain name, if it classes with a declaration of the current module.

### Importing a Standard Module

When `import` is followed by a plain name, Teascript looks for a module with that name among those that ship with the language:

```tea
import math

print(math.sqrt(16))
```

The module is bound to a variable of the same name, and its exported names are reached through it. If that name is already taken, or simply incovenient, `as` allows us to provide use an alias to use in place of the name:

```tea
import math as m

print(m.sqrt(16))
```

Several modules can be imported by a single statement, separated by commas:

```tea
import math, io, os, sys
```

The standard modules, such as `math`, `io` or `os`, are described more in the Standard Library part of this guide.

### Importing a File

When `import` is followed by a string, the string is the path of a Teascript file, relative to the file that contains the import statement. The path is written without the file extension: the module `geometry.tea` is then imported  as `"geometry"`. A path may also point into folders, using `/`, and may go up one level with `..`:

```tea
import "geometry" as geometry
import "utils/strings" as strs
import "../shared/config" as conf
```

The `as` clause names the variable through which the module is accessed. Without it, the file is still run, but nothing is bound; this is occasionally useful for a file whose only purpose is its side effects.

As with any other variable, the name is chosen by us, so the same file can be imported under whichever name reads best in the context:

```tea
import "geometry" as geo

print(geo.area(2))
```

As we said, a file is run only the first it is imported. Every later import of the same file, from any other file, gives access to the instance that already exists.

### Interpolated Paths

A path need not be a fixed string. Just like any other string, it can contain interpolated expressions, which are evaluated when the import statement is executed:

```tea
var format = "json"

import "formats/${format}" as codec
```

This statement imports `formats/json.tea` here, but it would import `formats/xml.tea` if the variable held `"xml"`. The path is still relative to the importing file, and allows the same rules as a plain string.

Interpolated paths allow a program to select a module at runtime; a plugin chosen by configuration, an implementation for the current platform, a translation for the language of the user. Notice that the variable bound by `as` is fixed when the program is compiled, so the code that follows can always refer to it by the same, whichever module ended up behind it. A common design is for all the alternatives to export the same names

### Importing Specific Names

Sometimes only a few things are needed from a module, and typing its name each can become a nuisance. The `from` statements imports names directly into the current file:

```tea
from math import sqrt, floor
from "geometry" import area, unit

print(sqrt(16))
print(area(2), unit)
```

It accepts all sources seen so far: a module name, a string, and an interpolated string. Each imported name can renamed with `as`, which is useful to avoid clashes:

```tea
from math import sqrt as root
from "formats/${format}" import encode, decode as parse
```

Only exported names can be imported. Asking for a name that the module does not export, or that is private, is an error.

## The Search Path

Although the two kinds of `import` look alike, they search in different places:

- A string path is looked up **relative** to the file doing the importing, and nowhere else.
- A plain name is looked up among the built-in modules first, and then in the module directories of the interpreter.

These directories are three **search paths**:

| Path | Contents |
| --- | --- |
| `lib` | Standard modules that ship with the interpreter |
| `package` | Installed packages |
| `script` | Modules used by the `tea` program itself, for options like dumping bytecode |

They are searched in exactly that order, and the first match always wins. A user of the language rarely needs to think about them; modules we wrote are always imported by path, and modules that come from Teascript or are third-party by name.

Some matters are left to the reference documentation; the exact rules of path resolution, how modules are cached, and what happens with circular imports. Modules can also be written in C and imported like any other, which is covered from the embedding side in [Calling C from Teascript](/guide/embedding/calling-c-from-teascript).

## An Example

We conclude this chapter with a small program divided into three files. Two modules describe shapes, and a third file uses them:

```text
main.tea
geometry/
    square.tea
    triangle.tea
```

```tea
// geometry/square.tea
export const sides = 4

export function area(side)
{
    return side * side
}
```

```tea
// geometry/triangle.tea
function half(n)
{
    return n / 2
}

export const sides = 3

export function area(base, height)
{
    return half(base * height)
}
```

The helper `half` is private to `triangle.tea`; no other file can call it, or clash with it. The two modules both export `area` and `sides`, and since each lives in its own module the names never collide.

```tea
// main.tea
import "geometry/square" as square
import "geometry/triangle" as triangle
from "geometry/square" import sides as square_sides

print(square.area(3))
print(triangle.area(6, 3))
print(square_sides)

var kind = "triangle"
import "geometry/${kind}" as chosen

print(chosen.sides)
```

```console
$ tea main.tea
9
9
4
3
```

The file `geometry/square.tea` is imported twice, first as a whole and then for a single name, but it is run only once. The last import builds its path from a variable, so changing `kind` to `"square"` makes `chosen` refer to the other module, without touching the lines that use it.

With modules in hand, we are ready for [Object-Oriented Programming](/guide/objects/object-oriented-programming).
