# Appendix D – Mathematical Reference

## D.1 Introduction

Ray tracing relies on mathematical operations to describe geometry, calculate intersections, and simulate the interaction between light and surfaces.

This appendix collects the most important mathematical concepts used throughout the book.

The formulas are presented as a reference and are independent of any particular programming language implementation.

## D.2 Vectors

A three-dimensional vector is represented by three components:

\[
\mathbf{v}=(v_x,v_y,v_z)
\]

Vectors are used to represent positions, directions, surface normals, and other geometric quantities.

### Vector Addition

\[
\mathbf{a}+\mathbf{b}
=
(a_x+b_x,\ a_y+b_y,\ a_z+b_z)
\]

### Vector Subtraction

\[
\mathbf{a}-\mathbf{b}
=
(a_x-b_x,\ a_y-b_y,\ a_z-b_z)
\]

### Scalar Multiplication

\[
s\mathbf{v}=(sv_x,sv_y,sv_z)
\]

### Vector Length

\[
\|\mathbf{v}\|=
\sqrt{v_x^2+v_y^2+v_z^2}
\]

### Normalization

A normalized vector has unit length:

\[
\hat{\mathbf{v}}=
\frac{\mathbf{v}}{\|\mathbf{v}\|}
\]

Normalization requires a nonzero vector.

## D.3 Dot Product

The dot product measures the alignment between two vectors:

\[
\mathbf{a}\cdot\mathbf{b}
=
a_xb_x+a_yb_y+a_zb_z
\]

It can also be expressed as:

\[
\mathbf{a}\cdot\mathbf{b}
=
\|\mathbf{a}\|\|\mathbf{b}\|\cos\theta
\]

It is commonly used for:

- Calculating angles between directions.
- Determining whether a surface faces a light source.
- Calculating projections.
- Evaluating diffuse illumination.

## D.4 Cross Product

The cross product produces a vector perpendicular to two input vectors:

\[
\mathbf{a}\times\mathbf{b}
=
\begin{pmatrix}
a_yb_z-a_zb_y\\
a_zb_x-a_xb_z\\
a_xb_y-a_yb_x
\end{pmatrix}
\]

It is useful for calculating triangle surface normals.

For triangle vertices \(A\), \(B\), and \(C\):

\[
\mathbf{n}=(B-A)\times(C-A)
\]

The resulting vector can be normalized to obtain a unit surface normal.

## D.5 Rays

A ray describes a starting point and a direction.

\[
R(t)=O+tD
\]

Where:

- \(O\) is the ray origin.
- \(D\) is the ray direction.
- \(t\) is the distance parameter along the ray.

A ray can represent a camera ray, shadow ray, or reflected ray.

## D.6 Ray-Sphere Intersection

A sphere is defined by its center \(C\) and radius \(r\):

\[
\|P-C\|^2=r^2
\]

Substituting the ray equation gives:

\[
\|O+tD-C\|^2=r^2
\]

Define:

\[
OC=O-C
\]

The resulting quadratic equation is:

\[
at^2+bt+c=0
\]

Where:

\[
a=D\cdot D
\]

\[
b=2(OC\cdot D)
\]

\[
c=OC\cdot OC-r^2
\]

The discriminant is:

\[
\Delta=b^2-4ac
\]

If \(\Delta<0\), there is no real intersection.

Otherwise, the candidate intersection parameters are:

\[
t_1=\frac{-b-\sqrt{\Delta}}{2a}
\]

\[
t_2=\frac{-b+\sqrt{\Delta}}{2a}
\]

The nearest valid positive parameter identifies the first intersection in front of the ray origin.

## D.7 Ray-Triangle Intersection

Triangle intersection can be calculated using the Möller–Trumbore algorithm.

For a triangle with vertices \(A\), \(B\), and \(C\), define:

\[
E_1=B-A
\]

\[
E_2=C-A
\]

The algorithm uses the ray direction and these edge vectors to calculate the intersection distance and barycentric coordinates.

A valid intersection must lie within the triangle.

The barycentric coordinates satisfy:

\[
u\geq0,\quad v\geq0,\quad u+v\leq1
\]

