# Chapter 8 – Putting the Ray Tracer Together

## 8.1 Introduction

A basic software ray tracer combines several components:

- A camera represented by a ray origin.
- A collection of geometric objects.
- Ray generation for individual pixels.
- Intersection calculations.
- Pixel color calculations.
- An image buffer.
- A graphics API for displaying the result.

In this example, Race handles the rendering calculations while native OpenGL functions handle image presentation.

## 8.2 Rendering Architecture

The rendering process consists of two main stages.

**CPU rendering**

The program iterates over the image pixels, generates a ray for each pixel, checks for intersections, and calculates its color.

**Image presentation**

The calculated pixel data is stored in a buffer, uploaded to an OpenGL texture, and displayed in a window.

The two stages are separate: generating an image does not automatically display it.

## 8.3 Creating the Image Buffer

First, define the image dimensions and create a pixel buffer.

```rust
let width = 640;
let height = 480;

let buffer = create_pixel_buffer(width, height);
```

The buffer will store the calculated colors of the rendered image.

## 8.4 Defining the Scene

The scene contains a sphere positioned in front of the camera.

```rust
let origin = ray.origin;

origin.x = 0.0;
origin.y = 0.0;
origin.z = 0.0;

ray.origin = origin;

let sphere: Sphere;

sphere.radius = 1.0;

let center = sphere.center;

center.x = 0.0;
center.y = 0.0;
center.z = -5.0;

sphere.center = center;
```

The camera origin is at the coordinate origin, while the sphere is positioned along the negative Z axis.

## 8.5 Iterating Over Pixels

The image is processed using two nested loops.

```rust
let y = 0;

while (y < height) {
    let x = 0;

    while (x < width) {
        let index = y * width + x;

        // Generate ray and calculate pixel color.

        x += 1;
    }

    y += 1;
}
```

The pixel index identifies the corresponding location in the linear buffer.

## 8.6 Calculating Pixel Colors

For each pixel, the program generates a normalized ray direction and performs a ray-sphere intersection test.

When an intersection is found, the program calculates the surface normal and converts it into an RGB color.

The resulting color is written into the pixel buffer:

```rust
set_pixel(
    buffer,
    index,
    color.x * 255.0,
    color.y * 255.0,
    color.z * 255.0,
    255.0
);
```

Pixels without an intersection should also receive a background color.

## 8.7 Uploading the Image to OpenGL

After CPU rendering is complete, the pixel buffer can be uploaded to a texture.

```rust
let texture = create_pixel_texture(
    buffer,
    width,
    height
);
```

A textured quad is initialized separately:

```rust
init_pixel_quad();
```

The shader program samples the texture and displays its contents.

## 8.8 Displaying the Rendered Image

The texture is displayed inside the GLFW application loop.

```rust
while (!glfwWindowShouldClose(window)) {
    clear_screen(0.0, 0.0, 0.0, 1.0);

    draw_pixel_texture(texture, program);

    glfwSwapBuffers(window);
    glfwPollEvents();
}
```

The rendering loop keeps the window open and presents the generated image.

## 8.9 Rendering Pipeline Summary

The complete pipeline can be represented as:

1. Initialize GLFW and OpenGL.
2. Create the window and shader program.
3. Create the pixel buffer.
4. Define the camera and scene.
5. Iterate over all image pixels.
6. Generate a ray for each pixel.
7. Test intersections with scene objects.
8. Calculate the pixel color.
9. Store the color in the buffer.
10. Upload the buffer to an OpenGL texture.
11. Display the texture in the window.

## 8.10 Future Improvements

A basic ray tracer can be extended with additional rendering features:

- Multiple spheres and other geometric primitives.
- Camera movement.
- Directional and point lighting.
- Shadows.
- Reflections.
- Material properties.
- More advanced shading techniques.

These are possible directions for extending the renderer and should not be confused with features already implemented in the current example.