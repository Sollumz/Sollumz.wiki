(TODO) 

## Static Collisions (.ybn.xml)
### Bound Composite
The base object for a static collision. All other collision objects are parented to this object.

### Bound Shape (Box, Sphere, Cylinder, Capsule, and Disc)

These are basic shapes that can be used in your collisions to simplify geometry. These must be parented to a Bound Composite.

### Bound Geometry/Bound Geometry BVH

These are more complex "bounding volume hierarchies" that contain much more data than the other bound types. These bound objects must be parented to a Bound Composite and can only contain Bound Polygons.

### Bound Polygon Shapes (Box, Sphere, Cylinder, Capsule)

These are similar to Bound Shapes, but they must be parented to a Bound Geometry. Usually, you'd want to use these instead of Bound Shapes.

### Bound Polygon Mesh
A Bound Polygon containing mesh data. Must be parented to a Bound Geometry.

In the .ybn.xml file format there are Box, Sphere, Cylinder, Capsule, and Triangle Bound Polygon types. However, in Sollumz we change Bound Polygon Triangle to Bound Polygon Mesh so that you don't have to have thousands of separate objects containing only single triangles like a mad man. So, if you want a mesh as a collision you would want to use a Bound Polygon Mesh.

### Bound Cloth
**TODO** (If you know how tf this bound type works please message us on discord)

### Collision Material
Collision materials define how a particular collision will behave in-game. These can only be applied to Bound Shapes and Bound Polygons. All bounds except for Bound Polygon Mesh can only have one collision material. 

***

## Drawables (.ydr.xml)
### Drawable
### Drawable Dictionary
### Drawable Model
### Geometry
### LOD
### Skeleton

***

## Fragments (.yft.xml)
### Fragment