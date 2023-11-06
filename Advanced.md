This page documents some of Sculk's more advanced features. It is intended to be read after you have familiarized yourself with Sculk. You will find some info about how Sculk works internally as well.

# Inlining

When Sculk compiles a function, it will assess whether or not that function is a candidate for *inlining*, which is an optimization technique that embeds a called function's body directly in the caller provided the called function is small. For performance-critical cases, Sculk will inline a function if it is determined to be a good candidate. For example:

```rust
fn double(x: int) -> int {
    return add(x, x);
}

fn add(a: int, b: int) -> int {
    return a + b;
}
```

When compiled in release, Sculk will notice that since `add`'s body is small, it'd be better to embed it directly in `double`. The result would look like this:
```rust
fn double(x: int) -> int {
    return x + x;
}
```

It is possible to control inlining yourself. Prepending a function declaration with `inline` will force Sculk to inline it everywhere (as long as there is no issue with doing so).
```rust
inline fn add(a: int, b: int) -> int {
    return a + b;
}
```

Sculk will often do a good job deciding which functions should be inlined, but you may rarely find it useful to force an inline for performance reasons.

# Exporting Functions

Sometimes, you may want other datapack authors to be able to call your functions even if they are not using Sculk (for example, if you are creating a library). By default, functions compiled by Sculk end up in a format that Sculk itself understands but is difficult to consume if someone is using another framework or writing commands by hand.

To make your Sculk function available to everyone, you need to use the `export` keyword.

```rust
export fn is_prime(n: int) -> bool {
  for let i = 2; i * i <= n; i += 1 {
    if n % i == 0 { return false; }
  }

  return true;
}
```

Exported functions, when compiled, will generate an extra .mcfunction file in the `data/<datapack>/functions/api` directory of your resulting datapack. This function file acts as an interface that allows people to be able to call your Sculk function, no matter what they are using.

# Memory Management

Sculk is a high-level language. Some of the features it offers rely on some underlying memory allocation scheme, which sounds strange: why would a language compiling to *datapacks* require something like a memory allocator? How would that even work? Isn't that slow?

To answer that question, let's go through a rough overview of how memory in Sculk works, and how exactly data gets stored and passed around.

## Green & Red Data

Consider the following function:
```rust
fn determinant(a: int, b: int, c: int) -> int {
    return b * b - 4 * a * c;
}
```

If you were to implement a version of this function in commands, you'd be capable of using only scoreboard operations. The parameters, calculations, and return type `determinant` possesses can all safely "live" on the scoreboard. In Sculk, *green data* is data that can *fully* exist on the scoreboard without requiring any other storage medium. Green data is often the best type, because data that lives on the scoreboard is fast to access, mess with and transfer.

Unfortunately, it is not always possible to have green data. Let's take the following example:
```rust
fn make_sequence(n: int) -> [int] {
    let arr: [int] = []

    for let i = 0; i <= n; i++ {
        arr.push(i);
    }

    return arr;
}
```
`make_sequence` is a function that creates a list containing all integers in `[0, n]`. Take a moment to think: can this function execute using only a scoreboard?

The first issue you may notice is that there is no *sane* way to place a list in the scoreboard if it is dynamically sized - which is to be expected. Most people use data storage to store their lists, and this immediately means that our data is *red*, because it no longer lives only on the scoreboard.
In fact, it lives on *both* the scoreboard and data storage.

Notice that `make_sequence` not only creates a list, but it returns it. This means that whoever calls the function must be able to somehow *access* the list, despite not actually being the one responsible for allocating it directly.

```rust
fn foo() {
    let a = make_sequence(5); // a is an [int], but... how does it know where its data lives?
}

fn make_sequence(n: int) -> [int] {
    let arr: [int] = []

    for let i = 0; i <= n; i++ {
        arr.push(i);
    }

    return arr;
}
```

The problem boils down to two things at this point:
- How do we allocate a list dynamically?
- How does this list get passed around?

The solution to both of these problems is that Sculk has a runtime *memory allocator*. When the allocator is called, it reserves a spot in data storage and returns a *key* to it. This key can be used to access the data in storage.

When a list is passed around, its *key* is what gets passed. The actual list contents remain firmly inside data storage. This is actually exactly why lists are a reference type: given that many places can hold a key to it, they will all be able to see the exact same instance of data.

(For those of you who have a technical background, this is extremely similar to how array data can live on the *heap*, with a pointer to the array living on the *stack*. In our case the heap is data storage and the stack is mostly the scoreboard)

With this in mind, we can finally understand how the Sculk snippets above function under the hood:
```rust
fn foo() {
    let a = make_sequence(5); // a holds a key to the returned array, and can access it
}

fn make_sequence(n: int) -> [int] {
    let arr: [int] = []; // the memory allocator is called, arr now holds a key to an empty array

    for let i = 0; i <= n; i++ {
        arr.push(i); // the array is accessed by key and modified
    }

    return arr; // the key is returned
}
```

Great, Sculk can allocate and pass around arbitrary data. But what about performance? Is this costly? And how is memory de-allocated when it is no longer used?

The first option that was considered is creating a garbage collector at runtime, which would be responsible for tracking unused data and freeing it. Although this idea is cool, it was immediately dismissed since implementing a good garbage collector is not an easy task, and it would likely create a notable dip in performance for programs that heavily use data storage.

The second option is plain reference counting. This means that every spot in memory keeps count of how many keys point to it, and once it reaches 0, it is automatically freed. This is much more lightweight and reasonable than garbage collection.

The third option is old-fashioned *bump allocation*. There would be no GC or reference counting - instead, when the allocator is called, it simply "bumps" its internal counter and returns the next available spot. This means that the allocator is extremely fast, but it comes at a cost: memory is not freed automatically, and cannot be freed individually. This means your program's memory usage can only *grow*, but rarely shrinks.

Sculk is likely to go in the second direction, to provide automatic memory management and minimize the performance impact.


## MemKey

MemKey is a Sculk type that represents a key to some data living in storage. It is a copy type, and acts as an opaque handle to data. You often will not interact with this type unless you are doing explicit memory manipulation. It is not possible to construct a MemKey directly - these can only be created by the memory allocator.
