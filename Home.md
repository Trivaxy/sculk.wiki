# Tutorial
Sculk is a small programming language with a simple syntax and a small set of rules. Many of the typical features in most other languages are present in Sculk, and if you have some prior programming experience, the language will feel familiar to you. You can quickly grasp Sculk by reading through this page in ~20 minutes.

This page details Sculk's design and how it will look once most of the features are implemented. That said, keep in mind that since Sculk is still a project that is in development, breaking changes to the language's design can happen at any point. Those changes will be reflected here on a best effort basis.

Features that have been implemented will be tagged with ✓. Unimplemented features are tagged with ✗. Work-in-progress features are tagged with 🚧. If there is no tag, then the feature is implemented.

# Variables
✓ Sculk allows you to define variables that hold a piece of data.
```rust
let x = 10;
let y = x + 2;
```
✓ The `let` keyword is used to define a new variable. You must always *initialize* variables when they are created.
You can also re-assign variables if needed.
```rust
x = 5;
y = x - 2;
```

✓ A variable cannot be accessed outside its scope. This is invalid:
```rust
fn foo() {
    let x = 10;
    // ...
}

fn bar() {
   let y = x; // invalid, x is not in this scope
}
```
✗ A variable that is defined outside functions is a *global variable,* and can be accessed from within any scope.
```rust
let x = 10;

fn foo() {
    let y = x; // this is fine
}
```

✓ You can optionally specify the type of a variable when it is declared:
```rust
let x: int = 10;
```
The compiler will usually infer the variable's type from the value you assign it. However, in a few cases, you may need to specify the type yourself.

✗ Using `const` instead of the `let` keyword will make the variable *constant*, meaning it cannot be changed after it has been initialized.
```rust
const x = 10;
x += 1; // error
```

# Math
✓ Sculk supports all the fundamental arithmetic operations. Namely, addition, subtraction, multiplication, division, and modulo. These correspond to scoreboard operations in-game.

Arithmetic expressions are evaluated with typical operator precedence.
```rust
let x = 3 * 2 + 1; // 7
let y = 10 * (x - 2) / 2; // 25
let z = y % 2; // 1
```

✗ More advanced mathematical functions such as square roots, exponentials, logarithms, etc. are available as part of Sculk's standard library.
TODO: Elaborate on this once such functions are implemented ^

✓ Sculk supports comparison operators, namely `>`, `>=`, `<`, `<=`, `==`, `!=`. They will always produce a boolean value.
```rust
let x = 5 < 6; // true
let y = x != x; // false
let z = 6 >= 6; // true
```

✓ Furthermore, the logical operators AND, OR and NOT are also supported on boolean types (`&&`, `||`, `!`).
```rust
let x = 5 < 6 && 9 > 3; // true
let y = x || 6 > 7; // true
let z = !x; // false
```

# Functions ✓
Functions are reusable pieces of code that can be defined and called from elsewhere.
```rust
fn foo() {
    broadcast("Hello, World!");
}
```
Functions are declared using the `fn` keyword, followed by a name, and a list of (potentially empty) parameters that the function receives. A return type can also be optionally specified using the `->` symbol followed by a type. (If omitted, the function does not return anything)

Here's an example of a function that receives a parameter and returns a `bool`:
```rust
fn is_even(x: int) -> bool {
    return x % 2 == 0;
}
```
Another example:
```rust
fn determinant(a: int, b: int, c: int) -> int {
    return b * b - 4 * a * c;
}
```

The `return` keyword is used to exit from a function. If the function has a return type, the `return` keyword must be followed by an expression to be returned from the function.

Unlike variables, parameters must *always* have their type specified by using the `:` symbol followed by a type.

Functions cannot shadow earlier functions. Re-defining a function is an error.

To call a function, use its name followed by the arguments you want to send:
```rust
fn foo() {
    let a = 1;
    let b = 3;
    let det = determinant(a, b, -5);
    broadcast(det);
}
```
A function that takes no parameters can be called with an empty parameter list, e.g `foo();`

