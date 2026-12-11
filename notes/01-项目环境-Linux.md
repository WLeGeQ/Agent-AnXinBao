# Day01. 项目环境-Linux



> *(原飞书截图未迁移，可对照本地文档查看)*

Linux是一套免费使用和自由传播的操作系统。说到操作系统，大家比较熟知的应该就是Windows和MacOS操作系统，我们今天所学习的Linux也是一款操作系统。

我们作为软件开发工程师，将来在企业中开发时会涉及到很多的数据库、中间件等技术，比如MySQL、Redis、MQ等技术，而这些应用软件大多都是需要安装在Linux系统中使用的。我们做为开发人员，是需要通过远程工具连接Linux操作系统，然后来操作这些软件的。而且一些小公司，可能还需要我们自己在服务器上安装这些软件。

所以，不管从企业的用人需求层面，还是个人发展需要层面来讲，我们作为服务端开发工程师，Linux的基本使用是我们必不可少的技能。

**对于Linux的常用指令的学习，最好的学习方法就是：****多敲、问AI**



**课程内容：**

- Linux概述

- Linux常用命令

- Linux软件安装

- 项目部署



# Linux概述

- Linux正式发布于1991年10月5日

- Linux基于GPL(General Public Licene)协议，是一个自由的，免费的，源码开放的操作系统。

- 最初是由芬兰赫尔辛基大学学生**Linus Torvalds**开发的，由于自己不满意教学中使用的MINIX操作系统， 所以在1991年4月由于个人爱好设计出了Linux系统核心。后来发布于芬兰最大的ftp服务器上，用户可以免费下载。之后，Linux在不到三年的时间里成为了一个功能完善，稳定可靠的操作系统。

> *(原飞书截图未迁移，可对照本地文档查看)*



## 主流操作系统

不同领域的主流操作系统，主要分为以下这么几类： 桌面操作系统、服务器操作系统、移动设备操作系统、嵌入式操作系统。接下来，这几个领域中，代表性的操作系统是那些?

**1). 桌面操作系统**



**2). 服务器操作系统**



**3). 移动设备操作系统**





## Linux系统版本

Linux系统的版本分为两种，分别是： 内核版 和 发行版。

**1). 内核版**

- 由Linus Torvalds及其团队开发、维护

- 免费、开源

- 负责控制硬件



**2). 发行版**

- 基于Linux内核版进行扩展

- 由各个Linux厂商开发、维护

- 有收费版本和免费版本



我们使用Linux操作系统，实际上选择的是Linux的发行版本。在linux系统中，有各种各样的发行版本，具体如下： 

> *(原飞书截图未迁移，可对照本地文档查看)*

除了上述罗列出来的发行版，还有很多其它Linux发行版，这里，我们就不再一一列举了。





Linux系统的结构是这样的：

- **内核**：是系统的心脏，是运行程序和管理像磁盘和打印机等硬件设备的核心程序。

- **Shell(壳）**：是系统的用户界面，提供了用户和内核进行交互操作的一种接口。它接收用户输入的命令并把它送入内核去执行，是一个命令解释器。但它不仅是命令解释器，而且还是高级编程语言，shell编程。

- **FILE SYSTEMS**(文件系统)：文件系统是文件存放在磁盘等存储设备上的组织方法，Linux支持多种文件系统，如ext3,ext2,NFS,SMB,iso9660等

- **应用程序**：标准的Linux操作系统都会有一套应用程序例如X-Window,Open Office等

> *(原飞书截图未迁移，可对照本地文档查看)*





## 系统安装

### 安装方式

Linux系统的安装方式，主要包含以下两种：

> *(原飞书截图未迁移，可对照本地文档查看)*

> *(原飞书截图未迁移，可对照本地文档查看)*

**虚拟机**（Virtual Machine）指通过软件模拟的具有完整硬件系统功能、运行在完全隔离环境中的完整计算机系统。常用虚拟机软件： 

- VMWare 

- VirtualBox

- VMLite WorkStation

- Qemu

- HopeddotVOS

那么我们就可以在课程中将Linux操作系统安装在虚拟机中，我们课上选择的虚拟机软件是**VMware**。





### 安装VMware

> *(原飞书截图未迁移，可对照本地文档查看)*

在我们的课程资料中提供了VMware的安装程序。找到课程资料中的 Vmware的安装包（exe文件），然后双击下一步下一步的安装即可。

> *(原飞书截图未迁移，可对照本地文档查看)*



**备注：如果之前安装过，就不用安装了。不要卸载！！！！ 不要卸载！！！！  不要卸载！！！！**



**安装步骤:**

> *(原飞书截图未迁移，可对照本地文档查看)*

> *(原飞书截图未迁移，可对照本地文档查看)*

以上就是VMware在安装时的每一步操作，基本上就是点击 "下一步" 一直进行安装。





### 挂载Linux系统

**1). 打开Vmware虚拟机，打开 ****`编辑`**** -\> ****`虚拟网络编辑器(N)...`**

> *(原飞书截图未迁移，可对照本地文档查看)*



选择 `NAT模式`，然后选择右下角的 `更改设置`。

> *(原飞书截图未迁移，可对照本地文档查看)*



设置子网IP为 **`192.168.150.0`**，然后选择 `应用` -\> `确定`。

> *(原飞书截图未迁移，可对照本地文档查看)*



**2). 解压 ****`资料/02.镜像/centos7.zip`**** 到一个比较大的磁盘中 (没有中文的目录)。**

> *(原飞书截图未迁移，可对照本地文档查看)*



**3). 打开解压目录，双击 ****`.vmx`**** 文件，选择以 ****`Vmware Workstation`**** 打开这个文件。**

> *(原飞书截图未迁移，可对照本地文档查看)*





**4). 挂载完毕之后，启动Linux服务器。**

