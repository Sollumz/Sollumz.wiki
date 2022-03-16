### Accessing the tools
The tools menu can be found in the 3D view sidebar

<img src="https://user-images.githubusercontent.com/46362482/140246942-457a7abc-cfd4-42cc-8425-ea9fe6f979fd.gif" alt="tools location" width="200"/>

***

## General Tools

### Views
These options allow you to hide various different Sollumz objects from the view with ease.

### Debug Tools
Some updates may have caused the sollum type of objects in the scene to change. The **Debug Hierarchy** tool can fix this. Select the object you want to fix, choose the sollum type that the object _should_ be from the dropdown, and click "Fix Hierarchy".

<img src="https://i.imgur.com/x8oXMCz.gif" alt="sollumz fix hierarchy" width="500" />

### Ymap Tools
Here you can import/export .ymap.xml files. If you have objects in the scene that are entities of the imported YMAP, each of these objects will have its position set according to the YMAP. Under the **Entity** sub-panel, you can edit the properties of the selected entity (Drawable objects only). Exporting will take these entity properties from all the Drawables in the scene and place them in the exported .ymap.xml file.

### Vertex Painter
This tool allows you to quickly paint all vertices of an object one color.

<img src="https://user-images.githubusercontent.com/35295214/141408752-2ad0507d-4b94-47e6-8ba1-0601dc8dffbc.gif" alt="sollumz vertex painter" width="800" />

***

## Drawable Tools

### Create Shader
This tools allows you to create a GTA V shader material on the selected object(s) (must be a Geometry object). Simply select a shader and click "Create Shader Material". If you're not sure which shader to use and just want a basic image texture, choose the default shader. (note: The .ydr.xml file format only allows for one material per Geometry object, so if you export a model that has geometries with multiple materials, those geometries will be split up by each material in the exported file. This shouldn't be a problem for most people though.)

<img src="https://user-images.githubusercontent.com/35295214/141403487-ec9c4f38-9b12-4fa9-a2ef-7b085258a6c6.gif" alt="creating a shader" width="800" />

### Create Drawable Objects
These operators allow you to create various different Drawable objects. 

**Create Sollumz Drawable** will create an empty drawable if nothing is selected. If objects are selected, this operator will create a single Drawable with a Drawable Model for each selected object. When the **Separate Objects** option is ticked, it will create a Drawable for each selected object. The **Use Names** option determines whether or not to use the names of the selected objects in the newly created Drawable.   


***

## Static Collision Tools

### Create Bounds
These operators allow you to create various different collision objects. These behave the same way as the Drawable creation tools.

### Create Material
Much like the **Create Shader** tool for Drawables, this operator creates a collision material on the selected object(s). The collision material will determine how the collision behaves when interacted with in-game. 

This only works on objects that have mesh data. The YBN format requires that each object has only one collision material. However, since Bound Poly Mesh is made up of Bound Poly Triangles, it _can_ have multiple materials.

### Center Composite
When importing world collisions, the Bound Composite empty object will be positioned at 0,0,0 while the rest of the collision objects will be positioned far off away from the origin. This tool is provided to center the Bound Composite empty object with the rest of the collisions. Using this tool will have no effect on export. **Note: Must have a Bound Composite empty selected for the button to appear!**

### Flag Presets
Flag presets allow you to quickly set collision flags for a Bound Geometry or Bound GeometryBVH object. If you have made any flag presets that you think may be useful to others please share them and we may bundle them with Sollumz!

* **Save Flag Preset** will save the current flags selection with the name provided. These files are stored in `addons/Sollumz/ybn/flag_presets.xml`.
* **Delete Flag Preset** deletes the selected flag preset (be careful this cannot be undone!) and **Apply Flags Preset** applies the selected flag preset to the object.
* **Clear Collision Flags** clears all selected flags from the object.

<img src="https://user-images.githubusercontent.com/46362482/142034391-5ae44b60-d81e-40e6-8572-ab43151f9a4a.gif" width="800"/>


***

## Sollumz Settings

### Shared Texture Folder
Sollumz allows you to supply a "shared texture folder", so the plugin can search for non-embedded textures in this folder on import of a .ydr.xml file. To set the shared texture folder, navigate to ``Edit > Preferences > Add-ons > Sollumz > Shared Texture Folder`` (note: this does read child directories too, so you can make sub folders underneath the main folder to separate your textures.)

<img src="https://user-images.githubusercontent.com/46362482/141886329-f8b3bb32-7637-4cee-8cc9-9fd9384cec1c.gif" width="800"/>
