

# Chapter 26 – Physically Based Shading in a Ray Tracer

## 26.1 From Material Parameters to Surface Appearance

A material determines how a surface interacts with incoming light.

In a physically based renderer, material properties are described using parameters that approximate the behavior of real surfaces.

For example, a racing vehicle contains many different materials:

- Painted bodywork.
- Rubber tires.
- Metal wheels.
- Glass windows.
- Plastic components.
- Carbon fiber.
- Headlight lenses.

These materials cannot be represented accurately using a single color value.

A physically based shading model provides a more consistent way to describe their appearance under different lighting conditions.

## 26.2 The Surface Scattering Model

When light reaches a surface, some of it may be reflected, absorbed, or transmitted.

A Bidirectional Reflectance Distribution Function (BRDF) describes how incoming light is reflected toward an outgoing direction.

The rendering equation uses the BRDF to evaluate the contribution of incoming illumination:

\[
L_o(\omega_o) =
L_e(\omega_o) +
\int_{\Omega}
f_r(\omega_i,\omega_o)
L_i(\omega_i)
|\mathbf{n}\cdot\omega_i|
\,d\omega_i
\]

Where:

- \(L_o\) is outgoing radiance.
- \(L_e\) is emitted radiance.
- \(f_r\) is the BRDF.
- \(L_i\) is incoming radiance.
- \(\omega_i\) is the incoming light direction.
- \(\omega_o\) is the outgoing viewing direction.
- \(\mathbf{n}\) is the surface normal.
- \(\Omega\) is the hemisphere above the surface.

This equation provides the theoretical foundation for physically based shading.

## 26.3 Microfacet Theory

Many real surfaces contain microscopic variations that influence how light is reflected.

Even a surface that appears smooth at normal viewing distances may contain microscopic facets with slightly different orientations.

Microfacet theory models a surface as a distribution of these small facets.

The overall appearance depends on how the facets are oriented and how they reflect incoming light.

This approach is widely used for metallic and dielectric materials.

It is particularly useful for vehicle surfaces because it can represent both broad highlights and sharp reflections.

## 26.4 The Cook-Torrance BRDF

A common microfacet-based reflection model is the Cook-Torrance BRDF.

Its specular component is often expressed as:

\[
f_{\text{specular}} =
\frac{D(h)F(v,h)G(l,v,h)}
{4(n\cdot l)(n\cdot v)}
\]

Where:

- \(D\) describes the distribution of microfacet orientations.
- \(F\) describes Fresnel reflection.
- \(G\) describes geometric masking and shadowing.
- \(n\) is the surface normal.
- \(l\) is the light direction.
- \(v\) is the viewing direction.
- \(h\) is the half-vector between the light and viewing directions.

Each term represents a different physical effect.

Together, they provide a useful approximation of specular reflection.

## 26.5 Normal Distribution Functions

The normal distribution function (NDF) describes the statistical orientation of microscopic surface facets.

One commonly used distribution is GGX, also known as Trowbridge-Reitz.

GGX produces a relatively broad distribution of microfacet orientations and is widely used in modern real-time and offline rendering.

The roughness parameter controls the shape of the distribution.

- Low roughness produces concentrated reflections.
- High roughness produces broader, more distributed reflections.

The relationship between perceptual roughness and the internal distribution parameter depends on the chosen implementation.

A common convention is to use the square of perceptual roughness as the distribution parameter.

## 26.6 Fresnel Reflection

The amount of light reflected from a surface depends partly on the viewing angle.

This behavior is described by the Fresnel effect.

At grazing angles, many surfaces reflect a greater proportion of incoming light.

The Schlick approximation is commonly used to estimate Fresnel reflection:

\[
F = F_0 + (1-F_0)(1-\cos\theta)^5
\]

Where:

- \(F_0\) is reflectance at normal incidence.
- \(\theta\) is the angle between the viewing direction and the relevant surface or microfacet normal.

This approximation is computationally inexpensive and useful for many common materials.

For a microfacet BRDF, the angle is evaluated using the half-vector.

## 26.7 Geometry and Shadowing

Microfacets can block light from reaching other microfacets.

This effect is described by the geometry term \(G\).

It accounts for masking and shadowing within the microscopic surface structure.

Without this term, a reflection model may produce unrealistic amounts of reflected energy, particularly at high roughness.

The geometry term is therefore an important part of a physically based specular model.

## 26.8 Diffuse and Specular Reflection

A simplified material model separates reflection into diffuse and specular components.

Diffuse reflection represents light scattered in many directions.

Specular reflection represents directional reflection associated with surface microstructure.

A simplified expression is:

\[
f_r = f_{\text{diffuse}} + f_{\text{specular}}
\]

However, these terms should not be combined arbitrarily.

A physically based material model must account for energy conservation and the material's reflective properties.

For metallic materials, the diffuse contribution is generally negligible compared with the specular response.

For common dielectrics, diffuse reflection and specular reflection can both contribute.

## 26.9 Different Materials on a Racing Vehicle

Different vehicle components require different material parameters.

**Painted bodywork**

Automotive paint often uses a layered structure. A dielectric clearcoat sits above the colored basecoat, and metallic or pearlescent flakes may contribute additional optical effects.

A simple metallic-roughness material can approximate some of this behavior, but it does not reproduce every property of real automotive paint.

**Rubber tires**

Rubber is generally a dielectric material with relatively high roughness. Its appearance is influenced by surface texture, tread geometry, and lighting.

**Metal wheels**

Metal surfaces produce colored specular reflections. Their appearance depends on the metal's optical properties and surface finish.

**Glass**

Glass is primarily characterized by reflection and transmission. Its appearance depends on the viewing angle, thickness, and surrounding environment.

These differences explain why one universal material configuration is insufficient for a detailed vehicle.

## 26.10 Material Textures

Material parameters can vary across a surface using textures.

A base color texture provides spatially varying color.

A roughness texture controls how reflection varies across the material.

A metallic texture describes which regions behave like conductors.

Normal maps provide additional surface orientation detail without changing the underlying geometry.

The renderer must interpret each texture according to its intended meaning.

For example, a roughness texture is data, not a display color. It should not be decoded using the sRGB transfer function.

## 26.11 A Practical Shading Roadmap for Race

A gradual implementation can follow this sequence:

1. Implement a diffuse BRDF.
2. Add directional and point-light evaluation.
3. Introduce a Fresnel approximation.
4. Implement a microfacet specular model.
5. Add a GGX normal distribution.
6. Add a geometry term.
7. Support metallic and roughness parameters.
8. Load material textures.
9. Add specialized material features such as clearcoat.
10. Validate the results against known reference scenes.

Each stage should be tested independently before being combined into a more complex material system.

## 26.12 Looking Ahead

Physically based shading provides a framework for describing how surfaces interact with light.

However, realistic vehicle rendering also depends on the environment reflected by those surfaces.

A polished car body may reflect the sky, track barriers, buildings, and nearby objects. Without an appropriate representation of the surrounding environment, even a sophisticated material model can look incomplete.

The next chapter examines environment lighting and image-based illumination.

