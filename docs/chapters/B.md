# Appendix B – Development Environment

## B.1 Introduction

Developing Race applications requires a working Race compiler and the native compilation tools used by its backend.

This appendix describes the development environment used throughout the book, with Windows 11 and MSYS2 as the primary reference platform.

## B.2 Operating System

The development environment used for the project consists of:

- Windows 11 (64-bit)
- MSYS2
- UCRT64 environment
- GCC for building the Race compiler
- LLVM infrastructure
- Clang for compiling Race programs

Other operating systems may be supported depending on the compiler build and available native dependencies.

## B.3 MSYS2

MSYS2 provides a Unix-like development environment on Windows, including package management and native development tools.

The UCRT64 environment is used for building the native Race compiler.

It provides access to GCC, LLVM-related tools, headers, libraries, and other development utilities.

## B.4 Building the Race Compiler

The Race compiler is implemented in C.

GCC is used to compile the compiler itself. LLVM provides the infrastructure used by the compiler's code-generation pipeline.

The compiler's build process is separate from compiling an application written in Race.

This distinction is important:

- GCC builds `racec`.
- `racec` compiles Race source files.
- Clang is invoked by the Race compiler to produce the native executable.

## B.5 Clang Configuration

Clang must be available through the system PATH.

To check the installation, open a terminal and execute:

```bash
clang --version
```

If the command is recognized, the compiler is available to applications that invoke it through the system environment.

The Race compiler uses Clang internally, so users do not normally need to invoke Clang manually for each Race source file.

## B.6 Compiling a Race Program

After installing and configuring the required tools, create a source file with the `.race` extension.

For example, `hello.race`:

```rust
extern fn printf(format: string) -> i32;

fn main() -> void {
    let _ = printf("Hello from Race!\n");
}
```

Compile the program using:

```bash
racec hello.race
```

The compiler generates a native executable.

The resulting executable can then be run directly from the terminal.

## B.7 Graphics Dependencies

Applications using graphics functionality require additional native dependencies.

The examples in this book use GLFW and OpenGL.

Depending on the application, the development environment may need:

- GLFW headers and libraries.
- OpenGL development libraries.
- GLAD or another OpenGL function loader.
- Native helper components used by the examples.

These dependencies must be available to the native compilation and linking process.

Race accesses their functionality through external function declarations.

## B.8 Verifying the Environment

Before working through the graphics examples, verify that the essential tools are available:

```bash
gcc --version
clang --version
```

For graphics applications, also verify that the required GLFW and OpenGL dependencies are installed and accessible.

A working compiler installation does not automatically guarantee that every graphics example can be built. Each example may require additional native libraries or helper components.

## B.9 Conclusion

The Race development environment combines a native C compiler, LLVM infrastructure, Clang, and the Race compiler itself.

GCC is used to build the compiler, while Clang is used internally when compiling Race applications.

Once these components are configured correctly, the same environment can be used to develop both simple Race programs and graphics applications connected to native libraries.