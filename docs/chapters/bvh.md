

# Chapter 22 – Efficient Ray Traversal and BVH Optimization

## 22.1 The Problem with Testing Every Triangle

A ray tracer needs to determine which objects are intersected by each ray.

For a simple scene containing one sphere, this operation is inexpensive. However, a detailed racing vehicle may contain thousands or even millions of triangles.

A straightforward implementation tests every ray against every triangle.

If a scene contains \(T\) triangles and the renderer traces \(R\) rays, the approximate number of intersection tests is:

\[
N = R \times T
\]

This approach quickly becomes impractical as scene complexity increases.

The solution is to reduce the number of triangles that need to be tested.

Spatial acceleration structures organize geometry so that entire groups of objects can be skipped when a ray cannot intersect them.

## 22.2 Bounding Volume Hierarchies

A Bounding Volume Hierarchy (BVH) organizes scene geometry into a tree of bounding volumes.

Each node represents a region of space containing one or more geometric primitives.

An internal node contains references to child nodes. A leaf node contains references to the actual geometry, such as triangles.

<AsyncImage query="ray tracing bounding volume hierarchy BVH tree boxes 3D visualization" aspectRatio="16:9" width="100%" maxHeight={250}/>

The hierarchy allows the renderer to reject large groups of geometry without testing individual triangles.

If a ray does not intersect a node's bounding volume, none of the geometry inside that node can be intersected by the ray.

This is the fundamental idea behind BVH traversal.

## 22.3 Axis-Aligned Bounding Boxes

A common bounding volume is an Axis-Aligned Bounding Box (AABB).

An AABB is a rectangular box whose faces are aligned with the coordinate axes.

It is represented by two points:

\[
B_{\min} = (x_{\min}, y_{\min}, z_{\min})
\]

\[
B_{\max} = (x_{\max}, y_{\max}, z_{\max})
\]

Together, these points define the minimum and maximum coordinates of the box.

An AABB can contain a sphere, triangle, mesh, or an entire group of objects.

Its main advantage is that ray-box intersection tests are relatively inexpensive.

## 22.4 Ray-AABB Intersection

A ray can be represented as:

\[
P(t) = O + tD
\]

Where:

- \(O\) is the ray origin.
- \(D\) is the ray direction.
- \(t\) is the distance parameter.

The slab method tests the ray against the three pairs of parallel planes defining an AABB.

For each axis, the algorithm calculates the interval of ray parameters for which the ray lies between the corresponding minimum and maximum coordinates.

For an axis with nonzero direction:

\[
t_0 = \frac{B_{\min} - O}{D}
\]

\[
t_1 = \frac{B_{\max} - O}{D}
\]

The values are reordered if necessary.

The intervals from the three axes are then combined:

\[
t_{\text{enter}} = \max(t_{x,\min},t_{y,\min},t_{z,\min})
\]

\[
t_{\text{exit}} = \min(t_{x,\max},t_{y,\max},t_{z,\max})
\]

The ray intersects the box when the intervals overlap and the intersection occurs within the relevant ray range.

Special handling is required when a ray direction component is zero or very close to zero. A robust implementation must avoid invalid divisions and handle boundary cases correctly.

## 22.5 Building the BVH

A BVH is constructed by recursively dividing geometry into smaller groups.

A simplified construction process is:

1. Calculate the bounding box of all primitives.
2. Determine a suitable axis or partitioning strategy.
3. Divide the primitives into two groups.
4. Calculate the bounding boxes of both groups.
5. Repeat the process recursively.
6. Stop when a group contains a sufficiently small number of primitives.

The resulting tree contains large bounding volumes near its root and smaller volumes toward its leaves.

The exact construction strategy affects traversal performance.

## 22.6 Splitting Strategies

There are several ways to divide geometry when constructing a BVH.

**Median splitting**

Primitives are sorted according to their centroid positions along a selected axis. The collection is divided around the median.

This is relatively straightforward and can produce balanced trees.

