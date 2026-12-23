# Appendix E – Glossary

This glossary defines the main programming, graphics, and ray-tracing terms used throughout the book.

**AABB (Axis-Aligned Bounding Box)**  
A box aligned with the coordinate axes, used to enclose geometry and accelerate ray intersection tests.

**Acceleration Structure**  
A data structure that reduces the number of geometric intersection tests required during rendering.

**Albedo**  
The fraction of incoming light reflected diffusely by a surface.

**Anti-Aliasing**  
A collection of techniques used to reduce visual artifacts caused by sampling a continuous image onto discrete pixels.

**Aspect Ratio**  
The ratio between an image's width and height.

**Barycentric Coordinates**  
Coordinates that describe a point relative to the vertices of a triangle. They are also used to interpolate vertex attributes.

**BRDF (Bidirectional Reflectance Distribution Function)**  
A mathematical function describing how a surface reflects incoming light toward an outgoing direction.

**BVH (Bounding Volume Hierarchy)**  
A tree structure that organizes bounding volumes to accelerate ray traversal through complex geometry.

**Camera Ray**  
A ray generated from a camera through a point on the image plane.

**Clang**  
An LLVM-based compiler used by the Race compilation pipeline to produce native executables.

**Diffuse Reflection**  
Light reflection distributed broadly across directions, commonly approximated by a Lambertian model.

**Environment Map**  
An image representing illumination and surrounding radiance in the environment.

**Fresnel Effect**  
The variation of surface reflectance with the angle of incidence.

**GLFW**  
A cross-platform library for creating windows, managing input, and creating graphics contexts.

**GLAD**  
An OpenGL function loader that provides access to OpenGL entry points.

**HDR (High Dynamic Range)**  
A representation capable of storing a wider range of brightness values than a typical display image.

**IBL (Image-Based Lighting)**  
A lighting technique that uses environment images to illuminate a scene.

**Intersection**  
The point or parameter at which a ray meets a geometric object.

**Linear Color Space**  
A color representation in which numerical values are proportional to light intensity.

**Microfacet Model**  
A surface reflection model that represents a material as a collection of microscopic reflective facets.

**Mipmapping**  
A texture-filtering technique that uses precomputed lower-resolution versions of a texture.

**Monte Carlo Integration**  
A numerical integration method that estimates an integral using samples.

**Normal**  
A vector perpendicular to a surface at a given point.

**OpenGL**  
A graphics API used in this project to display the final rendered image.

**Path Tracing**  
A Monte Carlo rendering technique that estimates light transport by tracing paths through a scene.

**Physically Based Rendering (PBR)**  
A rendering approach based on mathematical models of light and material interaction.

**Pixel Buffer**  
A memory region containing image pixel data.

**Ray**  
A mathematical representation of a starting point and a direction.

**Ray Tracing**  
A rendering technique that simulates the paths of rays through a scene to determine visible surfaces and lighting.

**Reflection**  
The change in direction of light when it reflects from a surface.

**Refraction**  
The change in light direction when it passes between media with different refractive indices.

**Roughness**  
A material parameter describing the microsurface variation that affects the appearance of specular reflection.

**Sampling**  
The process of evaluating a continuous signal at discrete locations or directions.

**Shadow Ray**  
A ray used to determine whether an object is visible to a light source.

**sRGB**  
A standardized nonlinear color space commonly used for image storage and display.

**Surface Normal**  
A normal vector describing the orientation of a surface.

**Texture Mapping**  
The process of assigning image data to the surface of a 3D object using texture coordinates.

**Tone Mapping**  
The conversion of high-dynamic-range lighting values into a range suitable for display.

**Triangle Mesh**  
A geometric object represented by a collection of connected or independent triangles.

**UV Coordinates**  
Two-dimensional coordinates used to map textures onto 3D surfaces.

**Vertex**  
A point in a geometric mesh, commonly containing position and other attributes.

**Visibility**  
The determination of whether one surface point can be seen from another without an intervening object.

**World Space**  
The coordinate system used to describe objects in the scene.

**Race**  
A compiled imperative programming language developed for graphics and racing-engine applications.

**racec**  
The native compiler used to compile Race source files into executables.