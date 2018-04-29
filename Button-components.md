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

#URL

`url: '[local]button.png'`

#Button to display the x-axis coordinates

#Use the upper right corner of the GUI interface as the origin

`x: 76`

#Button to display the y-axis coordinates

#Use the upper right corner of the GUI interface as the origin

`y: 140`

#Button image width and button width

`width: 68`

#Button image height and button height

`high: 16`

#The command executed after pressing the button can be multiple, you can use %player% variable instead of player name

`commands:`

`- 'help'`

#Whether to close the GUI after pressing the button

`close: true`

#You can use it to open another GUI interface

#Set to "-" to disable this function

`To: '-'`

## Test
The x and y coordinates of the button are the same as the contents of the custom picture. The origin is the upper left corner of the GUI interface.

The texture width of the button needs attention. Note that the height of the texture is the button texture you draw, the size of the button, the plugin will clip the 256*256 texture, and finally get the button you draw.

![](http://i4.fuimg.com/604599/3a9f951746409883.png)