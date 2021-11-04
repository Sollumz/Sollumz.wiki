Let's say I've got this nice cottage modeled, but when I try to walk my GTA V character into the cottage to relax after a long day of mercilessly murdering the citizens of Los Santos I fall right through! That's where collisions come into play.

In this tutorial, we will create a YBN from this cottage model

<img src="https://i.imgur.com/CcMQkv5.png" alt="cottage" width="800" />

### 1. Converting the model to a [Bound Composite](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-composite).
To do this, we will open the ``Sollumz Tools > Static Collision Tools > Create Bounds``, select the model, and click the **Create Bound Composite** button.
 
<img src="https://i.imgur.com/Wsuu1PV.gif" alt="converting model" width="800" />

### 2. Apply collision materials
Next, we will apply some collision materials to the [Bound Polygon Mesh](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-polygon-mesh) that was created. We can do this in ``Sollumz Tools > Static Collision Tools > Create Material``. Select the object, select the collision material from the list you wish to apply, and finally click **Create Collision Material**. 

<img src="https://i.imgur.com/97mmAXO.gif" alt="adding collision materials" width="800" />

You can add as many materials as you would like to a [Bound Polygon Mesh](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-polygon-mesh), but not the other bound types (see [Object Types](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-polygon-mesh) for more info). After this, you can go into edit mode and assign these materials to individual faces.

### 3. Apply collision flags
You will also want to apply some collision flags. These flags vary depending on what type of collision you are creating. In most cases, you will want to [apply the default flags preset](https://github.com/Skylumz/Sollumz/wiki/Object-Types#bound-polygon-mesh). 

### 3. Export
You're all set! This is all you have to do to make a working collision!

<img src="https://i.imgur.com/lPXRv3E.png" alt="adding collision materials" width="800" />
  