## Button
Plugins now support button components. You can add one or more button components to a GUI interface.
First of all, the buttons also need textures. However, there is a small requirement for the button textures. You need to draw the buttons in two states in a 256*256 png image. 
Both types of buttons must be placed side by side and must be drawn from the top left corner of the entire texture!
The style of a button can be this:

![](http://i4.fuimg.com/604599/76bc945829297734.png)

## Button configuration 
Regarding the other settings of the button, most of the parameters are the same as the previous custom picture.
A sample button file is:

#ID of the button, the ID of each button must be different, otherwise it will appear

#Unpredictable consequences

`id: 0`

#Text displayed on the button

`name: 'confirm'`

#URL mapping for button map

`url: '[local]button.png'`

#Button to display the x-axis coordinates

#Use the upper right corner of the GUI interface as the origin

`x: 76`

#Button to display the y-axis coordinates

#Use the upper right corner of the GUI interface as the origin

`y: 140`

#Button map width and button width

`width: 68`

#Button map height and button height

`high: 16`

#The command executed after pressing the button can be multiple

`commands:`

`- 'help'`

#Whether to close the GUI after pressing the button

`close: true`