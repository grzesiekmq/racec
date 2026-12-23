

# Chapter 28 – Memory Management and Data Layout

## 28.1 Why Memory Organization Matters

A software ray tracer processes large amounts of geometric and material data.

A detailed racing vehicle may contain:

- Thousands of vertices.
- Large triangle index buffers.
- Multiple material definitions.
- High-resolution textures.
- Bounding volume hierarchies.
- An image buffer containing the rendered result.

The way this information is stored can have a significant impact on performance.

Efficient memory organization reduces unnecessary data movement and helps the CPU access frequently used information.

## 28.2 Static Scene Data

In a static renderer, scene geometry does not change during rendering.

Once a model has been loaded and its transformations have been applied, the geometry can remain unchanged.

This creates an opportunity to separate data into two categories:

**Scene data**

- Mesh geometry.
- Vertex attributes.
- Materials.
- Textures.
- Object transformations.
- Acceleration structures.

**Rendering data**

- Camera parameters.
- Ray state.
- Intersection results.
- Temporary shading values.
- Accumulated pixel values.

Scene data can be prepared before rendering begins. Rendering data is used while calculating the final image.

This separation simplifies memory management and avoids unnecessary modifications to immutable scene information.

## 28.3 Array of Structures

Array of Structures (AoS) stores complete objects consecutively in memory.

For example, a vertex structure may contain:

```c
typedef struct {
    float x, y, z;
    float nx, ny, nz;
    float u, v;
} Vertex;
```

An array of vertices stores these structures one after another.

This representation is convenient because all attributes belonging to a vertex are grouped together.

It is useful when an operation needs several attributes of the same vertex.

## 28.4 Structure of Arrays

Structure of Arrays (SoA) stores each attribute in a separate array.

Instead of storing complete vertex structures, the renderer maintains separate arrays for:

- Positions.
- Normals.
- Texture coordinates.

For example:

```c
typedef struct {
    float *positions;
    float *normals;
    float *texcoords;
} MeshData;
```

This representation can be useful when operations process one attribute across many vertices.

It may also improve SIMD processing and reduce unnecessary memory transfers.

However, SoA is not automatically faster in every situation. The best layout depends on the operations performed by the renderer.

## 28.5 Cache Locality

Modern CPUs use several levels of cache to reduce the time required to access frequently used data.

Spatial locality means that accessing one memory location makes nearby locations likely to be accessed soon.

Temporal locality means that recently accessed data is likely to be accessed again.

A renderer can benefit from both properties.

For example, processing consecutive pixels in a row provides good spatial locality for the output image buffer.

Similarly, storing triangle data in compact arrays can improve access patterns during intersection testing.

Randomly accessing large collections of unrelated objects may result in more cache misses.

## 28.6 Memory Allocation

Repeated memory allocation during rendering can introduce unnecessary overhead.

A better approach is to allocate large buffers before the rendering process begins.

Typical allocations include:

- Image buffers.
- Geometry arrays.
- BVH node arrays.
- Triangle index arrays.
- Temporary traversal stacks.

If the renderer knows the required capacities in advance, it can allocate memory once and reuse it.

This also makes memory ownership easier to understand.

## 28.7 Memory Ownership and Lifetime

Every allocated resource should have a clearly defined owner and lifetime.

For example:

- The scene owns its meshes.
- Each mesh owns or references its geometry buffers.
- The renderer owns its output image buffer.
- The asset loader creates resources and transfers ownership to the scene.

The exact ownership rules depend on the implementation.

The important principle is that every allocation must have a predictable cleanup point.

This prevents memory leaks and accidental double releases.

## 28.8 BVH Memory Layout

A BVH can contain thousands or millions of nodes.

Storing nodes as individually allocated objects connected through pointers is convenient, but may produce scattered memory access.

An alternative is to store nodes in a contiguous array.

Each node can contain:

- Bounding box minimum.
- Bounding box maximum.
- Child node indices.
- Primitive range information for leaf nodes.

Using integer indices instead of pointers can simplify serialization and improve memory locality.

It also makes the hierarchy easier to inspect and debug.

## 28.9 Texture Memory

Textures often consume a significant portion of a renderer's memory.

A texture's approximate uncompressed storage requirement is:

\[
M = W \times H \times C \times B
\]

Where:

- \(W\) is texture width.
- \(H\) is texture height.
- \(C\) is the number of channels.
- \(B\) is the number of bytes per channel.

For example, an RGBA texture with 2048 × 2048 pixels and 8 bits per channel requires approximately 16 MiB of uncompressed pixel storage.

Multiple textures and mipmap levels can increase this requirement considerably.

A renderer should therefore avoid unnecessary copies and release resources that are no longer needed.

## 28.10 The Output Image Buffer

The final image is typically stored in a contiguous pixel buffer.

For an image with width \(W\), height \(H\), and four channels per pixel, the linear pixel index is:

\[
i = yW + x
\]

The corresponding channel offset is:

\[
o = 4i
\]

The four consecutive values represent the pixel's color channels, commonly red, green, blue, and alpha.

The exact representation depends on the selected pixel format.

For example, the renderer may accumulate floating-point radiance values and convert them into an 8-bit RGBA buffer only after tone mapping.

This avoids losing HDR information during lighting calculations.

## 28.11 Static Rendering Pipeline

A static renderer can organize its work into distinct phases:

1. Load scene assets.
2. Allocate geometry and texture memory.
3. Prepare materials.
4. Calculate object transformations.
5. Build acceleration structures.
6. Initialize the camera.
7. Allocate the output image.
8. Render all pixels.
9. Apply tone mapping and color conversion.
10. Display or save the completed image.

Once the scene has been prepared, the renderer can process the image without modifying its geometry.

This is a straightforward architecture for offline rendering.

## 28.12 A Practical Memory Roadmap for Race

A suitable development sequence is:

1. Define clear ownership rules for scene resources.
2. Store mesh geometry in contiguous buffers.
3. Store BVH nodes in arrays.
4. Allocate the image buffer before rendering.
5. Avoid temporary allocations inside pixel loops.
6. Separate immutable scene data from temporary rendering data.
7. Measure memory consumption for large assets.
8. Add resource cleanup and validation.

These improvements provide a stable foundation for rendering complex static scenes.

## 28.13 Looking Ahead

Efficient memory management helps the renderer process large scenes without unnecessary overhead.

The next important step is validating rendering results.

A renderer can produce an image that looks plausible while still containing incorrect intersections, normals, lighting calculations, or color conversions.

The next chapter examines testing and validation techniques for a physically based software renderer.

