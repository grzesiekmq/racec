# Chapter 19 – Path Tracing and Monte Carlo Integration

## 19.1 From Ray Tracing to Path Tracing

Traditional ray tracing can calculate visibility, direct illumination, reflections, and refraction by tracing rays through a scene.

However, realistic illumination involves many interactions between light and surfaces.

Light can bounce between objects multiple times before reaching the camera.

Path tracing is a rendering technique that estimates this light transport by following paths through the scene.

Instead of calculating only a limited set of predetermined interactions, it uses probabilistic sampling to estimate the contribution of many possible light paths.

This makes path tracing a powerful foundation for physically based rendering.

## 19.2 Light Paths

A light path consists of a sequence of interactions between rays and surfaces.

A simplified path might look like this:

```text
Camera
   |
   v
Surface A
   |
   v
Surface B
   |
   v
Surface C
   |
   v
Light source
```

Each interaction can involve reflection, transmission, or another scattering event.

The final pixel color depends on the radiance transported along these paths.

A path tracer estimates this contribution by generating and evaluating sampled paths.

## 19.3 The Monte Carlo Method

The rendering equation contains an integral over incoming directions.

For many material and lighting configurations, calculating this integral analytically is impractical.

Monte Carlo integration estimates an integral using random samples.

For an integral:

\[
I = \int_{\Omega} f(x)\,dx
\]

A Monte Carlo estimator is:

\[
I \approx \frac{1}{N}
\sum_{i=1}^{N}
\frac{f(x_i)}{p(x_i)}
\]

Where:

- \(N\) is the number of samples.
- \(x_i\) is a sampled point.
- \(p(x_i)\) is the probability density function used to generate that sample.
- \(f(x_i)\) is the evaluated integrand.

The samples do not need to be distributed uniformly. Choosing a useful probability distribution can reduce variance and improve convergence.

## 19.4 Sampling Directions

At a surface intersection, the path tracer needs to choose a new direction for the next ray.

The direction is sampled according to a probability distribution associated with the material's scattering behavior.

For example:

- A diffuse material scatters light over a hemisphere.
- A smooth mirror reflects light in a specific direction.
- A rough reflective material distributes reflected directions around the ideal reflection direction.
- A transparent material may transmit or reflect light.

The probability distribution is important because it determines how effectively the algorithm explores possible light paths.

## 19.5 The Path Through a Scene

A simplified path tracing algorithm follows this process:

1. Generate a camera ray for a pixel.
2. Find the closest surface intersection.
3. Evaluate the material at the intersection.
4. Calculate any emitted or directly visible light contribution.
5. Sample a new scattering direction.
6. Generate another ray.
7. Repeat until a termination condition is reached.
8. Accumulate the resulting radiance contribution.

Each path provides an estimate of the pixel's radiance.

Multiple paths are sampled to improve the estimate.

## 19.6 Samples Per Pixel

Path tracing is a stochastic rendering technique.

Individual samples can produce noisy results because they represent only a small portion of the possible light paths.

The renderer improves the estimate by tracing multiple paths for each pixel.

For \(N\) samples, the pixel estimate can be expressed as:

\[
L \approx \frac{1}{N}\sum_{i=1}^{N}L_i
\]

Where \(L_i\) represents the contribution of one sampled path.

Increasing the sample count generally reduces noise.

However, it also increases rendering time.

This creates an important trade-off between image quality and performance.

## 19.7 Variance and Convergence

Variance describes how much individual samples differ from the estimated result.

High variance produces visible noise.

Low variance produces more stable estimates.

For independent samples with finite variance, the standard error of the Monte Carlo estimate generally decreases proportionally to:

\[
\frac{1}{\sqrt{N}}
\]

This means that reducing noise by a factor of two typically requires approximately four times as many samples.

Sampling strategies and variance-reduction techniques are therefore important for efficient path tracing.

## 19.8 Russian Roulette

A path tracer needs a way to terminate paths without introducing systematic bias.

One technique is Russian roulette.

After a certain number of interactions, the algorithm randomly decides whether to continue tracing a path.

If the path continues, its contribution is adjusted according to the survival probability.

For a survival probability \(p\):

\[
L_{\text{adjusted}} = \frac{L}{p}
\]

This compensation preserves the expected contribution of the estimator.

Russian roulette allows paths with small expected contributions to terminate while maintaining an unbiased estimate under the appropriate sampling assumptions.

## 19.9 Direct Lighting and Importance Sampling

Randomly selecting directions over a hemisphere can be inefficient.

Many sampled directions may contribute little or no light.

Importance sampling addresses this problem by choosing directions that are more likely to produce significant contributions.

For example, a renderer can sample directions based on:

- The material's BRDF.
- The shape and position of light sources.
- A combination of material and lighting distributions.

Direct light sampling is particularly useful when a scene contains small light sources.

It helps the renderer discover important illumination paths more efficiently.

## 19.10 Path Tracing a Car Scene

Path tracing can reproduce lighting interactions that are difficult to approximate with simpler techniques.

For example:

- Light reflected from the road can illuminate the underside of a car.
- The environment can appear in the reflections on the body panels.
- Interior surfaces can receive indirect illumination through the windows.
- Multiple reflections can contribute to the appearance of metallic components.
- Soft shadows can emerge from area light sampling.

These effects are important for producing a convincing automotive render.

## 19.11 Planned Implementation in Race

Path tracing will be introduced only after the underlying ray tracer supports the necessary geometry, materials, and lighting operations.

The development sequence is:

1. Complete ray-triangle intersection.
2. Introduce mesh geometry and BVH traversal.
3. Implement a basic material scattering model.
4. Add random number generation.
5. Introduce hemisphere sampling.
6. Implement Monte Carlo accumulation.
7. Add direct light sampling.
8. Introduce Russian roulette.
9. Add importance sampling.
10. Improve sampling quality and performance.

The implementation will be developed incrementally rather than introducing the complete path tracer in one step.

## 19.12 Summary

Path tracing estimates global illumination by following sampled light paths through a scene.

Monte Carlo integration provides the mathematical foundation for estimating the rendering equation, while sampling strategies determine how efficiently the renderer explores possible paths.

This technique provides a foundation for realistic indirect illumination, reflections, and soft shadows in the final Race car renderer.