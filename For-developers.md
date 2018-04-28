## VexGui
To use VexView to display a custom GUI, you need to use the VexGui object.

The corresponding construction method is as follows:

This object contains the following attributes:

`url` picture URL

`x` coordinate of the x texture display

`y` coordinates of the y texture display

`w` The actual width of the texture

`h` The actual height of the texture

`xs` Texture display width (can be used for scaling)

`ys` Texture display height (can be used for zooming)

`lvc` Components contained in the GUI (VexComponents)

"Components" include: buttons, text content, pictures, The components will be described later.

You can add components to a VexGui object using the `addComponent()` method.

## Open the GUI for the player

You can use the `openGui()` static method of the VexViewAPI class to open a GUI for the player.

## Event system
The plug-in provides five kinds of events for controlling the player's various behaviors.

![](http://i1.fuimg.com/604599/67d40cc79bf7bb14.png)

From top to bottom they are:
* BQ conversation option selection event (monitoring player selected option)
* Button click event (used to listen to player click on custom button)
* Download failed event (Failed to download the client image)
* Player closes the menu event (the player triggers after pressing ESC)
* Custom scoreboard events (called before each refresh scoreboard content)

Among them, there is an enumeration class in DownloadFailed
* It includes: GUI, IMAGE, BUTTON, LOGIN_IMAGE, BQ_NPC_IMAGE, SCOREBOARD_IMAGE
* They are: GUI interface mapping, custom image mapping, custom button mapping, custom login interface, NPC mapping, custom scoreboard

Among them, there is also an enumerated class in PlayerCloseGuiEvent
* It includes: LOADING, OPENED, LOGIN
* These are: the loading interface, the interface that has been loaded and displayed for the player, and the custom login interface.

## Send FlowView scrolling broadcast
As a developer, it is also very simple to send a FlowView message to the player, just call the static method of the VexViewAPI class:

`sendFlowView(Player player, String text, int y)`

![](http://i4.fuimg.com/604599/4a8954ddabd30fbb.png)