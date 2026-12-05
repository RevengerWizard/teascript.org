---
title: Data Structures
number: "6."
weight: 2100
---

Numbers, strings and booleans each hold a single value. Most programs also need to group values together, and Teascript provides three main built-in types for that purpose: ranges, lists and maps.

A _range_ describes an arithmetic sequence of numbers. A _list_ is an ordered, growable sequence of arbitrary values, accessed by position. A _map_ associates keys with values, and is accessed by key. Together they are sufficient to represent most of the data a typical program manipulates.

## Ranges

A range denotes a numeric interval. A range is created using the operator `..`, placing the start on its left and the end on its right:

```tea
var r = 0..5
print(r)            // 0..5
print(typeof(r))    // "range"
```

A range does not store the numbers it describes. It records only a start, an end and a step, and produces the values on demand. Consequently, a range is cheap to create no matter how large the interval is.

The end of a range is _exclusive_; counting stops before reaching it. The range `0..5` therefore denotes the five values `0, 1, 2, 3, 4`, and, in general, `0..N` denotes exactly `N` values.

The most common use of a range is as the subject of an iterative `for`:

```tea
for var i in 0..5
{
    print(i)    // 0, 1, 2, 3, 4
}
```

### Steps

Unless told otherwise, a range advances by one. A step can be given by appending a second `..` and the step value:

```tea
for var i in 0..10..2
{
    print(i)    // 0, 2, 4, 6, 8
}
```

A negative step makes the range count downwards. In that case the start must be greater than the end, which remains excluded:

```tea
for var i in 5..0..-1
{
    print(i)    // 5, 4, 3, 2, 1
}
```

The `..` operator has lower precedence than the arithmetic operators, so its operands may be arbitrary arithmetic expressions without further parentheses, as in `1..N + 1`.

### Properties and Construction

The three components of a range can be read through the properties `start`, `end` and `step`:

```tea
var r = 10..50..5
print(r.start)  // 10
print(r.end)    // 50
print(r.step)   // 5
```

Ranges can also be creates with `Range.new`, which is convenient when the bounds are computed values. With one argument it creates the range from zero up to that number, with two arguments it takes the start and the end, and with three arguments it also takes the step:

```tea
print(Range.new(5))     // 0..5
print(Range.new(2, 8))  // 2..8
```

A range can be indexed to obtain the value at a given position, counting from zero. Negative positions count from the end:

```tea
var r = 10..20
print(r[0])     // 10
print(r[3])     // 13
print(r[-1])    // 19
```

Finally, a range can be expanded into a list by spreading it inside a list literal:

```tea
print([...0..5])    // [0, 1, 2, 3, 4]
```

Spreading is described in more detail in the next section.

## Lists

A list is an ordered collection of values. We create one with a list literal, which is a comma-separated sequence of expressions enclosed in square brackets:

```tea
var primes = [2, 3, 5, 7, 11]
var empty = []
var mixed = [1, "two", [3, 4], nil]
```

The items of a list need not to share a type, and a list may contain other lists. A trailing comma after the last item is permitted.

Inside a list literal, an expression preceded by `...` is _spread_; the items of the list, range or string it yields are inserted at that position.

```tea
var middle = [2, 3]
print([1, ...middle, 4])    // [1, 2, 3, 4]
```

The number of a list are numbered from zero. The subscript operator reads and writes an item:

```tea
print(primes[0])    // 2
primes[1] = 33
print(primes[1])    // 33
```

Negative indices count from the end of the list, so that `-1` denoted the last item, `-2` the one before it, and so on:

```tea
print(primes[-1])   // 1
```

An index that falls outside the list, whether reading or writing, raises an error. Writing to a position never extends the list; for that purpose we use `add`, described below.

### Slices

A _slice_ extracts a contiguous or regularly spaced portion of a list as a new list. A slice is written inside the subscript brackets, using colons to separate its parts:

| Form | Selects |
| --- | --- |
| `list[a:b]` | the items from index `a` up to, but not including, index `b` |
| `list[a:]` | the items from index `a` to the end of the list |
| `list[a:b:s]` | as `list[a:b]`, taking every `s`-th item |
| `list[a::s]` | as `list[a:]`, taking every `s`-th item |

```tea
var nums = [10, 20, 30, 40, 50]
 
print(nums[1:3])    // [20, 30]
print(nums[2:])     // [30, 40, 50]
print(nums[0::2])   // [10, 30, 50]
print(nums[1:4:2])  // [20, 40]
```

The starting index is mandatory, and must not be negative. The end index may be negative, in which case it is counted from the end of the list; an end index greater than the length of the list is treated as the length. If the start is not before the end, the result is the empty list.

```tea
rint(nums[1:-1])   // [20, 30, 40]
print(nums[3:100])  // [40, 50]
print(nums[4:2])    // []
```

With a negative step a slice walks the list backwards, so the start must come after the end, which is again excluded:

