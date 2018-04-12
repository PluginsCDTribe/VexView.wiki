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

authme、dalay项先不看，我们看看另外的三项内容，要给玩家打开一个自定义的GUI
首先就是要想好GUI的样式、GUI里面的内容。
因此，我们需要一些已经定义好的内容来帮助我们构造一个GUI界面。
text、image、gui、buttons（文本内容、图片内容、展示界面、按钮组件）正是我们需要定义的东西。