**Midpoint splitting**

The geometry is divided around the midpoint of its spatial extent.

This is simple but may produce uneven groups when geometry is distributed irregularly.

**Surface Area Heuristic**

The Surface Area Heuristic (SAH) estimates the expected traversal cost of candidate splits.

It considers the surface areas of child bounding boxes and the number of primitives they contain.

A simplified cost model is:

\[
C =
C_{\text{traversal}} +
P_L C_L +
P_R C_R
\]

Where:

- \(C_{\text{traversal}}\) is the cost of processing the current node.
- \(P_L\) and \(P_R\) estimate the probabilities of visiting the left and right children.
- \(C_L\) and \(C_R\) represent their estimated intersection costs.

SAH generally produces higher-quality trees than simple splitting methods, but building such trees requires more computation.

## 22.7 BVH Traversal

Once the BVH has been constructed, the renderer uses it to find intersections.

A simplified traversal process is:

1. Start at the root node.
2. Test the ray against the node's bounding box.
3. Skip the node if the ray misses it.
4. Visit the child nodes if the ray intersects the box.
5. Test individual primitives when reaching a leaf.
6. Keep track of the closest valid intersection.

Traversal can be implemented recursively or iteratively.

An iterative implementation commonly uses an explicit stack to keep track of nodes that still need to be visited.

The choice affects implementation complexity, memory requirements, and performance.

## 22.8 Closest Intersection

A ray may intersect several objects.

For visible surface rendering, the renderer normally needs the closest valid intersection along the ray.

If two intersections have distances \(t_1\) and \(t_2\), the nearer one is:

\[
t_{\text{closest}} = \min(t_1,t_2)
\]

The renderer maintains the current closest distance while traversing the hierarchy.

This information can also improve traversal efficiency. Bounding boxes that cannot contain a closer intersection may be skipped.

Care must be taken to distinguish valid forward intersections from intersections behind the ray origin.

## 22.9 BVH and Complex Racing Vehicles

A racing vehicle is a useful example of why acceleration structures matter.

A vehicle may contain separate meshes for:

- Body panels.
- Wheels and tires.
- Windows.
- Mirrors.
- Headlights.
- Interior components.
- Aerodynamic elements.

Testing every ray against every triangle in every component would be expensive.

A BVH allows the renderer to reject entire groups of triangles before performing detailed intersection calculations.

The same technique applies to the surrounding environment, including tracks, barriers, buildings, and other vehicles.

## 22.10 Static and Dynamic Geometry

Not all geometry changes at the same frequency.

A static track can usually keep the same acceleration structure throughout rendering.

A moving vehicle, on the other hand, may change its position or orientation between frames.

There are several possible approaches:

- Transform rays into an object's local coordinate system.
- Transform geometry and rebuild its acceleration structure.
- Update an existing hierarchy when the geometry changes.
- Use a separate top-level hierarchy for object instances.

A useful architecture separates acceleration structures for individual meshes from a higher-level structure containing scene objects.

This makes it possible to reuse mesh geometry while changing object transforms.

## 22.11 A Practical BVH Roadmap for Race

A suitable development sequence is:

1. Implement triangle intersection.
2. Implement AABB representation.
3. Implement ray-AABB intersection.
4. Build a simple binary BVH.
5. Add BVH traversal.
6. Track the closest triangle intersection.
7. Test the hierarchy against a brute-force reference implementation.
8. Investigate SAH-based construction.
9. Add support for object instances and moving geometry.

The brute-force implementation is especially valuable during development. It provides a reference against which the BVH results can be compared.

Both methods should return the same closest intersection for the same ray and scene, within appropriate numerical tolerances.

## 22.12 Looking Ahead

BVH traversal makes large triangle meshes practical, but the renderer still needs a way to represent complete scenes.

A scene contains more than geometry. It also contains object transforms, materials, lights, and potentially multiple instances of the same mesh.

The next chapter examines scene representation and how these elements can be organized into a coherent rendering system.