```tea
print(nums[4:0:-1])     // [50, 40, 30, 20]
```

A slice always produces a new list, and **never** modifies the original. The items themselves are not duplicated. A slice cannot be the target of an assignment.

Slices are built on ranges; the notation `list[a:b:s]` indexes the list with the range `a..b..s`. Consequently, a range stored in a variable can be used directly as an index:

```tea
var r = 1..4
print(nums[r])      // [20, 30, 40]
```

Strings can be indexed and sliced in exactly the same way. Indexing a string yields a string of one character, and slicing yields a substring:

```tea
var s = "teascript"
print(s[0])     // t
print(s[-1])    // t
print(s[0:3])   // tea
```

### Adding and Removing Items

The `add` method appends one or more values to the end of the list. It returns the list itself, so calls may be chained:

```tea
var list = []
list.add(1)
list.add(2, 3)
list.add(4).add(5)
print(list)     // [1, 2, 3, 4, 5]
```

The `insert` method takes a value and the position at which to place it, shifting the items that follow. The position must refer to an existing item.

```tea
list.insert(99, 0)
print(list)     // [99, 1, 2, 3, 4, 5]
```

To remove items we have two methods, which differ in how the item is identified. `delete` removes the item at a given index, while `remove` removes the first item equal to a given value. Both raise an error if there is nothing to remove. The method `clear` removes every item.

```tea
list.delete(0)      // removes 99, by position
list.remove(3)      // removes 3, by value
print(list)         // [1, 2, 4, 5]
list.clear()
print(list.len)     // 0
```

### Combining and Copying

The `+` operator concatenates two lists into a new one, leaving both operands unchanged. The method `extend` appends the items of another list in place.

```tea
var a = [1, 2]
var b = [3, 4]
 
print(a + b)    // [1, 2, 3, 4]
a.extend(b)
print(a)        // [1, 2, 3, 4]
```

Lists are not copied when they are assigned or passed to functions. Two variables can refer to the same list, and a change made through one is visible through the other:

```tea
var x = [1, 2, 3]
var y = x
y.add(4)
print(x)        // [1, 2, 3, 4]
```

When an independent list is needed, we call `copy`. The result is a _shallow_ copy; it holds the same items as the original, so any lists stored inside it is still shared.

```tea
var z = x.copy()
z.add(5)
print(x)        // [1, 2, 3, 4]
print(z)        // [1, 2, 3, 4, 5]
```

### Searching

The `in` operator tests whether a list contains a value; `contains` is the equivalent method. The method `index` returns the position of the first matching item, or `-1` if there is none, and `count` returns the number of matching items:

```tea
var letters = ["a", "b", "a", "c"]

print("b" in letters)           // true
print(letters.contains("z"))    // false
print(letters.index("c"))       // 3
print(letters.index("z"))       // -1
print(letters.count("a"))       // 2
```

To search by condition instead of by value, `find` accepts a function and returns the first item for which the function returns `true`, or `nil` if no item qualifies:

```tea
var nums = [3, 8, 12, 5]
print(nums.find((n) => n > 10))     // 12
print(nums.find((n) => n > 100))    // nil
```

### Iterating

A list can be traversed with an iterative `for`, which visits the items in order:

```tea
for var item in [10, 20, 30]
{
    print(item)
}
```

The method `foreach` is an alternative that calls a function once for each item:

```tea
[10, 20, 30].foreach((item) => print(item))
```

### Mapping, Filtering and Reducing

Three methods derive new values from a list by means of a function.

`map` returns a list containing the result of applying the function to each item.

`filter` returns the items for which the function returns `true`.

`reduce` combines the items into a single value; the function receives an accumulated result and the next item, and its return value becomes the new accumulated result, starting from the first item.

```tea
var nums = [1, 2, 3, 4, 5, 6]
 
print(nums.map((n) => n * n))               // [1, 4, 9, 16, 25, 36]
print(nums.filter((n) => n % 2 == 0))       // [2, 4, 6]
print(nums.reduce((acc, n) => acc + n))     // 21
```

None of these methods modifies the original list. Since `map` and `filter` return lists, they can be chained:

```tea
var total = nums.filter((n) => n % 2 == 0)
                .map((n) => n * 10)
                .reduce((acc, n) => acc + n)
print(total)    // 120
```

The function passed to `filter` and `find` should return a boolean.

### Sorting and Reordering

The `sort` method orders a list in place and returns the list. Called without arguments, it sorts numbers in ascending order:

```tea
var scores = [42, 7, 19, 3]
scores.sort()
print(scores)   // [3, 7, 19, 42]
```

Any other ordering requires a comparison function. It receives two items and must return `true` when the first should be placed before the second:

```tea
scores.sort((a, b) => a > b)
print(scores)   // [42, 19, 7, 3]
 
var names = ["Maya", "Alice", "Zed", "Bob"]
names.sort((a, b) => a < b)
print(names.join(", "))     // Alice, Bob, Maya, Zed
```

