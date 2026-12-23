# Chapter 17 – Shadow Rays and Visibility

## 17.1 How Shadows Work in Ray Tracing

A surface can receive light only when the light source is visible from that surface.

If another object blocks the path between the surface and the light source, the surface is in shadow.

Ray tracing can determine this visibility by sending additional rays toward light sources.

These rays are commonly called shadow rays.

Unlike camera rays, which determine what is visible to the camera, shadow rays determine whether a surface point is directly illuminated.

## 17.2 The Visibility Test

Consider a point \(P\) on a surface and a light source at position \(L\).

The direction toward the light can be calculated as:

\[
D = \frac{L-P}{\|L-P\|}
\]

A ray is then constructed:

\[
R(t) = P + tD
\]

The renderer checks whether this ray intersects any geometry between the surface point and the light source.

There are two possible results:

- No blocking intersection: the light is visible.
- Blocking intersection: the point is in shadow.

For a point light, the ray only needs to be tested over the distance between \(P\) and \(L\).

The maximum valid ray distance is:

\[
t_{\max} = \|L-P\|
\]

An intersection beyond the light source must not count as an occluder.

## 17.3 Shadow Ray Origins

A shadow ray should begin slightly above the surface.

Starting it exactly at the intersection point can cause the ray to intersect the same surface again because of floating-point precision limitations.

This can produce incorrect shadow results known as shadow acne.

A common solution is to offset the origin along the surface normal:

\[
P' = P + \epsilon N
\]

Where:

- \(P'\) is the adjusted ray origin.
- \(N\) is the surface normal.
- \(\epsilon\) is a small offset.

The offset should be chosen carefully. If it is too small, precision problems may remain. If it is too large, nearby geometry may be incorrectly skipped.

## 17.4 Hard Shadows

A point light is commonly approximated as a source emitting light from a single position.

For such a light, a point is either directly illuminated or fully blocked.

This produces a hard shadow boundary.

The visibility function can be expressed as:

\[
V(P,L) =
\begin{cases}
1 & \text{if the light is visible}\\
0 & \text{if the light is blocked}
\end{cases}
\]

The direct lighting contribution is multiplied by this visibility value.

If the light is blocked, its direct contribution is zero.

This is a simple but effective way to introduce shadows into a ray tracer.

## 17.5 Area Lights and Soft Shadows

Real light sources often have a non-zero physical area.

Different points on an area light can have different visibility from the same surface point.

As a result, shadows may contain both fully blocked and partially illuminated regions.

These transitions produce soft shadows.

To approximate this effect, the renderer samples multiple positions on the light source.

Each sample generates a shadow ray.

The visibility contributions can then be averaged:

\[
V(P) \approx \frac{1}{N}
\sum_{i=1}^{N} V_i(P)
\]

Where:

- \(N\) is the number of light samples.
- \(V_i\) is the visibility result for one sample.

More samples generally reduce noise, but increase computational cost.

## 17.6 Shadows and the Rendering Equation

Visibility is an important part of light transport.

In the rendering equation, incoming light contributes to a surface only when it can reach that surface.

A visibility function can therefore be included in the lighting calculation:

\[
L_o =
L_e +
\int_{\Omega}
f_r L_i V
|\mathbf{n}\cdot\omega_i|
\,d\omega_i
\]

Here, \(V\) describes whether incoming light is blocked along the relevant direction.

This connects shadow ray testing with the broader theory of physically based rendering.

## 17.7 Shadows in a Car Renderer

Shadows are essential for making a rendered car appear grounded in its environment.

Examples include:

- The car casting a shadow onto the road.
- Wheels casting shadows beneath the body.
- Body panels blocking light from other components.
- Mirrors and spoilers producing smaller shadows.
- The vehicle receiving illumination from nearby surfaces.

Without visibility testing, objects may appear visually disconnected from their surroundings.

## 17.8 Planned Implementation in Race

Shadow support will be introduced incrementally:

1. Introduce a point light representation.
2. Calculate the direction and distance to the light.
3. Generate shadow rays from surface intersections.
4. Implement a bounded ray-intersection test.
5. Add a small surface-origin offset.
6. Integrate visibility into direct lighting.
7. Extend the system to area lights.
8. Introduce multiple light samples for soft shadows.

Once BVH traversal is available, shadow rays can use the same acceleration structure as camera rays.

This is important because every additional shadow ray requires geometry visibility testing.

## 17.9 Summary

Shadow rays determine whether a light source is visible from a surface point.

They provide a direct way to calculate hard shadows and form the basis for soft shadows from area lights.

Visibility testing is a fundamental component of physically based light transport and will be essential for rendering a detailed car in a realistic environment.