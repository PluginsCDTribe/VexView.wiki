## VexGui, VexImage and VexButton
To use VexView to display a custom GUI interface, you need to use these classes: VexGui, VexImage, and VexButton

They correspond to GUI objects, custom picture objects, button objects, respectively.

The corresponding construction method is as follows:

![](http://i4.fuimg.com/604599/e5d41751f0c73be9.png)

![](http://i4.fuimg.com/604599/4a8c4ae275e2ab98.png)

![](http://i4.fuimg.com/604599/8f9c8e99c1b6bca3.png)

## Open the GUI for the player

You can use the openGui() method of the VexViewAPI class to open a GUI for the player.

![](http://i4.fuimg.com/604599/16c044c15d98d8a7.png)

A total of five methods, you can use any of them according to the actual situation, of which there are three parameters that need the above-mentioned three kinds of objects, the other two is the use of the configuration folder inside the file.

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