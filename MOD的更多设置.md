## 自动连接服务器
设置自动连接服务器非常简单，在客户端的`.minecraft`中找到`config`文件夹，然后打开`vexview.cfg`，找到`aoutconnect`项，将`Enable`设置为`true`，然后在下面的`IP`处填写服务器的IP地址，带上端口。

autoconnect {

    B:Enable=true

    S:IP=localhost:25565

}

## 自定义客户端标题
像上面一样，打开`vexview.cfg`文件，找到`client`项，直接在下面`Title`后面写上想要自定义的标题即可：

client {

    S:Title=卢本伟牛逼

}

## BQ对话框相对布局
考虑到某些玩家使用高分辨率的客户端，对话框显示出来的效果非常差，图片不会自动拉伸等，我们设计了相对布局。相对布局采用按游戏窗口大小百分比的形式，设置对话框的大小。将`Enable`项改为`true`以启用此功能，下方`Height`为相对高度，`Width`为相对宽度，对话框会自动居中。
relativelayout {

    B:Enable=false

    D:Height=0.2

    D:Width=0.9
}