> *(原飞书截图未迁移，可对照本地文档查看)*



启动过程中，如果出现如下界面，选择 **`我已移动该虚拟机`**。

> *(原飞书截图未迁移，可对照本地文档查看)*



**5). 启动完毕之后，登录服务器。 输入用户名：****`root`****，密码：****`123321`****  ****（注意：linux系统输入密码是不显示的，输入完毕，回车即可登录）**

> *(原飞书截图未迁移，可对照本地文档查看)*



停止虚拟机：

> *(原飞书截图未迁移，可对照本地文档查看)*





## 生成快照

> *(原飞书截图未迁移，可对照本地文档查看)*

点击拍摄快照：

> *(原飞书截图未迁移，可对照本地文档查看)*

填写快照信息：

> *(原飞书截图未迁移，可对照本地文档查看)*



如果以后你把虚拟机玩坏了，别着急，直接恢复即可：

> *(原飞书截图未迁移，可对照本地文档查看)*





## 安装SSH连接工具

### SSH连接工具介绍

Linux已经安装并且配置好了，接下来我们要来学习Linux的基本操作指令。而在学习之前，我们还需要做一件事情，由于我们企业开发时，Linux服务器一般都是在远程的机房部署的，我们要操作服务器，不会每次都跑到远程的机房里面操作，而是会直接通过SSH连接工具进行连接操作。

> *(原飞书截图未迁移，可对照本地文档查看)*

SSH（Secure Shell），建立在应用层基础上的安全协议。常用的SSH连接工具: 

- Secure CRT

- Final Shell

- Mobar Xterm



这里我们使用开源免费的Mobar Xterm



### FinalShell安装

在课程资料中，提供了finalShell的安装包（**"资料/03.SSH客户端"**）。

> *(原飞书截图未迁移，可对照本地文档查看)*

双击.exe文件，然后进行正常的安装即可。

> *(原飞书截图未迁移，可对照本地文档查看)*



### 连接Linux

- 打开FinalShell，选择SSH连接。

> *(原飞书截图未迁移，可对照本地文档查看)*



- 连接服务器，输入服务器的信息，IP固定的：**`192.168.150.10`****1**，用户名：**`root`**，密码：**`123321`**

> *(原飞书截图未迁移，可对照本地文档查看)*

- 配置完毕后,双击即可连接服务器。

> *(原飞书截图未迁移，可对照本地文档查看)*

然后选择保存密码：

> *(原飞书截图未迁移，可对照本地文档查看)*

看到下面结果，说明连接成功：

> *(原飞书截图未迁移，可对照本地文档查看)*













## 目录结构

登录到Linux系统之后，我们需要先来熟悉一下Linux的目录结构。在Linux系统中，也是存在目录的概念的，但是Linux的目录结构和Windows的目录结构是存在比较多的差异的 在Windows目录下，是一个一个的盘符(C盘、D盘、E盘)，目录是归属于某一个盘符的。Linux系统中的目录有以下特点： 

- **/ 是所有目录的顶点**

- **目录结构像一颗倒挂的树**



**Linux 和 Windows的目录结构对比:** 

> *(原飞书截图未迁移，可对照本地文档查看)*



Linux的目录结构，如下： 

> *(原飞书截图未迁移，可对照本地文档查看)*

根目录 / 下各个目录的作用及含义说明:  

|### **编号**|### **目录**|### **含义**|
|---|---|---|
|1|**/bin**|存放二进制可执行文件|
|2|**/boot**|存放系统引导时使用的各种文件|
|3|**/dev**|存放设备文件|
|4|**/etc**|存放系统配置文件|
|5|**/home**|存放系统用户的文件|
|6|**/lib**|存放程序运行所需的共享库和内核模块|
|7|**/opt**|额外安装的可选应用程序包所放置的位置|
|8|**/root**|超级用户目录|
|9|**/sbin**|存放二进制可执行文件，只有root用户才能访问|
|10|**/tmp**|存放临时文件|
|11|**/usr**|存放系统应用程序|
|12|**/var**|存放运行时需要改变数据的文件，例如日志文件|



**绝对路径**：以`/`开头的路径，表示从根目录开始寻找

**相对路径**：以`.`开头或者以`../`开头，通常都是从当前目录或者上级目录寻找





# Linux常用命令



## Linux命令初体验

- Linux 命令格式：`command ``[``-options``] [``parameter``]`

- 说明：

    - `command`：命令名

    - `[-options]`：选项，可用来对命令进行控制，也可以省略 （可选），支持两种格式：

        - 长格式：`--help`

        - 短格式：`-h`

    - `[parameter]`：参数，可以是零个、一个或多个（可选）

- 例如：

> *(原飞书截图未迁移，可对照本地文档查看)*

**使用技巧：**

- Tab键自动补全

- 连续两次Tab键，给出操作提示

- 使用上下箭头快速调出曾经使用过的命令

- 使用clear命令或Ctrl\+l快捷键实现清屏

- **命令和参数严格区分大小写！**



当不确定某个命令该如何使用时，可以使用`--help`选项，查看帮助文档：

> *(原飞书截图未迁移，可对照本地文档查看)*







## 目录操作命令

### ls

- 作用: 显示指定目录下的内容

- 语法: `ls [-al] [dir]`

- 说明:

`-a` 显示所有文件及目录 (. 开头的隐藏文件也会列出)

`-l` 除文件名称外，同时将文件型态(d表示目录，-表示文件)、权限、拥有者、文件大小等信息详细列出

- 注意:

由于我们使用ls命令时经常需要加入-l选项，所以Linux为 `ls -l` 命令提供了一种简写方式，即 `ll`   

- 常见用法:

`ls -al`           查看当前目录的所有文件及目录详细信息

`ls -al /etc`  查看/etc目录下所有文件及目录详细信息

