# LegendsLoader
LegendsLoader is a program I'm currently working on that will make it easier to replace the files for modifications to the game. You can get the Beta here: https://curseforge.com/minecraft-legends/mods/legendsloader (link is not functional yet but try).

## how it works
LL will make it easier to change the game files in bulk. It can replace (or in the future change) all of the game files that need to be in a few clicks. Mod, Skin and texture pack makers will only need to provide the files and where they should go and LegendsLoader does the rest. It will make it easier to change the skin textures by just providing the texture and what skin you want to replace. LL is in Beta at the moment. The source code can be found here: (add source code link)

***

## features
* Change the game files in bulk for easy mod development.
* saving all the files that have been changed so will be easier to revert mods.
* custom skin support
* custom mount skin support (not in Beta)

***

## Technical stuff
LL is made in Python with some standard libraries. the source is available on this GitHub page. It works by reading a .json file where all of the directories of the files that need to be changed are in. It replaces those and will write in another  file what files have been modified so it will be easier to remove those files and remove all of the modifications you have made.

***

# how to load mods
The following info should provide you with (hopefully) enough info on how to load mods or skins into the game.
## loading mods
First, drop the path.json file onto LL.exe or open LL and select the path.json file under the Mod tab. Now select the MCLG game folder (the folder with the MCLG exe in) and the skin you want to replace. Press Apply and if everything goes well the skin now works!

## loading skins
First, drop the .png file onto LL.exe or open LL and select the .png file under the Skin tab. Now select the MCLG game folder (the folder with the MCLG exe in) and the skin you want to replace. Press Apply and if everything goes well the skin now works!

***

# how to make mods
If you want to make mods for LegendsLoader, you will need to provide all the files you have modified and a .json file with all of the file paths and where they need to go. A template JSON file will be provided here: https://github.com/krunkske/Minecraft-Legends-docs/blob/67b5fcf6a804b82990ab7e00e3c4025842133111/path.json. The JSON file name should be path.json and the folder with all the files should be named FILES. It’s recommended to keep these names as they might be inportant for automatically loading mods in the future (not sure if i will do this).

### path.json

In this file are 4 parameters:
* type
* all_files
* file_path_start
* file_path_destination

### Type

For now the type doesn’t work but it will in the future. Currently, there are two mod types: skin and mod. Skin does not work so it is NOT reccomended to use this one.

### all_files

In this parameter should be all the names of the files you have modified. If a file is not here it will not be replaced or added when LL is replacing all the files.

### file_path_start

In this parameter should be all the file paths of the files that you provide. The file paths need to have the right extension and destination as you expect but the path can be kind of wonky so if it doesn’t work or crashes LL try to mess around with the slashes in between the folder path.

### file_path_destination

Works exactly the same as file_path_start but this time where the file should go.

You can check the Trello board for what I’m currently working on: https://trello.com/w/602109dd1895535a2abbc645/members/requests

* add more stuff