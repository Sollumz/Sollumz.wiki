Franklin has just modeled himself a beautiful vacation cottage in Blender. Now he wonders, "HOW DO I GET MY BEAUTIFUL COTTAGE IN LOS SANTOS?" [Drawables](https://github.com/Skylumz/Sollumz/wiki/Object-Types#drawable) allow him to do this.

In this tutorial, we will create a YDR from this cottage model

<img src="https://i.imgur.com/CcMQkv5.png" alt="cottage" width="800" />

### 1. Converting the model to a [Drawable](https://github.com/Skylumz/Sollumz/wiki/Object-Types#drawable).
To do this, we will open the ``Sollumz Tools > Drawable Tools > Create Drawable Objects``, select the model, and click the **Create Drawable** button.
 
<img src="https://user-images.githubusercontent.com/35295214/141402395-2f4c06ea-89c5-4dc3-8876-ed449854b061.gif" alt="converting model" width="800" />

### 2. Converting Materials
Sollumz will be able to automatically convert most basic shader node setups, using the **Convert Material To Shader Material** tool.

<img src="https://user-images.githubusercontent.com/35295214/141402892-ebda74ec-7a57-4dd2-aac8-8212de6990f1.PNG" alt="converted shader" width="800" />

If the tool is not able to convert your setup, the materials that were applied will be deleted and replaced with "default" shaders. If you want to use these shaders you can assign the textures in the shading tab. If not, you will have to use the [Create Shader Tool](https://github.com/Skylumz/Sollumz/wiki/Tools#create-shader). Select the object, then select the material you would like to create, and finally click **Create Shader**. 

<img src="https://user-images.githubusercontent.com/35295214/141403487-ec9c4f38-9b12-4fa9-a2ef-7b085258a6c6.gif" alt="creating a shader" width="800" />

Next, go enter **Shading** tab and assign the textures you would like to use accordingly. (note: Codewalker will not import any other image file format other than **.DDS**)

<img src="https://user-images.githubusercontent.com/35295214/141403876-ae60543a-57c3-4e62-ad24-04d15b61d114.gif" alt="assigning textures" width="800" />

To edit the shaders parameters, go into the material properties tab and open the Sollumz dropdown menu.

<img src="https://user-images.githubusercontent.com/35295214/141404080-ef713ad3-653a-4fb5-a703-32f8d0126a2f.gif" alt="editing shaders parameters" width="800" />

To make the textures embedded, go into the material properties tab and then open the Sollumz dropdown menu. From here you can select each image node and enable the embedded property as well as adjust any embedded texture properties (note: most of the embedded texture properties will be overwritten with the exact data on import with Codewalker). 

<img src="https://user-images.githubusercontent.com/35295214/141407238-9a5c26f0-916a-4ab2-8934-213cbbee695d.gif" alt="editing shaders parameters" width="800" />

### 3. Apply all drawable extras (LOD level, LOD distances, vertex colors)
You might also want to edit some other properties. You can adjust the LOD levels by selecting the Drawable object, clicking the object properties tab, and opening the Sollumz dropdown menu. 

<img src="https://user-images.githubusercontent.com/35295214/141404842-a752d90a-7482-4a1a-a485-411706c051c1.PNG" alt="lod distances" width="800" />

You can also adjust the LOD level of the object by clicking on the [Drawable Models](https://github.com/Skylumz/Sollumz/wiki/Object-Types#drawable-model) underneath the Drawable object. The LOD level of a Drawable Model will apply to all of its child geometries. While it is possible to have multiple Drawable Models with the same LOD level, it is not recommended.

<img src="https://user-images.githubusercontent.com/35295214/141404596-8b31d3f4-5a7b-4368-b278-049c886faac9.PNG" alt="lod level" width="800" />

If you want to change the vertex colors to a custom color, you can either use Blender's default [vertex color paint mode](https://www.youtube.com/watch?v=8mNk6r_bwxI) (note: the conversion tool will create a vertex color layer if one is not already on your model). If you would like to just paint all of the vertex colors a single color, you can also use the [Vertex Painter tool](https://github.com/Skylumz/Sollumz/wiki/Tools#vertex-painter)

<img src="https://user-images.githubusercontent.com/35295214/141408659-562b1bd9-93b4-4146-9189-4aa525c6ded6.PNG" alt="sollumz vertex painter" width="800" />

### 3. Export
This is all that's required to create a Drawable in Sollumz! Congratulations on making it to the end!

<img src="https://user-images.githubusercontent.com/35295214/141411493-6967c209-42e3-4702-ac07-cdfc99c72d45.png" alt="exported model" width="800" />
  