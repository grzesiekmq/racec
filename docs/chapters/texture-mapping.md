# Chapter 16 – Texture Mapping and Material Textures

## 16.1 Why Materials Need Textures

A material defines how a surface interacts with light. However, a single set of material parameters is often insufficient to describe an entire object.

Consider a car body. Different regions may have different colors, roughness values, and surface properties.

Textures allow these properties to vary across a surface.

Instead of assigning one constant color to an entire object, the renderer can retrieve material information from an image.

This makes it possible to represent complex surface details without requiring additional geometry for every small feature.

## 16.2 UV Coordinates

To map a two-dimensional image onto a three-dimensional surface, the renderer needs a way to associate surface positions with image coordinates.

UV coordinates provide this mapping.

They are usually represented as:

\[
(u,v)
\]

Both coordinates are commonly normalized to the range:

\[
u,v \in [0,1]
\]

The U coordinate represents the horizontal position in the texture, while V represents the vertical position.

Each vertex of a textured mesh can store its own UV coordinates.

When a ray intersects a triangle, the corresponding texture coordinates can be interpolated across the triangle.

## 16.3 Interpolating Texture Coordinates

Suppose a ray intersects a triangle with vertices \(A\), \(B\), and \(C\).

The intersection point can be represented using barycentric coordinates:

\[
P = \alpha A+\beta B+\gamma C
\]

The same weights can be used to interpolate UV coordinates:

\[
u = \alpha u_A+\beta u_B+\gamma u_C
\]

\[
v = \alpha v_A+\beta v_B+\gamma v_C
\]

The resulting UV coordinates identify the texture location associated with the intersection point.

This allows the renderer to retrieve material information at the exact location of the hit.

## 16.4 Texture Sampling

Once UV coordinates are available, the renderer needs to retrieve a texel from the texture.

For a texture with dimensions \(W \times H\), normalized coordinates can be converted into pixel coordinates.

A simplified mapping is:

\[
x = \lfloor uW \rfloor
\]

\[
y = \lfloor vH \rfloor
\]

The resulting coordinates must be handled according to the chosen texture addressing mode.

Common addressing modes include:

- Repeat.
- Clamp to edge.
- Mirrored repeat.

The renderer must also account for image origin conventions because some image formats and graphics APIs use different vertical coordinate orientations.

## 16.5 Texture Filtering

A texture does not always map one-to-one onto image pixels.

A single output pixel may cover an area smaller or larger than one texture texel.

Texture filtering determines how samples are combined.

**Nearest-neighbor filtering**

Selects the closest texel.

It is simple but can produce visible blockiness.

**Bilinear filtering**

Combines the four nearest texels using interpolation.

It produces smoother transitions between texels.

**Trilinear filtering**

Combines bilinear samples from two mipmap levels.

It reduces visible transitions between mipmap levels.

More advanced filtering methods can improve quality when textures are viewed at oblique angles.

## 16.6 Mipmapping

Mipmaps are precomputed versions of a texture at progressively smaller resolutions.

For example:

```text
1024 × 1024
512  × 512
256  × 256
128  × 128
64   × 64
```

When an object is far away, the renderer can use a smaller texture representation.

This reduces aliasing and unnecessary texture detail.

Mipmapping is particularly useful when rendering a car from different camera distances.

## 16.7 Material Texture Maps

A physically based material commonly uses several texture maps.

**Base Color Map**

Defines the surface color.

**Metallic Map**

Controls metallic properties across the surface.

**Roughness Map**

Defines how rough or smooth different regions appear.

**Normal Map**

Stores surface orientation information used to modify shading without changing the underlying geometry.

**Ambient Occlusion Map**

Provides precomputed information about local geometric occlusion. Its use should be understood as an approximation rather than a replacement for physically accurate visibility calculations.

These maps can be combined with constant material parameters.

## 16.8 Normal Mapping

Normal mapping adds small-scale surface detail by modifying the normal used during shading.

A normal map usually stores three components encoded as RGB values.

The sampled normal is typically interpreted in tangent space.

To use it in world space, the renderer needs a tangent basis consisting of:

- Tangent.
- Bitangent.
- Geometric normal.

Together, these vectors form the transformation between tangent space and world space.

Normal mapping can simulate details such as seams, small grooves, and surface imperfections without adding more triangles.

It does not change the actual geometry or ray intersection results.

## 16.9 Textures in a Car Renderer

Textures are essential for producing detailed vehicle surfaces.

Examples include:

- Paint color variations.
- Tire tread patterns.
- Dashboard materials.
- Seat surfaces.
- Carbon-fiber patterns.
- Small labels and decals.
- Surface roughness variations.

A combination of geometry, material parameters, and textures provides much greater visual detail than geometry alone.

## 16.10 Planned Implementation in Race

Texture support for the ray tracer will be developed in stages:

1. Extend triangle vertices with UV coordinates.
2. Interpolate UV coordinates at ray intersections.
3. Introduce texture image storage.
4. Implement texture sampling.
5. Add addressing and filtering modes.
6. Support base color textures.
7. Add metallic and roughness maps.
8. Implement tangent-space normal mapping.
9. Introduce mipmaps and improved filtering.

These capabilities will build on the mesh representation and texture-loading infrastructure.

## 16.11 Summary

Texture mapping connects two-dimensional image data with three-dimensional geometry.

UV coordinates determine where a texture is sampled, while filtering and mipmapping influence the quality of the result.

Material textures provide spatially varying surface properties and are essential for rendering detailed objects such as cars.