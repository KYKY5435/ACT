# ACT Lang Reference

## Basic stuff 

| Feature | Syntax |
|---|---|
| Comments | `% with this thingy` |
| Types | `int`, `float`, `bool`, `string`, `auto` |
| Arrays | `int[] a = [1, 2];  a ~= 3;  a[0]  a.length` |
| Strings | `"a" ~ "b"` (this is concatenation) |
| I/O | `std::io << x;  std::io >> x;` |
| Constants | `std::endl`, `std::space`, `std::tab`, `std::comma`, `std::quote` |
| Loops | `foreach (i; 0..10)`, `foreach (x; a)`, `while (c)` |
| Functions | `add(int a, int b) { return a + b; }` |
| Remainder | `a mod b` |
| Slices | `a[1..3]`, `a[1..$]`, `s[0..2]` |
| Structs | `struct P { int x; }  P p = P(1);  p.x` |
| Imports | `import rand;  rand::RandInt(2,5)` |
| Pointers | `Node* n = new Node(1, null);  n->val  &x  *p` |
| Unions | `union V { int i; float f; }  V v;  v.i = 1;` |

Arrays are shared, so handing one to a function does not create a copy. Contrary to this, Structs are copied when handed or assigned. Declare structs before using them (duh).

## Controlling program and variables

| Feature | Syntax |
|---|---|
| C-style loops | `for (int i = 0; i < 10; i++) { }` |
| Switch | `switch (x) { case 1: ... break; default: ... }` |
| Globals and constants | `int count = 0;  const int MAX = 10;` |
| Command-line arguments | `main(string[] args)` |
| Ternary operator | `x > 5 ? "big" : "small"` |
| Enums | `enum Color { Red, Green = 5 }  Color c = Color.Red;` |

Switch statements work with whole numbers and require `break` to avoid falling through and exploding.

## Types and operators

| Feature | Syntax |
|---|---|
| Other types | `char`, `byte`, `long`, `uint`, `ulong` |
| Hex literals | `0xFF` |
| Conversions | `int(x)`, `float(x)`, `char(x)` |
| Bitwise operators | `&`, `\|`, `^`, `shl`, `shr` |
| Compound bitwise assignment | `&=`, `\|=`, `^=` |
| Fixed-size arrays | `int[5] a;  int[n] b;  float[3] c = [1, 2, 3];` |
| Array slices | `a[1..3]`, `a[1..$]` |
| Nested arrays | `int[][] grid;  Node*[] list;` |

Fixed-size arrays are fixed size.

## Functions and methods

Functions, per imatree's request on cemetech, can be overloaded, and have generics to them. They can also be stored in variables:

```act
int function(int) f = square;
f(3);
```

For example, these two functions can live together and not explode:

```act
area(int w, int h) { ... }
area(float r) { ... }
```

Default arguments also woek:

