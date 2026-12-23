# Chapter 18 – Reflection and Refraction

## 18.1 Light at a Surface Boundary

When light reaches the boundary between two materials, several things can happen.

Depending on the material properties and the angle of incidence, light can be:

- Reflected.
- Transmitted through the boundary.
- Partially reflected and partially transmitted.
- Absorbed within the material.

Reflection and refraction are fundamental to rendering materials such as glass, water, and polished surfaces.

A physically based renderer needs to account for these interactions to produce convincing results.

## 18.2 The Reflection Direction

Specular reflection occurs when incoming light is reflected around the surface normal.

Let:

- \(D\) be the normalized incoming ray direction.
- \(N\) be the normalized surface normal.

The reflected direction is:

\[
R = D - 2(D\cdot N)N
\]

The resulting vector describes the direction of the reflected ray.

This equation assumes that both input vectors are normalized.

The reflected ray can be used to continue tracing the scene and determine what appears in a reflective surface.

## 18.3 Recursive Reflection Rays

When a ray intersects a reflective surface, the renderer can generate another ray in the reflected direction.

The new ray starts at the intersection point, with a small offset to avoid numerical self-intersection.

The renderer then traces this ray through the scene.

This process can continue through multiple reflections.

For example, a reflective car body may show parts of the surrounding environment, while a chrome component may produce stronger reflections.

However, tracing reflections indefinitely is not practical.

A renderer must limit the number of reflection interactions or use another termination strategy.

## 18.4 Refraction

Refraction describes the change in direction of light when it passes between materials with different refractive indices.

The refractive index is represented by \(n\).

Snell's law describes the relationship between the incoming and transmitted angles:

\[
n_1\sin\theta_1 = n_2\sin\theta_2
\]

Where:

- \(n_1\) is the refractive index of the first medium.
- \(n_2\) is the refractive index of the second medium.
- \(\theta_1\) is the angle of incidence.
- \(\theta_2\) is the angle of refraction.

The refractive index determines how strongly light changes direction at a boundary.

## 18.5 Calculating the Refraction Direction

A common vector formulation uses the normalized incoming direction \(D\), surface normal \(N\), and relative refractive index:

\[
\eta = \frac{n_1}{n_2}
\]

The cosine of the incident angle is:

\[
\cos\theta_i = -D\cdot N
\]

The discriminant is:

\[
k = 1-\eta^2(1-\cos^2\theta_i)
\]

If \(k\) is non-negative, the transmitted direction can be calculated:

\[
T = \eta D + (\eta\cos\theta_i-\sqrt{k})N
\]

The normal must be oriented consistently against the incoming ray, and the refractive indices must be selected according to the direction in which light crosses the boundary.

## 18.6 Total Internal Reflection

Sometimes light cannot pass through a material boundary.

This happens when light travels from a medium with a higher refractive index into one with a lower refractive index at a sufficiently large angle.

The phenomenon is called total internal reflection.

In the vector formulation above, it occurs when:

\[
k < 0
\]

There is then no real transmitted direction.

The renderer must handle this case as reflection rather than attempting to generate an invalid refraction ray.

## 18.7 Fresnel Reflection

Reflection and transmission are not independent of the viewing angle.

The Fresnel effect describes how the proportion of reflected light changes with the angle of incidence.

For dielectric materials, reflection generally becomes stronger at grazing angles.

This is why glass surfaces can exhibit stronger reflections near their edges.

Fresnel reflection is important for realistic glass and transparent materials.

## 18.8 Combining Reflection and Refraction

A transparent surface can both reflect and transmit light.

A physically based renderer can calculate the relative contributions using a Fresnel model.

Conceptually:

\[
L = F L_{\text{reflection}}
+ (1-F)L_{\text{transmission}}
\]

Where:

- \(F\) is the Fresnel reflection contribution.
- \(L_{\text{reflection}}\) is the reflected radiance.
- \(L_{\text{transmission}}\) is the transmitted radiance.

This simplified expression illustrates how the two contributions are combined. A complete implementation must also account for the material model, transmission, absorption, and energy conventions.

## 18.9 Applications in Car Rendering

Reflection and refraction are particularly important for automotive materials.

**Painted body panels**

Specular reflection allows the body to reflect its environment and display highlights.

**Chrome components**

Strong metallic reflections reproduce the appearance of polished metal.

**Windows**

Transparent glass requires reflection and transmission.

**Headlights**

Lens materials can involve reflection, transmission, and internal optical effects.

**Mirrors**

A mirror provides a useful test case for accurate reflected rays.

These effects contribute significantly to the visual quality of a car renderer.

## 18.10 Planned Implementation in Race

Reflection and refraction will be introduced in stages:

1. Implement the reflection direction calculation.
2. Trace secondary reflection rays.
3. Introduce a maximum recursion or bounce limit.
4. Implement Snell's law.
5. Handle total internal reflection.
6. Add dielectric Fresnel calculations.
7. Combine reflection and transmission.
8. Introduce material absorption and more advanced transparent materials.

These features will depend on the previously introduced ray intersection, material, and lighting systems.

## 18.11 Summary

Reflection changes the direction of light at a surface, while refraction describes how light travels through a boundary between materials with different refractive indices.

Snell's law, total internal reflection, and Fresnel reflection provide the mathematical foundation for these effects.

Together, they make it possible to represent reflective and transparent materials, including automotive glass, polished metal, and mirrors.