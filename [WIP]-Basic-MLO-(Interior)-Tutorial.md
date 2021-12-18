This guide will teach you how to create an MLO using Sollumz. This tutorial assumes you already know how to [create drawables](https://github.com/Skylumz/Sollumz/wiki/Basic-Ydr-Creation-Tutorial) and [collisions](https://github.com/Skylumz/Sollumz/wiki/Basic-Ybn-Creation-Tutorial).

We will be creating an interior for this house in Paleto Bay.

<img src="https://user-images.githubusercontent.com/46362482/146654594-a6d1d22b-a71c-4bbb-955e-23972d6badf1.png" width="800" />

## 1. Obtaining the necessary files

When creating any MLO, there are a few things you will need to acquire in Codewalker:
* Ydr file for the exterior
* World collisions for the exterior (ybn)
* Ymap containing the interior

For the exterior, simply select the exterior in Codewalker while in entity mode and note the name of the object in the selection panel

<img src="https://user-images.githubusercontent.com/46362482/146654908-00056367-fb21-44e2-a0cd-cc06d86fb8bf.png" width="800"/>

Copy this name, and paste it into the search field of the Codewalker RPF Explorer. You should see a .ydr file with that name. Right-click it and "Export XML" to a location of your choosing.

<img src="https://user-images.githubusercontent.com/46362482/146654981-e3e340ea-e71d-470a-8069-4111a247c15a.gif" width="800"/>

Next, switch to collision mode in Codewalker.

<img src="https://user-images.githubusercontent.com/46362482/146655040-b8e85d33-53c3-43df-9f63-95722d3885a9.gif" width="600" /> 

Now select the collision that is a part of your exterior. Repeat the same process for the exterior ydr, but this time you will be looking for a .ybn file.

Finally, you will want to obtain the ymap. Switch back to entity mode and select the exterior again. In the selection panel, you should see a "ymap" field. This is the name of the ymap that the exterior is a part of. Copy that name, search for it in the RPF explorer, and export the XML.

## 2. Modifying the files

You will need to cut out the windows and doors for the exterior and collisions. Create a new Blender file and import the ydr and ybn. You will notice that the collisions are located far off in the distance which is expected as they are _world_ collisions meaning they are positioned in [world space](https://bladecast.pro/blog/local-vs-world-space-why-two). To teleport to the collision, select any of the [GeometryBVH](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-geometrybound-geometry-bvh) objects or Bound Polygons and press the Numpad "." key. You may also notice that the [Bound Composite](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-composite) is located at``0,0,0``, far away from the rest of the collisions. To fix this you can run the [Center Composite tool](https://github.com/Skylumz/Sollumz/wiki/Tools#center-composite), which will make the composite easier to work with, but not affect export. 

