# Chapter 2 – Language Basics

## 2.1 Program Structure

A Race program currently uses an imperative programming model.

The `main` function is the program entry point. Its body contains the instructions executed by the program.

```rust
fn main() -> void {
    let width = 640;
    let height = 480;
}
```

## 2.2 Variables

Variables are declared using the `let` keyword.

```rust
let width = 640;
let height = 480;
```

Variables can also be declared with an explicit type:

```rust
let position: Vec3;
```

## 2.3 Data Types

The following types are used in the current Race examples:

| Type | Description |
|---|---|
| `void` | No return value |
| `bool` | Boolean value |
| `i32` | 32-bit integer |
| `f32` | 32-bit floating-point number |
| `string` | String value |
| `ptr` | Pointer |

## 2.4 Structures

Structures group related data into a single type.

They are declared using the `struct` keyword.

```rust
struct Vec3 {
    x: f32,
    y: f32,
    z: f32
}
```

A structure variable is declared using its type:

```rust
let position: Vec3;
```

## 2.5 Accessing Structure Fields

Structure fields are accessed using the dot operator.

```rust
position.x = 10.0;
position.y = 0.0;
position.z = 0.0;
```

Fields can also be read and assigned to other variables:

```rust
let x = position.x;
let y = position.y;
let z = position.z;
```

## 2.6 Nested Structures

A structure can contain fields of another structure type.

```rust
struct Ray {
    origin: Vec3,
    direction: Vec3
}

struct Sphere {
    center: Vec3,
    radius: f32
}
```

This makes it possible to represent more complex data models using smaller structures.

## 2.7 Modifying Nested Structure Data

A nested structure field can be copied into a local variable, modified, and assigned back.

```rust
let origin = ray.origin;

origin.x = 0.0;
origin.y = 0.0;
origin.z = 0.0;

ray.origin = origin;
```

This pattern is useful when working with nested structures.

## 2.8 Imperative Programming

Race programs use sequential instructions to manipulate data and control execution.

For example:

```rust
let x = 10;
let y = 20;

let result = x + y;
```

The program executes each statement in order.

Control flow, including conditional statements and loops, is covered in the next chapter.

## 2.9 External Functions

Race supports declarations for functions provided by external libraries.

They use the `extern fn` syntax.

```rust
extern fn glfwInit() -> i32;

extern fn glfwTerminate() -> void;
```

External functions allow Race programs to interact with native libraries and system APIs.

Their usage is covered in a separate chapter.