✗ You can specify that a parameter is `const`. Doing so will prevent you from modifying the parameter. In addition, any `const` variable or parameter cannot be passed as a non-`const` parameter.
Typically, `const` *parameters* are only useful when working with reference types (See the `Types` section TODO: link).

```rust
fn foo(const list: [int]) {
    push(list, 10); // error
}
```

✗ Functions cannot be defined inside other functions. This may change in the future.

**Note** that functions in Sculk are not one-to-one equivalent to functions in Minecraft. In many cases, a single Sculk function can correspond to multiple .mcfunction files after compilation. You do not need to worry about this unless you are trying to interface directly with the generated .mcfunction files.
TODO: add a link elaborating on this ^

# Control Flow 🚧
✓ As with many other languages, Sculk has `if` statements which allow you to conditionally execute code.
```rust
fn broadcast_even(x: int) {
    if is_even(x) {
      broadcast("Even!");
    }
}
```
✓ `if` statements expect a boolean value/expression as their condition. You can also execute code in an `else` clause if this condition turns out to be false.
```rust
fn broadcast_even(x: int) {
    if is_even(x) {
      broadcast("Even!");
    } else {
      broadcast("Odd!");
    }
}
```

✓ Sculk also allows you to chain `else if` statements.
```rust
fn foobar(x: int) {
    if x % 2 == 0 {
        broadcast("Foo");
    } else if x % 3 == 0 {
        broadcast("Bar");
    } else if x % 5 == 0 {
        broadcast("Baz");
    } else {
        broadcast("!!!");
    }
}
```

✗ In certain scenarios, you may want to execute one of multiple actions based on a **discrete** value. A `jump` statement allows you to construct a jump table which will pick a branch to execute based on that given value.
```rust
fn price(material: string) -> int {
    jump material {
        "dirt" -> return 1,
        "copper" -> return 5,
        "gold" -> return 13,
        "diamond" -> return 30,
        _ -> {
            broadcast("unknown material!");
            return 0;
        }
    }
}
```
Every arm in the jump statement consists of a `int`, `bool`, `fixed` or `string` constant on the left, followed by a `->`, then the statement(s) on the right to execute. The `_` arm is executed if none of the other arms match, and it may be omitted.

The two primary reasons you may want to use a jump table are:
- cleaner syntax when matching on distinct values, instead of chaining many `else if` statements
- when you have numerous arms, a jump table is much more efficient than chaining `else if` statements

# Loops
Looping in Sculk can be done in two ways:
- `for` loops ✓
- `while` loops ✗
- `foreach` loops ✗

`for` loops in Sculk are based on the way C does it. They include an initialization statement that runs first, then a condition check that runs before every iteration (terminating the loop if it is false), and finally a post-loop statement.
```rust
fn fibonacci(n: int) -> int {
    let a = 0;
    let b = 1;
    
    for let i = 0; i < n; i += 1 {
	let t = a;
	a = b;
	b += t;
    }

    return a;
}
```

`while` loops contain only a condition check, and will keep executing until the condition is false.
```rust
fn fibonacci(n: int) -> int {
    let a = 0;
    let b = 1;
    let i = 0;
    
    while i < n {
	let t = a;
	a = b;
	b += t;
	i += 1;
    }

    return a;
}
```

`foreach` loops will iterate through a list of elements, assigning a temporary variable to the element in every iteration.
They are discussed further in the list section.
```rust
let nums = [1, 2, 3];

foreach x in nums {
    broadcast(x);
}
```

To provide extra control over loops, you can use the `break` statement to terminate and exit the enclosing loop.
```rust
let i = 0;
let x = 10;
for i = 1; i <= x; i += 1 {
    if i == x / 2 {
        break;
    }
}

broadcast(i == 5); // true
```

