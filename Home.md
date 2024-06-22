# MOD介绍

> [!IMPORTANT]
>
> 模组核心：`Fabric`  
> 支持版本：`1.20.6+`  
> 安装要求：`仅客户端`  

&nbsp;  
# 模组定位
Dynaval开发灵感来源于脚本，它的定位更像一个“助手”，它并不像FAWE那样强大，同时它些许功能基于FAWE，在下面的描述中，我会逐渐让你了解它是做什么的，以及它是怎样工作的。

 > [!TIP]
 > 
 > `Dynaval的应用场景通常是在服务器中，而不是在客户端中！`

&nbsp;  
# 工作原理
Dynaval的工作是通过`修改客户端跟服务器之间的交互`来是现实的，例如：

 ```
 更改玩家的交互、更改客户端的发送的指令、更改客户端显示、执行预设脚本......
 ```

 > [!TIP]
 >
 > 执行这些操作几乎都是基于`客户端发送的数据包`，以及使用一些`存在的指令`来实现的！`如果没有创造权限，你将不能使用大部分功能，同时服务器需要FAWE！`

&nbsp;    
# 特点介绍   

> [!NOTE]
>
> - [ ] 在此章中我挑选了部分功能进行介绍，如果有兴趣了解全部，可以前往WIKI查看。

### 	◉特殊方块

你将可以`获取方块任意状态的物品`，并且它会根据你的视线进行旋转，这些物品本身是无法直接使用的，所以需要一些指令权限，例如：`setblock`、`fill`、`sphere`、`pos1+pos2+set`。

> [!WARNING]
>
> 你必须要拥有其中一条指令的权限！建议是worldedit的sphere指令


### 	◉动态参数

假设你输入[TID]，它会`返回对准的方块ID、state`，假设此时你对准的是草方块，此时你输入指令
`//rep [TID] sand`会等同于输入`//rep grass_block[snowy=false] sand`

&nbsp;  
# 特点介绍   

> [!NOTE]
>
> - [ ] 在此章中我挑选了部分功能进行介绍，如果有兴趣了解全部，可以前往WIKI查看。

### 	◉特殊方块

你将可以`获取方块任意状态的物品`，并且它会根据你的视线进行旋转，这些物品本身是无法直接使用的，所以需要一些指令权限，例如：`setblock`、`fill`、`sphere`、`pos1+pos2+set`。

> [!WARNING]
>
> 你必须要拥有其中一条指令的权限！建议是worldedit的sphere指令


### 	◉动态参数

假设你输入[TID]，它会`返回对准的方块ID、state`，假设此时你对准的是草方块，此时你输入指令
`//rep [TID] sand`会等同于输入`//rep grass_block[snowy=false] sand`

&nbsp;  
# 功能介绍

> ### [Assit](https://github.com/Bais-dynavla/Dynaval/wiki/Func%E2%80%90Assit)  
> ### [Cmds](https://github.com/Bais-dynavla/Dynaval/wiki/Func%E2%80%90Cmds)  
> ### [Value](https://github.com/Bais-dynavla/Dynaval/wiki/Func%E2%80%90Value)  
> ### [Anchor](https://github.com/Bais-dynavla/Dynaval/wiki/Func%E2%80%90Anchor)
> ### [KeyBind](https://github.com/Bais-dynavla/Dynaval/wiki/Func%E2%80%90KeyBind)  
> ### [KeyCmds](https://github.com/Bais-dynavla/Dynaval/wiki/Func%E2%80%90KeyCmds)  
> ### [Viewport](https://github.com/Bais-dynavla/Dynaval/wiki/Func%E2%80%90Viewport)
> ### [Blend](https://github.com/Bais-dynavla/Dynaval/wiki/Func%E2%80%90Blend%E2%80%90V1.1.2.0)
> ### [Library](https://github.com/Bais-dynavla/Dynaval/wiki/Func%E2%80%90Library%E2%80%90V1.1.2.0)
> ### [Config](https://github.com/Bais-dynavla/Dynaval/wiki/Config)

&nbsp;  
## 注意事项

> [!CAUTION]
>
> 在部分服务器中，发送消息过快，会导致您被踢出服务器！
>
> 当你的游戏延迟很高的情况下，模组中的部分移动功能会失效！因为它是不稳定的！

&nbsp;  
## 购买须知

> [!TIP]
>
> 正如你所见，它并不是一个免费的模组，我不期望所有使用它的人都会支持正版，假如你有能力，我希望你支持正版。如果你觉得这个模组还不错，请帮我多多宣传它！同时，如果你在使用过程中遇到Bug可以向我的Github或者Discord进行反馈！以下是相关链接：
>
> **Wiki**：[维基百科](https://github.com/Bais-dynavla/Dynaval/wiki/DynaVal)
>
> **Issues：**[问题反馈](https://github.com/Bais-dynavla/Dynaval/issues)
>
> **Discord：**[点我加入](https://discord.gg/KARPHPJD95)
>
> **Patreon：**[下载链接](https://patreon.com/bais_?utm_medium=unknown&utm_source=join_link&utm_campaign=creatorshare_creator&utm_content=copyLink)
>
> **Youtube：**[视频教程](https://www.youtube.com/channel/UCJ1M2jMLTW3inYL-QgiukVQ)
>
> **QQ群：**[786395598]()

