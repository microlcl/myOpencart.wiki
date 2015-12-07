现在对opencart的二次开发中，许多开发者都使用VQMOD技术来进行。那么什么是VQMOD?

"vQmod™"（又称为虚拟快速Mod）是一個覆盖系统的设计，以避免改变原系统的核心文件，目前已经逐渐成为主流趋势。这个概念很简单，创建xml搜索/替换脚本文件，而不是直接更改核心文件。在页面加载解析为每个源核心文件使用php函数include或require_once来载入脚本文件。当源核心文件需要修改时，会生成一个临时文件。该临时文件在执行过程中取代了原来的核心文件，原来的核心文件是永远不会改变的。

因此，vQmod可在执行过程中不修改任何原本的核心文件，而对于原核心文件产生虚拟改变的效果。

目前vQmod使用xml.

安装VQMOD：
1.[下载VQMOD for opencart 拓展 ](http://www.opencart.com/index.php?route=extension/extension/info&extension_id=19501)，我们目前vqmod的版本为最新的2.1.0.1。

2.下载后解压,将upload文件夹中的所有文件拷贝到opencart项目的根目录，覆盖原来项目中的文件（会覆盖admin\controller\extension和admin\controller\extension）两个文件，建议覆盖前备份。

3.完成步骤2以后，我们就完成了vqmod在opencart上的安装，下面可以进行我们第一个helloWorld的练习：

*以vqmod为基础的插件xml文件必须以".vqmod.xml" 或 ".ocmod.xml" 结尾，这样才能被vqmod机制所识别。

关于vqmod的扩展开发的基本语法可以参考这个文档：[opencart使用vqmod教程](http://www.yunxiu.org/blog/article/4438.htm) 只看"opencart使用vqmod教程" 部分即可，其他部分并不适用于2.1.0.1版本opencart的vqmod。

开发完成插件之后，在后台的扩展功能=》扩展安装中可以安装扩展，在扩展功能=》扩展配置中可以管理扩展插件。
## **注意：在安装或是卸载扩展插件之后，请务必在扩展配置tag中点击刷新，这样配置才会生效，否则有可能不会生效。**

在扩展被安装后，系统会根据扩展xml中的各种操作在system/storage/modification 目录下生成新的对应文件以在项目运行时代替原来代码中的文件，而原本代码中的文件是不做修改的。我们可以在这里对我们的插件进行debug。