# Lists ✗
Lists are Sculk's primary structure of storing collections of data. They are written as a comma-separated sequence of values enclosed in square brackets.
```rust
let numbers = [2, 0, 2, 3];
let just_one = [1];
let maybe_three = [1, 2, 4];
```
Lists are **homogenous**, that is, they can only contain one type of data. This means you cannot have a list that contains, for example, integers *and* booleans.
Assigning an *empty* list to a variable requires you to specify the variable's type explicitly. The type of a list is denoted as `[T]`, where `T` is the type of the list's contents.

```rust
let empty = []; // error: what type does the list hold? Sculk doesn't know
let empty: [int] = []; // ok!
```

You can access elements in a list like so:
```rust
let numbers = [2, 5, 9];
broadcast(numbers[0]); // 2
broadcast(numbers[1]); // 5
broadcast(numbers[2]); // 9
```

An example of iterating through a list:
```rust
fn broadcast_all(list: [int]) {
    for let i = 0; i < list.len; i += 1 {
        broadcast(list[i]);
    }

    // A more concise way to loop is with foreach:
    foreach i in list {
        broadcast(i);
    }
}
```
`list.len` returns the number of elements in the list.

Lists can contain other lists:
```rust
let too_many_lists = [[0, 1, 2], [0], [3, 1]];
let foo: [[bool]] = []; // A list of lists of bools
```

There are several built-in functions to manipulate lists:
- `List.push(val)`: adds `val` to the end of the list
- `List.pop()`: removes the value at the end of the list and returns it, or `none` if the list is empty
- `List.remove(index)`: removes the value at the specified index and returns it, or `none` if the list is empty/the index is out of bounds
- `List.clear()`: removes all elements in the list, turning it empty. This is advisable over setting the list to an empty list

(See the section on `Types` to understand `none`)

# Strings ✗
There are many cases where working with sequences of characters is needed. Sculk provides a `string` data type that represents such sequences of characters.
```rust
let x = "Hello, World!";
```
Strings are written as text enclosed by quotes `"`. Strings can contain any character *with the exception of* `"`, `'`, `\`. This is due to internal limitations, but may be resolved in the future.

There are several functions that can be used to manipulate strings:
- `str1.append(str2)`: creates a new string containing `str2` appended to the end of `str1`
- `str.substr(start, end)`: returns a new string that is a slice of `string` from `start` (inclusive) to `end` (exclusive)
- there's other functions too, TODO: add them here


# Structures ✓
Structures allow you to create your own data types. They provide a mechanism for bundling different instances of data together as one.
```rust
struct BlockPos {
    x: int
    y: int
    z: int
}
```
The above defines a `struct` named `BlockPos` containing three integer fields `x`, `y`, and `z`.
Creating an instance of a struct is similar to calling a function. Write the name of the struct followed by a comma-separated list of arguments to be passed to the fields respectively.
```rust
let block_pos = BlockPos(10, -52, 30); // BlockPos { x = 10, y = -52, z = 30 }
```
You can access each field of an instance using the field access operator `.`:
```rust
broadcast(block_pos.z); // 30
```
Structures can contain any data member in their fields, including lists or other structs. The only exception is that a structure is not allowed to contain itself, either directly or indirectly.

It is important to note that, by default, structs are always *assigned and passed by copy*. For example:
```rust
let pos1 = BlockPos(0, 10, 0);
let pos2 = pos1; // pos2 is a copy of pos1
pos1.y = 0;
broadcast(pos1.y); // 0
broadcast(pos2.y); // 10
```
```rust
// Usage: up_wrong(some_pos)
// this is incorrect, as some_pos will not change
fn up_wrong(pos: BlockPos) {
    pos.y += 1;
}

// Usage: some_pos = up(some_pos);
// this is correct, as we set some_pos to the proper value
fn up(pos: BlockPos) -> BlockPos {
    return BlockPos(pos.x, pos.y + 1, pos.z);
}
```

It is possible to bundle functionality into structs by defining functions within them. Those functions can be called with the `.` operator.
```rust
struct BlockPos {
    x: int
    y: int
    z: int

    static fn new(x: int, y: int, z: int) -> BlockPos {
        return BlockPos(x, y, z);
    }

