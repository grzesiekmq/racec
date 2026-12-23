# Appendix C – Native Integration

## C.1 Introduction

One of the important capabilities of Race is its ability to interact with native code.

This allows Race applications to use existing libraries and system functionality without requiring every low-level operation to be implemented directly in the language.

Native integration is particularly important for graphics applications, where libraries such as GLFW and OpenGL provide functionality for window management and rendering.

## C.2 External Function Declarations

Race uses `extern fn` to declare functions implemented outside the language.

For example:

```rust
extern fn glfwInit() -> i32;
extern fn glfwTerminate() -> void;
```

These declarations tell the compiler about the functions that can be called from Race.

They do not provide the function implementations.

The corresponding native symbols must be available through the application's linking process or the native integration mechanism used by the compiler.

## C.3 Function Parameters and Return Types

An external declaration specifies the function's parameter list and return type.

For example:

```rust
extern fn glfwCreateWindow(
    width: i32,
    height: i32,
    title: string,
    monitor: ptr,
    share: ptr
) -> ptr;
```

The declaration describes the interface expected by the Race compiler.

The parameter types and return type must match the native function's calling interface. Incorrect declarations can lead to compilation errors or incorrect runtime behavior.

## C.4 Accessing GLFW

GLFW provides functionality for creating and managing application windows.

A Race application can access GLFW through external declarations:

```rust
extern fn glfwInit() -> i32;
extern fn glfwTerminate() -> void;

extern fn glfwCreateWindow(
    width: i32,
    height: i32,
    title: string,
    monitor: ptr,
    share: ptr
) -> ptr;

extern fn glfwMakeContextCurrent(window: ptr) -> void;
extern fn glfwSwapBuffers(window: ptr) -> void;
extern fn glfwPollEvents() -> void;
extern fn glfwWindowShouldClose(window: ptr) -> i32;
```

This allows the application to initialize GLFW, create a window, process events, and present rendered frames.

## C.5 Accessing OpenGL

OpenGL provides the graphics interface used to display the final ray-traced image.

Race can access OpenGL functionality through native bindings and helper components.

For example, the application may expose a simple screen-clearing function:

```rust
extern fn clear_screen(
    r: f32,
    g: f32,
    b: f32,
    a: f32
) -> void;
```

A native implementation can translate this call into the corresponding OpenGL operation.

This approach also allows custom C wrappers to expose more convenient interfaces to Race.

## C.6 Custom Native Components

Not every native function needs to come from an external library.

The project can also provide its own C implementations.

For example, a native helper could handle an operation that is not yet convenient to express in Race.

This is useful for:

- Image-buffer management.
- Model loading.
- Texture creation.
- Geometry processing.
- Other low-level operations.

The Race program can call these components through `extern fn` declarations, provided that their interfaces are supported by the compiler and correctly linked.

## C.7 Linking Native Libraries

Declaring an external function does not automatically provide its implementation.

The corresponding native library or object code must be available during the executable's linking stage.

For example, a graphics application may require GLFW, OpenGL, GLAD, and custom C helper files.

The exact dependencies depend on the functions used by the application.

## C.8 Interface Compatibility

Native integration requires careful agreement between Race types and native C types.

For example:

| Race type | Typical C equivalent |
|---|---|
| `i32` | `int32_t` |
| `f32` | `float` |
| `ptr` | `void*` |
| `string` | Character pointer interface |

These are conceptual correspondences. Actual compatibility depends on the compiler's ABI implementation, string representation, calling convention, and the native function signature.

A declaration should always reflect the real native interface.

## C.9 Conclusion

Native integration allows Race to cooperate with established C libraries and custom native components.

Through `extern fn`, Race applications can access functionality provided by GLFW, OpenGL, and other libraries.

This capability is especially valuable while the language is evolving. It allows graphics and ray-tracing applications to use mature native components while the corresponding functionality is gradually developed within Race itself.