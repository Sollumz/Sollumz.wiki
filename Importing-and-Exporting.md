## Drawable (.ydr.xml)
### Importing
Ensure the .ydr.xml is present with a folder (of the same name of the YDR file) containing all embedded textures of that YDR.

### Exporting
YDRs should be structured as such: 
`Drawable > Drawable Models > Geometries`

![ydr structure](https://i.imgur.com/x9uEv8y.png)

## Drawable Dictionary (.ydd.xml)
### Importing
Just as you would do with YDR, an embedded texture folder (of the same name as the YDR) must exist in the same directory as the YDD.

### Exporting
YDDs should be structured as such:
``Drawable Dictionary > Drawables``

![ydd structure](https://i.imgur.com/o8GD0Hk.png)

## Static Collision (.ybn.xml)
### Importing
No additional files are required. Simply import any .ybn.xml file.

### Exporting
The base of a static collision is its Bound Composite. This object will be the parent of all other objects. A Bound Composite can contain any other bound objects (i.e. Bound Geometry, Bound Box, etc) except for bound polygons. Bound polygons can only be contained under either a Bound Geometry or Bound Geometry BVH. Bound Polygon Meshes can contain any mesh data, but all other shape bound types must remain the same shape. Spheres must remain uniform.

![ybn structure](https://i.imgur.com/W94ybvH.png)

***

### Import/Export Options
* **Import Directory** - Imports all Codewalker XML files the directory provided.

* **Export All** - Exports all Sollumz objects in the active scene.

* **Export Selected** - Exports selected Sollumz objects in the active scene.

 