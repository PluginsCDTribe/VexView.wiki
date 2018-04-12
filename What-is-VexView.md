## Getting Start
What is VexView?

Please forgive me, My English is not very good

It allows you to open a custom GUI for the player, and you can customize buttons, pictures, text messages, a full server-controlled GUI.

## Join announcement configuration
Let's first take a look at announcement.yml (Join announcement configuration)

Which GUI file to use (Please edit any gui file in **plugins\VexView\gui**)

`gui: 'normal'`

#GUI open delay on player join the server (Set to -1 to disable Join announcement)

`delay: 60`

#Whether to open AuthMe hook ,if true ,the GUI will not be displayed until the player login.

`authme: true`

#Picture displayed on GUI (Please edit any image file in **plugins\VexView\image**)

`image: 'example'`

#Custom text message content (Please edit any text file in **plugins\VexView\text**)

`text: 'text'`

#Custom button (Please edit any button file in **plugins\VexView\button**)

`buttons:`

`— 'test'`

Through this configuration file, you should understand the full content of a GUI.
text、image、gui、buttons ,these are the basic elements that make up a GUI

