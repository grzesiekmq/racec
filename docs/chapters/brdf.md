# Chapter 14 – BRDF: Describing Surface Reflection

## 14.1 Why Materials Matter

Geometry determines the shape of an object, while lighting determines how it is illuminated.

However, neither alone determines its final appearance.

A material describes how a surface interacts with incoming light.

Consider several parts of a car:

- Painted body panels produce visible highlights.
- Tires generally have a rough, diffuse appearance.
- Glass reflects its surroundings and transmits light.
- Polished metal can produce strong directional reflections.

These differences are described using mathematical models of surface reflection.

One of the most important tools for this purpose is the Bidirectional Reflectance Distribution Function (BRDF).

## 14.2 What Is a BRDF?

A BRDF describes how much incoming light from one direction is reflected toward another direction at a surface point.

It is represented by:

\[
f_r(\omega_i,\omega_o)
\]

Where:

- \(\omega_i\) is the incoming light direction.
- \(\omega_o\) is the outgoing viewing direction.
- \(f_r\) describes the reflection response of the surface.

The BRDF is part of the rendering equation introduced in the previous chapter.

Its SI unit is inverse steradians (\(sr^{-1}\)).

A BRDF does not describe the light source itself. Instead, it describes the reflective properties of the material.

## 14.3 Important BRDF Properties

A physically meaningful BRDF generally follows several important properties.

**Positivity**

A BRDF cannot produce negative reflected energy:

\[
f_r \geq 0
\]

**Energy conservation**

A passive surface cannot reflect more energy than it receives.

The reflected energy, integrated over all outgoing directions, must not exceed the incoming energy.

**Reciprocity**

For ordinary reciprocal materials, exchanging the incoming and outgoing directions does not change the BRDF:

\[
f_r(\omega_i,\omega_o)
=
f_r(\omega_o,\omega_i)
\]

These properties help ensure that material models behave consistently with physical principles.

## 14.4 Diffuse Reflection

Diffuse reflection describes light scattered across many outgoing directions.

An ideal Lambertian surface has a constant BRDF:

\[
f_r = \frac{\rho}{\pi}
\]

Where:

- \(\rho\) is the diffuse reflectance.
- \(\pi\) is the mathematical constant.

This model is simple and useful for representing approximately matte surfaces.

Examples include rough, non-metallic materials such as certain plastics, rubber, and painted surfaces under simplified conditions.

Real materials can exhibit more complex behavior, so the Lambertian model is only an approximation.

## 14.5 Specular Reflection

Specular reflection concentrates reflected light around particular directions.

A smooth surface can produce sharp highlights, while a rough surface spreads reflected light over a wider range of directions.

This distinction is especially important when rendering reflective car paint, glass, and polished metal.

The shape and intensity of specular highlights depend on the material's reflective properties and surface microstructure.

## 14.6 Microfacet Theory

Many modern physically based material models use microfacet theory.

The basic idea is that a surface can be represented as a collection of extremely small reflective facets.

Although the surface may appear smooth at normal viewing distances, its microscopic structure influences how light is reflected.

A commonly used microfacet BRDF model has the form:

\[
f_r =
\frac{D(h)F(\omega_i,h)G(\omega_i,\omega_o)}
{4|\mathbf{n}\cdot\omega_i|
|\mathbf{n}\cdot\omega_o|}
\]

Where:

- \(D\) describes the distribution of microfacet orientations.
- \(F\) describes Fresnel reflection.
- \(G\) describes masking and shadowing between microfacets.
- \(h\) is the half-vector between the incoming and outgoing directions.
- \(\mathbf{n}\) is the surface normal.

Each term represents a different aspect of microscopic reflection.

## 14.7 Fresnel Reflection

The Fresnel effect describes how reflection changes with the angle at which light reaches a surface.

For many materials, reflection becomes stronger at grazing angles.

This is why the edges of a curved car body can appear more reflective than areas facing the viewer directly.

The Fresnel term is an important part of realistic specular reflection models.

## 14.8 Surface Roughness

Roughness describes the distribution of microscopic surface orientations.

In a microfacet model:

- Low roughness produces concentrated highlights.
- High roughness produces broader highlights.

Roughness is not simply a visual blur filter. It changes the underlying distribution of reflected light.

For a car renderer, roughness is particularly useful for distinguishing polished paint from matte plastic, rubber, or worn surfaces.

## 14.9 BRDF and Car Materials

Different car components require different reflection models and parameters.

**Car paint**

Typically uses a combination of diffuse and specular reflection, with more advanced paint models potentially accounting for multiple layers and metallic flakes.

**Rubber**

Usually has a relatively rough appearance and broad highlights.

**Metal**

Reflects light differently from non-metallic materials. Its color and reflectance are strongly associated with its optical properties.

**Glass**

Requires additional treatment for transmission and refraction. A reflection-only BRDF is not sufficient to describe transparent glass completely.

These distinctions will become important when introducing a material system for Race.

## 14.10 Planned Implementation in Race

The material system will be developed incrementally:

1. Introduce a material representation.
2. Implement a basic diffuse BRDF.
3. Add a specular reflection model.
4. Introduce roughness.
5. Implement a Fresnel approximation.
6. Add a microfacet BRDF.
7. Extend the material model to support metallic and transparent surfaces.

The first implementation will use a simplified reflection model. More advanced models will be introduced as the renderer develops.

## 14.11 Summary

The BRDF describes how a material reflects incoming light toward outgoing directions.

Diffuse and specular reflection represent two important aspects of surface appearance. Microfacet theory provides a more detailed model by describing the microscopic structure of a surface.

Together, these concepts form an essential part of physically based material rendering.