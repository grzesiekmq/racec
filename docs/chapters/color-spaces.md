

# Chapter 25 – Color Spaces, Linear Lighting, and Tone Mapping

## 25.1 Color Is More Than RGB Values

A rendered image is commonly represented using red, green, and blue channels.

However, RGB values do not always represent physical light in a directly usable form.

A renderer must distinguish between the numerical representation of color and the amount of light represented by that color.

This distinction is important because lighting calculations involve operations such as addition, multiplication, and averaging.

Performing these operations directly on incorrectly interpreted color values can produce unrealistic results.

## 25.2 Linear and Nonlinear Color Spaces

Most images displayed on standard monitors use the sRGB color space.

sRGB is designed to provide a convenient representation of color for display. Its encoding is nonlinear.

Rendering calculations, however, should generally operate in linear color space.

In a linear representation, doubling a value corresponds to doubling the represented light intensity.

In sRGB, the relationship between encoded values and light intensity is nonlinear.

For this reason, texture colors are normally converted from sRGB into linear values before being used in lighting calculations.

The conversion is performed separately for each color channel.

For an sRGB channel value \(C_s\), normalized to the range 0–1:

\[
C_l =
\begin{cases}
\frac{C_s}{12.92}, & C_s \leq 0.04045 \\
\left(\frac{C_s+0.055}{1.055}\right)^{2.4}, & C_s > 0.04045
\end{cases}
\]

Where:

- \(C_s\) is the encoded sRGB value.
- \(C_l\) is the corresponding linear value.

The inverse conversion is required when producing an sRGB image for display.

## 25.3 Why Lighting Must Be Calculated in Linear Space

Consider two light contributions.

If their intensities are represented by linear values, they can be added directly:

\[
L_{\text{total}} = L_1 + L_2
\]

This operation represents the combined contribution of both sources.

However, adding encoded sRGB values does not produce the same physical result.

A renderer that performs lighting calculations directly in sRGB can produce incorrect brightness and color relationships.

The correct workflow is:

1. Decode color textures into linear values.
2. Perform lighting and material calculations in linear space.
3. Accumulate radiance contributions.
4. Apply exposure and tone mapping.
5. Encode the final result for display.

## 25.4 High Dynamic Range

Real-world lighting can contain a much wider range of intensities than a standard display can reproduce.

For example, a scene may contain:

- Dark shadows.
- Moderately illuminated surfaces.
- Bright reflections.
- Direct sunlight.
- Extremely bright light sources.

A renderer should preserve these differences during lighting calculations.

This is why radiance values should not be restricted to the display range of 0–1 during rendering.

High Dynamic Range (HDR) representation allows values above 1.0 to remain available for later processing.

A floating-point image buffer is commonly used for this purpose.

## 25.5 Tone Mapping

Tone mapping converts HDR image values into a range suitable for display.

A simple approach is to apply a mapping function to each channel.

One possible tone-mapping operator is the Reinhard operator:

\[
C_{\text{mapped}} = \frac{C}{1+C}
\]

This compresses large values while preserving the general brightness ordering.

For example:

- A value of 0.5 becomes approximately 0.33.
- A value of 1.0 becomes 0.5.
- A value of 4.0 becomes 0.8.

More advanced tone-mapping operators can preserve contrast and highlight details differently.

The choice of operator influences the final appearance of the rendered image.

## 25.6 Exposure

Exposure controls the overall brightness of an image.

A simplified exposure operation can be expressed as:

\[
C_{\text{exposed}} = C_{\text{linear}} \cdot 2^E
\]

Where:

- \(C_{\text{linear}}\) is the original linear color.
- \(E\) is the exposure value in stops.

Increasing exposure makes the image brighter. Decreasing it makes the image darker.

Exposure is normally applied before tone mapping.

This allows the renderer to adjust the image's overall brightness without discarding HDR information prematurely.

## 25.7 Gamma Correction

Gamma correction is commonly associated with converting linear values into a display-compatible representation.

However, sRGB encoding is not exactly a simple power function.

The sRGB transfer function uses a piecewise conversion, as described earlier.

Applying a simple gamma approximation may be acceptable in some simplified rendering pipelines, but accurate sRGB output should use the proper transfer function.

The display pipeline must also avoid applying the conversion twice.

## 25.8 Color Management in a Racing Renderer

A racing scene can contain a wide variety of colors and lighting conditions.

Examples include:

- Painted vehicle bodywork.
- Metallic surfaces.
- Rubber tires.
- Glass.
- Asphalt.
- Grass.
- Track markings.
- Headlights and other emissive surfaces.

Each material may use different textures and reflectance properties.

Consistent color management ensures that these elements are evaluated in the same color space.

It also makes comparisons between materials and lighting conditions more reliable.

## 25.9 A Practical Color Pipeline for Race

A suitable rendering pipeline can be organized as follows:

1. Load texture data.
2. Identify which textures use sRGB encoding.
3. Convert color textures into linear values.
4. Keep non-color data, such as normal maps and roughness maps, in their appropriate data representation.
5. Perform lighting calculations in linear space.
6. Accumulate HDR radiance.
7. Apply exposure.
8. Apply tone mapping.
9. Convert the result into sRGB.
10. Write the final image into the display buffer.

This separation prevents display encoding from interfering with lighting calculations.

## 25.10 Looking Ahead

Color management establishes a consistent foundation for producing display-ready images.

However, realistic rendering also depends on how light interacts with different materials.

A painted car body, a tire, and a glass window respond to illumination in different ways.

The next chapter examines how these materials can be represented and evaluated using physically based shading models.

