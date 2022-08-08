# Frequently Asked Questions

## What is Sollumz capable of?
* Currently Sollumz is capable of creating and editing models (.YDRs and .YDDs), Including but not limited to, buildings, clothing, peds, props, Etc.
*  Creating and editing archetypes (.YTYP and .YMAP) Including but not limited to MLOs, map placements, item definitions, etc.
*  Supports object and ped animations (.YCD) Limited to object animations and ped animations.
*  Creating and editing collisions(.YBN and .YDR) static collisions and embedded collisions, etc.


## What does Sollumz currently not support?
* Currently, Sollumz does not have .YFT support or .YTD support, https://www.gta5-mods.com/tools/folders2ytd is a good substitute for .YTD support meanwhile.


## How do I install Sollumz?
* Go to https://github.com/Skylumz/Sollumz and press "Code" then download the zip file. Next open Blender then edit > preferences > add-ons > 'Install', then choose the downloaded zip file from earlier and restart Blender. 


## How do I import files to Blender with Sollumz?
* You will need Codewalker to get the required files to import, make sure you have the **LATEST** version, find the model you want to export in Codewalker's RPF explorer and right click -> export as XML.
[Codewalker Download](https://cdn.discordapp.com/attachments/351357358460370944/968648553641701468/CodeWalker30_dev43.zip)


## When I import a YDR the textures are not loaded
* Save all the textures from either the model viewer (in Codewalker) or from the .YTD. In Blender go to file -> external data -> find missing files


## My MLO shows up in Codewalker but not in game?
* Make sure you have applied the default flags to your bound GeometryBVH of your MLO shell collision. Also make sure you generate a manifest with your MLO YMAP and YTYP in it 


## I'm getting an error when importing a file
* 9/10 the reason something imports incorrectly is your Sollumz version is outdated, keep your Sollumz up to date.


## I'm getting the error "object has no attribute "sollum_type" when exporting
* Your object materials must be all Sollumz materials for it to properly export.


## When exporting I get the error "no objects of type: drawable dictionary or drawable or bound composite to export
* Check if your object hierarchy is correct, or you probably didn't select hierarchy when going to export.


## I'm getting the error "object does not have geometry data" when exporting
* Your object hierarchy is incorrect or your drawable model is empty / missing drawable geometry.
