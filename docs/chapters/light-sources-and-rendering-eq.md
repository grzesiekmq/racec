# Chapter 13 – Light Sources and the Rendering Equation

## 13.1 Understanding Light in Rendering

A renderer needs more than geometry and camera rays to produce a meaningful image.

It must also describe how light interacts with objects in a scene.

In the real world, visible surfaces receive light from sources such as the sun, lamps, and other illuminated objects. Some of this light is absorbed, while some is reflected toward the observer.

A physically based renderer attempts to model these interactions using mathematical descriptions of light transport.

This requires distinguishing between several related quantities.

## 13.2 Radiant Energy and Power

Radiant energy describes energy carried by electromagnetic radiation.

Radiant flux, commonly represented by \(\Phi\), describes the rate at which radiant energy is transferred.

\[
\Phi = \frac{dQ}{dt}
\]

Where:

- \(Q\) is radiant energy.
- \(t\) is time.
- \(\Phi\) is radiant flux.

Its SI unit is the watt (W).

Radiant flux is useful when describing the power emitted by a light source or transferred through a surface.

## 13.3 Irradiance

Irradiance describes the amount of radiant power arriving at a surface per unit area.

It is represented by \(E\):

\[
E = \frac{d\Phi}{dA}
\]

Its SI unit is watts per square metre:

\[
W/m^2
\]

The orientation of a surface affects how much light it receives.

For a small surface area illuminated by a directional source, the received power depends on the angle between the surface normal and the incoming light direction.

A surface facing the light receives more energy than one oriented at a steep angle to it.

## 13.4 Radiance

Radiance describes the amount of light travelling in a particular direction, per projected area and per solid angle.

It is represented by \(L\).

Its SI unit is:

\[
W/(m^2 \cdot sr)
\]

Where \(sr\) represents steradians, the unit of solid angle.

Radiance is particularly important in rendering because it describes light along a direction.

A camera ray can be understood as measuring the radiance arriving from the scene along that ray.

## 13.5 The Rendering Equation

The rendering equation provides a mathematical description of how light arriving at a surface contributes to the light leaving that surface.

For a surface point \(x\) and outgoing direction \(\omega_o\):

\[
L_o(x,\omega_o) =
L_e(x,\omega_o) +
\int_{\Omega}
f_r(x,\omega_i,\omega_o)
L_i(x,\omega_i)
|\mathbf{n}\cdot\omega_i|
\,d\omega_i
\]

Where:

- \(L_o\) is outgoing radiance.
- \(L_e\) is emitted radiance.
- \(f_r\) is the bidirectional reflectance distribution function (BRDF).
- \(L_i\) is incoming radiance.
- \(\omega_i\) is the incoming light direction.
- \(\omega_o\) is the outgoing direction.
- \(\mathbf{n}\) is the surface normal.
- \(\Omega\) represents the hemisphere of incoming directions.

The equation contains two contributions:

1. Light emitted directly by the surface.
2. Light reflected from other directions in the scene.

The integral accounts for light arriving from the hemisphere above the surface.

## 13.6 Direct and Indirect Illumination

Lighting contributions are often divided into two categories.

**Direct illumination**

Light reaches a surface directly from a light source without first reflecting from another surface.

Examples include sunlight illuminating a car body or a lamp illuminating a wheel.

**Indirect illumination**

Light reaches a surface after one or more interactions with other surfaces.

For example, light reflected from the road can illuminate the underside of a car.

Indirect illumination is important for realistic rendering because surfaces do not exist in isolation.

## 13.7 Light Sources

A renderer can support several types of light sources.

**Point light**

A point light emits light from a single position in space.

It is useful for approximating small light sources.

**Directional light**

A directional light represents light arriving from a consistent direction.

It is commonly used to approximate sunlight.

**Area light**

An area light emits light from a surface with a non-zero area.

Unlike a point light, it can produce soft shadows because light arrives from multiple positions.

These light models provide different ways to describe illumination in a scene.

## 13.8 Applying Lighting to a Car Renderer

For a car renderer, lighting has a major influence on the appearance of materials.

Consider a few examples:

- Body paint reflects light and can produce visible highlights.
- Glass transmits and reflects light.
- Tires generally have a rough appearance with broader, less intense highlights.
- Metal components can produce strong specular reflections.

A renderer must account for both the light sources and the surface properties to reproduce these effects.

The rendering equation provides the theoretical foundation for these calculations.

## 13.9 Planned Implementation in Race

Lighting will be introduced incrementally:

1. Implement a basic directional light.
2. Calculate the angle between the surface normal and light direction.
3. Introduce diffuse reflection.
4. Add point lights.
5. Introduce shadow testing.
6. Add area lights and more advanced illumination.
7. Develop a more complete light transport model.

The first implementation will be deliberately simpler than the full rendering equation. More advanced integration methods will be introduced later.

## 13.10 Summary

Light transport is the foundation of physically based rendering.

Radiant flux, irradiance, and radiance describe different aspects of electromagnetic energy. The rendering equation combines incoming light, surface reflection, and emitted light into a general model of illumination.

Understanding these quantities provides the foundation for implementing realistic lighting and materials in Race.