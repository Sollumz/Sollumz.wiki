### Accessing the tools
The tools menu can be found in the 3D view sidebar

![tools location](https://user-images.githubusercontent.com/46362482/140246942-457a7abc-cfd4-42cc-8425-ea9fe6f979fd.gif)

## General Tools

### Views
These options allow you to hide various different Sollumz objects from the view with ease.

### Ymap Tools
Here you can import/export .ymap.xml files. If you have objects in the scene that are entities of the imported YMAP, each of these objects will have its position set according to the YMAP. Under the **Entity** sub-panel, you can edit the properties of the selected entity (Drawable objects only). Exporting will take these entity properties from all the Drawables in the scene and place them in the exported .ymap.xml file.

### Vertex Painter
This tool allows you to quickly paint all vertices of an object one color.

## Drawable Tools

### Create Shader
This tools allows you to create a GTA V shader material on the selected object(s). Simply select a shader and click "Create Shader Material". If you're not sure which shader to use and just want a basic image texture, choose the default shader. 

Note: The .ydr.xml file format only allows for one material per Geometry object, so if you export a model that has geometries with multiple materials, those geometries will be split up by each material in the exported file. This shouldn't be a problem for most people though.

### Create Drawable Objects
These operators allow you to create various different Drawable objects. 

**Create Sollumz Drawable** will create an empty drawable if nothing is selected. If objects are selected, this operator will create a single Drawable with a Drawable Model for each selected object. When the **Separate Objects** option is ticked, it will create a Drawable for each selected object. The **Use Names** option determines whether or not to use the names of the selected objects in the newly created Drawable.   