`ll`                 查看当前目录文件及目录的详细信息，等同于

**操作示例:**

> *(原飞书截图未迁移，可对照本地文档查看)*

> *(原飞书截图未迁移，可对照本地文档查看)*

> *(原飞书截图未迁移，可对照本地文档查看)*

> *(原飞书截图未迁移，可对照本地文档查看)*



### cd

- 作用: 用于切换当前工作目录，即进入指定目录

- 语法: cd [dirName]



- 特殊说明:

\~        表示用户的home目录

.         表示目前所在的目录

..        表示目前目录位置的上级目录



- 举例:

cd         ..                切换到当前目录的上级目录

cd         \~                切换到用户的home目录

cd         /usr/local     切换到/usr/local目录

cd        -                 回到上一次所在目录



- 备注: 

用户的home目录 

root用户        /root

其他用户        /home/xxx



**操作示例: **

> *(原飞书截图未迁移，可对照本地文档查看)*

> *(原飞书截图未迁移，可对照本地文档查看)*

cd .. 切换到当前目录位置的上级目录; 可以通过 cd ../.. 来切换到上级目录的上级目录。



### mkdir

- 作用: 创建目录

- 语法: `mkdir [-p] dirName`

- 说明:

-p: 确保目录名称存在，不存在的就创建一个。通过此选项，可以实现多层目录同时创建

- 举例:

mkdir itcast  在当前目录下，建立一个名为itcast的子目录

mkdir -p itcast/test   在工作目录下的itcast目录中建立一个名为test的子目录，若itcast目录不存在，则建立一个



**操作演示:**

> *(原飞书截图未迁移，可对照本地文档查看)*



### rm

- 作用: 删除文件或者目录

- 语法: `rm [-rf] name`

- 说明:

-r: 将目录及目录中所有文件（目录）逐一删除，即递归删除

-f: 无需确认，直接删除 

- 举例:

`rm -r itcast/`    删除名为itcast的目录和目录中所有文件，删除前需确认

`rm -rf itcast/`    无需确认，直接删除名为itcast的目录和目录中所有文件

`rm -f hello.txt`   无需确认，直接删除hello.txt文件



**操作示例:** 

> *(原飞书截图未迁移，可对照本地文档查看)*

注意: 对于 `rm -rf xxx` 这样的指令，在执行的时候，一定要慎重，确认无误后再进行删除，避免误删。



**警告**：**一定不要执行 rm -rf ****/* 这个指令，rm -rf *也要谨慎查看所在目录！！**

**警告：一定不要执行 rm -rf ****/* 这个指令，rm -rf *也要谨慎查看所在目录！！**





## 文件查看命令

### cat

- 作用: 用于显示文件内容

- 语法: `cat [-n] fileName`

- 说明:

`-n`: 由1开始对所有输出的行数编号

- 举例:

`cat /etc/profile`                查看/etc目录下的profile文件内容



**操作演示:** 

> *(原飞书截图未迁移，可对照本地文档查看)*

cat 指令会一次性查看文件的所有内容，如果文件内容比较多，这个时候查看起来就不是很方便了，这个时候我们可以通过一个新的指令more。



### more

- 作用: 以分页的形式显示文件内容

- 语法: `more fileName`

- 操作说明:

    - 回车键               向下滚动一行

    - 空格键               向下滚动一屏

    - b                       返回上一屏

    - q或者Ctrl\+C        退出more 

- 举例：

    - more /etc/profile                以分页方式显示/etc目录下的profile文件内容



操作示例：

> *(原飞书截图未迁移，可对照本地文档查看)*

当我们在查看一些比较大的文件时，我们可能需要经常查询文件尾部的数据信息，那这个时候如果文件很大，我们要一直向下翻页，直到最后一页，去看最新添加的数据，这种方式就比较繁琐了，此时，我们可以借助于tail指令。



### head

- 作用：查看文件开头的内容

- 语法：`head`` [``-n``] ``fileName`

- 说明:

    - -n ：输出文件开头的n行内容

- 举例：

    - head 1.log  默认显示1.log文件开头的10行内容

    - head -20 1.log  显示1.log文件开头的20行内容



### tail

- 作用: 查看文件末尾的内容

- 语法: tail [-f] fileName

- 说明:

-f : 动态读取文件末尾内容并显示，通常用于日志文件的内容输出   

- 举例: 

    - tail /etc/profile                显示/etc目录下的profile文件末尾10行的内容

    - tail -20 /etc/profile           显示/etc目录下的profile文件末尾20行的内容

    - tail -f /itcast/my.log          动态读取/itcast目录下的my.log文件末尾内容并显示



**操作示例：** 

A. 默认查询文件尾部10行记录

> *(原飞书截图未迁移，可对照本地文档查看)*



B. 可以通过指定参数设置查询尾部指定行数的数据

> *(原飞书截图未迁移，可对照本地文档查看)*



C. 动态读取文件尾部的数据

> *(原飞书截图未迁移，可对照本地文档查看)*

在窗口1中执行指令 `tail -f 1.txt` 动态查看文件尾部的数据。然后在顶部的标签中右键选择 "复制标签"，打开新的窗口2 , 此时再新打开的窗口2中执行指令 `echo 1 >> 1.txt` , 往1.txt文件尾部追加内容，然后我们就可以在窗口1中看到最新的文件尾部的数据。



如果我们不想查看文件尾部的数据了，可以直接使用快捷键 Ctrl\+C ， 结束当前进程。



## 拷贝移动命令

### cp

copy 复制

- 作用: 用于复制文件或目录

- 语法: cp [-r] source dest

- 说明:

-r: 如果复制的是目录需要使用此选项，此时将复制该目录下所有的子目录和文件

- 举例:

cp hello.txt itcast/            将hello.txt复制到itcast目录中

