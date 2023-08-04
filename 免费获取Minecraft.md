`本教程仅供玩家免费体验，真正游玩时还请购买正版Minecraft`
## 关于HMCL(Hello Minecraft Launcher)
[HMCL](https://github.com/huanghongxun/HMCL/)是由开发者[huanghongxun](https://github.com/huanghongxun/)及其团队所开发的Minecraft启动器，用于在没有正版账户的情况下启动与正版Minecraft类似的游戏的启动器。
## 下载HMCL
1.前往[这里](https://github.com/huanghongxun/HMCL/)下载HMCL发行版。  
`打开后界面如下`

<img src="https://github.com/XFTY/QX_wiki/blob/master/images/Minecraft%E5%9F%BA%E7%A1%80/02-y-1.png" height=400>

2.点击Assets，展开下载列表  
3.下载对应版本。
- Windows用户：下载以.exe或.jar为后缀的文件(不是.sha1)
  - 大部分的电脑运行的都是Windows操作系统。

- MacOS用户：下载以.jar为后缀的文件
  - 检查一下电脑，如果有苹果logo的就是苹果电脑。(大废话)

- Linux用户：下载以.jar或.sh为后缀的文件
  - 觉得操作系统很奇怪的大概率是Linux。

## 配置Java环境
> 下载好了，是不是急忙就双击了？结果你发现根本跑不起来......  

那是因为你没有配置Java环境！  
接下来，我们将开始配置Java环境。  

>由于MC1.17以后，Java版本必须满足Java17才能启动，因此，我们需要更具你的游玩需要，选择对应的Java版本

> 如果你不知道想玩哪一个MC版本，可以先下载Java17

### Windows用户
- [下载Java8 (需选择下载类型)](https://www.java.com/zh-CN/download/manual.jsp)
- [下载Java17 (点击直接下载)](https://download.oracle.com/java/17/latest/jdk-17_windows-x64_bin.exe)  

双击安装包，跟着软件提示一步一步走就行了。  
### MacOS(OSX)用户
- [下载Java8 (需选择下载类型并往下扒拉一下网页)](https://www.java.com/zh-CN/download/manual.jsp)
- [下载Java17 M1及后续版本芯片 (点击直接下载)](https://download.oracle.com/java/17/latest/jdk-17_macos-aarch64_bin.dmg)
- [下载Java17 Intel芯片 (点击直接下载)](https://download.oracle.com/java/17/latest/jdk-17_macos-x64_bin.dmg)  

双击安装包，跟着软件提示一步一步走就行了。  
> MacOS我没用过，不知道这样可不可以，如果有懂点的可以修改一下。  
### Linux用户
#### 安装OpenJDK
- 使用apt安装  
  Java8
  ```bash
      # 在root账户中运行！
      apt update
      apt upgrade
      apt install openjdk-8-jdk-headless
  ```
  Java17
  ```bash
      # 在root账户中运行！
      apt update
      apt upgrade
      apt install openjdk-17-jdk-headless
  ```

- 使用rpm安装  
  1.检查当前系统是否已安装Java  
  ```bash
      rpm -qa | grep java
  ```
  如果没有输出，代表操作系统没有Java，如果有可先卸载。  

  2.下载.rpm格式的Java安装包  

  Java8  
  需要您**手动下载安装包**, [前往Java8官方网站](https://www.java.com/en/download/manual.jsp)
  
  Java17  
  [.rpm x64安装包下载](https://download.oracle.com/java/17/archive/jdk-17.0.8_linux-x64_bin.rpm)

  安装Java
  ```bash
      rpm -ivh [filename.rpm]
  ```
  打开系统配置文件
  ```bash
      vi /etc/profile
  ```
  按下键盘上的`I`进入`--INSTERT--`模式  
  在文件末尾添加Java环境变量
  ```vim
      JAVA_HOME=[JavaInstallPath]
      CLASSPATH=.:$JAVA_HOME/lib/tools.jar
      PATH=$JAVA_HOME/bin:$PATH
      export JAVA_HOME CLASSPATH PATH
  ```
  按下`Esc`键，输入`:wq`，然后按下`Enter`键。  
  用source命令使/etc/profile配置生效
  ```bash
      source /etc/profile
  ```
#### 安装JavaFX
进入[oracle下载页面](https://www.oracle.com/java/technologies/javafxscenebuilder-1x-archive-downloads.html#javafx-scenebuilder-2.0-oth-JPR), 下载JavaFX。  
安装JavaFX。
```bash
    sudo dpkg -i [filename.deb]
```
### 所有操作系统用户
> 这里是为了判断Java是否安装好了，如果觉得太麻烦可以不用判断  

我们将确认Java是否安装到位：  
- Windows用户: win+R 输入 `cmd`  
- MacOS用户: 在Dock栏中依次点击 `启动台->实用工具->终端`
- Linux用户: 打开终端

在打开的终端中
输入：
```bash
    java -version
```
查看安装是否到位。  
一般情况下，你会看到输出：
```bash
    openjdk version "17.0.8" 2023-07-18 #视Java版本而定
    OpenJDK Runtime Environment (build 17.0.8+7-Ubuntu-122.04) #视Java版本、系统版本而定
    OpenJDK 64-Bit Server VM (build 17.0.8+7-Ubuntu-122.04, mixed mode, sharing) #视Java版本、设置而定
```
证明安装完成。
## 启动HMCL
双击HMCL文件。  
`如果安装成功，你会看到如下界面`  
<img src="https://github.com/XFTY/QX_wiki/blob/master/images/Minecraft%E5%9F%BA%E7%A1%80/02-y-2.png" height=500>
## 创建离线账户
点击`没有游戏账户`，在点击`离线账户`。  
输入用户名。  
离线账户注册成功。
## 下载游戏版本
点击`没有游戏版本`，点击`安装新的游戏版本`并选择你想要的游戏版本。   
 > 如果你不知道想玩哪个版本，无脑选最新版本

接下来，上面的东西无需理会，直接点击`安装`。  
等待mc安装完成。

`安装完成后，如果配置正确，返回HMCL主界面时应该看到如下画面`
<img src="https://github.com/XFTY/QX_wiki/blob/master/images/Minecraft%E5%9F%BA%E7%A1%80/02-y-3.png" height=500>
## 启动游戏
点击`启动游戏`即可完成对mc的最后配置。  
恭喜你，成功安装了Minecraft!
> 这篇文章码了一个下午......

上一页：获取Minecraft  
下一页：游玩Minecraft
|[<-上一页](https://github.com/XFTY/QX_wiki/wiki/%E8%8E%B7%E5%8F%96Minecraft)|免费获取Minecraft|[下一页->](https://github.com/XFTY/QX_wiki/wiki/%E6%B8%B8%E7%8E%A9Minecraft)|
|---|---|---|