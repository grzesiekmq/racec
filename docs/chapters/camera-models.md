# Chapter 11 – Camera Models and Ray Generation

## 11.1 The Role of a Camera

A camera defines how a three-dimensional scene is projected onto a two-dimensional image.

In a ray tracer, the camera determines the origin and direction of the rays sent into the scene.

Each pixel corresponds to a ray, or potentially multiple rays when sampling is used.

The renderer uses these rays to determine which surfaces are visible from the camera's position.

A camera model therefore needs to describe:

- Its position in world space.
- The direction in which it looks.
- Its orientation.
- Its field of view.
- The image aspect ratio.

## 11.2 The Pinhole Camera Model

A common starting point is the pinhole camera model.

It represents a camera as a single point through which rays pass before entering the scene.

The image plane is positioned in front of this point. Each location on the image plane defines a ray direction.

```text
                  Scene
                    |
                    |
                 Ray direction
                    /
                   /
Camera point  ----/------ Image plane
                   
                    
                     Pixel
```

This model is simple and provides the foundation for perspective projection.

It does not simulate a physical lens, aperture, or depth of field. Those effects can be introduced with more advanced camera models.

## 11.3 Field of View

The field of view (FOV) determines how much of the scene is visible through the camera.

A larger FOV shows a wider portion of the scene. A smaller FOV produces a narrower view.

For a perspective camera, the vertical field of view is commonly expressed as an angle.

The relationship between the vertical FOV and the focal distance is:

\[
h = 2d\tan\left(\frac{\theta}{2}\right)
\]

Where:

- \(h\) is the height of the image plane.
- \(d\) is the distance from the camera to the image plane.
- \(\theta\) is the vertical field of view.

This relationship allows the renderer to calculate the size of the image plane.

## 11.4 Image Aspect Ratio

The aspect ratio describes the relationship between image width and height:

\[
A = \frac{W}{H}
\]

Where:

- \(W\) is the image width.
- \(H\) is the image height.

For example, an image with a resolution of 1280 × 720 has an aspect ratio of approximately 1.778.

The horizontal dimensions of the image plane must account for this ratio. Otherwise, the rendered scene may appear stretched or compressed.

## 11.5 Generating Camera Rays

To generate a ray for a pixel, the renderer first determines the pixel's position on the image plane.

The pixel coordinates are mapped to normalized screen coordinates.

For pixel coordinates \((x,y)\), one possible mapping is:

\[
u = \frac{x+0.5}{W}
\]

\[
v = \frac{y+0.5}{H}
\]

The additional \(0.5\) places the sample at the pixel center.

The coordinates are then transformed into image-plane coordinates using the field of view and aspect ratio.

For a camera looking along its local negative Z axis, the ray direction can be constructed from the image-plane position and normalized.

The resulting ray is:

\[
R(t) = O + tD
\]

Where \(O\) is the camera position and \(D\) is the normalized ray direction.

## 11.6 Camera Coordinate System

A camera needs its own coordinate system to support rotation and movement.

A common approach uses three perpendicular basis vectors:

- Right – the camera's horizontal direction.
- Up – the camera's vertical direction.
- Forward – the camera's viewing direction.

These vectors define the camera's orientation in world space.

A ray generated in camera space can be transformed into world space using this basis.

This separation makes it possible to move and rotate the camera without changing the underlying geometry.

## 11.7 Planned Camera Implementation in Race

The camera implementation will be developed in stages:

1. Introduce a camera data structure.
2. Store the camera position and orientation.
3. Add a configurable vertical field of view.
4. Calculate the image aspect ratio.
5. Generate normalized camera rays.
6. Transform rays from camera space into world space.
7. Connect camera movement to the rendering loop.

The exact Race implementation will depend on the language features available for vector operations and data storage.

## 11.8 Summary

The camera controls how the renderer observes the scene.

The pinhole camera model provides a straightforward way to generate perspective rays. Field of view, aspect ratio, and camera orientation determine how those rays are distributed through the scene.

A configurable camera will allow the renderer to move beyond a fixed viewpoint and eventually support different views of a detailed car model.