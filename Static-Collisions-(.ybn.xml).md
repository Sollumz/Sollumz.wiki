### Importing
No additional files are required. Simply import any .ybn.xml file.

### Exporting
Ensure your collisions match the object hierarchy below and export.

### Object Hierarchy
The base of a static collision is its Bound Composite. This object will be the parent of all other objects. A Bound Composite can contain any other bound objects (i.e. Bound Geometry, Bound Box, etc) except for bound polygons. Bound polygons can only be contained under either a Bound Geometry or Bound Geometry BVH. Bound Polygon Meshes can contain any mesh data, but all other shape bound types must remain the same shape. Spheres must remain uniform.

![ybn structure](https://i.imgur.com/W94ybvH.png)

### Tools
**TODO**