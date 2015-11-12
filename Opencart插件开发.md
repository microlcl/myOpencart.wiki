
    关于OpenCart插件开发的相关文档，我找到如下几个，可能不太全面，
希望大家也可以帮助添加一些自己认为不错的文档。


### 1.OpenCart中文手册

    首先这个手册的主要内容不是教你如何开发插件和功能，而是让你作为一个使用者的来了解OpenCart的主要功能和作用，以及如何操作，
我们熟悉整个网站的模板如何添加，商品信息如何操作，地域语言货币之类的如何设置等等。


链接：

[OpenCart中文手册](https://ibm.box.com/s/7eyr6eutmr0ql7o0cb38wgcj6ijeougx)

### 2.OpenCart二次开发手册

    这个文档简单描述了OpenCart的程序架构，开发模式，和各个文件路径，和每个文件的大概作用，大家也可以简单浏览一下。


链接：

[OpenCart二次开发手册](https://ibm.box.com/s/rpumduu5hflxvzzm0f28rfccd5277qmk)

### 3.OpenCart使用技巧

    这本涉及到了OpenCart从使用到开发到部署到安全策略SEO等等各个环节的一些小技巧，可惜是英文。


链接：

[OpenCart使用技巧（上）](https://ibm.box.com/s/pw4zejvwghy2d2x7qzivk9pscylu4q8k)

[OpenCart使用技巧（下）](https://ibm.box.com/s/cx1d9shb59a8se7d60xssref6l3obpxx)


### 4.OpenCart数据字典

    开发过程中可能会用到的一些资料。

链接：

[OpenCart数据字典](https://ibm.box.com/s/vfsyscixtxpidmiusnrlnna7xtxwj1sj)


### 5.快速虚拟MOD（vqmod）

插件的安装和使用中需要用到的一个小工具。

安装方法是：

解压上传vqmod文件夹到opencart网站根目录下

确保 vqmod 和 vqmod/vqcache/ 可写 （服务器是755或777）

确保 /index.php和/admin/index.php 可写

访问 http://你的域名/vqmod/install/ 安装

链接：

[OpenCart专用vqmod 2.5.1](https://ibm.box.com/s/6bsyvo8yu5l2rwkvqzb1rpfnxv7r6r5o)


    看了上面的资料大家可能对OpenCart的插件开发还是一头雾水，所以我建议大家还是实际操作一下。
比如选一个比较小的插件，按照提示把代码覆盖安装在我们的工程底下，通过svn的同期化来比较一下本地修改和服务器代码之间的差别，
这样更加有助于你理解插件是如何运行在整个工程之下的。