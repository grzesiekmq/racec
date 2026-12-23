# Chapter 12 – Surface Normals and Geometric Orientation

## 12.1 What Is a Surface Normal?

A surface normal is a vector perpendicular to a surface at a given point.

It describes the orientation of the surface and provides essential information for lighting calculations.

For a sphere, the normal at a point on its surface points outward from the sphere's center.

For a triangle, the normal is perpendicular to the plane defined by its three vertices.

Surface normals are used in many rendering operations, including:

- Diffuse lighting.
- Specular reflection.
- Shading calculations.
- Surface orientation tests.
- Geometric intersection processing.

## 12.2 Calculating a Triangle Normal

Consider a triangle with three vertices:

\[
A,\ B,\ C
\]

Two edge vectors can be calculated:

\[
E_1 = B-A
\]

\[
E_2 = C-A
\]

The cross product of these vectors produces a vector perpendicular to the triangle:

\[
N = E_1 \times E_2
\]

The resulting vector is the geometric normal.

To obtain a unit normal, normalize it:

\[
\hat{N} = \frac{N}{\|N\|}
\]

A normalized vector has a length of one.

This makes it suitable for calculations involving angles and lighting.

## 12.3 The Cross Product and Vertex Order

The order of the triangle vertices affects the direction of its normal.

For example:

\[
(B-A)\times(C-A)
\]

produces the opposite direction from:

\[
(C-A)\times(B-A)
\]

This is important because the renderer needs a consistent convention for determining which side of a surface is facing outward.

Incorrect vertex ordering can result in inverted normals and unexpected lighting.

## 12.4 Geometric and Shading Normals

There are two important types of normals in rendering.

**Geometric normal**

The geometric normal describes the actual orientation of the triangle's surface.

It is calculated from the triangle's vertices.

**Shading normal**

The shading normal determines how lighting calculations are performed.

It can differ from the geometric normal to create smoother visual transitions between adjacent triangles.

For example, a low-polygon sphere may consist of relatively flat triangles. Using interpolated vertex normals can make its surface appear smoother.

The geometric surface remains unchanged; only the shading calculation is modified.

## 12.5 Barycentric Interpolation

When a ray intersects a triangle, the intersection point can be represented using barycentric coordinates.

For triangle vertices \(A\), \(B\), and \(C\):

\[
P = \alpha A + \beta B + \gamma C
\]

Where:

\[
\alpha+\beta+\gamma=1
\]

The coefficients describe the position of the intersection point relative to the triangle's vertices.

If each vertex has a shading normal, those normals can be interpolated:

\[
N = \alpha N_A+\beta N_B+\gamma N_C
\]

The interpolated normal should then be normalized.

This technique allows smooth shading across a mesh.

## 12.6 Why Normals Matter for Car Rendering

A car model contains many different surface shapes:

- Curved body panels.
- Flat glass surfaces.
- Wheel surfaces.
- Rounded lights.
- Interior components.

The orientation of these surfaces determines how they respond to light.

For example, the same material can appear bright on a surface facing a light source and dark on a surface facing away from it.

Correct normals are therefore essential for producing convincing lighting and preserving the shape of the model.

## 12.7 Planned Implementation in Race

The normal-processing implementation will follow these steps:

1. Calculate triangle edge vectors.
2. Implement the vector cross product.
3. Calculate geometric triangle normals.
4. Normalize normal vectors.
5. Associate normals with mesh geometry.
6. Add interpolated shading normals.
7. Use normals in lighting calculations.

The implementation will build on Race's existing vector and structure support. Features requiring triangle arrays and mesh storage will be introduced when those capabilities are available.

## 12.8 Summary

Surface normals describe the orientation of geometry and form the foundation of surface shading.

Geometric normals come directly from triangle geometry, while shading normals can be interpolated to produce smoother visual results.

Understanding both types is essential before introducing physically based materials and lighting.