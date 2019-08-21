这是一个Minecraft命令行工具，可用来在MacOS上启动Minecraft客户端进行游戏，也可以用来在Mac或者Linux上部署Minecraft私人服务器(非在线验证模式)，服务器类型目前支持: `纯净(pure)`、`水龙头(spigot)`、`Paper`三种，计划支持`Forge`服，但Forge服对JDK版本有依赖

功能测试主要在Mac平台上进行，工具需要依赖JDK环境。

制作资源包时,有时需要查看原版客户端的资源包文件有哪些,可以使用: `jar -xf 1.14.2.jar`命令来解压客户端文件,提取
`assets`目录来进行修改, 之后再把`assets`目录下的所有文件打包成资源包发布即可 