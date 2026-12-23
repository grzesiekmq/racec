# Chapter 10 – Acceleration Structures: AABB and BVH

## 10.1 Why Acceleration Structures Matter

A ray tracer needs to determine which objects a ray intersects.

For a simple scene containing one sphere, testing every ray against the sphere is inexpensive. However, a detailed 3D car model may contain thousands or even millions of triangles.

Testing every ray against every triangle quickly becomes a performance bottleneck.

Acceleration structures reduce the number of intersection tests by organizing scene geometry into spatial groups.

Instead of immediately testing individual triangles, the renderer first checks whether a ray can intersect a larger region containing them.

Two important concepts are:

- Axis-Aligned Bounding Boxes (AABB)
- Bounding Volume Hierarchies (BVH)

## 10.2 Axis-Aligned Bounding Boxes

An Axis-Aligned Bounding Box is a rectangular volume whose sides are aligned with the coordinate axes.

An AABB is defined by two points:

- Minimum point: the smallest X, Y, and Z coordinates.
- Maximum point: the largest X, Y, and Z coordinates.

Conceptually:

```text
AABB
 ├── min: (minX, minY, minZ)
 └── max: (maxX, maxY, maxZ)
```

The box encloses a geometric object or a group of objects.

For example, a triangle can be enclosed by calculating the minimum and maximum coordinates of its three vertices.

A ray can then be tested against the box before performing the more expensive ray-triangle intersection test.

If the ray misses the box, the enclosed geometry can be skipped.

## 10.3 Ray–AABB Intersection

The ray equation is:

\[
P(t) = O + tD
\]

Where:

- \(O\) is the ray origin.
- \(D\) is the ray direction.
- \(t\) represents the distance along the ray.

The intersection algorithm determines whether the ray enters and exits the bounding box.

One common approach is the slab method.

Each axis defines an interval in which the ray can intersect the box. The intervals are then combined to determine whether a valid intersection exists.

This test is generally much cheaper than testing every triangle individually.

## 10.4 Bounding Volume Hierarchy

A Bounding Volume Hierarchy organizes geometry into a tree of bounding boxes.

Each node represents a region of space.

An internal node contains two or more child nodes, while a leaf node contains references to actual geometry, such as triangles.

Conceptually:

```text
              Root AABB
              /       \
          AABB A     AABB B
          /   \       /   \
        ...   ...   ...   ...
```

The hierarchy allows the renderer to reject large groups of geometry with a small number of intersection tests.

### BVH Traversal

When a ray is traced:

1. Test the ray against the root bounding box.
2. If there is no intersection, stop.
3. If there is an intersection, visit the child nodes.
4. Continue until reaching leaf nodes.
5. Test the triangles stored in the relevant leaves.
6. Keep track of the closest valid intersection.

This process avoids testing geometry that cannot possibly contribute to the ray's result.

## 10.5 Why BVH Is Important for Car Rendering

A detailed car model is composed of many individual surfaces:

- Body panels
- Wheels and tires
- Windows
- Lights
- Interior components
- Smaller mechanical details

Each surface may contain many triangles.

Without an acceleration structure, the renderer may need to test every ray against a very large number of triangles.

A BVH makes it possible to organize the model spatially and skip entire groups of triangles when they are outside the ray's path.

This is especially important when rendering detailed models at high resolutions.

## 10.6 Planned Implementation in Race

The BVH implementation will be introduced incrementally.

The planned development sequence is:

1. Implement a triangle representation.
2. Implement ray-triangle intersection.
3. Introduce a mesh representation.
4. Calculate AABBs for triangles and groups of triangles.
5. Build a BVH from mesh geometry.
6. Implement ray traversal through the hierarchy.
7. Compare performance with and without BVH.

These features require suitable geometry storage and data structures in Race. The implementation will follow once the necessary language capabilities are available.

## 10.7 Summary

Acceleration structures are essential for scaling ray tracing beyond simple scenes.

An AABB provides a fast way to test whether a ray can reach a region of geometry. A BVH organizes many such regions into a hierarchy, allowing the renderer to skip large portions of a scene.

Together, these techniques provide an important foundation for rendering complex objects, including a detailed 3D car model.