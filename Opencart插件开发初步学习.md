现在对opencart的二次开发中，许多开发者都使用VQMOD技术来进行。那么什么是VQMOD?

"vQmod™"（又称为虚拟快速Mod）是一個覆盖系统的设计，以避免改变原系统的核心文件，目前已经逐渐成为主流趋势。这个概念很简单，创建xml搜索/替换脚本文件，而不是直接更改核心文件。在页面加载解析为每个源核心文件使用php函数include或require_once来载入脚本文件。当源核心文件需要修改时，会生成一个临时文件。该临时文件在执行过程中取代了原来的核心文件，原来的核心文件是永远不会改变的。

因此，vQmod可在执行过程中不修改任何原本的核心文件，而对于原核心文件产生虚拟改变的效果。

目前vQmod使用xml.

安装VQMOD：
1.[下载VQMOD for opencart 拓展 ](http://www.opencart.com/index.php?route=extension/extension/info&extension_id=19501)，我们目前vqmod的版本为最新的2.1.0.1。

2.下载后解压,将upload文件夹中的所有文件拷贝到opencart项目的根目录，覆盖原来项目中的文件（会覆盖admin\controller\extension和admin\controller\extension）两个文件，建议覆盖前备份。

3.完成步骤2以后，我们就完成了vqmod在opencart上的安装，下面可以进行我们第一个helloWorld的练习：

*以vqmod为基础的插件xml文件必须以".vqmod.xml" 或 ".ocmod.xml" 结尾，这样才能被vqmod机制所识别。

下面一个简单的扩展插件：

> <?xml version="1.0" encoding="UTF-8"?>
> <modification xmlns="https://github.com/vqmod/vqmod"
> 	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
> 	xsi:schemaLocation="https://github.com/vqmod/vqmod https://raw.githubusercontent.com/vqmod/vqmod/master/vqmod.xsd">
> 	>
> 	<id>test_for_vqmod</id>
> 	<version>1.0.0</version>
> 	<vqmver>2。5。1。6</vqmver>
> 	<author>gongbf</author>
> 	<file name="catalog/view/theme/default/template/common/header.tpl">
> 		<operation>
> 			<search position="after">                                             
>                 <![CDATA[
>                   <li><a href="<?php echo $login; ?>"><?php echo $text_login; ?></a></li>
>                 ]]>
> 			</search>
> 			<add>
>                 <![CDATA[
>            <li><a href="">hello world!</a></li>
>                 ]]>
> 			</add>
> 		</operation>
> 	</file>
> </modification>
