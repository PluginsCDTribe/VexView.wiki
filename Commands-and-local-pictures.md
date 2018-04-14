## Commands
Plugins support the use of commands to open a GUI menu, so you can use this feature to open a custom GUI for the player, depending on how you use it.

The command to open the GUI is:

* /opengui <player name> <GUI file name> <picture file name> <text file name> <button component... (can be multiple)>
* Permission: vexview.admin

If you want to reload plugins, you can use: 

* /vexreload - Reload plugin
* Permission: vexview.admin

## Local pictures
For some players, due to network reasons, there may be problems with the resolution of the image URL. However, we provide a local image loading method. Simply put the image into the MOD to display the local image.

1. First, open the MOD body as a compressed file and find the following path: VexView_MOD.jar\assets\vexview\textures\custom
1. Then put the picture you made into it and place the local picture.
1. The url link in the plug-in configuration file can be filled with the form "[local] + image name" to tell the plug-in that this is a local image and use the local one directly. For example: [local]gui.png
1. Finally, entering the server can display custom local pictures.