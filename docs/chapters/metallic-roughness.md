# Chapter 15 – The Metallic-Roughness Material Model

## 15.1 From BRDF Theory to Material Parameters

The previous chapter introduced the BRDF and explained how surfaces reflect incoming light.

A renderer needs a practical way to describe these reflective properties.

One widely used approach is the metallic-roughness material model.

It represents a material using a small set of parameters that control its appearance.

The most important parameters are:

- Base color.
- Metallic.
- Roughness.

Additional parameters can describe transparency, normal variation, and other surface properties.

This model is widely used in real-time rendering and is also a useful foundation for offline rendering systems.

## 15.2 Base Color

Base color describes the fundamental color of a material.

For a non-metallic surface, it primarily determines the color of diffuse reflection.

For a metallic surface, it influences the color of specular reflection.

Base color is commonly represented using three color components:

\[
C = (R,G,B)
\]

In a physically based workflow, color values should generally be represented in linear color space when used in lighting calculations.

This is important because typical image color values are often stored using an sRGB transfer function rather than linear intensity values.

## 15.3 Metallic

The metallic parameter describes whether a material behaves like a metal or a non-metal.

It is commonly represented as a normalized value:

\[
m \in [0,1]
\]

Where:

- \(m=0\) represents a non-metallic material.
- \(m=1\) represents a metallic material.

Intermediate values are useful for blending or texture filtering, although real physical materials are not generally mixtures of metals and dielectrics at every point.

Metallic materials primarily reflect light through their specular response.

Non-metallic materials have both diffuse and specular reflection.

Examples include:

| Material | Typical metallic value |
|---|---:|
| Rubber tire | 0.0 |
| Plastic trim | 0.0 |
| Car paint | Usually 0.0 |
| Chrome | 1.0 |
| Aluminum | 1.0 |

Car paint requires special attention: metallic-looking paint is not necessarily represented by setting the entire material to metallic. Many automotive paint systems contain multiple layers and metallic flakes that require more advanced models.

## 15.4 Roughness

Roughness controls the distribution of reflected light.

It is commonly represented as:

\[
r \in [0,1]
\]

Where:

- Low roughness produces concentrated highlights.
- High roughness produces broader, more distributed highlights.

For example:

- Polished metal has low roughness.
- Matte plastic has higher roughness.
- Rubber generally has a relatively rough appearance.

Roughness affects the microfacet distribution used by the specular BRDF.

It is therefore a physical shading parameter, not simply a post-processing effect.

## 15.5 Dielectrics and Conductors

The metallic-roughness model distinguishes between two broad material categories.

**Dielectrics**

These are non-metallic materials such as plastic, rubber, glass, and many paints.

They typically have a relatively weak specular reflection at normal incidence, with a stronger response at grazing angles.

They also exhibit diffuse reflection when opaque.

**Conductors**

These are metallic materials such as aluminum, copper, and iron.

Their specular reflection is generally colored and depends on their optical properties.

They do not use the same diffuse reflection model as ordinary opaque dielectrics.

This distinction is important when designing a physically based material system.

## 15.6 Metallic-Roughness and the BRDF

The metallic-roughness workflow provides parameters used by the BRDF.

A simplified conceptual model can be expressed as a combination of diffuse and specular contributions:

\[
f_r = f_{\text{diffuse}} + f_{\text{specular}}
\]

For a non-metallic material, both terms contribute.

For a metallic material, the diffuse contribution is generally removed and the specular response becomes colored according to the base color.

A practical implementation uses a microfacet specular model, including Fresnel reflection and a roughness-dependent distribution.

The exact equations depend on the chosen BRDF implementation.

## 15.7 Material Representation

A material can conceptually be represented by the following data:

```text
Material
 ├── baseColor
 ├── metallic
 └── roughness
```

This is a conceptual representation rather than a declaration of currently supported Race syntax.

The renderer evaluates these parameters when a ray intersects geometry.

The material associated with the hit surface determines how incoming light contributes to the final pixel color.

## 15.8 Applying Materials to a Car

A car model contains many surfaces with different material properties.

For example:

| Component | Material characteristics |
|---|---|
| Body paint | Colored surface with specular highlights |
| Chrome trim | Metallic, relatively smooth |
| Tires | Non-metallic, relatively rough |
| Windows | Transparent or layered glass model |
| Interior plastics | Non-metallic, variable roughness |
| Brake discs | Metallic |

Using separate materials allows the renderer to reproduce the differences between these components.

A single material assigned to the entire model would not provide sufficient control over its appearance.

## 15.9 Planned Implementation in Race

The material system will be introduced in stages:

1. Define a material data representation.
2. Store base color.
3. Add metallic and roughness parameters.
4. Associate materials with mesh geometry.
5. Implement diffuse reflection for non-metals.
6. Implement microfacet specular reflection.
7. Add material textures.
8. Extend the system for layered paint and transparent surfaces.

The implementation will follow the development of Race's mesh and data-storage capabilities.

## 15.10 Summary

The metallic-roughness model provides a practical way to describe surface appearance using base color, metallic, and roughness parameters.

These values control the diffuse and specular behavior of materials through the BRDF.

This model will provide the foundation for assigning physically based materials to individual parts of a car model.