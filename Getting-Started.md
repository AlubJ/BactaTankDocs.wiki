# Recommened Tools
* [Paint.NET](https://getpaint.net/) - An image editor
* [Blender](https://www.blender.org/download/) - For mesh replacements
* [Noesis](https://drive.google.com/file/d/1YffKkOsI0iKoXMIoEZyhQOOrE4Klb5Bf/view?usp=sharing) - A model viewer with a TTGames script
* [HxD](https://mh-nexus.de/en/hxd/) - A hex editor (For advanced users)

# Prerequisites
Firstly, you need a copy of the game you are going to be modding, extracted. Please follow this guide [here](https://www.youtube.com/watch?v=_EQ3hPrh0V8) before proceeding.

Before attempting any mesh replacements you will need a copy of Blender 2.8 or greater with the BactaTank plugin installed. You can find the plugin located in the `plugin` folder. To install in Blender go to `Edit >> Preferences >> Add-ons >> Install` and select `ttgames-model-format.zip` and install. After installing check the box to enable the plugin.

# Creating a Character
## Loading a Character
To load a character into BactaTank, either use; a preset character (amazing character bases built by talented modders to make your mods easier to make) or a character you want to load. You can drag character files onto BactaTank to open them too!
![bt_homepage](https://user-images.githubusercontent.com/47273965/199872809-8ddef9ad-430a-4548-a7ed-ac3c6fd0d5ba.gif)

## Editing Textures
To edit textures, select a texture, and export it. You can edit it in Paint.NET and save it as a `.dds` file with compression levels at `DXT1`, `DXT3`, or `DXT5`. To replace a texture click the `Replace Texture` button and select a new `.dds` file.
![bt_textures](https://user-images.githubusercontent.com/47273965/199873112-c96d64c0-b75b-4a13-8b6b-4b2a9404cb31.gif)

## Replacing Meshes
To replace a mesh, you should start by exporting the mesh you wish to replace to correctly align the new mesh. Export the new mesh from Blender as a `.btank` file and replace said mesh. BactaTank only allows for mesh replacements on static meshes.
![bt_meshes](https://user-images.githubusercontent.com/47273965/199874027-a36b0c2b-473d-463c-9b9e-b37cceab4342.gif)
