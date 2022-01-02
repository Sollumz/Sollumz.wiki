Autumn has found an outfit she wants to wear in Los Santos, but the clothing was designed for a male ped and doesn't quite fit her right. Now she's wondering "How can I tailor these clothes to fit ME better?"

For this tutorial, we will be modifying a piece of clothing for a Freemode ped model.

<img src="https://user-images.githubusercontent.com/32906107/147858925-590bbe0c-51b6-4f65-af4a-24771aa2f9c4.png" alt="sleeveless shirt" width="800" />
<br/>


### 1. Exporting the Files
The first step is to export the male and female Freemode ped skeletons to use when importing and exporting clothes that are rigged to the ped. These are located at **x64v.rpf\models\cdimages\streamedpeds_mp.rpf** and can be saved separately to be used with any ped clothing or accessories you edit in the future.

<img src="https://user-images.githubusercontent.com/32906107/147859612-d59e6964-f628-4590-8d54-f9997dab7df8.png" alt="ped skeletons" width="800" />
<br/>


Next, you will need to find the name of the article of clothing you want to edit. You can find these categorized and searchable at <a href="https://tobii.space" target="_blank">tobii.space</a> or your favorite GTA file index site.
<img src="https://user-images.githubusercontent.com/32906107/147859115-0c742245-20c9-4424-badb-84a8fab8cd94.png" alt="tobii.space" width="800" />
<br/>


Find the item you want to modify in CodeWalker RPF Explorer by searching for a unique part of the item's name. Note that the preview for clothing might be checkered or blank as the textures are assigned in game to allow for different colors and patterns.

<img src="https://user-images.githubusercontent.com/32906107/147883176-62c521e8-bc5a-42af-aabd-1bf4b6aa2911.png" alt="RPF Explorer" width="800" />
<br/>

Export this file to XML in its own folder.

<img src="https://user-images.githubusercontent.com/32906107/147883458-3138c815-07ed-4da3-89de-445b1448485a.png" alt="Exported Files" width="600" />
<br/>

Export the .YTD texture dictionary with the name matching the color you want to use as a preview while modeling.

<img src="https://user-images.githubusercontent.com/32906107/147884321-de5ef962-fdf4-4716-939c-59e903e3926e.png" alt="Exported Files" width="600" />
<br/>

### 2. Arranging the Files

Copy the matching male **or** female skeleton .yft.xml file from where you downloaded it above.

<img src="https://user-images.githubusercontent.com/32906107/147884290-f66dd3fb-fd60-4acb-85b2-714c00205afa.png" alt="Exported Files" width="600" />
<br/>


Copy the .DDS texture from the _diff_ folder exported with the YTD file and paste it into the folder with the same name as your piece of clothing alongside the _normal_ and _spec_ textures.

<img src="https://user-images.githubusercontent.com/32906107/147884438-117a2c36-c1c3-4e18-a9ad-5f097d60be59.png" alt="Texture Files" width="600" />
<br/>


### 3. Importing Files

Use the following settings to import your .ydd.xml file for editing. The _diff_ texture you placed in the folder above will automatically be loaded as your object’s texture with the right mapping, and the .yft.xml file will be used to provide the skeleton when the 'Import External Skeleton' box is checked.

<img src="https://user-images.githubusercontent.com/32906107/147884555-a01e0bc9-7473-4720-8372-b0cefdc8328a.png" alt="Import Settings" width="800" />
<br/>


### 4. Working with Imported Files

You can click the _eye_ icon on these items in Blender to hide all except the high-LOD version of your item. The _eye_ icon on the top object will hide the skeleton controls so they’re not in the way. The .001, .002, and .003 versions of the model are the High, Mid, and Low LOD versions of the item respectively.

<img src="https://user-images.githubusercontent.com/32906107/147884606-8fc5438c-d164-4a11-827e-32943f4c838b.png" alt="Imported Files in Blender" width="600" />
<br/>


Rename the very top item to remove any .### after the object name. It will usually swap names with the skeleton object below it. This makes sure when you export the YDD it has the right name.

<img src="https://user-images.githubusercontent.com/32906107/147884829-c3bea148-23fa-4696-8131-5fd782d865d1.png" alt="Imported Files in Blender" width="600" />
<br/>

<img src="https://user-images.githubusercontent.com/32906107/147884830-ad235701-fd78-4aad-8902-ef07c936f15a.png" alt="Imported Files in Blender" width="600" />
<br/>


### 5. Edit the Model

From here, make any changes to the different LOD versions of your model. Be sure when editing not to make any changes to the skeleton or the Vertex Groups for your objects unless you're very sure of what you're doing. Don't forget to save your Blender project in case you need to make changes again in the future!
<br/>


When you finish making the edits to your clothing's model, select the whole hierarchy by right-clicking the top item and choosing 'Select Hierarchy'.

<img src="https://user-images.githubusercontent.com/32906107/147885112-ef2ea9a0-37eb-4a4b-adbd-82301e481cf9.png" alt="Select Items for Export" width="600" />
<br/>


### 6. Exporting the Model

Use these settings to export your model after editing and selecting the whole hierarchy.

<img src="https://user-images.githubusercontent.com/32906107/147885121-fd51ccc9-51b3-4014-b588-35e61219ff6b.png" alt="Exporting from Blender" width="800" />
<br/>


After exporting, to make sure your model imports correctly to RPF Explorer, rename the folder exported alongside the .ydd.xml and remove any extra numbers so it matches the name of the .ydd.xml file.

<img src="https://user-images.githubusercontent.com/32906107/147885196-aa6769b6-4926-4c23-a063-7233aab4f272.png" alt="Renaming Texture Folder" width="600" />
<br/>


Open CodeWalker RPF Explorer to a location in your _mods_ folder and enable Edit mode. Drop the .ydd.xml file into the window or right-click in the window and choose 'Import XML' and it will be converted to a new .ydd file for use in the GTA engine.

<img src="https://user-images.githubusercontent.com/32906107/147885273-a4b5bedc-9928-4a15-a0f8-8efb568ad324.png" alt="Import YDD to RPF Explorer" width="800" />
<br/>


### 7. After Exporting

If you double-click the newly imported model to view it in the RPF Explorer preview, you can see your object with its changes. From here you can check for any errors or strange shading and repeat above steps to correct them if needed. This file is ready to import to your custom clothing files, however you have them set up, and will be compatible with all the .YTD texture files that the original clothing item used.

<img src="https://user-images.githubusercontent.com/32906107/147885379-cc5dbec6-2d6f-401d-afe5-eb8a7d6bc3f5.png" alt="Import YDD to RPF Explorer" width="800" />
<br/>

Have fun, and happy modding!