```act
# ACT Language Reference

## Basics

| Feature | Syntax |
|---|---|
| Comments | `% like this` |
| Types | `int`, `float`, `bool`, `string`, `auto` |
| Arrays | `int[] a = [1, 2];  a ~= 3;  a[0]  a.length` |
| Strings | `"a" ~ "b"` (concatenation) |
| I/O | `std::io << x;  std::io >> x;` |
| Constants | `std::endl`, `std::space`, `std::tab`, `std::comma`, `std::quote` |
| Loops | `foreach (i; 0..10)`, `foreach (x; a)`, `while (c)` |
| Functions | `add(int a, int b) { return a + b; }` |
| Remainder | `a mod b` |
| Slices | `a[1..3]`, `a[1..$]`, `s[0..2]` |
| Structs | `struct P { int x; }  P p = P(1);  p.x` |
| Imports | `import geometry;  geometry::manhattan(p)` |
| Pointers | `Node* n = new Node(1, null);  n->val  &x  *p` |
| Unions | `union V { int i; float f; }  V v;  v.i = 1;` |

Arrays are shared, so passing one to a function doesn't copy it. Structs are copied when passed or assigned. Declare structs before using them.

## Control flow and variables

| Feature | Syntax |
|---|---|
| C-style loops | `for (int i = 0; i < 10; i++) { }` |
| Switch | `switch (x) { case 1: ... break; default: ... }` |
| Globals and constants | `int count = 0;  const int MAX = 10;` |
| Command-line arguments | `main(string[] args)` |
| Ternary operator | `x > 5 ? "big" : "small"` |
| Enums | `enum Color { Red, Green = 5 }  Color c = Color.Red;` |

Switch statements work with whole numbers and require `break` to avoid falling through.

## Types and operators

| Feature | Syntax |
|---|---|
| Other types | `char`, `byte`, `long`, `uint`, `ulong` |
| Hex literals | `0xFF` |
| Conversions | `int(x)`, `float(x)`, `char(x)` |
| Bitwise operators | `&`, `\|`, `^`, `shl`, `shr` |
| Compound bitwise assignment | `&=`, `\|=`, `^=` |
| Fixed-size arrays | `int[5] a;  int[n] b;  float[3] c = [1, 2, 3];` |
| Array slices | `a[1..3]`, `a[1..$]` |
| Nested arrays | `int[][] grid;  Node*[] list;` |

Fixed-size arrays start filled and can't grow. Bitwise operators bind tighter than equality operators, like in Python.

## Functions and methods

Functions can be overloaded and have default arguments. They can also be stored in variables:

```act
int function(int) f = square;
f(3);
```

For example, these two functions can coexist:

```act
area(int w, int h) { ... }
area(float r) { ... }
```

Default arguments work too:

```act
greet(string name, string hi = "Hello") { ... }
```

Structs can have methods:

```act
struct Vec2 {
    float x;
    float y;

    length_sq() {
        return x * x + y * y;
    }
}

Vec2 v = Vec2(3, 4);
v.length_sq();
```

Methods are ordinary functions with a hidden `this` pointer. Fields can be accessed directly, and methods work on pointers too (`p->method()`). Method-style calls also work with built-in types, so `s.trim()` and `a.length_sq()` are valid.

## Generics

Generic functions are instantiated at compile time for each type they're used with, much like C++ templates.

```act
largest<T>(T[] items) {
    // ...
}

largest([3, 9, 4]);
largest<string>(names);
```

Generic structs are supported as well:

```act
struct Stack<T> {
    T[] items;

    push(T v) {
        items ~= v;
    }
}

Stack<int> s;
s.push(3);
```

Unlike generic functions, generic structs need their types specified explicitly (`Pair<int, string>(1, "a")`).

## Operator overloading

Operators can be defined for structs and unions:

```act
operator+(Vec2 a, Vec2 b) {
    return Vec2(a.x + b.x, a.y + b.y);
}

Vec2 c = a + b;
```

Supported operators:

`+ - * / mod == != < > <= >= ~`

Unary `-` is supported too. At least one operand must be a struct or union. Compound addition (`a += b`) uses `operator+`.

Operators don't need a module prefix, but the file defining them must be imported.

## Standard library

| Category | Functions |
|---|---|
| Files | `std::readText(p)`, `std::write(p, s)`, `std::append(p, s)`, `std::exists(p)` |
| Strings | `std::split(s, ",")`, `std::find(s, part)` |
| Conversions | `std::toInt(s)`, `std::toFloat(s)`, `std::toString(n)` |
| String manipulation | `std::upper`, `std::lower`, `std::trim`, `std::replace` |
| String checks | `std::startsWith`, `std::endsWith`, `std::contains` |
| Maths | `std::sqrt(x)` |
| System | `std::system("ls")` |
| Formatted output | `std::printf("%d items, %s\n", count, name)` |
| Formatted input | `std::scanf("%d %s", n, word)` |
| Character input | `std::getchar()`, `std::EOF` |

`printf` checks argument types for you. `scanf` reads into plain variables (or `&x` if you prefer), returning the number of values read, or `-1` at the end of input. `%s` reads one word.

## Imports and C interoperability

Import a file with `import geometry;`. Its globals and functions are accessed through `geometry::name`.

External C functions can be declared like this:

```act
extern "math.h" float pow(float, float);

