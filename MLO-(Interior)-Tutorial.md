**Note:** This tutorial uses the new ytyp tools which are unreleased, so you must download Sollumz from the Github repo to follow along. Just note that some features can break on the Github repo since it is being actively developed.

***

This guide will teach you how to create an MLO using Sollumz. This tutorial assumes you already know how to [create drawables](https://github.com/Skylumz/Sollumz/wiki/Basic-Ydr-Creation-Tutorial) and [collisions](https://github.com/Skylumz/Sollumz/wiki/Basic-Ybn-Creation-Tutorial).

We will be creating an interior for this house in Paleto Bay.

<img src="https://user-images.githubusercontent.com/46362482/146654594-a6d1d22b-a71c-4bbb-955e-23972d6badf1.png" width="800" />

## 1. Obtaining the necessary files

When creating any MLO, there are a few things you will need to acquire in Codewalker:
* Drawable for the exterior (.ydr)
* World collisions for the exterior (.ybn)
* Map placement file that places the exterior (.ymap)

For the exterior, simply select the exterior in Codewalker while in entity mode and note the name of the object in the selection panel

<img src="https://user-images.githubusercontent.com/46362482/146654908-00056367-fb21-44e2-a0cd-cc06d86fb8bf.png" width="800"/>

Copy this name, and paste it into the search field of the Codewalker RPF Explorer. You should see a .ydr file with that name. Right-click it and "Export XML" to a location of your choosing.

<img src="https://user-images.githubusercontent.com/46362482/146654981-e3e340ea-e71d-470a-8069-4111a247c15a.gif" width="800"/>

Next, switch to collision mode in Codewalker.

<img src="https://user-images.githubusercontent.com/46362482/146655040-b8e85d33-53c3-43df-9f63-95722d3885a9.gif" width="600" /> 

Now select the collision that is a part of your exterior. Repeat the same process for the exterior ydr, but this time you will be looking for a .ybn file.

Finally, you will want to obtain the ymap. Switch back to entity mode and select the exterior again. In the selection panel, you should see a "ymap" field. This is the name of the ymap that the exterior is a part of. 

<img src="https://user-images.githubusercontent.com/46362482/147365238-2bb684e1-06d6-477b-bffd-57981e090a96.png" width="400" /> 

Copy that name, search for it in the RPF explorer, and export the XML.

## 2. Modifying the files

You will need to cut out the windows and doors for the exterior and collisions. Create a new Blender file and import the ydr and ybn. You will notice that the collisions are located far off in the distance which is expected as they are _world_ collisions meaning they are positioned in [world space](https://bladecast.pro/blog/local-vs-world-space-why-two). To teleport to the collision, select any of the [GeometryBVH](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-geometrybound-geometry-bvh) objects or Bound Polygons and press the Numpad "." key. 

<img src="https://user-images.githubusercontent.com/46362482/146681356-c97fc332-6f0b-49b6-8089-ebf4b9231020.gif" width="800" />

You may also notice that the [Bound Composite](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-composite) is located at ``0,0,0``, far away from the rest of the collisions. To fix this you can run the [Center Composite tool](https://github.com/Skylumz/Sollumz/wiki/Tools#center-composite), which will center the composite empty to the rest of the collision objects without affecting export. This step is not required but can make the world collision easier to work with in Blender.

Let's now import the ymap so that we can align the exterior with the world collisions. From the ``Sollumz Tools > General Tools > Ymap Tools`` click ``Import ymap.xml``, and select the ymap you exported from Codewalker earlier.

<img src="https://user-images.githubusercontent.com/46362482/146681479-51a73227-16e0-4887-ad7a-1d45f9e3b201.gif" width="400" />  

You should notice now that our house is lined up with the world collisions. 

<img src="https://user-images.githubusercontent.com/46362482/146681525-f67e2881-05d6-4aa0-bf91-3f1ee7f82345.png" width="800" />

Proceed to cut out the doors and windows of both the collision and the drawable in any way you'd like. **Note**: if you are modifying a [Bound Polygon Shape](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-polygon-shapes-box-sphere-cylinder-capsule) (i.e. Bound Polygon Box) and wish to edit the mesh data you must convert it to a [Bound Polygon Mesh](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-polygon-mesh) first! You can do this by clicking the ``Sollumz Tools > Collision Tools > Create Bounds > Create Polygon Bound`` operator while the object you wish to convert is selected and the "Bound Polygon Mesh" item is selected from the dropdown. You will also want to tick "Replace Original" so that it will not create a new object.

<img src="https://user-images.githubusercontent.com/46362482/149412556-c57d9255-47d2-4a95-b1ae-db9e09a5fff9.gif" width="400" />


You should end up with something like this:


<img src="https://user-images.githubusercontent.com/46362482/146684247-fe86ce98-3219-4f6d-920b-d25ae5e6be2a.png" width="800" />

## 3. Creating the shell and collision

If you have not already, read the [Basic Ydr Creation Tutorial](https://github.com/Skylumz/Sollumz/wiki/Basic-Ydr-Creation-Tutorial) and [Basic Ybn Creation Tutorial](https://github.com/Skylumz/Sollumz/wiki/Basic-Ybn-Creation-Tutorial) to learn how to create drawables and collisions. I'd recommend modeling the shell first and then creating a [Bound Composite](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-composite) from the shell mesh you created like so:

<img src="https://user-images.githubusercontent.com/46362482/146684411-df27789e-ff75-4b77-984d-f20676300bf1.gif" width="800" />

The "shell" is generally a mesh with the walls, floors, and ceilings of the interior.

I'd name the objects to something useful like ``mlo_test_shell`` and ``mlo_test_col``. From here feel free to texture your shell or make any other changes to your liking. Also be sure to [apply flags](https://github.com/Skylumz/Sollumz/wiki/Basic-Ybn-Creation-Tutorial#3-apply-collision-flags) to all of the [GeometryBVH](https://github.com/Skylumz/Sollumz/wiki/Basic-Ybn-Creation-Tutorial#3-apply-collision-flags) objects you created in your interior collision.

## 4. Ytyp Creation

We now have everything we need to create a ytyp for the MLO. Open the ``Sollumz Tools > Archetype Definition`` panel and click ``Create YTYP``.
 
<img src="https://user-images.githubusercontent.com/46362482/146684930-bea4af9e-b2ef-4ee2-9210-fdbf3794d91a.png" width="400" />

Rename it to whatever you want, but it should stay consistent with the rest of the files. I named mine "mlo_test". 

Next, we will need to create an Archetype that defines our shell: 

<img src="https://user-images.githubusercontent.com/46362482/146685099-4ee3dbf5-a476-4a8f-8c1c-3853ec4a1bdb.gif" width="800" />

Then, we will need to create an Archetype that defines the MLO instance. Repeat the same process as you did for the shell, but select "MLO" from the dropdown and select your interior collision.

You should now have two archetypes—one for the MLO instance and one for the shell drawable. 

<img src="https://user-images.githubusercontent.com/46362482/147121838-02ca8070-3dec-4609-9090-c39d8ed9a8bb.png" width="400" />

## 5. Creating Rooms

Every MLO instance needs a "limbo" room which is the size of the entire MLO instance and is the room that represents the outside world. In Sollumz, you can easily create a limbo room by simply clicking the "Create Limbo Room" in the "Rooms" subpanel.

<img src="https://user-images.githubusercontent.com/46362482/147131499-18ecd00e-f81d-445f-a880-54d3684ab4fa.gif" width="600" />

If you can't see the room's blue bounding box, ensure "Show Room Gizmo" is enabled and you have the archetype's linked object selected.

Now you can start defining the other rooms in your MLO. To make this process easier, there is a "Set Bounds From Selection" button which will automatically set the room extents based on your selected vertices.

<img src="https://user-images.githubusercontent.com/46362482/147131604-e69fb00e-6e07-450d-a348-8e3bcd72b54f.gif" width="600" />

For me, I only have one room, so I will just use the "Create Limbo Room" tool again to get a room with the size of the whole interior and rename it to "main".

## 6. Room IDs

One thing the ybn tutorial does not mention is room IDs. Room IDs are properties of collision materials that determine which room the material's linked polygons are a part of. This is how the game determines which room the player is in. 

You can find the room IDs here:

<img src="https://user-images.githubusercontent.com/46362482/147132451-4ce3b64c-6b6f-4a02-988c-2f935080bd6d.png" width="400" />

You can set the room IDs in the ``Material Properties > Sollumz`` panel.

<img src="https://user-images.githubusercontent.com/46362482/146684708-5012e17f-4669-419b-b71b-9670dfeb4f83.png" width="400" />

The materials linked to walls and ceilings can have a room ID of 0 (the default value). Only the materials linked to floor polygons need their room ID set (which should be something greater than 0).

## 7. Add shell as an entity

The entities contained within an MLO instance are defined in the ytyp—not the ymap, so we must add the interior shell as an entity. With the object shell selected, select the MLO archetype, open the entities panel, and select "Add Selected Object as Entity".

<img src="https://user-images.githubusercontent.com/46362482/147122656-e9f52070-6f5c-4a50-9474-05fce08aca28.gif" width="600" />

Next, ensure the limbo room we created earlier is selected, and next to "Attached Room" click "Set to Selected". The shell should always be added to the limbo room. 

<img src="https://user-images.githubusercontent.com/46362482/147131652-135b0eaf-2e83-457f-8913-6663a960d733.gif" width="600" />

## 8. Create Portals

Now we need to create portals. Portals define where your doors and windows are located or any "hole" that makes the outside world visible. In Sollumz, creating portals is a very simple process. With your interior collision selected, simply select 4 verts, and in the portal panel click "Create Portal From Verts". You should now see your portal.

<img src="https://i.imgur.com/DIz9luP.gif" width="600" />
 
Next, set the correct "room from" and "room to" values. You will notice a blue arrow on your portal. This arrow indicates the direction your portal is facing which will be different depending on whether or not you created the portal from inside the MLO or outside of the MLO. For windows and doors, you should create the portal from the outside of the interior so that the arrow points to the outside.

<img src="https://i.imgur.com/GFNzx40.png" width="600" />

In my case, all of my portals are from main to limbo, meaning they are from the main room to the outside world. 

<img src="https://i.imgur.com/rHjT7iu.gif" width="600" />

Repeat this process for all your doors and windows.

## 9. Export

Everything on the Blender side of things is done, so you can export the ytyp, shell, exterior, interior collision, and world collisions. Ensure that the exterior and world collision files have the same name as the original file. If your shell, interior collision, or exterior has any transformations (position, rotation, or scale changed), then you will need to export those objects with "Use Parent Transforms" unchecked (found in the export window). If you imported a ymap to align your exterior then you will have to have this option unchecked when exporting it unless you moved it back to 0,0,0 and undid any scaling/rotation.
 
**Note:**  "Use Parent Transforms" only affects the transforms of the top-level drawable empty object. So if you for some reason lined up your shell by moving the geometry mesh object (not the parent empty) and export with "Use Parent Transforms" unchecked it will do nothing. Make sure you position your drawable/collision with the parent empty—not the mesh objects inside of the empty. 

<img src="https://user-images.githubusercontent.com/46362482/147135676-7f74bfc6-641f-4e0a-b76f-0ec755983169.png" width="400" />

The world collisions need to be exported with "Use Parent Transforms" _checked_, since they are positioned in world space.  You can limit the export to "Selected Objects" to export things separately. 

<img src="https://user-images.githubusercontent.com/46362482/147135993-7c4c6015-f7d8-4c7e-bbdc-26eb3622265f.png" width="400" />

## 10. Import into Codewalker

You will need to import all of these files into a custom rpf archive. If you want to see your MLO in story mode you will need to set up a mods folder. In my case, I will be streaming the assets as a FiveM resource, so I have just created a folder in my GTA V directory and created an rpf inside called "mlotutorial.rpf".

<img src="https://user-images.githubusercontent.com/46362482/147137569-a6ff952d-f45e-407e-b752-aa330055d87a.png" width="400" />

Restart Codewalker before moving on to the next step.

## 11. Creating a Codewalker project

Next, we will need to create a Codewalker project so we can create a ymap and edit the occlusions. Press "T" on your keyboard to bring up the tool panel, and create a new ymap file.

<img src="https://user-images.githubusercontent.com/46362482/147139877-963511b9-6fc2-44a5-ac4e-71fe483340b6.gif" width="400" />

Rename the ymap file to your liking. To stick with the file naming standards of GTA I will name mine "mlo_test_milo_". You can save both the ymap and the project to anywhere you want now, just be sure to remember to save whenever you make changes because you may have to restart Codewalker and reopen the project at some point.

Now, create a new ymap entity, set the archetype name to the name of the MLO archetype from the ytyp, and click "Calculate Streaming Extents".

<img src="https://user-images.githubusercontent.com/46362482/147140796-53922aae-fa31-48d2-8bad-f8efac715834.gif" width="600" />

Align your shell with the exterior. Assuming you modeled the shell over-top of the exterior, you should be able to set the shell's position and rotation to the position and rotation of the exterior in the ymap. In my case, the exterior ``cs1_06_house2.ydr`` is included in the ymap ``cs1_06_strm_1.ymap``, so I can obtain the position and rotation from that file. You could also select the exterior in Codewalker or in Blender (if you imported the ymap) to view the position and rotation.

You should now have something like this:

<img src="https://user-images.githubusercontent.com/46362482/147141814-cdd66fa8-260a-46c7-909e-f1b917db8f61.png" width="600" />

If not, ensure you have followed all steps correctly up to this point. Also, if the interior disappeared after moving/rotating it, try restarting Codewalker.

If you see the bounding box but there is nothing inside of it, you probably exported the shell incorrectly. This happens when you either import a ymap to line up your shell/interior collision with the exterior or move it manually. If you do that and export without having "Use Parent Transforms" checked and try to position the entity in the ymap, the geometry will be offsetted. Let's say you imported a ymap in Blender to align your shell. The drawable is now at ``123, 456, 789``. You export with "Use Parent Transforms" _checked_ (wrong) and place the shell in the ymap at the position ``123, 456, 789``. The actual origin of the geometry would now be at ``246, 912, 1578`` (``position of drawable in blender + position of ymap entity``). Unchecking "Use Parent Transforms" will export the shell at ``0, 0, 0`` (and reset rotation) so that when you place it with the ymap, the origin of geometry will actually be at the position you specify in the ymap. Return to [step 9](https://github.com/Skylumz/Sollumz/wiki/MLO-(Interior)-Tutorial#9-export) and ensure you export the shell and interior collision with "Use Parent Transforms" unchecked. 

## 12. Removing occlusions

We're almost done here! All we need to do now is remove the occlusions. Switch to occlusions mode in Codewalker. 

<img src="https://user-images.githubusercontent.com/46362482/147142892-bb78d532-ec3b-4a7f-8479-3a1f7d5274e0.gif" width="600" />

Notice you can now see these blue and red models. These are the occluder models, and they tell the game engine to not render geometry when the camera is inside of them. So if there are occlusions where your interior is located, it will cause issues. 

<img src="https://user-images.githubusercontent.com/46362482/147142966-25a40877-a3cc-436e-8b38-782972eafb02.png" width="600" />

This is the case for me, so the first thing I am going to do is add the occlusion ymap to my project. Select any of the occlusions and in the project window you should see an "Occluder Model" window pop up. Select the "Add to Project" button and the occlusion ymap will be added to your project.

<img src="https://user-images.githubusercontent.com/46362482/147143333-8b5ced2c-7cb4-4de2-b392-8cf6e964f2fe.gif" width="800" />

Proceed to delete all occlusions that block your interior by selecting them and pressing the "del" key.

<img src="https://user-images.githubusercontent.com/46362482/147144506-1cfff721-796b-4890-9d32-a358084b506a.gif" width="600" />

Save this occlusion ymap with all your other files.

## 13. Generating the manifest

As with any custom asset, before putting it into the game we need to generate the _manifest.ymf file or else you will not see the MLO in-game. This can easily be done from the Codewalker project window: 

<img src="https://user-images.githubusercontent.com/46362482/147144961-cbf95945-ecd6-4d86-b959-b5629dc37e4f.gif" width="600" />

Save this manifest file with your other files.

## 15. Loading the MLO in-game

This step will differ depending on whether you are [streaming your assets in FiveM](https://forum.cfx.re/t/how-to-stream-vehicles-models-from-server-to-client/274) or loading it into the mods folder. Bottom line, you will need to include all of the files you modified and created which should be:
* Exterior drawable (.ydr)
* World collisions (.ybn)
* Interior "shell" drawable (.ydr)
* Interior collision (.ybn)
* Ytyp
* Ymap that places your MLO
* _manifest.ymf
* Occlusion ymap (if you had to modify this)

That's it, you should now see your MLO in-game!

<img src="https://user-images.githubusercontent.com/46362482/147146633-ca02a255-cf93-4a62-bae3-7782af454706.png" width="800" />