

# Chapter 20 – Sampling Strategies and Noise Reduction

## 20.1 Why Sampling Produces Noise

Path tracing estimates lighting by tracing a finite number of paths from each pixel. Because the paths are selected using random or pseudo-random samples, two renderings of the same scene may produce slightly different results.

This variation appears as image noise.

A small number of samples per pixel can produce visible fluctuations in brightness, especially in areas illuminated indirectly or by small light sources.

Increasing the number of samples generally reduces this noise. However, the improvement becomes progressively smaller.

For many Monte Carlo estimators, the standard deviation decreases approximately with the square root of the sample count:

\[
\sigma_N \propto \frac{1}{\sqrt{N}}
\]

This means that reducing noise by a factor of two typically requires four times as many samples.

The goal is therefore not simply to trace more rays. It is to choose samples more effectively.

## 20.2 Samples Per Pixel

Samples per pixel (SPP) describes how many independent camera samples are evaluated for each pixel.

For example:

- 1 SPP: one camera sample per pixel.
- 4 SPP: four samples per pixel.
- 16 SPP: sixteen samples per pixel.
- 64 SPP: sixty-four samples per pixel.

Each sample can produce a slightly different radiance estimate. The final pixel value is calculated by averaging the accumulated samples:

\[
L_{\text{pixel}} =
\frac{1}{N}
\sum_{i=1}^{N} L_i
\]

Where:

- \(N\) is the number of samples.
- \(L_i\) is the radiance estimated by sample \(i\).

Higher SPP usually improves image stability, but increases rendering time.

## 20.3 Random Sampling

The simplest strategy is to select sample positions independently and randomly.

For camera sampling, a random position is selected inside each pixel. This allows rays to originate from different locations within the pixel area rather than always passing through its center.

Random sampling is easy to understand and implement. However, it can produce uneven distributions. Some regions may contain clusters of samples while others contain relatively few.

These irregularities contribute to visible noise.

## 20.4 Jittered Sampling

Jittered sampling divides a pixel into smaller regions and selects one random position inside each region.

For example, a pixel can be divided into a 2 × 2 grid:

\[
N = 2 \times 2 = 4
\]

One sample is selected from each cell.

This approach provides a more uniform distribution than unrestricted random sampling while preserving some randomness.

Jittered sampling is particularly useful for anti-aliasing because it distributes camera rays across the pixel area.

## 20.5 Stratified Sampling

Stratified sampling generalizes the idea of dividing a sampling domain into smaller regions.

Instead of allowing all samples to fall anywhere in the domain, the domain is partitioned into strata. Samples are then distributed among those regions.

This reduces the probability of large gaps or clusters.

Stratification can be applied to different sampling dimensions, including:

- Pixel positions.
- Light source positions.
- Reflection directions.
- Lens positions.
- Time values for motion blur.

The main advantage is better sample coverage with the same number of samples.

## 20.6 Low-Discrepancy Sequences

Another approach is to use deterministic sequences designed to distribute points more uniformly than ordinary random sampling.

Examples include:

- Halton sequences.
- Sobol sequences.

These are known as low-discrepancy sequences.

Unlike independent random samples, low-discrepancy samples are constructed to avoid excessive clustering and large empty regions.

They are useful in Monte Carlo rendering because a more uniform distribution can reduce integration error for many types of functions.

Their effectiveness depends on how samples are mapped to the dimensions of the rendering problem. Poor mappings or unsuitable dimensional ordering can reduce their benefits.

## 20.7 Importance Sampling

Not every direction contributes equally to the final lighting result.

For example, when evaluating direct illumination, directions pointing toward a light source are generally more useful than directions pointing into empty space.

Importance sampling uses a probability distribution that favors samples expected to contribute more strongly to the result.

The probability density function (PDF) describes how likely a sample is to be selected from a particular region.

When estimating an integral, samples must be weighted according to their probability:

\[
I \approx
\frac{1}{N}
\sum_{i=1}^{N}
\frac{f(x_i)}{p(x_i)}
\]

Where:

- \(f(x_i)\) is the function being evaluated.
- \(p(x_i)\) is the probability density of the sample.
- \(N\) is the number of samples.

Importance sampling does not simply select bright directions and ignore everything else. The PDF weighting is essential to preserve a correct estimate.

## 20.8 Anti-Aliasing Through Subpixel Sampling

A pixel represents an area of the image, not just a single mathematical point.

If the renderer evaluates only the center of each pixel, thin geometry and sharp edges can produce aliasing.

Subpixel sampling addresses this by tracing multiple camera rays through different positions within the pixel.

The resulting values are combined into one pixel estimate.

This produces smoother transitions along object boundaries and reduces jagged edges.

For a car model, anti-aliasing is especially important around:

- Body contours.
- Mirrors.
- Windows.
- Wheel boundaries.
- Thin geometric details.

Subpixel sampling is therefore useful even before implementing advanced lighting.

## 20.9 Adaptive Sampling

A fixed number of samples per pixel is not always efficient.

Some parts of an image converge quickly, while others remain noisy. Adaptive sampling attempts to allocate more samples to pixels that need them.

A renderer can estimate the variance of accumulated samples and use it to decide whether additional sampling is necessary.

A simplified strategy is:

1. Generate an initial number of samples.
2. Estimate the variance for each pixel.
3. Identify pixels whose estimates remain unstable.
4. Allocate additional samples to those pixels.
5. Stop when a chosen convergence condition is satisfied or a maximum sample count is reached.

Adaptive sampling can save substantial rendering time, especially when noise is concentrated in specific regions.

However, convergence thresholds must be selected carefully. An overly aggressive stopping condition can leave visible noise in the final image.

## 20.10 Denoising

Denoising attempts to reduce visible noise in an image after or during rendering.

There are two broad approaches.

**More accurate sampling**

The renderer traces additional paths and improves the statistical estimate itself.

**Image-space denoising**

A separate algorithm analyzes the rendered image and attempts to remove noise while preserving important details.

Modern denoisers may use information such as:

- Surface normals.
- Depth.
- Albedo.
- Motion vectors.

These additional inputs help distinguish actual geometric and material boundaries from random variations.

Denoising can produce useful results with relatively few samples, but it may also remove fine details or introduce artifacts. It should not be treated as a replacement for physically meaningful sampling.

## 20.11 A Practical Sampling Strategy for Race

The first implementation should remain simple.

A reasonable development sequence is:

1. Generate one camera sample per pixel.
2. Add multiple samples per pixel.
3. Introduce jittered subpixel positions.
4. Accumulate and average sample results.
5. Add stratified sampling.
6. Experiment with low-discrepancy sequences.
7. Introduce importance sampling for direct lighting.
8. Add adaptive sampling when the renderer supports reliable variance estimation.

Each stage builds on the previous one and provides a measurable improvement.

## 20.12 Looking Ahead

Sampling quality affects almost every part of a path tracer. It influences anti-aliasing, direct illumination, indirect lighting, reflections, refractions, and material appearance.

For Race, these techniques are planned rendering capabilities rather than existing language features.

The long-term objective is to use them in a software ray tracer capable of rendering detailed racing vehicles and environments. A car model introduces many different geometric features, materials, and lighting conditions, making efficient sampling especially important.

The next step is to examine how rendering performance can be improved through parallel execution and efficient memory access.

