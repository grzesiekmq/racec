# 🎄 racec — Native Compiler for the racelang language

> **Merry Christmas 2026 & Happy Coding!** 🎅✨  
> Welcome to the first alpha pre-release of `racec` — a holiday gift for systems programming and compiler enthusiasts!

**`racec`** is the official native compiler for the **racelang** (`.race`) programming language. Built from scratch in C on top of the **LLVM** backend, it compiles `.race` source files directly into fast, standalone native machine code (`.exe`).

## ✨ Features

- **Native Performance:** Powered by LLVM to emit optimized native executables without a VM or garbage collector overhead.
- **Direct C FFI:** Seamless interoperability with C libraries (`extern fn`), proven in real-time graphics using **GLFW** and **OpenGL**.
- **Value-Type Structs:** Clean syntax for nested data structures (`struct Vec3`, `struct Ray`, `struct Sphere`).
- **Editor Support:** Syntax highlighting and code formatting available via [racefmt](https://github.com).

## 🚀 Quick Start

### 1. Download
Grab the latest pre-built Windows x64 binary (`racec-windows-x64.zip`) from the [**Releases**](https://github.com) page and extract it to a folder of your choice (e.g., `C:\race\bin`).

### Prerequisites
- **Windows x64**
- **Clang** (via [MSYS2 UCRT64](https://msys2.org) or [LLVM](https://github.com)) available in your system `PATH` (along with `glfw3` for graphics examples).


*(Optional)* Add the extracted folder to your system `PATH` so you can invoke `racec` from any terminal.

### 2. Write your first program (`hello.race`)
```rust
extern fn puts(s: string) -> i32;

struct Vec3 {
    x: f32,
    y: f32,
    z: f32
}

fn main() -> void {
    let v: Vec3;
    v.x = 1.0;
    v.y = 2.0;
    v.z = 3.0;

    puts("Merry Christmas from Race!");
}
```

### 3. Compile & Run
```bash
racec hello.race
```

## 🛠️ Ecosystem

- **[racec](https://github.com)** — Official native compiler binaries, documentation, and issue tracker.
- **[racefmt](https://github.com)** — Syntax highlighter and formatter extension for `.race` files.

## ⚠️ Status (`v0.1.0-alpha`)

`racec` is currently in active early development (**pre-release**). Expect frequent updates, new language features, and diagnostic improvements. Found a bug or have a feature request? Feel free to open an [**Issue**](https://github.com)!

## 📄 License & Attribution

- `racec` compiler binaries are proprietary software © 2026 **grzesiekmq**.
- This software uses components of the **LLVM Project**, licensed under the [Apache License v2.0 with LLVM Exceptions](https://llvm.org).
