##1. 获取除源码之外的各种资源文件

使用apktool将apk反编译得到smali和各种资源文件



打开命令行界面，定位到apktool文件夹，输入以下命令： 
	
	apktool.bat d -f  test.apk  test
	
注：命令中test.apk指的是要反编译的APK文件全名，test为反编译后资源文件存放的目录名称，即为：

	apktool.bat  d  -f  [apk文件]  [输出文件夹]
    
如果你想将反编译完的文件重新打包成apk，那你可以：输入

	apktool.bat  b  test

##2. 获取源码

将要反编译的APK后缀名改为.rar或.zip并解压，得到其中的额classes.dex文件（它就是java文件编译再通过dx工具打包而成的）

将获取到的classes.dex放到dex2jar-0.0.9.15文件夹内，定位到dex2jar.bat所在目录，输入
	
	dex2jar.bat  classes.dex
	
在该目录下会生成一个classes_dex2jar.jar的文件，打开工具jd-gui文件夹里的jd-gui.exe，用该工具打开之前生成的classes_dex2jar.jar文件，便可以看到源码了

##3. 得到完整项目
将1获得的资源文件和2获得的java源码组合，即可得到完整的项目

##4. 工具下载地址

CSDN下载地址

[apktool](http://download.csdn.net/detail/vipzjyno1/7025111)

[apktool for mac](http://download.csdn.net/detail/xue_wei_love/8633211)

[dex2jar](http://download.csdn.net/detail/vipzjyno1/7025127)

[jd-gui](http://download.csdn.net/detail/vipzjyno1/7025145)

[Android反编译工具包](http://download.csdn.net/detail/vipzjyno1/7025729)

官方最新版本下载地址：

[apktool](https://code.google.com/p/android-apktool/downloads/list)

[dex2jar](https://code.google.com/p/dex2jar/downloads/list)

[jd-gui](http://jd.benow.ca)

##注意

	1.因为dex2jar不能正确处理循环，反编译的代码可能会出现问题，需要自行酌情解决
		
	2.由于源码通常会经过混淆，故反编译出的源码阅读会有一定障碍
	
	
##其他资源

[Android APK反编译就这么简单](http://blog.csdn.net/vipzjyno1/article/details/21039349/)

[对某APK的一次分析](http://bbs.pediy.com/showthread.php?p=1074745)
	