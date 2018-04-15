## 开启BQ对话框
如果你使用了 BetonQuest 插件，那么现在就可以获得更逼格的展示了，你可以自定义对话展示框。

注意：支持任意数量的选项，请跟据实际情况设置选项数量，避免选项过多无法显示。

你可以自定义以下内容：
* 对话框样式（仅本地）
* 按钮样式（仅本地）
* NPC立绘（URL或本地）

首先来说如何开启此功能，首先请确保你服务器安装并成功加载了BetonQuest插件。

打开服务端文件夹下的plugin/VexView/bqconversation.yml文件

`gui: true`

将gui项设置为true。

然后在BQ的配置文件中，将default_conversation_IO项，修改为simple（必须 | 考虑到多方面原因，没有使用接口）

`default_conversation_IO: simple`
## NPC立绘设置

然后回到VexView的配置文件中，在这里，你可以自定义每一个NPC的立绘图。（其实就是在对话框左端展示的图片）

要自定义一个NPC立绘图，首先要让这个NPC能够被插件识别，我们找到 plugins\BetonQuest\default\conversations 目录

打开你的对话配置，找到quester项，en后面的名称即为NPC英文名称（如果没有请自行添加）

`quester: `
`  en: 'Innkeeper'`
`  cn: "§5旅馆老板"`

我们在bqconversation.yml下面接着写，具体格式如下：

#NPC在BQ对话中配置文件中的英文名称

`Innkeeper: `
`   image: '[local]t.png'`
`   xSize: 239`
`   ySize: 261`
`   xShow: 120`
`   yShow: 130`

最后，进入游戏，与NPC对话时，就可以显示出我们的自定义面板了！

![](http://i4.fuimg.com/604599/c17ec3c756ad11d2.png)