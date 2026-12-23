

# Chapter 27 – Environment Lighting and Image-Based Illumination

## 27.1 Why the Environment Matters

A realistic scene is illuminated by more than explicitly defined light sources.

In the real world, surfaces receive light from their surroundings. The sky, nearby buildings, the ground, and other objects all contribute to illumination.

This indirect contribution is particularly important for reflective materials.

Consider a racing car with a polished body. Its appearance depends not only on direct sunlight but also on reflections of the sky, track surface, barriers, and surrounding environment.

A renderer that supports only direct light sources cannot reproduce these interactions completely.

Environment lighting provides a way to represent illumination coming from the surrounding world.

## 27.2 Environment Maps

An environment map represents incoming light as a function of direction.

Instead of describing the environment using individual geometric objects, the renderer uses an image that represents the surrounding illumination.

A common representation is an equirectangular image.

It maps spherical directions onto a rectangular texture.

<AsyncImage query="HDRI equirectangular environment map outdoor sky landscape panorama" aspectRatio="16:9" width="100%" maxHeight={230}/>

Each direction corresponds to a location in the environment image.

When a ray or reflection direction is evaluated, the renderer converts that direction into texture coordinates and samples the environment map.

This makes it possible to represent complex lighting conditions without explicitly modeling every surrounding object.

## 27.3 Mapping Directions to Texture Coordinates

An environment map needs a mapping between 3D directions and 2D texture coordinates.

For a normalized direction:

\[
\mathbf{d} = (x,y,z)
\]

One common spherical mapping uses:

\[
u = \frac{1}{2} +
\frac{\operatorname{atan2}(z,x)}{2\pi}
\]

\[
v = \frac{1}{2} -
\frac{\arcsin(y)}{\pi}
\]

The exact signs and axis conventions depend on the environment map's orientation.

The resulting coordinates are used to sample the environment texture.

This allows the renderer to obtain incoming radiance for an arbitrary direction.

## 27.4 Image-Based Lighting

Image-Based Lighting (IBL) uses environment images to illuminate a scene.

It can provide both diffuse and specular illumination.

For diffuse surfaces, the environment contributes light from many directions across the hemisphere above the surface.

For reflective surfaces, the environment provides directional information that can be used to approximate reflected radiance.

IBL is especially useful when rendering materials that depend strongly on their surroundings.

## 27.5 Diffuse Environment Lighting

Diffuse surfaces scatter incoming light over a broad range of directions.

The diffuse contribution can be expressed using the rendering equation:

\[
L_o =
\int_{\Omega}
f_r L_i(\omega_i)
(\mathbf{n}\cdot\omega_i)
\,d\omega_i
\]

For a Lambertian material, the BRDF is constant:

\[
f_r = \frac{\rho}{\pi}
\]

Where \(\rho\) is the diffuse reflectance.

Evaluating the integral directly for every pixel can be expensive.

A common solution is to precompute an irradiance environment map.

This map stores the integrated diffuse illumination for different surface directions.

The renderer can then evaluate diffuse environment lighting using a texture lookup.

## 27.6 Specular Environment Lighting

Specular materials respond to the environment according to their roughness and viewing direction.

A perfectly smooth mirror reflects the environment in a sharply defined direction.

A rough surface produces a broader reflection because microscopic surface orientations distribute the reflected light over a wider range.

A simple environment lookup along the ideal reflection direction is therefore insufficient for rough materials.

The renderer needs to account for the distribution of reflected directions.

## 27.7 Prefiltered Environment Maps

A common approach is to precompute multiple versions of an environment map with different roughness levels.

Each version represents a different degree of specular blur.

- Low roughness preserves sharp environmental details.
- Medium roughness produces broader reflections.
- High roughness produces heavily blurred reflections.

During rendering, the material's roughness determines which level is sampled.

This approach is commonly called specular environment prefiltering.

It is particularly useful in real-time rendering, where expensive integration can be moved into a preprocessing stage.

Offline ray tracers can also use direct importance sampling of environment illumination.

## 27.8 Importance Sampling the Environment

An environment map may contain areas with significantly different brightness.

For example, the sun may occupy a small region while most of the sky is relatively dim.

Sampling all directions uniformly can waste many samples on regions that contribute little light.

Importance sampling addresses this by selecting directions according to their estimated contribution.

A probability distribution can be constructed from the environment map's luminance.

Brighter regions receive a higher probability of being sampled.

However, samples must still be weighted using the corresponding probability density function to maintain a correct estimator.

The sampling distribution should also account for the spherical solid angle represented by each environment map region. Uniformly selecting rectangular texture coordinates does not produce uniform sampling over a sphere.

## 27.9 Environment Reflections on Vehicle Materials

Environment lighting has a particularly visible effect on automotive materials.

**Painted bodywork**

The clearcoat layer reflects large environmental features, creating broad highlights and reflections.

**Metal wheels**

Metallic surfaces reflect the surrounding environment with colors influenced by their optical properties.

**Windows**

Glass reflects the environment while also transmitting light from objects behind it.

**Carbon fiber**

The surface produces directional reflections influenced by its layered structure and texture.

A suitable environment map can make these materials appear much more convincing.

## 27.10 Environment Maps and Actual Geometry

Environment maps are an approximation of the surrounding world.

They provide directional illumination, but they do not automatically represent nearby objects as actual geometric surfaces.

For example, an environment map can show a building reflected in a car window. However, the reflection will not respond correctly if the vehicle moves close to that building unless the environment representation is updated or actual geometry is used.

A complete renderer can combine environment lighting with geometric scene intersections.

The environment map then provides illumination when a ray leaves the modeled scene without hitting an object.

## 27.11 A Practical Environment Lighting Roadmap for Race

A gradual implementation can follow these steps:

1. Load an HDR environment image.
2. Implement direction-to-texture coordinate mapping.
3. Sample the environment when a ray misses scene geometry.
4. Add environment illumination to diffuse shading.
5. Introduce environment importance sampling.
6. Implement specular environment reflections.
7. Add roughness-dependent prefiltering or direct sampling.
8. Validate the results using reflective and diffuse materials.

The first milestone should be simple: use an environment map as the background and as the source of incoming radiance for rays that miss all geometry.

## 27.12 Looking Ahead

Environment lighting provides a much richer illumination model than a few isolated light sources.

However, rendering a complete racing scene also requires efficient handling of moving objects and changing geometry.

Vehicles move, wheels rotate, and cameras change their position. Some scene elements remain static while others change every frame.

The next chapter examines animation, motion, and temporal aspects of rendering.

