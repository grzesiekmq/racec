# Getting Started

## 1.1 What is Race?

Race is a compiled programming language designed for performance-oriented applications, particularly in the field of racing games and graphics programming.

The language is implemented in C and uses LLVM as its code generation backend. Its native compiler, `racec`, translates Race source files into standalone executable programs.

Race provides a compact syntax, static types, structures, and access to external libraries through function declarations.

## 1.2 The Race Compiler

The official compiler is called `racec`.

It compiles `.race` source files into native Windows executables.

Before using the compiler, make sure that Clang is installed and available through the system `PATH`.

## 1.3 Your First Race Program

Create a file named `hello.race`:

```rust
extern fn printf(format: string) -> i32;

fn main() -> void {
    let _ = printf("Hello from Race!\n");
}
```

This program declares an external function named `printf` and calls it from `main`.

## 1.4 Compiling the Program

Open a terminal in the directory containing `hello.race` and run:

```bash
racec hello.race
```

The compiler generates a native executable:

```text
hello.exe
```

## 1.5 Running the Program

Run the generated executable:

```bash
hello.exe
```

Expected output:

```text
Hello from Race!
```

You have now compiled and executed your first Race program.