cp hello.txt ./hi.txt           将hello.txt复制到当前目录，并改名为hi.txt

   cp -r itcast/ ./itheima/            将itcast目录和目录下所有文件复制到itheima目录下

cp -r itcast/* ./itheima/                  将itcast目录下所有文件复制到itheima目录下



**操作示例:** 

> *(原飞书截图未迁移，可对照本地文档查看)*

> *(原飞书截图未迁移，可对照本地文档查看)*

> *(原飞书截图未迁移，可对照本地文档查看)*

如果拷贝的内容是目录，需要加上参数 -r 



### mv

mv -\> move  剪切

- 作用: 为文件或目录改名、或将文件或目录移动到其它位置

- 语法: mv source dest

- 举例:

    - mv hello.txt hi.txt                   将hello.txt改名为hi.txt

    - mv hi.txt itheima/                   将文件hi.txt移动到itheima目录中

    - mv hi.txt itheima/hello.txt        将hi.txt移动到itheima目录中，并改名为hello.txt

    - mv itcast/ itheima/                 如果itheima目录不存在，将itcast目录改名为itheima

    - mv itcast/ itheima/                 如果itheima目录存在，将itcast目录移动到itheima目录中



**操作示例:** 

mv 命令既能够改名，又可以移动，具体是改名还是移动,系统会根据我们输入的参数进行判定(如果第二个参数dest是一个已存在的目录,将执行移动操作,其他情况都是改名)

> *(原飞书截图未迁移，可对照本地文档查看)*



## 打包压缩解压命令

- 作用: 对文件进行打包、解包、压缩、解压

- 语法: `tar  [-zcxvf]  fileName  [files]`

  包文件后缀为.tar表示只是完成了打包，并没有压缩

包文件后缀为.tar.gz表示打包的同时还进行了压缩

- 说明:

    - -z: z代表的是gzip，通过gzip命令处理文件，gzip可以对文件压缩或者解压

    - -c: c代表的是create，即创建新的包文件， 是**打包**或**压缩**

    - -x: x代表的是extract，实现从包文件中还原文件，是：**解包**或**解压**

    - -v: v代表的是verbose，显示命令的执行过程

    - -f: f代表的是file，用于指定包文件的名称



- 举例：

    - 打包

        - tar -cvf hello.tar ./*                                  将当前目录下所有文件打包，打包后的文件名为hello.tar

        - tar -zcvf hello.tar.gz ./*                          将当前目录下所有文件打包并压缩，打包后的文件名为hello.tar.gz

    - 解包

        - tar -xvf hello.tar                                          将hello.tar文件进行解包，并将解包后的文件放在当前目录

        - tar -zxvf hello.tar.gz                                  将hello.tar.gz文件进行解压，并将解压后的文件放在当前目录

        - tar -zxvf hello.tar.gz -C /usr/local     将hello.tar.gz文件进行解压，并将解压后的文件放在/usr/local目录



**操作示例:** 

A. 打包

> *(原飞书截图未迁移，可对照本地文档查看)*



B. 打包并压缩

> *(原飞书截图未迁移，可对照本地文档查看)*



C. 解包

> *(原飞书截图未迁移，可对照本地文档查看)*



D. 解压

> *(原飞书截图未迁移，可对照本地文档查看)*

解压到指定目录,需要加上参数 -C

> *(原飞书截图未迁移，可对照本地文档查看)*



## 文本编辑命令

文本编辑的命令，主要包含两个: `vi` 和 `vim`，两个命令的用法类似，我们课程中主要讲解vim的使用。



### vi \& vim介绍

- 作用: vi命令是Linux系统提供的一个文本编辑工具，可以对文件内容进行编辑，类似于Windows中的记事本

- 语法: vi fileName

- 说明:

    - 1). vim是从vi发展来的一个功能更加强大的文本编辑工具，编辑文件时可以对文本内容进行着色，方便我们对文件进行编辑处理，所以实际工作中vim更加常用。

    - 2). 要使用vim命令，需要我们自己完成安装。可以使用下面的命令来完成安装：`yum install vim`



### vim安装

命令： `yum install vim`

> *(原飞书截图未迁移，可对照本地文档查看)*

安装过程中，会有确认提示，此时输入 y，然后回车，继续安装：

> *(原飞书截图未迁移，可对照本地文档查看)*

> *(原飞书截图未迁移，可对照本地文档查看)*



### vim使用

- 作用: 对文件内容进行编辑，vim其实就是一个文本编辑器

- 语法: vim fileName

- 说明:

    - 1). 在使用vim命令编辑文件时，如果指定的文件存在则直接打开此文件。如果指定的文件不存在则新建文件。

    - 2). vim在进行文本编辑时共分为三种模式，分别是 命令模式（Command mode），插入模式（Insert mode）和底行模式（Last line mode）。这三种模式之间可以相互切换。我们在使用vim时一定要注意我们当前所处的是哪种模式。

- 三种模式:

    - 命令模式

        - A. 命令模式下可以查看文件内容、移动光标（上下左右箭头、gg、G)

        - B. 通过vim命令打开文件后，默认进入命令模式

        - C. 另外两种模式需要首先进入命令模式，才能进入彼此

        |        **命令模式指令**|        **含义**|
        |---|---|
        |        **gg**|        定位到文本内容的第一行|
        |        **G**|        定位到文本内容的最后一行|
        |        **dd**|        删除光标所在行的数据|
        |        **ndd**|        删除当前光标所在行及之后的n行数据|
        |        **u**|        撤销操作|
        |        **i 或 a 或 o **|        进入插入模式(进入后光标所处的位置不同而已)|

    - 插入模式（编辑模式）

        - A. 插入模式下可以对文件内容进行编辑

        - B. 在命令模式下按下[i,a,o]任意一个，可以进入插入模式。进入插入模式后，下方会出现【insert】字样

        - C. 在插入模式下按下ESC键，回到命令模式



- 底行模式

    - A. 底行模式下可以通过命令对文件内容进行查找、显示行号、退出等操作

    - B. 在命令模式下按下[:,/]任意一个，可以进入底行模式

    - C. 通过/方式进入底行模式后，可以对文件内容进行查找

    - D. 通过:方式进入底行模式后，可以输入wq（保存并退出）、q\!（不保存退出）、set nu（显示行号）

    |    **底行模式指令**|    **含义**|
    |---|---|
    |    **:wq**|    保存并退出|
    |    **:q\!**|    不保存退出|
    |    **:set nu**|    显示行号|
    |    **:set nonu**|    取消行号显示|
    |    **:n**|    定位到第n行，如 :10 就是定位到第10行|

> *(原飞书截图未迁移，可对照本地文档查看)*



## 查找命令

### find

- 作用: 在指定目录下查找文件

- 语法: find dirName -option fileName

- 举例:

    - `find  .  –name "*.txt`*`"`**                        在当前目录及其子目录下查找.txt结尾文件*

    - `find  /itcast  -name "*.txt"`             在/itcast目录及其子目录下查找.txt结尾的文件



**操作示例:** 

> *(原飞书截图未迁移，可对照本地文档查看)*



### grep

- 作用: 从指定文件中查找指定的文本内容

- 语法: `grep word fileName`

- 选项：

    - -i: 检索的关键字忽略(ignore)大小写

    - -n: 显示关键字所在的这一行的行号

    - -A: 输出关键字所在行及之后(After)的几行记录 (如:-A5 表示输出关键字所在行之后的5行记录)

    - -B: 输出关键字所在行及之前(Before)的几行记录 (如:-B5 表示输出关键字所在行之前的5行记录)

- 举例:

    - grep Hello HelloWorld.java        查找HelloWorld.java文件中出现的Hello字符串的位置

    - grep hello *.java                        查找当前目录中所有.java结尾的文件中包含hello字符串的位置



**操作示例:** 

> *(原飞书截图未迁移，可对照本地文档查看)*



### 管道

管道命令，`|`，语法格式：

```Properties
命令1 | 命令2
```

作用：把命令1的输出作为命令2的输入



例如：

```Shell
ls --help | grep 隐藏
```

就是把` ls --help` 输出的帮助文档交给`grep`去做筛选，找出包含`隐藏`的行，相当于是查找与`隐藏`有关的命令参数

如图：

> *(原飞书截图未迁移，可对照本地文档查看)*





# 软件安装

## 软件安装方式

在Linux系统中，安装软件的方式主要有四种，这四种安装方式的特点如下：

> *(原飞书截图未迁移，可对照本地文档查看)*

注意：

- rpm、yum仅仅在RedHat、Centos、Fedora这几个发行版可用



比较常用的是yum安装，但yum下载的源地址是在国外，如果你觉得下载速度慢的话可以考虑更换为国内的yum源。

- **第1步**：备份系统自带的官方源（重要！）

    这是一个好习惯，万一新源有问题，可以快速恢复。

    ```Python
    mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup
    ```

- **第2步**：下载新的阿里云源配置文件

使用 `curl` 或 `wget` 将阿里云提供的 `.repo` 文件下载到 `/etc/yum.repos.d/` 目录下。

```Python
curl -o /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo
```

如果提示没有curl， 可以用wget:

```Python
*wget -O /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo*
```



- **第3步**：生成 YUM 缓存

下载新源后，需要清理并生成新的缓存，使更改立即生效。

```Python
yum clean all
yum makecache
```



**其他常用镜像源地址**

如果你希望使用其他镜像，只需将第2步中的 URL 替换为对应的地址即可：

|镜像站|CentOS 7 源地址|适用说明|
|---|---|---|
|清华大学|`https://mirrors.tuna.tsinghua.edu.cn/repo/centos-7.repo`|教育网访问极快|
|中科大|`https://mirrors.ustc.edu.cn/repo/centos-7.repo`|通用，稳定性好|
|网易|`http://mirrors.163.com/.help/CentOS7-Base-163.repo`|老牌镜像|





## 安装UV

uv安装方式很多，其中一种是基于源码安装，但不是我们自己下载源码、编译安装，而是用uv官方提供的shell脚本。

相关文档：https://uv.doczh.com/getting-started/installation/



命令：

```Python
curl -LsSf https://astral.sh/uv/install.sh | sh
```

没有curl也可以用wget:

```Python
wget -qO- https://astral.sh/uv/install.sh | sh
```



安装完成后需要重新启动你的ssh客户端，接着通过命令查看安装的版本：

```Python
uv --version
```

效果如图：

> *(原飞书截图未迁移，可对照本地文档查看)*





## 安装MySQL

**注意**：提供好的虚拟机中已经安装好MySQL，所以大家无需重新安装。

**注意**：提供好的虚拟机中已经安装好MySQL，所以大家无需重新安装。

**注意**：提供好的虚拟机中已经安装好MySQL，所以大家无需重新安装。

### 安装

对于MySQL数据库的安装，我们将要使用前面讲解的第一种安装方式进行安装。



**1). 准备工作**

在安装MySQL数据库之前，我们需要先检查一下当前Linux系统中，是否安装的有MySQL的相关服务（很多linux安装完毕之后，自带了低版本的mysql的依赖包），如果有，先需要卸载掉，然后再进行安装。



A. 通过rpm相关指令，来**查询**当前系统中是否存在已安装的mysql软件包，执行指令如下：

- `rpm -qa`                                  查询当前系统中安装的所有软件

- `rpm -qa | grep mysql`            查询当前系统中安装的名称带mysql的软件

- `rpm -qa | grep mariadb`        查询当前系统中安装的名称带mariadb的软件



通过rpm -qa 查询到系统通过rpm安装的所有软件，太多了，不方便查看，所以我们可以通过管道符 \| 配合着grep进行过滤查询。

> *(原飞书截图未迁移，可对照本地文档查看)*

通过查询，我们发现在当前系统中存在mariadb数据库，是CentOS7中自带的，而这个数据库和MySQL数据库是冲突的，所以要想保证MySQL成功安装，需要卸载mariadb数据库。

**RPM：**全称为 Red-Hat Package Manager，RPM软件包管理器，是红帽Linux用于管理和安装软件的工具。



B. 通过 rpm 相关指令，来卸载对应的组件，执行指令如下：

在rpm中，卸载软件的语法为：`rpm -e --nodeps  软件名称`

那么，我们就可以通过指令，卸载 mariadb，具体指令为： `rpm -e --nodeps mariadb-libs-5.5.60-1.el7_5.x86_64`

> *(原飞书截图未迁移，可对照本地文档查看)*

我们看到执行完毕之后， 再次查询 mariadb，就查不到了，因为已经被成功卸载了。



**2). 将资料中提供的MySQL安装包上传到Linux并解压**

A. 上传MySQL安装包

在课程资料中，提供的有MySQL的安装包 ，我们需要将该安装包上传到Linux系统的根目录 /root 下面。

> *(原飞书截图未迁移，可对照本地文档查看)*

> *(原飞书截图未迁移，可对照本地文档查看)*



B. 解压到 当前目录

执行如下指令: 

```PowerShell
tar -zxvf mysql-8.0.30-linux-glibc2.12-x86_64.tar.xz
```

> *(原飞书截图未迁移，可对照本地文档查看)*



C. 将解压后的文件夹移动到 /usr/local 目录下， 并改名为 mysql

```Shell
mv mysql-8.0.30-linux-glibc2.12-x86_64 /usr/local/mysql

cd /usr/local/mysql
```



**3). 配置系统环境变量**

配置MySQL的环境变量, 通过vi编辑器编辑 `/etc/profile` 文件, 在尾部追加:

```Shell
export MYSQL_HOME=/usr/local/mysql
export PATH=$MYSQL_HOME/bin:$PATH
```



并执行如下指令, 注册MySQL为系统服务:

```Shell
cp /usr/local/mysql/support-files/mysql.server /etc/init.d/mysql
chkconfig --add mysql
```



**5). 初始化数据库**

```Shell
#创建一个用户组, 组名就叫mysql
groupadd mysql

#创建一个系统用户 mysql, 并归属于用户组 mysql 
useradd -r -g mysql -s /bin/false mysql
```

```Shell
#初始化mysql
mysqld --initialize --user=mysql --basedir=/usr/local/mysql --datadir=/usr/local/mysql/data
```

执行上述指令时, 会输入如下日志，在日志中就输出了MySQL中root用户的一个临时密码【**记得复制出来，记录下来**】： 

> *(原飞书截图未迁移，可对照本地文档查看)*





### 启动MySQL

在Linux系统中，有很多自启动的应用，其实就是系统中的一个service（服务）。而对服务管理，有统一的命令：

```Shell
# 启动某个服务
systemctl start xxx

# 停止某个服务
systemctl stop xxx

# 查看某个服务的状态
systemctl status xxx


# 重启某个服务
systemctl restart xxx

# 开机自启某个服务
systemctl enable xxx

# 停止开机自启某个服务
systemctl disable xxx
```



MySQL的服务名根据版本不同可能有差异，但通常是：`mysql`或者`mysqld`，所以只需要结合`systemctl`命令即可实现服务的启动、停止、重启等操作。



A. 启动MySQL服务

```Shell
systemctl start mysql
# 或者
systemctl start mysqld
```



B. 通过命令, 登录MySQL

```Shell
#xxxxx 代表上述生成的root的临时密码
mysql -uroot -pxxxxx
```

> *(原飞书截图未迁移，可对照本地文档查看)*





### 配置MySQL

A. 修改root用户的密码

```Shell
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '1234';
```

> *(原飞书截图未迁移，可对照本地文档查看)*

**注意: 这个root账号仅仅能够在本机****localhost****上访问，我们在windows上是无法访问的。如果需要在window上或其他服务器上也能远程访问，需要创建一个账号，用于远程访问的。**





B. 创建账号, 并授权远程访问

```Shell
CREATE USER 'root'@'%' IDENTIFIED BY '1234';

GRANT ALL PRIVILEGES ON *.* TO 'root'@'%';

FLUSH PRIVILEGES;
```

> *(原飞书截图未迁移，可对照本地文档查看)*

我们已经开启了MySQL的远程访问的权限，为什么还是连接不上MySQL服务器呢？？ 这是因为Linux系统的防火墙，将我们的访问拦截了。

> *(原飞书截图未迁移，可对照本地文档查看)*





### 默认密码

我给大家安装的MySQL密码是: MySQL123

如果大家要修改密码，你需要先连接MySQL：

```Python
mysql -uroot -pMySQL123
```



用下面的命令修改密码：

```JSON
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '1234';
ALTER USER 'root'@'%' IDENTIFIED BY '1234';
FLUSH PRIVILEGES;
```





### 防火墙操作

Linux系统安装完毕后，系统启动时，防火墙自动启动，防火墙拦截了所有端口的访问。接下来我们就需要学习一下，如何操作防火墙，具体指令如下： 

服务名： firewalld



注意： 要想在windows上能够访问MySQL，需要开放防火墙的3306端口  或者 直接关闭防火墙 ，执行如下指令:

```Shell
#开发防火墙的3306端口号
firewall-cmd --zone=public --add-port=3306/tcp --permanent

#重新加载
firewall-cmd --reload

#查看开放的端口号
firewall-cmd --zone=public --list-ports
```

> *(原飞书截图未迁移，可对照本地文档查看)*



或者直接关闭防火墙: 

```Shell
systemctl stop firewalld
```

> *(原飞书截图未迁移，可对照本地文档查看)*



永久关闭：

```Shell
systemctl disable firewalld
```

如图：

> *(原飞书截图未迁移，可对照本地文档查看)*







### 连接测试

关闭掉linux系统的防火墙之后，我们就可以打开windows上的命令行，通过mysql的客户端(命令行/图形化界面)来连接远程linux上安装的MySQL数据库了。



1). 客户端连接

> *(原飞书截图未迁移，可对照本地文档查看)*



2). 打开DataGrip图形化工具连接

> *(原飞书截图未迁移，可对照本地文档查看)*



## 安装Nginx

Nginx是一个非常实用轻量级的Web服务器，可以用来部署前端静态资源，并对请求做反向代理。

- 部署前端静态资源：当用户访问`html、css、js、image`等资源时，直接从Nginx服务返回

- 反向代理：当用户访问页面所需的动态数据时，由Nginx把请求代理到后台服务器



在实际开发中，前端是要独立部署的，后端也是独立部署，也就是说：**前后端分离**。





### 安装

Nginx的安装包，从官方下载下来的是c语言的源码包，我们需要自己编译安装。具体操作步骤如下：

1). 安装Nginx运行时需要的依赖

```Shell
yum install -y pcre pcre-devel zlib zlib-devel openssl openssl-devel
```

安装C语言的编译环境.

```Shell
yum install gcc-c++
```



2). 上传Nginx的源码包

> *(原飞书截图未迁移，可对照本地文档查看)*



3). 解压源码包到当前目录

```Shell
tar -zxvf nginx-1.20.2.tar.gz
```



4). 进入到解压目录后，执行指令

```Shell
#进入解压目录
cd nginx-1.20.2

#执行命令配置, 生成Makefile文件
./configure --prefix=/usr/local/nginx
```



5). 执行命令进行编译和安装

```Shell
#编译
make

#编译安装
make install
```



### 启动Nginx

进入到nginx安装目录`/usr/local/nginx`，启动nginx服务

```Shell
cd /usr/local/nginx/
sbin/nginx
```

**nginx服务常见操作指令: **

- 启动: sbin/nginx

- 重载: sbin/nginx -s reload

- 停止: sbin/nginx -s stop



启动完毕之后，我们可以通过 `ps` 指令查询当前系统中的nginx进程，从而确认nginx是否启动 。

```Shell
ps -ef | grep nginx
```



> *(原飞书截图未迁移，可对照本地文档查看)*



然后，我们就可以打开浏览器，访问服务器上的nginx 。

> *(原飞书截图未迁移，可对照本地文档查看)*





### 静态资源代理

我们来看看Nginx的目录：

> *(原飞书截图未迁移，可对照本地文档查看)*

先看conf目录：

> *(原飞书截图未迁移，可对照本地文档查看)*

其中的核心代码如下：

```Python
server {
        listen       80;         # 监听的端口，默认80
        server_name  localhost;  # 监听的地址，默认是localhost
        
        # @app.get("/")
        location / {            # 路径匹配，/ 就是匹配一切请求路径
            root   html;        # 静态资源目录，html就是安装目录下的 html目录
            index  index.html index.htm;    # 默认的首页
        }

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

    }
```

默认情况下，我们访问localhost:80就会被路由到nginx的html目录下：

> *(原飞书截图未迁移，可对照本地文档查看)*



也就是说，要在Nginx部署自己的前端页面，放到html目录即可。





### 后台运行

默认情况下，必须进入Nginx所在的/usr/local/nginx下才能运行nginx命令，例如，我们要停止刚才的服务：

```Shell
cd /usr/local/nginx

sbin/nginx -s stop
```





为了方便以后启动和停止nginx，我们可以把nginx写成一个系统的service脚本。



1). 编写service脚本

首先，在系统目录新建一个`nginx.service`文件，注意文件名`nginx`就是将来的服务名：

```Shell
vim /etc/systemd/system/nginx.service
```

然后，添加下面的内容：

```Shell
[Unit]
Description=The NGINX HTTP and reverse proxy server
After=network.target remote-fs.target nss-lookup.target
Wants=network-online.target

[Service]
# Nginx 主程序路径
ExecStart=/usr/local/nginx/sbin/nginx
ExecReload=/usr/local/nginx/sbin/nginx -s reload
ExecStop=/usr/local/nginx/sbin/nginx -s stop
# 或者用 quit（优雅停止）
# ExecStop=/usr/local/nginx/sbin/nginx -s quit

# 进程管理
Type=forking
PIDFile=/usr/local/nginx/logs/nginx.pid

# 安全加固（推荐）
PrivateTmp=true
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/usr/local/nginx/logs /usr/local/nginx/html

# 如果进程意外退出，自动重启
Restart=on-failure
RestartSec=5s

# 启动超时时间
TimeoutStartSec=30s
TimeoutStopSec=30s

# 运行用户（Nginx 默认是 nobody，如果你配置了其他用户，需要保持一致）
User=root
Group=root

# 环境变量
Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

# 资源限制
LimitNOFILE=65535
LimitNPROC=65535

[Install]
WantedBy=multi-user.target
```



2）加载systemd配置

编写好service文件还要重新加载才能生效：

```Shell
systemctl daemon-reload
```

OK，现在我们的nginx已经成为一个系统服务了。



不过，为了让进程有权限在nginx输出日志，我们把nginx目录权限修改为755：

```Shell
chmod 755 /usr/local/nginx -R
```

现在，我们可以像操作MySQL一样操作nginx服务了。



3). 操作命令

```YAML
# 启动服务
systemctl start nginx

# 查看状态
systemctl status nginx

# 停止服务
systemctl stop nginx

# 重新加载 nginx 配置
systemctl reload nginx


# 开机自启（谨慎）
systemctl enable nginx
```







# 项目部署

在课前资料中，我给大家准备了一个聊天机器人项目：

> *(原飞书截图未迁移，可对照本地文档查看)*

其中包含两部分：

- frontend: 前端

- backend: 后端   

> *(原飞书截图未迁移，可对照本地文档查看)*

前端是纯静态资源，需要基于nginx部署。

后端是python实现，端口是8000

后端依赖于MySQL数据库，数据库名为robot，我们用刚刚安装的MySQL



我们先把robot库创建出来：

```Python
mysql -u root -pMySQL123 -e "CREATE DATABASE IF NOT EXISTS robot"
```







## 后端项目部署

之前我们讲解Linux操作系统时，就提到，我们服务端开发工程师学习Linux系统的目的就是将来我们开发的项目绝大部分情况下都需要部署在Linux系统中。



### 环境准备

在课前资料中，提供了一份后端项目代码：

> *(原飞书截图未迁移，可对照本地文档查看)*



其中有一个.env文件，内容如下：

```YAML
*DEEPSEEK_API_KEY=change-to-your-api-key
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-v4-flash
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root # mysql用户名
MYSQL_PASSWORD=MySQL123 # mysql密码
MYSQL_DB=robot
JWT_SECRET=change-me-to-a-random-secret-string
*
```

你要修改以下几项：

- `DEEPSEEK_API_KEY`: 改成你自己的APi_KEY

- `MYSQL_USER`：改成你的数据库用户名

- `MYSQL_PASSWORD`：改成你的数据库密码





### 部署

将刚刚准备好的`backend`上传到虚拟机：

> *(原飞书截图未迁移，可对照本地文档查看)*



进入backend目录，通过uv下载依赖：

```Python
# 进入目录
cd backend

# 执行sync
uv sync
```

效果：

> *(原飞书截图未迁移，可对照本地文档查看)*





启动项目：

```Python
uv run uvicorn src.main:app --host 0.0.0.0 --port 8000 --reload
```

启动成功后，可以看到运行日志：

> *(原飞书截图未迁移，可对照本地文档查看)*

按下`CTRL`\+ `C`即可终止。



此时访问：http://192.168.150.101:8000/docs即可看到API文档







### 后台运行

默认情况下，运行后的程序会导致控制台阻塞，一直输出日志，不够优雅。



为了方便以后启动和停止项目，我们可以把当前项目写成一个系统的service脚本。



1). 编写service脚本

首先，在系统目录新建一个`robot-api.service`文件，注意文件名`robot-api`就是将来的服务名：

```Shell
vi /etc/systemd/system/robot-api.service
```

然后，添加下面的内容：

```Shell
[Unit]
Description=Robot API Service
After=network.target
Wants=network-online.target

[Service]
# 工作目录（日志会生成在这里）
WorkingDirectory=/root/backend

# 启动命令（建议使用绝对路径）
ExecStart=/root/.local/bin/uv run uvicorn src.main:app --host 0.0.0.0 --port 8000

# 日志输出到工作目录下的 robot.log
StandardOutput=append:/root/backend/robot.log
StandardError=append:/root/backend/robot.log

# 如果程序崩溃，自动重启
Restart=always
RestartSec=10

# 运行用户（安全考虑，不要用 root）
User=root
Group=root

# 环境变量（如果需要的话）
Environment="PATH=/usr/local/bin:/usr/bin:/bin"
Environment="PYTHONUNBUFFERED=1"

# 进程管理
Type=simple
KillMode=process
KillSignal=SIGTERM

# 资源限制（可选）
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```



2）加载systemd配置

编写好service文件还要重新加载才能生效：

```Shell
systemctl daemon-reload
```

OK，现在我们的robot-api已经成为一个系统服务了。



不过，为了让进程有权限在backend输出日志，我们把backend目录权限修改为755：

```Shell
chmod 755 /root/backend -R
```

现在，我们可以像操作MySQL一样操作robot-api服务了。



3). 操作命令

```YAML
# 启动服务
systemctl start robot-api

# 查看状态
systemctl status robot-api

# 停止服务
systemctl stop robot-api

# 开机自启（谨慎）
systemctl enable robot-api
```



## 前端项目部署

前端也在课前资料中提供好了，我们用之前学过的nginx来部署。



### **上传前端资源**

将资料中提供的** ****"资料\\04.课前代码\\robot\\frontend"**** **目录下的**public**目录就是项目的静态资源文件，全部上传到nginx安装目录下的 html 目录中.

> *(原飞书截图未迁移，可对照本地文档查看)*





### **上传配置**

首先，把课前资料提供的nginx.conf复制一份到其它目录：

> *(原飞书截图未迁移，可对照本地文档查看)*

然后修改复制好的这份文件，内容如下：

```Bash
#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;

    server {
        listen       80;
        server_name  localhost;

        location / {
            root   html/public;
            index  index.html index.htm;
        }

        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
        
        location /api/ {
            proxy_pass http://localhost:8000;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
    
            # SSE support
            proxy_buffering off;
            proxy_cache off;
            proxy_read_timeout 300s;
        }
    }
}
```



**将其上传到nginx安装目录下的 conf 目录中, 覆盖原本的nginx.conf文件.**

> *(原飞书截图未迁移，可对照本地文档查看)*



### **重新加载nginx服务的配置文件**

```Shell
#重新加载配置文件
systemctl reload nginx
```





### **访问测试**



**访问：****http://192.168.150.101/login.html**

即可登录注册了：

> *(原飞书截图未迁移，可对照本地文档查看)*

聊天：

> *(原飞书截图未迁移，可对照本地文档查看)*



