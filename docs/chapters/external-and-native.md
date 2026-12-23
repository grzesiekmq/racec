# Chapter 4 – External Functions and Native Integration

## 4.1 Introduction

Race supports external function declarations through the `extern fn` keyword.

External functions allow Race programs to interact with functionality implemented outside the language, including native libraries and C functions.

This mechanism is particularly useful for graphics programming, where APIs such as GLFW and OpenGL provide functionality that can be accessed from Race.

## 4.2 Declaring External Functions

An external function declaration specifies its name, parameters, and return type.

```rust
extern fn glfwInit() -> i32;

extern fn glfwTerminate() -> void;
```

The declaration does not contain a function body. It describes a function provided by an external implementation.

## 4.3 Function Parameters

External functions can accept parameters with explicitly declared types.

```rust
extern fn glfwCreateWindow(
    width: i32,
    height: i32,
    title: string,
    monitor: ptr,
    share: ptr
) -> ptr;
```

This declaration describes a function that receives window dimensions, a title, two pointer arguments, and returns a pointer.

## 4.4 Calling External Functions

After declaring an external function, it can be called from the program.

```rust
fn main() -> void {
    glfwInit();

    let window = glfwCreateWindow(
        1280,
        720,
        "Race",
        null,
        null
    );

    glfwMakeContextCurrent(window);
}
```

The example demonstrates how Race code can use GLFW to initialize the library and create a window.

## 4.5 Native Graphics Integration

Race can use external functions to access graphics APIs.

For example, the following declarations expose selected GLFW operations:

```rust
extern fn glfwMakeContextCurrent(window: ptr) -> void;

extern fn glfwWindowShouldClose(window: ptr) -> i32;

extern fn glfwSwapBuffers(window: ptr) -> void;

extern fn glfwPollEvents() -> void;

extern fn glfwSwapInterval(interval: i32) -> void;
```

These functions provide access to window management and event processing.

## 4.6 OpenGL Integration

External declarations can also expose OpenGL-related functionality.

```rust
extern fn glCreateShader(shaderType: i32) -> i32;

extern fn glCompileShader(shader: i32) -> void;

extern fn glCreateProgram() -> i32;

extern fn glAttachShader(program: i32, shader: i32) -> void;

extern fn glLinkProgram(program: i32) -> void;

extern fn glUseProgram(program: i32) -> void;
```

Race can use these declarations to create shaders and programs and activate them for rendering.

## 4.7 Custom Native Functions

External functions do not have to come from third-party libraries.

A project can expose its own native functionality through C functions.

For example:

```rust
extern fn init_opengl() -> i32;

extern fn clear_screen(
    r: f32,
    g: f32,
    b: f32,
    a: f32
) -> void;
```

This makes it possible to keep low-level platform-specific operations in native code while writing application logic in Race.

## 4.8 Graphics Application Example

The following example demonstrates a basic GLFW application using external functions.

```rust
extern fn glfwInit() -> i32;
extern fn glfwMakeContextCurrent(window: ptr) -> void;
extern fn glfwWindowShouldClose(window: ptr) -> i32;
extern fn glfwSwapBuffers(window: ptr) -> void;
extern fn glfwPollEvents() -> void;
extern fn glfwCreateWindow(
    width: i32,
    height: i32,
    title: string,
    monitor: ptr,
    share: ptr
) -> ptr;

extern fn init_opengl() -> i32;

extern fn clear_screen(
    r: f32,
    g: f32,
    b: f32,
    a: f32
) -> void;

fn main() -> void {
    glfwInit();

    let window = glfwCreateWindow(
        1280,
        720,
        "Race",
        null,
        null
    );

    glfwMakeContextCurrent(window);
    init_opengl();

    while (!glfwWindowShouldClose(window)) {
        clear_screen(0.0, 1.0, 0.0, 1.0);

        glfwSwapBuffers(window);
        glfwPollEvents();
    }
}
```

This example illustrates how Race can coordinate a native graphics application using external APIs.