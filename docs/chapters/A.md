# Appendix A – RaceLang Language Reference

## A.1 Overview

Race is a compiled, imperative programming language designed for applications involving graphics, simulation, and racing game technology.

Programs are compiled using the native Race compiler, `racec`, which generates native executables through an LLVM-based compilation pipeline.

This appendix summarizes the language constructs currently available in Race.

## A.2 Program Structure

A Race program uses `main` as its entry point.

```rust
fn main() -> void {
    // Program statements
}
```

The `main` function is the entry point of the application. User-defined function implementations are not currently supported.

## A.3 External Function Declarations

External functions provide access to functionality implemented outside Race.

```rust
extern fn glfwInit() -> i32;
extern fn glfwTerminate() -> void;
```

An external declaration specifies the function name, parameter types, and return type.

The implementation must be provided by a linked native library or application component.

## A.4 Variables

Variables are declared using `let`.

```rust
let width = 1280;
let height = 720;
```

Variables can also have explicit type annotations:

```rust
let position: Vec3;
```

The supported type and initialization combinations depend on the compiler implementation.

## A.5 Basic Types

The language currently includes the following types:

| Type | Description |
|---|---|
| `void` | No return value |
| `bool` | Boolean value |
| `i32` | 32-bit integer |
| `f32` | 32-bit floating-point value |
| `string` | String value |
| `ptr` | Pointer |

## A.6 Structures

Structures group related data into named fields.

```rust
struct Vec3 {
    x: f32,
    y: f32,
    z: f32
}
```

A structure can contain fields of supported types, including other structures.

## A.7 Member Access

Structure fields can be accessed using the dot operator.

```rust
let position: Vec3;

position.x = 1.0;
position.y = 2.0;
position.z = 3.0;
```

A structure value can also be copied into a local variable, modified, and assigned back.

## A.8 Control Flow

Race provides conditional execution through `if` and repetition through `while`.

```rust
if (width > 0) {
    width -= 1;
}
```

```rust
while (width > 0) {
    width -= 1;
}
```

## A.9 Operators

Race supports arithmetic, comparison, and logical operations used by its implemented expressions.

The exact operator set and precedence should be verified against the current lexer and parser before treating this appendix as an exhaustive language specification.

## A.10 Compilation

Race source files use the `.race` extension.

A program can be compiled with:

```bash
racec main.race
```

The compiler generates a native executable. Clang must be available in the system PATH for the compilation process.

## A.11 Native Integration

Race can access native functionality through external declarations.

This mechanism allows applications to use libraries such as GLFW and OpenGL, as well as custom C components.

It is particularly useful for graphics applications where native libraries provide low-level operations and Race coordinates the application logic.

## A.12 Current Language Scope

Race is actively evolving. This reference describes the language as implemented at the time of writing.

Features such as user-defined function implementations, general-purpose arrays, and additional language constructs are outside the scope of this reference until they are implemented and verified.

For the latest compiler information, consult the official Race compiler repository and its release documentation.