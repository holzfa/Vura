<div align="center">
<img src="assets/icon.svg" alt="Vura logo" width="128" height="128">

# Vura

**A statically typed, natively compiled language with Kotlin-style syntax and systems-level speed.**
No virtual machine. No garbage collector.

![Version](https://img.shields.io/badge/version-0.1.0-5980a6?style=flat-square)
![Status](https://img.shields.io/badge/status-work%20in%20progress-d14a08?style=flat-square)
![Target](https://img.shields.io/badge/target-LLVM-262d3a?style=flat-square&logo=llvm&logoColor=white)
![License](https://img.shields.io/badge/license-Unlicense-lightgrey?style=flat-square)

[Documentation](https://holzfa.github.io/Vura-Docs/#language) · [Examples](./examples/) · [Bloom compiler](https://github.com/holzfa/Bloom)

</div>

---


## Overview

Vura combines the readable syntax of a modern high-level language with the speed and predictable memory behavior of a systems language. Source code is compiled to LLVM IR and from there to native machine code. 

- **Clarity**: code reads the way it behaves
- **Simplicity**: few concepts, each with one clear job
- **Predictable**: no hidden allocations, no hidden control flow
- **Native performance**: no VM, no GC, no pauses

> [!WARNING]
> Vura is in early development. The syntax is still changing, and the compiler cannot build programs yet.


## A taste of Vura

```vura
from Std import println

fun main() {
    println("Hello, Vura!")
}
```

Variables, with inference where the value makes the type obvious:

```vura
val maxSpeed: Int = 200   // assigned once
var speed = 0             // reassignable
const MAX_PLAYERS = 4     // compile time constant
```

Structs are value types, classes are reference types:

```vura
struct Point {
    var x: Int
    var y: Int

    constructor(x: Int, y: Int) {
        self.x = x
        self.y = y
    }
}
// Or short:
// struct Point(var x: Int, var y: Int)

class Player(val name: String) {
    private var health: Int = 100

    fun takeDamage(amount: Int) {
        health -= amount
    }
}

val a = Point(1, 2)
val b = a                  // b is a copy

val hero = Player("Vura")  // lives on the heap
```

Traits and inheritance:

```vura
trait Printable {
    fun toText() -> String
}

class Dog : Printable {
    impl fun toText() -> String :> "Dog"
}
```

More in [`examples/`](examples/).


## Memory model

Vura has no garbage collector and no explicit pointers.

|                           Kind                           | Lives on | Copied on assignment |    Equality    |
| :------------------------------------------------------- | :------: | :------------------: | -------------- |
| ![Struct](assets/file/dark/structVura_dark.svg) `struct` | stack    | yes                  | by value       |
| ![Class](assets/file/dark/classVura_dark.svg) `class`    | heap     | no                   | by identity    |
| ![Enum](assets/file/dark/enumVura_dark.svg) `enum`       | stack    | yes                  | by value       |

Class instances are reference counted. The compiler inserts the counting at predictable places, and the destructor runs the moment the count reaches zero. Reference cycles are broken with `weak` references.


## Status

Vura is built together with its reference compiler **Bloom**, written in Kotlin.

|          Component            |       State      |
| ----------------------------- | ---------------- |
| Lexer                         | Done             |
| Parser                        | Done             |
| Type checker                  | Planned          |
| Language server               | Planned          |
| Editor Plugins(Jebrains, Zed) | WIP              |
| Code generation (LLVM)        | WIP              |
| Runtime (reference counting)  | Planned          |


## Examples

Source files use the `.vu` extension.

|                           File                            |                  Shows                   |
| --------------------------------------------------------- | ---------------------------------------- |
| [hello.vu](examples/hello.vu)                             | the entry point and printing             |
| [variables.vu](examples/variables.vu)                     | `val`, `var`, `const` and type inference |
| [control_flow.vu](examples/control_flow.vu)               | `if` expressions, `while`, `for`         |
| [structs_and_classes.vu](examples/structs_and_classes.vu) | value types versus reference types       |
| [traits.vu](examples/traits.vu)                           | traits and inheritance                   |
| [memory.vu](examples/memory.vu)                           | reference counting and `weak`            |


## Editor support

A plugin for JetBrains IDEs is currently working with syntax highlighting and project generation and detection. In the future it will add semantic colors, completion, hover information, go to definition and live error reporting for `.vu` files, eventually backed by a language server that shares its lexer, parser and type checker with the compiler.


## Contributing
Issues, discussions and propositions are all very welcome, thank you for helping.


## License

Released into the public domain under the [Unlicense](LICENSE).
