### Note: The new wiki is at https://docs.sollumz.org/.
***

## Static Collisions (.ybn.xml)
### Bound Composite
The base object for a static collision. All other collision objects are parented to this object.

### Bound Shape (Box, Sphere, Cylinder, Capsule, and Disc)

These are basic shapes that can be used in your collisions to simplify geometry. These must be parented to a Bound Composite.

### Bound Geometry/Bound Geometry BVH

These are more complex "bounding volume hierarchies" that contain much more data than the other bound types. These bound objects must be parented to a Bound Composite and can only contain Bound Polygons. Bound Geometry types are only found in yfts or ydrs with embedded collisions. Bound Geometry objects cannot contain any of the [Bound Polygon Shapes](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-polygon-shapes-box-sphere-cylinder-capsule).

### Bound Polygon Shapes (Box, Sphere, Cylinder, Capsule)

These are similar to Bound Shapes, but they must be parented to a Bound GeometryBVH. Usually, you'd want to use these instead of Bound Shapes.

### Bound Polygon Mesh
A Bound Polygon containing mesh data. Must be parented to a Bound Geometry.

In the .ybn.xml file format there are Box, Sphere, Cylinder, Capsule, and Triangle Bound Polygon types. However, in Sollumz we change Bound Polygon Triangle to Bound Polygon Mesh so that you don't have to have thousands of separate objects containing only single triangles like a mad man. So, if you want a mesh as a collision you would want to use a Bound Polygon Mesh.

### Bound Cloth
**TODO**

### Collision Material
Collision materials define how a particular collision will behave in-game. These can only be applied to Bound Shapes and Bound Polygons. All bounds except for Bound Polygon Mesh can only have one collision material. 

***

## Drawables (.ydr.xml)
### Drawable
The Drawable is the base object for a .ydr.xml and all Drawable-related objects are parented to this object.
 
### Drawable Model
Drawable Models are parented to a Drawable object and can contain Geometry objects.

### Geometry
Geometry objects are parented to Drawable Model objects and contain the Geometry that make up a Drawable.

***

## Drawable Dictionary (.ydd.xml)
Drawable Dictionary objects allow for grouping multiple Drawables.

***

## Fragments (.yft.xml)
### Fragment
Fragment objects can contain Drawables, Static Collisions, and physics properties. Fragments can also contain glass windows and shatter maps. These files are usually used for vehicles, breakable objects, and props.