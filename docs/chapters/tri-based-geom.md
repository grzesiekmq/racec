# Chapter 9 – Triangle-Based Geometry

## 9.1 Introduction

A sphere is a useful starting point for learning ray tracing, but complex 3D models require a more flexible representation of geometry.

Most 3D models, including cars, are represented using polygon meshes.

A polygon mesh consists of vertices and faces. In triangle-based rendering, each face is represented by three vertices.

This chapter introduces the concepts required to extend a basic ray tracer from spheres to triangle meshes.

## 9.2 Triangle Representation

A triangle is defined by three points in 3D space.

Each point can be represented using the `Vec3` structure.

Conceptually, a triangle contains:

- Vertex A
- Vertex B
- Vertex C

In Race, its data can be represented as:

```rust
struct Triangle {
    a: Vec3,
    b: Vec3,
    c: Vec3
}
```

*Implementation status: this is a proposed structure for the next development stage, not a claim that Triangle is already supported in the current renderer.*

## 9.3 Triangle Meshes

A mesh is a collection of triangles that together represent a 3D object.

For example, a car model can contain separate mesh parts:

- Body
- Wheels
- Windows
- Interior
- Lights

Each mesh part can contain many triangles.

This representation allows a ray tracer to work with complex objects using a common geometric primitive.

## 9.4 Ray-Triangle Intersection

To render a triangle mesh, the ray tracer needs to determine whether a ray intersects an individual triangle.

One commonly used method is the Möller–Trumbore intersection algorithm.

It calculates whether a ray intersects a triangle using:

- Ray origin
- Ray direction
- Triangle vertices
- Intersection distance
- Barycentric coordinates

The barycentric coordinates describe the intersection position relative to the triangle's vertices.

## 9.5 Why Triangle Intersection Matters

Once ray-triangle intersection is implemented, the renderer can work with geometry imported from conventional 3D models.

Instead of testing only a sphere, it can test the triangles that make up a mesh.

This is the foundation for rendering detailed objects such as cars.

## 9.6 From Triangles to Acceleration Structures

Testing every triangle individually becomes increasingly expensive as mesh complexity grows.

A detailed car model can contain a large number of triangles.

The next step is therefore to introduce spatial acceleration structures.

Two important concepts are:

- Axis-Aligned Bounding Boxes (AABB)
- Bounding Volume Hierarchies (BVH)

These structures reduce the number of triangle intersection tests required during rendering.

## 9.7 Summary

Triangle-based geometry is an important milestone in the development of a software ray tracer.

It provides the foundation for:

1. Representing polygon meshes.
2. Loading complex 3D geometry.
3. Rendering individual mesh parts.
4. Building acceleration structures.
5. Rendering complete vehicle models.