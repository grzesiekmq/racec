# Chapter 6 – Pixel Buffers and Image Rendering

## 6.1 Introduction

A pixel buffer is a block of memory used to store image data.

In graphics programming, a program can generate an image by calculating the color of individual pixels and storing the results in a buffer.

Race can access native pixel-buffer functionality through external functions.

## 6.2 Creating a Pixel Buffer

A pixel buffer can be created using its width and height.

```rust
extern fn create_pixel_buffer(width: i32, height: i32) -> ptr;
```

Example:

```rust
let width = 640;
let height = 480;

let buffer = create_pixel_buffer(width, height);
```

The returned pointer represents the allocated pixel buffer.

## 6.3 Setting Pixel Colors

The `set_pixel` function provides access to an individual pixel.

```rust
extern fn set_pixel(
    buffer: ptr,
    index: i32,
    r: f32,
    g: f32,
    b: f32,
    a: f32
) -> void;
```

The `index` parameter identifies the pixel in the buffer.

Example:

```rust
set_pixel(
    buffer,
    0,
    255.0,
    0.0,
    0.0,
    255.0
);
```

This sets the first pixel to red, assuming the native function interprets the color components as RGBA values in the 0–255 range.

## 6.4 Filling the Buffer

A native helper can initialize the entire pixel buffer.

```rust
extern fn fill_pixels(
    buffer: ptr,
    width: i32,
    height: i32
) -> void;
```

Example:

```rust
fill_pixels(buffer, width, height);
```

The actual fill color and initialization behavior depend on the native implementation.

## 6.5 Converting Coordinates into a Pixel Index

For an image stored row by row, a two-dimensional pixel coordinate can be converted into a linear index.

The formula is:

\[
index = y \cdot width + x
\]

Example:

```rust
let index = y * width + x;
```

This is useful when iterating over all pixels in an image.

## 6.6 Iterating Over an Image

Nested `while` loops can process every pixel in a two-dimensional image.

```rust
let y = 0;

while (y < height) {
    let x = 0;

    while (x < width) {
        let index = y * width + x;

        set_pixel(
            buffer,
            index,
            255.0,
            0.0,
            0.0,
            255.0
        );

        x += 1;
    }

    y += 1;
}
```

This example fills the image with red pixels.

## 6.7 Creating an OpenGL Texture

Once the pixel data is available, it can be uploaded to an OpenGL texture.

```rust
extern fn create_pixel_texture(
    pixels: ptr,
    width: i32,
    height: i32
) -> i32;
```

Example:

```rust
let texture = create_pixel_texture(
    buffer,
    width,
    height
);
```

The returned integer represents the OpenGL texture identifier.

## 6.8 Displaying the Texture

A textured quad can be used to display the generated image.

The following native functions provide the required functionality:

```rust
extern fn init_pixel_quad() -> void;

extern fn create_pixel_shader() -> i32;

extern fn draw_pixel_texture(
    texture: i32,
    shader: i32
) -> void;
```

Example:

```rust
init_pixel_quad();

let shader = create_pixel_shader();

draw_pixel_texture(texture, shader);
```

The native implementation handles the OpenGL resources and drawing operations.

## 6.9 Image Rendering Pipeline

The complete process can be summarized as follows:

1. Create a pixel buffer.
2. Calculate pixel colors.
3. Store the colors in the buffer.
4. Upload the buffer to an OpenGL texture.
5. Draw the texture on the screen.

This approach separates image generation from image presentation.

It is particularly useful for CPU-based rendering techniques such as software rasterization and ray tracing.