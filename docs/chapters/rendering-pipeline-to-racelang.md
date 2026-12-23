# Chapter 31 – Connecting the Rendering Pipeline to RaceLang

## 31.1 RaceLang as the Rendering Layer

The goal of this project is to build a software ray tracer using RaceLang.

RaceLang provides the program structure, data declarations, control flow, and access to native functionality through external function declarations.

The renderer is organized around two cooperating layers:

- **RaceLang:** controls the rendering process, configures the scene, and coordinates the individual stages.
- **Native C components:** provide lower-level functionality such as asset loading, geometry processing, memory management, and operations not yet implemented directly in RaceLang.

This division allows the project to develop incrementally without requiring every subsystem to be implemented inside the language first.

## 31.2 Representing Rendering Data in RaceLang

RaceLang already supports structures and member access. These features provide a foundation for representing basic ray-tracing data.

For example, the following declarations describe a three-dimensional vector, a ray, and a sphere:

```rust
struct Vec3 {
    x: f32,
    y: f32,
    z: f32
}

struct Ray {
    origin: Vec3,
    direction: Vec3
}

struct Sphere {
    center: Vec3,
    radius: f32
}
```

These structures represent the basic geometric concepts used by the renderer.

The same approach can be extended to other rendering data as the language develops, including camera parameters, material properties, and scene configuration.

More complex data collections, such as mesh vertices and triangle indices, will require additional language or native-library support.

## 31.3 Connecting Native Components

RaceLang uses `extern fn` declarations to access functions implemented outside the language.

For example, the application already uses this mechanism to connect with GLFW and OpenGL:

```rust
extern fn glfwInit() -> i32;
extern fn glfwTerminate() -> void;

extern fn init_opengl() -> i32;

extern fn clear_screen(
    r: f32,
    g: f32,
    b: f32,
    a: f32
) -> void;
```

The declarations describe the functions available to the Race program. Their implementations are provided by native code and linked into the application.

The same integration approach can be used for future ray-tracing components.

Potential native interfaces include:

- Loading a 3D model.
- Reading mesh geometry.
- Allocating geometry buffers.
- Building a BVH.
- Performing operations on large geometry collections.
- Uploading the final image to an OpenGL texture.

These are planned interfaces, not existing RaceLang language features.

## 31.4 Organizing the Application

The Race program acts as the entry point and coordinates the rendering stages.

Conceptually, its responsibilities are:

1. Initialize the application and graphics context.
2. Initialize the native rendering components.
3. Load the vehicle asset.
4. Prepare the static scene.
5. Configure the camera and lighting.
6. Execute the rendering process.
7. Display the completed image.

The actual implementation will be distributed between RaceLang and native components according to the capabilities available at each stage.

RaceLang does not currently provide user-defined function implementations or general-purpose array support. Consequently, this architecture should not assume that all rendering operations can already be expressed directly in Race.

For now, the entry point can coordinate supported operations through external declarations. More functionality can move into RaceLang as the language evolves.

## 31.5 Preparing the Vehicle Scene

A vehicle model contains many meshes, vertices, triangles, materials, and textures.

These resources need to be prepared before the ray tracer starts generating camera rays.

A native asset-processing component can initially handle:

- Loading the model.
- Extracting mesh data.
- Resolving material references.
- Loading textures.
- Applying static transformations.
- Building the BVH.

RaceLang can then control the configuration of the resulting scene and initiate rendering through the available native interfaces.

This approach also creates a clear boundary between the language and the renderer's internal data representation.

## 31.6 The RaceLang Rendering Workflow

The complete application can be understood as the following sequence:

```text
RaceLang Program
       |
       v
Initialize GLFW and OpenGL
       |
       v
Initialize Native Components
       |
       v
Load Vehicle Asset
       |
       v
Prepare Static Scene
       |
       v
Build Acceleration Structures
       |
       v
Configure Camera and Lighting
       |
       v
Render Image
       |
       v
Upload Image to OpenGL Texture
       |
       v
Display Result
```

The CPU performs the ray-tracing calculations. OpenGL handles the presentation of the completed image in the application window.

This keeps the distinction between rendering and displaying explicit.

## 31.7 Implementation Roadmap

The integration should follow the actual development state of RaceLang.

**Stage 1 – Existing functionality**

Use the currently supported structures, variables, control flow, external declarations, and OpenGL bindings to organize the basic ray-tracing application.

**Stage 2 – Native geometry support**

Introduce native components for loading and storing mesh geometry. This provides a practical way to work with large collections of vertices and triangles before RaceLang has native array support.

**Stage 3 – Triangle intersection and BVH**

Connect the geometry representation to the ray-triangle intersection and acceleration systems.

**Stage 4 – Materials and textures**

Expose the necessary material and texture data to the rendering pipeline.

**Stage 5 – Complete vehicle rendering**

Combine the imported vehicle, camera, lighting, materials, and acceleration structures into a complete static scene.

**Stage 6 – Expand RaceLang**

As the language gains additional capabilities, progressively move suitable rendering operations from native code into RaceLang.

## 31.8 Conclusion

RaceLang does not need to implement every part of the renderer before it can control a useful graphics application.

Its current features already provide a foundation for structuring the application and connecting it to native graphics and computational components.

The native layer can initially handle complex data processing, while RaceLang coordinates the overall rendering workflow.

As the language develops, more of the renderer can be expressed directly in Race.

The long-term objective remains the same: use RaceLang to build a software ray tracer capable of rendering a complete racing vehicle as a static image.