# 使用说明

## 安装

```bash
$ pip install orzmc
```
execute `orzmc -h` in shell to check the help info about this python `CLI` tool

## OrzMC的能力 

- Run Minecraft Client Downloaded From Mojang Office API
- Deploy Minecraft Server on your own Clound Manchine
- Backup world for your minecraft server
- ForceUpgrade your world from old version to newer

### 运行客户端

#### 运行纯净版客户端（交互模式）
```bash
$ pip install orzmc
$ orzmc
```

#### 运行纯净版客户端（命令一键模式）

```bash
$ pip install orzmc
$ orzmc -v 1.14.2 -u player_name
```

#### 运行forge客户端

```bash
$ pip install orzmc
$ orzmc -t forge
```

### 部署服务端(Ubuntu/MacOS)

#### 使用默认设置部署纯净服

default set jvm initial memory alloc `512M`, and max memory alloc `2G`

```bash
$ pip install orzmc
$ orzmc -s
```

#### 部署服务端并指定JVM内存分配策略

```bash
$ pip install orzmc
$ orzmc -s -m 512M -x 2G -v 1.14.2
```

#### 使用`-t`选项部署`Spigot`/`Forge`服务端

##### Spigot服务端部署

- 部署前需要安装`jre`和`git`这两个工具

```bash
$ pip install orzmc
$ orzmc -s -t spigot -m 512M -x 1G -v 1.14.2
```

##### Forge服务端部署

```bash
$ pip install orzmc
$ orzmc -s -t forge -m 512M -x 1G -v 1.14.2
```

由于Forge包是用JDK 8编译的，所以建安装的JDK环境为JDK8系统，不要太高，目前不兼容，会出现无法部署Forge服务器的情况。

---

游戏目录存放在当前用户的家目录下面：`~/minecraft`