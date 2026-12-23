

# Chapter 23 – Scene Representation and Object Instancing

## 23.1 From Individual Objects to Complete Scenes

A ray tracer needs a representation of everything that can affect the final image.

A scene may contain:

- Geometric objects.
- Meshes and triangles.
- Materials.
- Light sources.
- Cameras.
- Object transformations.
- Acceleration structures.

Keeping all this information in a single collection quickly becomes difficult to manage.

A better approach is to separate the scene into logical components.

Geometry describes the shape of an object. Materials describe how its surfaces interact with light. Transformations define its position and orientation. Lighting describes the sources of illumination.

The renderer combines these elements when evaluating rays.

## 23.2 Geometry and Scene Objects

A geometric mesh describes the actual shape of an object.

For example, a racing car body can be represented by a collection of triangles. Its wheels, windows, mirrors, and other components may be represented by separate meshes.

However, a mesh does not necessarily need to contain information about where it appears in the world.

This distinction allows the same geometry to be reused in multiple places.

A scene object can reference a mesh and provide additional information:

- Position.
- Rotation.
- Scale.
- Material assignment.
- Visibility or rendering properties.

This separation makes scene management more flexible.

## 23.3 Coordinate Spaces

A 3D renderer commonly uses several coordinate spaces.

**Model space**

Coordinates defined relative to an object's own origin.

**World space**

Coordinates describing the object's position in the complete scene.

**Camera space**

Coordinates expressed relative to the camera.

**Screen space**

Coordinates used to identify positions in the rendered image.

Keeping these spaces separate makes transformations easier to understand.

For example, a wheel can be modeled around its own local origin and then positioned relative to the vehicle. The vehicle itself can be positioned on the racing track.

## 23.4 Object Transformations

An object transformation changes its position, orientation, or scale.

A typical transformation combines:

- Translation.
- Rotation.
- Scaling.

These operations can be represented using matrices.

A point in homogeneous coordinates can be transformed using:

\[
P' = MP
\]

Where:

- \(P\) is the original point.
- \(M\) is the transformation matrix.
- \(P'\) is the transformed point.

For a scene object, the transformation matrix maps coordinates from model space into world space.

Transformation order matters. For example, rotating an object before translating it can produce a different result from translating it before rotating it.

## 23.5 Transforming Rays into Object Space

There is an important technique for rendering transformed objects.

Instead of transforming every vertex into world space, the renderer can transform a ray into the object's local coordinate system.

Let \(M\) be the object-to-world transformation matrix.

The inverse matrix transforms a world-space ray into object space:

\[
O_{\text{local}} = M^{-1} O_{\text{world}}
\]

\[
D_{\text{local}} = M^{-1} D_{\text{world}}
\]

The renderer can then test the transformed ray against the original mesh.

This allows one mesh to be reused with different transformations.

An important detail is that ray directions use a direction transformation rather than a point transformation. Translation must not affect the direction vector.

When non-uniform scaling is involved, normal vectors require special treatment. They are transformed using the inverse transpose of the object's transformation matrix.

## 23.6 Object Instancing

Instancing means using the same geometry multiple times with different transformations or other instance-specific properties.

Consider a racing scene containing several identical tire barriers.

Instead of storing a separate copy of the geometry for every barrier, the renderer can store one mesh and create multiple instances.

Each instance references the same mesh but has its own transformation.

<AsyncImage query="3D racing circuit tire barriers repeated identical objects track scene" aspectRatio="16:9" width="100%" maxHeight={220}/>

Instancing reduces duplicated geometry and can simplify scene management.

It is useful for:

- Wheels.
- Track barriers.
- Roadside objects.
- Repeated architectural elements.
- Identical vehicle components.

## 23.7 Materials and Geometry

Geometry and materials should also be represented separately.

A mesh defines the shape of a surface, while a material defines its visual properties.

For example, the same geometric shape could be rendered with different materials:

- Painted metal.
- Rubber.
- Glass.
- Plastic.
- Carbon fiber.

A mesh can contain material assignments for different groups of triangles.

This is especially important for imported vehicle models, where different parts of the same model use different surface properties.

## 23.8 Scene Graphs

A scene graph represents objects through hierarchical relationships.

An object can contain child objects whose transformations are relative to the parent.

For example:

- A vehicle is the parent.
- Its body and wheels are children.
- A wheel may contain additional components such as a rim and brake disc.

If the vehicle moves, its child objects move with it.

The world transformation of a child is calculated by combining its local transformation with the transformation of its parent.

For a simple hierarchy:

\[
M_{\text{world}} =
M_{\text{parent}} M_{\text{local}}
\]

The exact multiplication convention depends on the matrix and vector conventions used by the renderer.

Scene graphs are useful for representing complex objects, although they are not the only possible scene organization.

## 23.9 Scene Acceleration Structures

A complete scene may contain many individual meshes.

Building one acceleration structure for every triangle in the entire world is possible, but it can make object management and updates more complicated.

An alternative is to use two levels of acceleration:

**Bottom-level acceleration structure (BLAS)**

Contains the geometry of an individual mesh.

**Top-level acceleration structure (TLAS)**

Contains references to mesh instances and their world-space bounds.

This approach separates mesh geometry from object placement.

If a vehicle moves but its geometry remains unchanged, the renderer may only need to update the top-level structure.

This is particularly useful for scenes containing repeated objects or moving vehicles.

## 23.10 A Practical Scene Architecture for Race

A future Race renderer could organize its data around several concepts:

1. Meshes containing geometric primitives.
2. Materials describing surface properties.
3. Scene objects referencing meshes.
4. Transformations defining object placement.
5. Instances allowing geometry reuse.
6. Acceleration structures for efficient intersection queries.
7. A camera describing the rendered viewpoint.
8. Light sources describing scene illumination.

This architecture should be introduced incrementally.

The first useful milestone is a scene containing multiple independently transformed meshes. More advanced features, such as hierarchical scene graphs and two-level BVHs, can follow.

## 23.11 Looking Ahead

A scene representation provides the foundation for rendering complete environments, but complex models still need to enter the renderer.

Racing vehicles are commonly created in external 3D modeling tools and exported using standardized formats.

The next chapter examines how a renderer can load external 3D assets, preserve their geometry and materials, and prepare them for ray tracing.

