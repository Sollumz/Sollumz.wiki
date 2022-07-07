# Frequently Asked Questions

## What is Sollumz capable of?
* Currently Sollumz is capable of creating and editing models (.YDRs and .YDDs), Including but not limited to, buildings, clothing, peds, props, Etc.
*  Creating and editing archetypes (.YTYP and .YMAP) Including but not limited to MLOs, map placements, item definitions, etc.
*  Supports object and ped animations (.YCD) Limited to object animations and ped animations.
*  Creating and editing collisions(.YBN and .YDR) static collisions and embedded collisions, etc.


## What does Sollumz currently not support?
* Currently, Sollumz does not have .YFT support or .YTD support https://www.gta5-mods.com/tools/folders2ytd is a good substitute for .YTD support meanwhile.

## How do I install Sollumz?
* Go to https://github.com/Skylumz/Sollumz and download the latest version as a .ZIP, open Blender and go to edit -> preferences -> add-ons -> 'install' make sure to restart Blender.


## How do i import files to Blender with Sollumz?
* You will need codewalker to get the required files to import, make sure you have the LATEST version, find the model you want to export in codewalkers RPF explorer and right click -> export as XML https://cdn.discordapp.com/attachments/351357358460370944/968648553641701468/CodeWalker30_dev43.zip


## When I import a YDR the textures are not loaded
*  Save all the textures either from the model viewer or from the .YTD, in Blender go to file -> external data -> find missing files


## My MLO shows up in codewalker but not in game?
* Make sure you have applied the default flags to your bound geometryBVH of your mlo shell collision. also make sure you generate a manifest with your MLO ymap and ytyp in it 



## Im getting an error when importing a file
*9/10 the reason something imports incorrectly is your Sollumz is outdated, keep your Sollumz up to date.


## Im getting the error "object has no attribute "sollum_type" when exporting
*Your objects materials must be all sollumz materials for it to properly export



## When exporting i get the error "no objects of type: drawable dictionary or drawable or bound composite to export
* Recheck your object hierarchy is correct, or you probably didnt select hierarchy when going to export


## I am getting the error "object does not have geometry data" when exporting
* Your object hierarchy is incorrect or your drawable model is empty / missing drawable geometry
