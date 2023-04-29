# LegendsLoader
LegendsLoader is a program I'm currently working on that will make it easier to replace the files for modifications to the game. It will only need one file and all the files it should replace.

## how it works
LL will make it easier to change the game files in bulk. It can replace or change all of the game files that need to be in one simple click. Mod/texture pack makers will only need to provide the files and where they should go and Legends Loader does the rest. It will also make it easier to change the skin textures by just providing the texture and what skin you want to replace it with. LL will hopefully be released soon!

***

## features
* changing the files in bulk
* saving all the files that have been changed so it’s easier to revert mods
* custom skin support
* more stuff I hope

***

## Technical stuff
LL is made in Python and on release, the source code will be published on this GitHub page. It works by reading a .json file that the developer provides. In that file are all of the directories of the files that need to be changed. It replaces those and will write in another .json file what files have been modified so it will be easier to remove those files and remove all of the modifications you have made.

***

# how to load mods
The following info should provide you with (hopefully) enough info on how to load mods or skins into the game.

## loading skins
First, drop the .png file onto LL.exe or open LL and select the .png file under the Skin tab. Now select the MCLG game folder (the folder with the MCLG exe in) and the skin you want to replace. Press Apply and if everything goes well the skin now works!

***

# how to make mods
If you want to make mods using LegendsLoader, you will need to provide all the files you have modified and a .json file with all of the file paths and where they will have to go. A template JSON file will be provided here: https://github.com/krunkske/Minecraft-Legends-docs/blob/67b5fcf6a804b82990ab7e00e3c4025842133111/path.json

It’s recommended to keep the same file name for now. In this file are 4 parameters:
* type
* all_files
* file_path_start
* file_path_destination

### Type

For now the type doesn’t matter but it will in the future. Currently, there are two mod types: skin and mod. Skin is for skins and mod is for modifications.

### all_files

In this parameter should be all the names of the files you have modified. If a file is not here it will not be replaced or added when LL is replacing all the files.

### file_path_start

In this parameter should be all the file paths of the files that you provide. The file paths need to have the right extension and destination as you expect but the path can be kind of wonky so if it doesn’t work or crashes LL try to mess around with the slashes in between the folder path.

### file_path_destination

Works exactly the same as file_path_start but this time where the file should go.

You can check the Trello board for what I’m currently working on: https://trello.com/w/602109dd1895535a2abbc645/members/requests

* add more stuff