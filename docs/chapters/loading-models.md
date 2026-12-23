

# Chapter 24 – Loading 3D Models and Asset Processing

## 24.1 Why External 3D Assets Matter

Creating complex geometry directly in source code is impractical.

A racing vehicle may contain thousands of vertices, triangles, material assignments, and texture references. Track environments can contain considerably more geometry.

Most production assets are therefore created in dedicated 3D modeling applications and exported into standardized file formats.

A renderer needs an asset-loading system that can read these files and convert their contents into an internal representation.

The loading process is not simply about reading vertex positions. It must also preserve the relationships between meshes, materials, textures, and object transformations.

## 24.2 Choosing a Model Format

Several formats are commonly used to exchange 3D assets.

**glTF**

glTF is designed for efficient transmission and loading of 3D scenes. It supports meshes, materials, textures, animations, and scene hierarchies.

**GLB**

GLB is the binary form of glTF. It can package scene data and referenced resources into a single file.

**OBJ**

OBJ is a simpler geometry format. It commonly stores vertex positions, texture coordinates, normals, and references to material files.

**FBX**

FBX is widely used in production pipelines and supports complex scene information, including animation and hierarchical relationships.

For a modern renderer, glTF and GLB are particularly useful because they provide a structured representation of complete 3D scenes.

## 24.3 The Asset Loading Pipeline

A typical model-loading pipeline contains several stages:

1. Open the asset file.
2. Parse its structure.
3. Read scene nodes and transformations.
4. Extract mesh geometry.
5. Extract material definitions.
6. Load referenced textures.
7. Convert data into renderer-compatible structures.
8. Build acceleration structures.
9. Add the resulting objects to the scene.

Separating these stages makes the importer easier to maintain and debug.

It also allows different file formats to use the same internal scene representation.

## 24.4 Mesh Geometry

A mesh usually contains vertex attributes and an index buffer.

Common vertex attributes include:

- Position.
- Normal.
- Texture coordinates.
- Tangent.
- Vertex color.

Positions describe the shape of the mesh.

Normals describe surface orientation and are used for lighting calculations.

Texture coordinates associate surface points with positions in texture images.

Tangents and bitangents provide the coordinate system required for tangent-space normal mapping.

A triangle mesh can use indexed geometry, where multiple triangles reference the same vertices.

This avoids storing duplicate vertex data for every triangle.

## 24.5 Indexed Geometry

Consider a simple quad composed of two triangles.

Without indexing, six vertex references would be stored.

With indexed geometry, the mesh can store four vertices and a separate index list describing the two triangles.

For example, the index sequence could be:

\[
(0,1,2), (0,2,3)
\]

Each group of three indices identifies one triangle.

Indexed geometry reduces duplicated data and is widely used in real-time graphics.

For ray tracing, the importer can preserve indexed meshes or convert them into a representation more suitable for intersection testing.

The appropriate choice depends on the renderer's memory layout and acceleration structure.

## 24.6 Scene Hierarchies and Node Transformations

Imported models often contain a hierarchy of nodes.

A vehicle may have separate nodes for:

- The body.
- Front wheels.
- Rear wheels.
- Windows.
- Interior components.
- Lighting elements.

Each node may define a local transformation.

The importer must combine parent and child transformations to determine the final world-space placement of each mesh.

Ignoring these transformations can result in incorrectly positioned or oriented geometry.

The hierarchy should therefore be preserved or converted into an equivalent internal representation.

## 24.7 Materials and Textures

A model importer must preserve material assignments.

A single vehicle can use many materials, each with different surface properties.

For a metallic-roughness material, relevant properties include:

- Base color.
- Metallic factor.
- Roughness factor.
- Base color texture.
- Metallic-roughness texture.
- Normal texture.
- Ambient occlusion texture.
- Emissive properties.

Textures may be stored inside the asset file or referenced externally.

The importer must resolve these resources and make them available to the renderer.

It should also account for texture color spaces. Color textures and data textures do not necessarily use the same color interpretation.

## 24.8 Preparing Geometry for Ray Tracing

Imported meshes are not automatically ready for efficient ray tracing.

The renderer may need to:

1. Validate vertex and index data.
2. Apply node transformations or preserve instance transforms.
3. Calculate missing geometric information where appropriate.
4. Prepare material references.
5. Calculate mesh bounds.
6. Build a bottom-level BVH.
7. Register the mesh in the scene.

The acceleration structure should be built after the geometry has been converted into the representation expected by the intersection system.

If geometry changes, the corresponding acceleration structure may need to be updated or rebuilt.

## 24.9 Asset Validation

External assets cannot always be assumed to contain valid data.

An importer should handle problems such as:

- Missing files.
- Invalid indices.
- Empty meshes.
- Unsupported material features.
- Missing texture resources.
- Invalid transformations.
- Unexpected vertex attribute layouts.

Clear error reporting is important.

A failed asset load should produce a useful diagnostic rather than causing the renderer to crash or silently display incorrect geometry.

## 24.10 A Practical Import Pipeline for Race

For the first vehicle-rendering milestone, a useful implementation sequence is:

1. Load a simple glTF or GLB model.
2. Extract its triangle meshes.
3. Preserve mesh indices and vertex attributes.
4. Process node transformations.
5. Import basic material properties.
6. Load base color textures.
7. Convert meshes into the internal scene representation.
8. Build a BVH for each mesh.
9. Render the imported model using the existing ray-generation and intersection pipeline.

Advanced material features and animation can be introduced later.

The first objective is to load a static vehicle model and render its geometry correctly.

## 24.11 Looking Ahead

Model loading connects the renderer to real production assets.

Once a vehicle can be imported, the next challenge is ensuring that its materials and textures look correct.

A model may have accurate geometry but still appear unrealistic if its color data, surface properties, or texture interpretation are incorrect.

The next chapter examines color representation, linear light calculations, and tone mapping.

