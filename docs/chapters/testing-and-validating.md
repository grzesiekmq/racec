

# Chapter 29 – Testing and Validating a Ray Tracer

## 29.1 Why Rendering Needs Validation

A ray tracer combines geometry, mathematics, materials, lighting, and numerical calculations.

An error in any of these areas can affect the final image.

For example:

- Incorrect ray directions can distort the camera projection.
- Incorrect intersection calculations can produce missing geometry.
- Incorrect normals can reverse lighting responses.
- Incorrect BRDF evaluation can produce unrealistic reflections.
- Incorrect color conversion can change the final image.

A renderer should therefore be tested at multiple levels rather than evaluated only by looking at the final image.

## 29.2 Unit Testing Mathematical Operations

The first level of validation focuses on individual mathematical operations.

Useful tests include:

- Vector addition and subtraction.
- Dot products.
- Cross products.
- Vector normalization.
- Matrix multiplication.
- Matrix inversion.
- Ray generation.
- Bounding-box intersection.

For example, the dot product of two perpendicular vectors should be zero:

\[
(1,0,0)\cdot(0,1,0)=0
\]

The length of a normalized vector should be approximately one:

\[
\|\mathbf{v}\| \approx 1
\]

Floating-point calculations require a tolerance when comparing expected and actual results.

Exact equality is generally inappropriate for many mathematical operations.

## 29.3 Testing Ray Intersections

Intersection routines should be tested independently from shading.

For a sphere centered at the origin with radius one, a ray traveling along the negative Z axis from \((0,0,3)\) should intersect the sphere.

A ray passing outside the sphere should produce no intersection.

Additional cases should cover:

- Tangential intersections.
- Rays starting inside a sphere.
- Rays pointing away from the sphere.
- Intersections behind the ray origin.
- Degenerate or invalid inputs.

Triangle intersection routines need similarly varied tests.

Testing edge cases is particularly important because geometric algorithms often fail near boundaries.

## 29.4 Testing AABB Intersection

Bounding-box intersection tests are essential for BVH correctness.

A useful test suite should include:

- Rays passing through the box.
- Rays missing the box.
- Rays parallel to one or more box axes.
- Rays originating inside the box.
- Rays touching a box boundary.
- Rays whose valid intersection lies outside the permitted ray interval.

The BVH must never reject a node containing a valid closer intersection.

An incorrect bounding-box test can silently remove visible geometry from the rendered result.

## 29.5 Comparing BVH with Brute Force

One of the most effective validation methods is to compare accelerated intersection results with a simple brute-force implementation.

The brute-force renderer tests every primitive.

The BVH renderer uses hierarchical traversal to reduce the number of tests.

For the same scene and ray, both implementations should identify the same closest valid intersection.

A comparison can check:

- Whether an intersection exists.
- Which primitive was hit.
- The closest distance.
- The intersection position.
- The resulting surface normal.

Small floating-point differences may be acceptable, but meaningful differences indicate a problem.

This technique is useful when developing new acceleration structures.

## 29.6 Testing Normals

Surface normals directly affect shading.

For a triangle with vertices \(A\), \(B\), and \(C\), a geometric normal can be calculated using:

\[
\mathbf{n} =
\frac{(B-A)\times(C-A)}
{\|(B-A)\times(C-A)\|}
\]

A test should verify that the resulting normal:

- Has approximately unit length.
- Is perpendicular to the triangle edges.
- Has the expected orientation.

Reversing the vertex order reverses the normal direction.

This is important when importing models because inconsistent triangle winding can produce incorrect surface orientation.

## 29.7 Testing Materials and Lighting

Material models should be tested using controlled scenes.

A useful test scene can contain:

- A diffuse sphere.
- A metallic sphere.
- A rough dielectric surface.
- A smooth reflective surface.
- A transparent object.

Each object can be illuminated using the same environment.

This makes it easier to compare material responses without changing multiple variables at once.

For physically based materials, validation should also consider energy conservation and expected Fresnel behavior.

## 29.8 Reference Images

Reference images provide another way to evaluate rendering results.

A renderer can be tested using scenes with known geometry, materials, and lighting.

The resulting image can be compared with an established reference.

Pixel-by-pixel comparison is useful when the rendering conditions are identical.

However, physically based rendering often involves stochastic sampling, so exact equality may not be realistic.

More useful comparisons may include:

- Mean absolute error.
- Mean squared error.
- Root mean squared error.
- Structural Similarity Index.

These metrics measure different aspects of image differences and should not be treated as interchangeable.

## 29.9 Deterministic Rendering

Random sampling makes rendering results vary between executions.

This can make debugging difficult because a visual difference may be caused by sampling variation rather than a code change.

A fixed random seed provides repeatable sample sequences.

For a given scene, camera, configuration, and seed, the renderer should produce the same sampling pattern.

Deterministic rendering makes automated tests and image comparisons much easier.

It is especially useful when developing Monte Carlo algorithms.

## 29.10 Performance Regression Testing

Correctness is not the only aspect that needs validation.

Optimization changes can introduce unexpected performance regressions.

A benchmark suite should measure representative scenes with different characteristics:

- Simple geometry.
- Dense triangle meshes.
- Large textures.
- Many BVH nodes.
- Complex materials.
- Different image resolutions.

Useful measurements include:

- Total render time.
- Rays traced per second.
- Intersection tests per ray.
- Average BVH traversal depth.
- Memory consumption.

Performance measurements should use consistent hardware, scene settings, and rendering configurations whenever possible.

## 29.11 Image Regression Testing

An image regression test stores a previously generated image as a reference.

After modifying the renderer, the same scene is rendered again.

The new image is compared with the reference.

If the difference exceeds a chosen tolerance, the test reports a possible regression.

This approach is useful for detecting unintended changes in:

- Geometry.
- Material evaluation.
- Lighting.
- Texture sampling.
- Tone mapping.
- Color conversion.

Some differences may be expected after intentional rendering changes. Reference images should therefore be updated only after the new behavior has been reviewed.

## 29.12 A Practical Testing Roadmap for Race

A gradual validation process can follow these steps:

1. Test vector and matrix operations.
2. Test ray generation.
3. Test sphere intersections.
4. Test triangle intersections.
5. Test AABB intersections.
6. Compare BVH results with brute-force results.
7. Test normal calculations.
8. Validate material and lighting models.
9. Introduce deterministic rendering.
10. Add image regression tests.
11. Measure performance across representative scenes.

This approach catches errors close to their source rather than relying entirely on visual inspection.

## 29.13 Looking Ahead

A reliable renderer needs a way to demonstrate its capabilities through complete scenes.

The final goal of this project is not simply to display geometric primitives. It is to render a detailed racing vehicle with convincing materials, lighting, and reflections.

The next chapter brings the previous concepts together into a practical static rendering workflow for a complete vehicle scene.

