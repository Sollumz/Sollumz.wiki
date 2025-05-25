### Note: The new wiki is at https://docs.sollumz.org/.
***

## Briefly ##
In this tutorial we will import cabrio roof animation, slightly edit it and export to game.

Process is the same for peds or weapons.

Basic blender animation knowledge is required to follow this tutorial.

## Preparing Scene and Importing Animation ##
Before editing animation we have to prepare our scene. 

1. Open <ins>Codewalker RPF Explorer</ins>
2. Find `carbonizzare.yft` and `va_carbonizzare.ycd` located on path `update\x64\dlcpacks\patchday1ng\dlc.rpf\x64\levels\gta5\vehicles.rpf`
3. Right click on each file and select <ins>Export XML</ins> option in the menu
4. In Blender, go to `File->Import->Codewalker XML` and import `carbonizzare.yft.xml`
5. Once you have vehicle in scene, open import menu again and select `va_carbonizzare.ycd.xml`
6. In toolbar `Animation->Target skeleton` on the right  select `pack:/carbonizzare` and proceed import

![](https://i.imgur.com/4PsnIW1.png)

## Using Nonlinear Animation for Preview ##
Select roof clip in and press <ins>Apply Clip to NLA</ins> button in Sollumz Properties Panel

![](https://i.imgur.com/0Qs35Px.png)

## Editing Nonlinear Animation ##
In order to edit NLA, go to `Editor Type > Dope Sheet > Action Editor`

![](https://i.imgur.com/Lhz4pKU.png)

![](https://i.imgur.com/TuYUb6z.png)

Select roof animation action in drop down on the top middle of the tab

![](https://i.imgur.com/Ed8MYTc.png)

Now you will see all animation frames

![](https://i.imgur.com/16HEmHb.png)

Select vehicle skeleton and go to pose mode

![](https://i.imgur.com/vneHcKB.png)

![](https://i.imgur.com/14RoufP.png)

Now you can add, edit and remove animation frames

![](https://i.imgur.com/VsOOOP1.png)

## Exporting Edited Animation ##

When you've done with changes, go to `File > Export > Codewalker XML` and export Clip Dictionary

<img src=https://i.imgur.com/vrjR3NG.gif>