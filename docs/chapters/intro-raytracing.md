# Chapter 7 – Introduction to Ray Tracing

## 7.1 What Is Ray Tracing?

Ray tracing is a rendering technique that simulates the paths of light rays to determine how objects appear in an image.

In a basic software ray tracer, a ray is generated for each pixel. The program checks whether the ray intersects an object in the scene and calculates the resulting pixel color.

Race can be used to implement this process using structures, arithmetic expressions, conditional statements, and loops.

## 7.2 Representing a Ray

A ray is defined by two three-dimensional vectors:

- Origin – the starting position of the ray.
- Direction – the direction in which the ray travels.

A Race structure can represent this data:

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
```

The mathematical representation of a ray is:

\[
P(t) = O + tD
\]

Where:

- \(P(t)\) is a point along the ray.
- \(O\) is the ray origin.
- \(D\) is the ray direction.
- \(t\) is the distance parameter along the ray.

## 7.3 Representing a Sphere

A sphere is defined by its center and radius.

```rust
struct Sphere {
    center: Vec3,
    radius: f32
}
```

For example:

```rust
let sphere: Sphere;

sphere.radius = 1.0;

let center = sphere.center;

center.x = 0.0;
center.y = 0.0;
center.z = -5.0;

sphere.center = center;
```

This places the sphere in front of a ray originating at the coordinate origin and pointing along the negative Z axis.

## 7.4 Generating Ray Directions

A ray tracer needs to generate a direction for each pixel.

The pixel coordinates can be mapped to normalized screen coordinates.

```rust
let u = (x / width) * 2.0 - 1.0;
let v = (y / height) * 2.0 - 1.0;
```

The direction is then constructed:

```rust
dir.x = u;
dir.y = -v;
dir.z = -1.0;
```

To normalize the direction vector, calculate its length:

\[
L = \sqrt{x^2 + y^2 + z^2}
\]

Then divide each component by the length:

```rust
let length = sqrtf(
    dir.x * dir.x +
    dir.y * dir.y +
    dir.z * dir.z
);

dir.x = dir.x / length;
dir.y = dir.y / length;
dir.z = dir.z / length;
```

The resulting vector has a length of approximately 1.

## 7.5 Ray-Sphere Intersection

One of the simplest ray tracing operations is determining whether a ray intersects a sphere.

A sphere is described by:

\[
(P-C)\cdot(P-C)=r^2
\]

Where:

- \(P\) is a point on the sphere.
- \(C\) is the sphere center.
- \(r\) is the sphere radius.

Substituting the ray equation into the sphere equation produces a quadratic equation:

\[
at^2+bt+c=0
\]

The coefficients are:

\[
a=D\cdot D
\]

\[
b=2(O-C)\cdot D
\]

\[
c=(O-C)\cdot(O-C)-r^2
\]

## 7.6 Calculating the Discriminant

The discriminant determines the number of real solutions to the quadratic equation.

\[
\Delta=b^2-4ac
\]

- If \(\Delta < 0\), there is no real intersection.
- If \(\Delta = 0\), the ray touches the sphere.
- If \(\Delta > 0\), there are two real intersection parameters.

The square root can be calculated using an external mathematical function:

```rust
extern fn sqrtf(value: f32) -> f32;
```

Example:

```rust
let sqrt_delta = sqrtf(delta);
```

## 7.7 Finding the Intersection Point

The quadratic equation has two possible solutions:

\[
t_1=\frac{-b-\sqrt{\Delta}}{2a}
\]

\[
t_2=\frac{-b+\sqrt{\Delta}}{2a}
\]

The smaller positive solution represents the nearest intersection in front of the ray origin.

Once a valid \(t\) is found, the intersection point can be calculated:

\[
P=O+tD
\]

In Race:

```rust
let hit_point: Vec3;

hit_point.x = origin.x + dir.x * t;
hit_point.y = origin.y + dir.y * t;
hit_point.z = origin.z + dir.z * t;
```

## 7.8 Calculating the Surface Normal

The surface normal of a sphere at the intersection point is the vector from the sphere center to that point.

\[
N=P-C
\]

In Race:

```rust
let normal: Vec3;

normal.x = hit_point.x - center.x;
normal.y = hit_point.y - center.y;
normal.z = hit_point.z - center.z;
```

For a unit sphere, this vector is already normalized when the intersection point is accurate.

For a sphere with another radius, normalize the normal vector before using it for lighting or shading.

## 7.9 Visualizing the Normal

A surface normal can be converted into an RGB color.

For a normalized normal with components in the range \([-1,1]\), each component can be mapped to \([0,1]\):

\[
Color=\frac{N+1}{2}
\]

In Race:

```rust
let color: Vec3;

color.x = (normal.x + 1.0) * 0.5;
color.y = (normal.y + 1.0) * 0.5;
color.z = (normal.z + 1.0) * 0.5;
```

This produces a simple normal visualization, where surface orientation determines the pixel color.

## 7.10 Summary

This chapter introduced the fundamental operations of a basic ray tracer:

1. Representing rays and spheres with structures.
2. Generating directions for image pixels.
3. Normalizing direction vectors.
4. Calculating ray-sphere intersections.
5. Finding intersection points.
6. Calculating surface normals.
7. Converting normals into pixel colors.

These operations form the mathematical foundation for more advanced rendering techniques.