    fn offset(dx: int, dy: int, dz: int) -> BlockPos {
        return BlockPos(
            self.x + dx,
            self.y + dy,
            self.z + dz
        );
    }
}
```
When a function is defined inside a struct, it is said to be a member or a _method_ of the struct. If the function is labelled `static`, it becomes associated with the struct's name only but not its values. Otherwise, the function is an instance method that can access the struct's fields by using the `self` keyword.

It is important to note that modifying `self` will not modify the caller struct, as `self` is a copy! For example:
```rust
struct Counter {
    val: int

    fn increment(by: int) {
        self.val += by;
    }
}

fn foo() {
    let c = Counter(0);
    c.increment(5);
    braodcast(c.val); // 0, not 5!
}
```
In other words, underneath the hood `c.increment(5)` looks like `Counter.increment(c, 5)`, and since we know structs are passed by copy as default, it makes sense why this wouldn't actually modify `c`. We can discuss other techniques in the TODO: Reference and Allocation section.

Static methods can be called by accessing the type directly. For example:
```rust
struct Vector {
    x: int
    y: int
    z: int

    static fn unit(val: int) -> Vector {
        return Vector(val, val, val);
    }
}

fn foo() {
    let v = Vector.unit(10);
}
```

# Command Literals ✓
While many things are possible using only Sculk, there are rare scenarios where you simply cannot express an action using only Sculk code. The solution in this scenario is to use *command literals*, which allow you to embed commands directly into your files.
```rust
special fn tp_all_to(x: int, y: int, z: int) {
    /summon minecraft:marker 0 0 0 {Tags: ["tmptp"]};
    /execute as @e[tag=tmptp,limit=1] store result entity @s Pos[0] double 1 run scoreboard players get #x test.tp_all_to;
    /execute as @e[tag=tmptp,limit=1] store result entity @s Pos[1] double 1 run scoreboard players get #y test.tp_all_to;
    /execute as @e[tag=tmptp,limit=1] store result entity @s Pos[2] double 1 run scoreboard players get #z test.tp_all_to;
    /execute at @e[tag=tmptp,limit=1] run tp @a ~ ~ ~;
    /kill @e[tag=tmptp,limit=1];
}
```
Command literals are prefixed with a `/` and must end with a `;`. Anything can be put into a command literal, even if it is an invalid Minecraft command. The compiler will insert the literal in the position it appears in when generating the output .mcfunction files.

Notice the `special` keyword in the function definition. Command literals may only be placed inside `special` functions anywhere a statement is expected. Macros work as well by using `/$`, however, this makes it more complicated to call the Sculk function and it is generally discouraged.

Bear in mind that command literals should never be your first resort. They are meant to only be used when there no alternative exists, and much of their usage happens within Sculk's standard library to bridge the language with commands in a safe way.

TODO: Add a link/tutorial on how to make command literals interface with regular sculk code. Bit of a topic

# Event Handlers ✗
Events are Sculk's primary way of signaling that *some* in-game event has happened. Sculk allows you to define a function as an *event handler*, meaning that the function will be called whenever this event occurs in-game. 

Many events have information associated with them, and those are passed into the event handler as arguments.

The most common event is the `Tick` event, which fires every in-game tick and carries no information.
```rust
// A very simple counter

let x = 0;

@Tick
fn on_tick() {
    broadcast(x++);
}
```
Prepending a function definition with an `@` followed by an event's name will turn that function into an event handler. 
```rust
@BlockDestroy
fn on_block_destroyed(x: int, y: int, z: int) {
    // ...
}
```
(The hypothetical `BlockDestroy` event would trigger whenever a block is broken, passing the position of the broken block as arguments)

TODO: Figure out what events are useful, how to actually be able to implement them as event handlers

# Types
Sculk supports a handful of built-in data types.
- `int`: Represents a 32-bit integer ✓
- `bool`: Booleans with only `true` and `false` as possible values ✓
- `fixed`: Represents a 32-bit fixed-point number. See the `Fixed Point Numbers` section. TODO: Link ✗
- `[T]`: A list containing elements of type `T`. See the `Lists` section. TODO: Link ✗
- `string`: A sequence of characters ✗

Users can define [their own types](https://github.com/Trivaxy/sculk/wiki#structures-) as well.

It is important to note that, even in Sculk, types have different semantics when it comes to assigning and passing to functions. More specifically, some types are *copy* types, while others are *reference* types.

Copy types are always assigned and passed into functions by copy. Almost every type in Sculk is a copy type, including:
- `int`
- `bool`
- `fixed`
- All structures

```rust
let x = 90;
let y = x;
y -= 10;
broadcast(y); // 80
broadcast(x); // 90, because x is not modified as y is a copy
```

```rust
fn square(x: int) {
    x *= x;
}

