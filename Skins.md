# Skins
adding custom skins to the game is at the moment not possble. However you can change the texture of all the available base game skins.

***

### location

`{root}\data\resource_packs\badger_base\textures\entity\`

the base skin files are stored in this folder. the dlc skins are ,once downloaded, stored in the same folder. Some files could potentially be here:
`{root}\internalStorage\premium_cache\` (needs checking!!!!)

***

### info
All skins need 6 files to function: the texture of the skin, lightmap of the skin, bumpmap of the skin, texture of the eyes, lightmap of the eyes and the bumpmap of the eyes.

***

### structure

**This is only checked for the base skins**

`tex_hero_Name_Biome_01,02,03_Type.png`

The Name property in the filename refers to the name of the character. there are 5 names with each 01, 02 or 03 after the next property:
* **champion**
* **guardian**
* **magus**
* **ranger**
* **warrior**

The Biome property in the file name refers to the biome the skin belongs to. there are 3 biome types: (add biome names)
* **bg**
* **rg**
* **dl**

The biome property can also be empty if the skin does not belong to a specific biome.


The Type property in the filename refers to what the textures purpose is. there are 6 types: 
* **d** = the skin
* **mr** = lightmap of the skin
* **n** = bumpmap of the skin
* **face_d** = the eyes/face
* **face_mr** = light map of the eyes
* **face_n** = bumpmap of the eyes

***

### modify
You can choose any of the skins to modify. Above information should provide you with enough information about what files you should modify. The only requirement is that the textures need to have the same file name. We will provide you with a template resource pack that will include all of the textures that you can change. You can get it here: https://github.com/krunkske/Minecraft-Legends-docs/blob/1658e2ffa3673facbe5d4a9ff9cc46328ecefafe/skins_template.zip

![skin template](https://github.com/krunkske/Minecraft-Legends-docs/blob/bfcbe00c057b9d08aaee58e22db8587ee600704e/skin_template_5x.png)

1. Left arm
2. Right arm
3. (red line) Cuff on both hands
4. Face (does not get used)
5. At waist down to knees
6. Head
7. Cape
8. Left leg
9. Right leg
10. Torso
11. Right shoulder
12. Left shoulder

DISCLAIMER!
In Minecraft Legends there is a Marketplace where you can buy skins. They don't officially allow any modifications to the skins. **Edit at your own risk!**

***
### credits
Skin template resource pack by Ikethepro18

Skin template modified by Krunkske

Corresponding body parts by Ajaze and Ikethepro18
***

### extra
* for now on CurseForge there is an explanation/mod: https://www.curseforge.com/minecraft-legends/mods/hero-templates
### To Do
* Add more info to the page