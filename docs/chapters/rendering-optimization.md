

# Chapter 21 – Parallel Rendering and Performance Optimization

## 21.1 Why Performance Matters

A software ray tracer performs a large number of calculations for every rendered image.

For each pixel, it may need to:

- Generate camera rays.
- Test rays against scene geometry.
- Calculate surface intersections.
- Evaluate materials.
- Trace shadow rays.
- Generate reflection and refraction rays.
- Accumulate lighting contributions.

The computational cost increases with image resolution, geometric complexity, and the number of samples per pixel.

A simple scene containing one sphere is inexpensive to render. A detailed racing vehicle with thousands of triangles, multiple materials, and complex lighting requires substantially more work.

Performance optimization is therefore an important part of the renderer's architecture.

## 21.2 The Cost of Rendering

A useful starting point is to understand the main factors affecting rendering time.

The approximate workload depends on:

\[
W \propto P \times S \times C
\]

Where:

- \(P\) is the number of pixels.
- \(S\) is the number of samples per pixel.
- \(C\) represents the average computational cost of a sample.

This is a simplified model. The actual cost also depends on scene complexity, ray depth, intersection efficiency, and memory access patterns.

For example, doubling the image width and height produces four times as many pixels. If the number of samples per pixel remains unchanged, the rendering workload can increase by approximately four times.

## 21.3 Independent Pixel Rendering

One of the most useful properties of ray tracing is that pixels can usually be rendered independently.

A pixel's initial camera rays do not need information from neighboring pixels. Each pixel can calculate its own color and write the result into its assigned location in the image buffer.

This makes ray tracing particularly suitable for parallel execution.

The image can be divided into smaller tasks, with each task responsible for rendering a portion of the image.

For example:

- Worker 1 renders the first image region.
- Worker 2 renders another region.
- Worker 3 processes a third region.
- Worker 4 processes the remaining region.

After all tasks finish, their results form the complete image.

## 21.4 Multithreading

Multithreading allows multiple CPU threads to execute rendering tasks concurrently.

A basic architecture consists of:

1. An image buffer shared by rendering workers.
2. A collection of independent pixel or tile tasks.
3. Multiple worker threads.
4. A synchronization mechanism for task completion.

The image buffer can be shared because each worker writes to a different region.

However, shared memory still requires careful design. Workers must not write to the same pixel simultaneously unless the operation is explicitly synchronized.

The renderer should also avoid unnecessary synchronization inside the innermost rendering loop. Excessive locking can reduce the performance gained from parallel execution.

## 21.5 Image Tiling

Instead of assigning individual pixels to workers, the renderer can divide the image into rectangular tiles.

For example, a 1280 × 720 image could be divided into smaller regions of 32 × 32 pixels.

Each tile becomes an independent rendering task.

<AsyncImage query="computer graphics ray tracing image rendering tiled image grid visualization" aspectRatio="16:9" width="100%" maxHeight={220}/>

Tiling offers several advantages:

- Tasks contain groups of nearby pixels.
- Workers can process contiguous regions of memory.
- Task scheduling becomes easier.
- The renderer can distribute work dynamically.

Tile size matters. Very small tiles create scheduling overhead, while very large tiles may cause some workers to remain idle while others finish their work.

The best size depends on the CPU, scene, and rendering workload.

## 21.6 Load Balancing

Not every region of an image requires the same amount of computation.

Some pixels may miss all geometry and return a background color immediately. Others may intersect complex objects and generate many secondary rays.

If rendering tasks are assigned statically, one worker may finish much earlier than another.

Dynamic task scheduling can help solve this problem.

Instead of assigning all work in advance, workers obtain another tile whenever they finish their current task.

This allows available CPU resources to remain productive for longer.

## 21.7 Memory Access Patterns

Rendering performance is influenced not only by calculations but also by memory access.

Modern CPUs are significantly faster at accessing data already available in their cache than at repeatedly retrieving data from main memory.

A renderer should therefore organize its data to support predictable and efficient access.

Important considerations include:

- Contiguous pixel buffers.
- Compact geometry representations.
- Avoiding unnecessary memory allocations.
- Reusing temporary data where practical.
- Processing nearby pixels together.

For example, writing consecutive pixels into a contiguous image buffer is generally more cache-friendly than accessing unrelated memory locations.

## 21.8 Data-Oriented Design

Data-oriented design focuses on how data is stored and accessed rather than organizing everything around individual objects.

For a ray tracer, this can be particularly important when processing large numbers of triangles.

A traditional representation may store each triangle as a separate structure containing three vertices and additional attributes.

Another approach is to store related attributes in separate contiguous arrays.

These approaches are commonly described as:

- Array of Structures (AoS).
- Structure of Arrays (SoA).

The choice affects cache behavior, memory bandwidth, and the ability to process multiple values efficiently.

There is no universally best representation. The renderer should use measurements to determine which organization works better for its workload.

## 21.9 SIMD and Vectorization

SIMD stands for Single Instruction, Multiple Data.

It allows a processor to perform the same operation on multiple data values using one instruction.

For example, a CPU may process several floating-point values together rather than calculating each one independently.

Ray tracing offers opportunities for SIMD because many calculations have similar structure.

Potential candidates include:

- Vector arithmetic.
- Bounding-box intersection tests.
- Groups of ray-triangle tests.
- Pixel processing.

However, efficient vectorization requires suitable data layouts and predictable execution.

Divergent control flow can reduce SIMD efficiency. For example, different rays may intersect different objects and follow different execution paths.

## 21.10 GPU Acceleration

Although this book focuses on software ray tracing, GPUs provide another important approach to rendering performance.

A GPU contains many processing units designed to execute large numbers of similar operations concurrently.

Ray tracing workloads can benefit from this architecture, particularly when large groups of rays perform comparable calculations.

GPU acceleration introduces additional challenges:

- Data transfer between CPU and GPU.
- GPU memory management.
- Shader programming.
- Parallel execution constraints.
- Synchronization between rendering stages.

A software renderer remains valuable even when GPU acceleration is available. It provides a clear reference implementation and allows rendering algorithms to be tested independently of a graphics API.

## 21.11 Measuring Performance

Optimization should be based on measurement rather than assumptions.

A renderer should record useful metrics, such as:

- Total rendering time.
- Time spent generating camera rays.
- Time spent on intersection tests.
- Number of traced rays.
- Number of samples per pixel.
- Number of geometry intersection tests.

These measurements help identify the most expensive parts of the renderer.

For example, if most of the rendering time is spent testing rays against triangles, improving material calculations will have little effect on total performance.

Optimization should target the actual bottleneck.

## 21.12 A Practical Optimization Roadmap for Race

The rendering architecture can evolve incrementally:

1. Establish a correct single-threaded renderer.
2. Measure rendering time.
3. Organize pixel storage into contiguous buffers.
4. Introduce image tiles.
5. Add a worker-thread system.
6. Implement dynamic task scheduling.
7. Optimize geometry storage and intersection routines.
8. Investigate SIMD for suitable calculations.
9. Consider GPU acceleration as a separate rendering backend.

The first priority is correctness and a measurable baseline. Parallel execution should be introduced only after the single-threaded renderer has a reliable structure.

## 21.13 Looking Ahead

A fast renderer needs more than parallel execution. It also needs efficient algorithms for finding geometric intersections.

As the scene grows from a simple sphere to a complete racing vehicle, testing every ray against every triangle becomes increasingly expensive.

The next chapter examines how spatial acceleration structures, particularly Bounding Volume Hierarchies, can reduce the number of intersection tests.