fn foo() {
    let v = 4;
    square(v);
    broadcast(v); // 4
}
```

Reference types are always passed and assigned through a reference to them instead of producing a copy. Different variables or arguments that are set to the same value will point to the same piece of data (if it's a reference type). Only two types in Sculk are reference types:
- Lists
- Strings

These types will always behave as reference types, avoiding copies when passed into functions or assigned to variables, and thus modifiable from anywhere.
```rust
fn foo() {
    let my_str = "Hello, ";
    world(my_str);

    broadcast(my_str); // "Hello, World"

    let still_my_str = my_str;
    concat(still_my_str, "!!!");

    broadcast(my_str); // "Hello, World!!!"
}

fn world(str: string) {
    concat(str, "World");
}
```

It is possible to create a *reference value* for when copy semantics may not be suitable for you.

✗ Sculk also supports the concept of *optional types*. These are types who may have a value, or have a special value of `none`. The concept is very akin to nullable types in other languages.

To turn a type into an optional type, simply append `?` at the end. Sometimes the compiler cannot infer if a variable is an optional type, in which case you must specify it manually.
```rust
let x: int? = 5;
let y: fixed? = none;
let z = none; // error, z has an unknown type
```

Optional types will always either hold a valid value, or have a value of `none` if a value is absent.
It is not possible to access an optional type's value directly, as it may be `none`. Instead, accessing its value is *only* valid if it happens inside a *guarded if clause*. 
```rust
let x: int? = 5;
broadcast(x); // error, expecting int, not int?
```
However, this is valid:
```rust
let x: int? = 5;
if x { broadcast(x); }

// "if x" is a shorthand for:
if x != none { broadcast(x); }

// Both work.
```
✗ Inside a guarded if clause, the variable's type will transform from `T?` to `T`.

The only criteria for guarded if clauses is that the condition check must guarantee that the variable is not `none`, as such, a condition like `if y > z && x` is also valid.

✗ Sometimes, you only want to use the value in an optional type if it is present, otherwise supplying your own value. Sculk provides the `or` keyword for this purpose, which will return the optional type's value if it is not `none`, otherwise it will return another given value.
```rust
let x: int? = none;
let y = x or 4;
broadcast(y); // 4
x = 10;
let y = x or 4;
broadcast(y); // 10
```

```rust
fn bar(x: int?) -> int {
    // or has the lowest precedence in expressions, so this equivalent to x or (5 * 2)
    return x or 5 * 2;
}

fn foo() {
    broadcast(bar(1)); // 1
    broadcast(bar(none)); // 10
}
```

# References and Boxing ✗

Sometimes, the copy semantics of certain types may not be desirable, whether it be for performance reasons, or you would like to mutate a value from several places.

To solve this, Sculk allows you to create and hold *references* to values that have been *boxed*. We'll explain by examining this snippet of code, understand why it doesn't work, and how we can fix it:
```rust
struct Clock {
    seconds: int
    hours: int
}

fn restart(clock: Clock) {
    clock.seconds = 0;
    clock.hours = 0;
}