They can also be used to interpolate vertex attributes such as texture coordinates and normals.

## D.8 Surface Normals

A surface normal describes the orientation of a surface.

For a sphere:

\[
N=\frac{P-C}{r}
\]

For a triangle:

\[
N=
\operatorname{normalize}
\left((B-A)\times(C-A)\right)
\]

Normals are essential for evaluating lighting and surface reflection.

## D.9 Reflection

The reflection direction of an incoming direction \(I\) around a unit normal \(N\) is:

\[
R=I-2(I\cdot N)N
\]

The normal orientation and incoming direction convention must be consistent when applying this equation.

## D.10 Refraction

Refraction describes how light changes direction when crossing between materials with different indices of refraction.

Snell's law is:

\[
n_1\sin\theta_1=n_2\sin\theta_2
\]

Where:

- \(n_1\) is the refractive index of the first medium.
- \(n_2\) is the refractive index of the second medium.
- \(\theta_1\) is the incident angle.
- \(\theta_2\) is the refracted angle.

When the incident angle exceeds the critical angle for the relevant transition, total internal reflection occurs.

## D.11 Axis-Aligned Bounding Boxes

An Axis-Aligned Bounding Box (AABB) is defined by minimum and maximum coordinates:

\[
B_{\min}=(x_{\min},y_{\min},z_{\min})
\]

\[
B_{\max}=(x_{\max},y_{\max},z_{\max})
\]

A ray-box intersection test determines whether a ray passes through the box.

AABB tests are fundamental to BVH traversal.

## D.12 The Rendering Equation

The rendering equation describes the outgoing radiance from a surface:

\[
L_o(x,\omega_o)=
L_e(x,\omega_o)+
\int_{\Omega}
f_r(x,\omega_i,\omega_o)
L_i(x,\omega_i)
|\mathbf{n}\cdot\omega_i|
\,d\omega_i
\]

Where:

- \(L_o\) is outgoing radiance.
- \(L_e\) is emitted radiance.
- \(f_r\) is the BRDF.
- \(L_i\) is incoming radiance.
- \(\mathbf{n}\) is the surface normal.
- \(\Omega\) is the hemisphere of incoming directions.

This equation provides the theoretical foundation for physically based shading and path tracing.

## D.13 BRDF

The Bidirectional Reflectance Distribution Function describes how a surface reflects incoming light toward an outgoing direction.

A simplified Lambertian BRDF is:

\[
f_r=\frac{\rho}{\pi}
\]

Where \(\rho\) represents diffuse reflectance.

More advanced models, such as Cook–Torrance, use microfacet distributions and Fresnel calculations to represent specular reflection.

## D.14 Monte Carlo Integration

Monte Carlo methods approximate integrals using random samples.

For an integral:

\[
I=\int f(x)\,dx
\]

An estimator using \(N\) samples is:

\[
I\approx\frac{1}{N}
\sum_{i=1}^{N}f(x_i)
\]

For importance sampling, probability density functions must be included in the estimator.

This approach is fundamental to path tracing.

## D.15 Color Space Conversion

sRGB values are nonlinear representations of color.

For an sRGB component \(C_{sRGB}\), conversion to linear space is:

\[
C_{linear}=
\begin{cases}
\frac{C_{sRGB}}{12.92},
& C_{sRGB}\leq0.04045\\
\left(\frac{C_{sRGB}+0.055}{1.055}\right)^{2.4},
& C_{sRGB}>0.04045
\end{cases}
\]

Lighting calculations should generally be performed in linear color space.

## D.16 Tone Mapping

Tone mapping converts high-dynamic-range radiance values into a displayable range.

A simple Reinhard operator is:

\[
C_{mapped}=\frac{C}{1+C}
\]

This is one possible tone-mapping approach. More advanced operators can provide additional control over exposure and contrast.

## D.17 Conclusion

The mathematical concepts in this appendix form the foundation of the ray-tracing algorithms discussed throughout the book.

Understanding vectors, intersections, surface orientation, light transport, and sampling makes it easier to understand how the renderer works and how its individual components fit together.