The `reverse` method reverses a list in place, and `flat` returns a new list in which nested lists have been replaced by their items:

```tea
print([[1, 2], [3], [4, 5]].flat())     // [1, 2, 3, 4, 5]
```

### Joining

The method `join` converts every item of a list to a string and concatenates the results, placing an optional separator between them:

```tea
print(["tea", "coffee", "milk"].join(", "))     // tea, coffee, milk
print([1, 2, 3].join())                         // 123
```

When a large text is assembled from many small pieces however, a string buffer, described in the next chapter, is a better choice.

## Maps

A map is a collection of _entries_, each associating a key with a value. Where a list is indexed by position, a map is indexed by key, which makes it the natural representation for records and for any lookup table.

A map literal is a comma-separated sequence of entries enclosed in curly braces. An entry is a name, an equals sign and a value. The name will be the string key:

```tea
var person = {
    name = "Ada",
    age = 36,
    city = "London",
}
```

Notice that entries use `=` rather than a colon. To use a key that is not a plain name, such as a number or the result of an expression, we enclose it in square brackets:

```tea
var squares = {
    [1] = 1,
    [2] = 4,
    [3] = 9,
}
```

The empty map is written `{}`. A trailing comma is permitted, as in lists.

Any value may be used as a key, except for `nil` and `NaN`. String and numbers are by far the most common. Keys that are lists, maps or other objects are compared by identity, not by content: two distinct lists with the same items are different keys.

### Reading and Writing

The subscript operator reads and writes entries. Assigning to a key that is not present adds an entry; assigning to an existing key replaces its value.

```tea
print(person["name"])       // Ada
person["age"] = 37
person["job"] = "mathematician"
```

Reading a key that is not present raises an error. When a key may be missing, the `get` method is the appropriate tool. It takes a key and an optional default, and returns the default, or `nil` if none was given, when the key is absent:

```tea
print(person.get("city"))               // London
print(person.get("country"))            // nil
print(person.get("country", "unknown")) // unknown
```

### Membership and Size

The `in` operator tests whether a map contains a key, and `contains` is the equivalent method. The `count` property gives the number of entries.

```tea
print("name" in person)         // true
print("email" in person)        // false
print(person.contains("age"))   // true
print(person.count)             // 4
```

Note that `in` tests for keys, not for values.

### Removing Entries

The `delete` method removes the entry for a given key, and raises an error if the key is not present. The `clear` method removes all entries.

```tea
if "job" in person
{
    person.delete("job")
}
```

### Keys and Values

The properties `keys` and `values` each return a new list, holding respectively the keys and the values of the map:

```tea
var ages = { ada = 36, grace = 45, linus = 28 }
 
print(ages.keys.len)                        // 3
print(ages.values.reduce((a, b) => a + b))  // 109
```

A map imposes no particular order on its entries.

The order in which keys are produced by `keys`, `values` and iteration may differ from the order in which they were inserted, and programs should **not** depend on it. When a stable order is needed, we can sort the keys:

```tea
for var name in ages.keys.sort((a, b) => a < b)
{
    print("${name} is ${ages[name]}")
}
```

### Iterating

An iterative `for` over a map visits each entry once, producing a two-item list `[key, value]`. The pair can then be unpacked into two variables, as with multiple return values:

```tea
for var name, age in ages
{
    print("${name}: ${age}")
}
```

Alternatively, `foreach` calls a function with the key and the value of each entry as two arguments:

```tea
ages.foreach((name, age) => print("${name}: ${age}"))
```

A map should not be modified, by adding or deleting entries, while it is being traversed.

### Combining and Copying

The `+` operator creates a new map containing the entries of both operands; when a key occurs in both, the value from the right operand is kept. The method `update` merges the entries of another map into the map it is called on, with the same rule, and returns that map.

```tea
var defaults = { color = "green", size = 10 }
var custom = { size = 20 }
 
var settings = defaults.copy()
settings.update(custom)
print(settings["color"])    // green
print(settings["size"])     // 20
```

As with lists, assigning a map does not copy it, and `copy` produces a shallow copy.

## An Example

The following program counts how many times each word occurs in a list. It uses a map to hold the counts, `get` with a default of `0` to handle words seen for the first time, and a sorted list of keys to print the results in a predictable order:

```tea
var words = ["tea", "green", "tea", "black", "tea", "green"]
var counts = {}

for var word in words
{
    counts[word] = counts.get(word, 0) + 1
}
 
for var word in counts.keys.sort((a, b) => a < b)
{
    print("${word}: ${counts[word]}")
}
```

```console
$ tea count.tea
black: 1
green: 2
tea: 3
```

This chapter has described the most frequently used methods of ranges, lists and maps. The complete list, with the precise behavior of each method, is given in the [List Methods](/api/tea/list/) and [Map Methods](/api/tea/map/) references.

The next chapter, [String Buffers](/guide/objects/string-buffers), shows how to build large strings efficiently.
