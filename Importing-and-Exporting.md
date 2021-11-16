## Drawable (.ydr.xml)
### Importing
Ensure the .ydr.xml is present with a folder (of the same name of the YDR file) containing all embedded textures of that YDR.

### Exporting
YDRs should be structured as such: 
`Drawable > Drawable Models > Geometries`

![ydr structure](https://i.imgur.com/x9uEv8y.png)

### Shared folder setting
Sollumz allows you to supply a "shared texture folder", so the plugin can search for non-embedded textures in this folder on import of a .ydr.xml file. To set the shared texture folder, navigate to ``Edit > Preferences > Add-ons > Sollumz > Shared Texture Folder``

<img src="https://user-images.githubusercontent.com/46362482/141886329-f8b3bb32-7637-4cee-8cc9-9fd9384cec1c.gif" width="800"/>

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

## Import Options
* **Import Directory** - Imports all Codewalker XML files the directory provided.

![import dir](https://user-images.githubusercontent.com/35295214/141876110-dd0e6542-9093-4e4a-bab5-fa617445b4a8.PNG)

## Export Options
### Batch Mode
![batch mode](https://user-images.githubusercontent.com/35295214/141876795-25bde78e-3196-4406-ae2a-3586560db5d8.PNG)41
* **OFF** - Uses [Limit To](https://github.com/Skylumz/Sollumz/wiki/Importing-and-Exporting/_edit#info-menu) options
* **SCENE** - Exports every sollum object found in every scene. 
* **COLLECTION** - Exports all collections (excluding content from children collections)
* **SCENE COLLECTIONS** - Exports all collections including master (including content from children collections)
* **ACTIVE SCENE COLLECTIONS** - Exports all active collections (including content from children collections)

### Info Menu
![info menu](https://user-images.githubusercontent.com/35295214/141875798-5a0ee726-ce52-4fdc-a284-57eca7df9860.PNG)
* **Limit to - Selected** - Exports selected Sollumz objects in the active scene.
* **Limit to - Active collection** - Exports selected Sollumz objects in the active scene. (dependent on batch mode being OFF)
* **Sollum Types - Drawables** - Option to enable/disable exporting drawables.
* **Sollum Types - Drawable Dictionarys** - Option to enable/disable exporting drawable dictionarys.
* **Sollum Types - Bounds** - Option to enable/disable exporting bounds.

### Geometry Menu
![geo menu](https://user-images.githubusercontent.com/35295214/141875801-979ec42d-616b-4c07-8929-5f68dbbc3c77.PNG)
* **Use Transforms** - Exports all Sollum geometries with the transforms applied
 