// Now we'll test....
fn test() {
    let clock = Clock(0, 12);
    
    restart(clock);
    broadcast(clock.hours);
}
```

If you invoke `test`, you'll notice that despite us calling the `restart` function and passing in our clock, it remains unchanged. This is simply because `Clock` is a structure, [which is a copy type](https://github.com/Trivaxy/sculk/wiki#types), and thus passing `clock` into the function actually created a copy of it and passed that instead.

This is obviously not the behavior we want. It'd be nice if we could pass in a *reference* to the clock rather than a copy. Now is a good time to introduce two new keywords: `box` and `ref`.

`box` is a keyword that can be placed before any expression. It causes the resulting value of that expression to get *boxed*, which means you can now obtain references to it.

`ref` is a keyword that can be placed before any type, which transforms that type into a *reference* type that can refer to a value that exists elsewhere.

Put in simpler terms, if we have an expression of type `T`, then `box expression` will box the value and return the type `ref T`.

Let's fix our code and explain more thoroughly how it works:
```rust
struct Clock {
    seconds: int
    hours: int
}

fn restart(clock: ref Clock) {
    clock.seconds = 0;
    clock.hours = 0;
}

// Now we'll test....
fn test() {
    let clock = box Clock(0, 12);
    
    restart(clock);
    broadcast(clock.hours);
}
```

Our code now functions as intended. If we print `clock.hours`, we'll see that it indeed has been set to `0`. This is because we changed our `restart` function to accept a *reference* to a clock, and to obtain a reference to pass in, we `box`ed our clock and got back a type of `ref Clock`.

`ref T` can appear anywhere a type is expected as they are also valid types; you are not limited to function signatures:
```rust
struct HoldReference {
    vector: ref Vector
    a: ref int
}
```
```rust
fn foo() {
    let g = box 5;
    let a: ref int = g; // the type is only specified for clarity, it's not needed here

    a -= 1;

    broadcast(g); // 4
}
```

One last important fact to mention is that you are responsible for *freeing* boxed values when you no longer need them. Values that have been boxed will sit in memory under your management, and while not freeing them isn't disastrous, it will cause memory leaks. It is also important to only free boxed values when there is nothing holding a reference to them, otherwise they will refer to a boxed value that no longer exists, which in turn can lead to strange behavior from your datapack!

Freeing a boxed value can be done by using the `free` keyword, followed by an expression which results in a reference type. For example:
```rust
fn foo() {
    let x = box 10;
    free x;

    free box 5; // also valid, but useless

    let a = box true;
    let b = a;

    free a; // dangerous! b now refers to a value that doesn't exist

    let c = box false; // this value isn't freed... memory leak!
}
```

# Imports and Modules ✗

To promote re-use and project hygiene, Sculk allows you to separate your code into different files. A single Sculk file is called a *module*. In order to access another module's contents from within your own file, you will need to use the `import` keyword followed by a relative path to the module.

For example:

```rust
// math.sculk

fn max(a: int, b: int) -> int {
    if (a > b) { return a; }
    return b;
}
```

```rust
// array.sculk

import "math"; // bring in the math module

fn find_max(a: [int]) -> bool {
    let r = a[0];
    
    foreach n in a {
        r = math.max(r, n);
    }

    return r;
}
```

As seen above, a module's name is simply the name of the file, and accessing its contents is done with the `.` operator.

When specifying the path to a Sculk module, directories are separated via `/`, and `..` refers to the current directory's parent.
For example:
```
your_project/
├─ foo.sculk
├─ buzz.sculk
├─ util/
│  ├─ baz.sculk
│  ├─ extra/
│  │  ├─ bee.sculk
```

If `foo` wanted to import the `baz`, `buzz`, and `bee` modules, it would specify them like so:
```rust
import "buzz";
import "util/baz";
import "util/extra/bee";
```

If `bee` wanted to import `baz`, `buzz`, and `foo`, it would specify them like so:
```rust
import "../baz";
import "../../buzz";
import "../../foo";
```

When importing a module, you can also specify an alias for it, which can be useful for resolving name clashes (or just for personal preference).
```rust
import "util/math" as m;

let v = m.max(..);
```

At the moment, Sculk has no design for controlling visibility, meaning that importing a module will expose all of its contents to you.