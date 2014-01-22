下面的文档将介绍如何安装LTP

## 获得LTP

作为安装的第一步，你需要获得LTP。LTP包括两部分，分别是项目源码和编译好的模型文件。你可以从以下链接获得最新的LTP项目源码。

* Github项目托管：[https://github.com/HIT-SCIR/ltp/releases](https://github.com/HIT-SCIR/ltp/releases)

同时，你可以从以下一些地方获得LTP的模型。

* [百度云](http://pan.baidu.com/share/link?shareid=1988562907&uk=2738088569)
* 当前模型版本3.1.0


## 安装CMake

LTP使用编译工具CMake构建项目。在安装LTP之前，你需要首先安装CMake。CMake的网站在[这里](http://www.cmake.org)。如果你是Windows用户，请下载CMake的二进制安装包；如果你是Linux，Mac OS或Cygwin的用户，可以通过编译源码的方式安装CMake，当然，你也可以使用Linux的软件源来安装。

## Windows(MSVC)编译

第一步：构建VC Project

在项目文件夹下新建一个名为build的文件夹，使用CMake Gui，在source code中填入项目文件夹，在binaries中填入build文件夹。然后Configure -> Generate。

![win-cmake](http://ir.hit.edu.cn/~yjliu/image/2013-7-12-cmake-win-setup.png)

或者在命令行build 路径下运行

	cmake ..

第二步：编译

构建后得到ALL_BUILD、RUN_TESTS、ZERO_CHECK三个VC Project。使用VS打开ALL_BUILD项目，选择Release方式构建项目。

(注：由于boost::multi_array与VS2010不兼容，并不能使用Debug方式构建项目。)

## Linux，Mac OSX和Cygwin编译

Linux、Mac OSX和Cygwin的用户，可以直接在项目根目录下使用命令


	./configure
	./make


进行编译。

## 简单地试用

编译成功后，会在./bin文件夹下生成如下一些二进制程序：

| 程序名 | 说明 |
| ------ | ---- |
| ltp_test | LTP调用程序 |
| ltp_server* | LTP Server程序 |

在lib文件夹下生成以下一些静态链接库(**)

| 程序名 | 说明 |
| ------ | ---- |
| splitsnt.lib | 分句lib库 |
| segmentor.lib | 分词lib库 |
| postagger.lib | 词性标注lib库 |
| parser.lib | 依存句法分析lib库 |
| ner.lib | 命名实体识别lib库 |
| srl.lib | 语义角色标注lib库 |

同时，在tools/train文件夹下会产生如下一些二进制程序：

| 程序名 | 说明 |
| ------ | ---- |
| otcws | 分词的训练和测试套件 |
| otpos | 词性标注的训练和测试套件 |
| otner | 命名实体识别的训练和测试套件 |
| lgdpj | 依存句法分析训练和测试套件 |
| lgsrl | 语义角色标注训练和测试套件 |

* (注*：在window版本中ltp_server、Maxent、SRLExtract、SRLGetInstance并不被编译。)
* (注**：window下产生的静态库的后缀是.lib，linux下产生的静态库的后缀是.a)