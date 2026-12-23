# Chapter 5 – Data Structures for Graphics

## 5.1 Introduction

Graphics programming often requires working with structured data.

In 3D applications, common data includes positions, directions, geometric objects, and colors.

Race structures provide a way to organize this information into reusable data types.

## 5.2 The Vec3 Structure

A three-dimensional vector can be represented using three floating-point components.

```rust
struct Vec3 {
    x: f32,
    y: f32,
    z: f32
}
```

The `Vec3` structure is useful for representing positions, directions, and other three-dimensional values.

A variable can be declared as follows:

```rust
let position: Vec3;
```

Its components can then be assigned individually:

```rust
position.x = 10.0;
position.y = 0.0;
position.z = 0.0;
```

## 5.3 The Ray Structure

A ray consists of an origin and a direction.

Both values can be represented using `Vec3`.

```rust
struct Ray {
    origin: Vec3,
    direction: Vec3
}
```

A ray variable can be initialized through its fields:

```rust
let ray: Ray;

let origin = ray.origin;

origin.x = 0.0;
origin.y = 0.0;
origin.z = 0.0;

ray.origin = origin;
```

The direction can be assigned in the same way:

```rust
let direction = ray.direction;

direction.x = 0.0;
direction.y = 0.0;
direction.z = -1.0;

ray.direction = direction;
```

## 5.4 The Sphere Structure

A sphere can be represented by its center position and radius.

```rust
struct Sphere {
    center: Vec3,
    radius: f32
}
```

The center uses the `Vec3` type, while the radius is a floating-point value.

Example:

```rust
let sphere: Sphere;

sphere.radius = 1.0;

let center = sphere.center;

center.x = 0.0;
center.y = 0.0;
center.z = -5.0;

sphere.center = center;
```

## 5.5 Working with Multiple Structures

Structures can be combined to represent a simple ray tracing scene.

```rust
let ray: Ray;
let sphere: Sphere;
let position: Vec3;
```

The `Ray` describes the viewing ray, while the `Sphere` represents a geometric object in the scene.

The `Vec3` type provides a common representation for their spatial data.

## 5.6 Structure Data in Graphics Programming

The same approach can be extended to other graphics-related data types.

For example, structures can represent:

- Camera positions and directions.
- Object positions.
- Surface normals.
- Light positions.
- Geometric primitives.

This makes structures an important part of organizing graphics applications written in Race.