pow(2, 10);
```

Libraries can be linked using flags before the source filename.

## Errors and memory

```act
try {
    throw "oops";
} catch (e) {
    // ...
}

assert(x > 0, "message");
scope(exit) cleanup();
```

Division by zero, invalid array indices, and null pointer dereferences are caught as errors and can be handled with `catch`.

`scope(exit)` runs on `return`, `break`, and `continue`, but not when an error is thrown past it.

Memory can also be freed manually:

```act
free(list);
free(node_ptr);
```

Freeing an array empties it; freeing a pointer releases it and sets it to `null`. This is optional when Boehm GC is installed. Only free pointers obtained from `&` of a whole local variable. Strings can't be freed, since many of them are fixed text.

## Limitations

Classes and inheritance aren't planned. C functions requiring structs or variable arguments aren't supported yet, and generic functions can't have default arguments.

Structs can have methods inside of them:

```act
struct Vec2 {
    float x;
    float y;

    length_sq() {
        return x * x + y * y;
    }
}

Vec2 v = Vec2(3, 4);
v.length_sq();
```

## Generics

Generic functions are instantiated at compile time for each type they're used with, similar to C++ templates.

```act
largest<T>(T[] items) {
    // ...
}

largest([3, 9, 4]);
largest<string>(names);
```

Generic structs are supported as well:

```act
struct Stack<T> {
    T[] items;

    push(T v) {
        items ~= v;
    }
}

Stack<int> s;
s.push(3);
```

Unlike generic functions, generic structs need their types defined (`Pair<int, string>(1, "a")`).

## Operator overloading

Operators can be defined for structs and unions:

```act
operator+(Vec2 a, Vec2 b) {
    return Vec2(a.x + b.x, a.y + b.y);
}

Vec2 c = a + b;
```

Supported operators:

`+ - * / mod == != < > <= >= ~`

Operators don't need a module prefix, but the file defining them must be imported.

## Standard library included in `import std`

| Category | Functions |
|---|---|
| Files | `std::readText(p)`, `std::write(p, s)`, `std::append(p, s)`, `std::exists(p)` |
| Strings | `std::split(s, ",")`, `std::find(s, part)` |
| Conversions | `std::toInt(s)`, `std::toFloat(s)`, `std::toString(n)` |
| String manipulation | `std::upper`, `std::lower`, `std::trim`, `std::replace` |
| String checks | `std::startsWith`, `std::endsWith`, `std::contains` |
| Maths | `std::sqrt(x)` |
| System | `std::system("ls")` |
| Formatted output | `std::printf("%d items, %s\n", count, name)` |
| Formatted input | `std::scanf("%d %s", n, word)` |
| Character input | `std::getchar()`, `std::EOF` |

## Imports and C interoperability

You can import files by doing `import rand;`. Its globals and functions can be used by doing `rand::[name]`.

External C functions can be declared to be used like this:

```act
extern "math.h" float pow(float, float);

pow(2, 10);
```

## Errors and memory

```act
try {
    throw "oops";
} catch (e) {
    // ...
}

assert(x > 0, "message");
scope(exit) cleanup();
```

Division by zero, invalid array indices, and null pointer dereferences are caught as errors and the transpiler screams at you.

`scope(exit)` runs on `return`, `break`, and `continue`, but not when an error is thrown past it or when it fumbles the ball.

Memory can also be freed manually if you're feeling like it today:

```act
free(list);
free(node_ptr);
```

Freeing an array empties it; freeing a pointer releases it and sets it to `null`. You don't need to do that if Boehm GC is installed. 



### anything not stated above probably wont work.
