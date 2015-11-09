本地run步骤：

*所需软件下载：[ide and env](http://pan.baidu.com/s/1gdmA8qZ)

_*本文档搭建环境：_

 _win7 X64;_

 _Wampserver 2.5;_

 _eclipse-php-mars-1;_

 _opencart-2.1.0.1;_


### 1.安装php运行环境Wampserver（Apache + Mysql + php5.5.12）.

打开压缩包中的wampserver2.5-Apache-2.4.9-Mysql-5.6.17-php5.5.12-64b.exe 进行安装，一路next。

安装过程中会弹出一个界面，让你选择默认浏览器。

安装结束时会让你填写STMP server 和邮箱。这里先不设置。

安装完成后后选择打开Wampserver，在windows右下角应用标识区里面会出现Wampserver的标志。刚开始为红色，随着apache服务器和mySql服务的启动会变成黄色，最后变成绿色。当变成绿色时，说明整个环境已经就绪。若标志停留在黄色或者红色，请检查本机80端口和3306端口是否被占用以及本地是否已经开启mySql服务，若已经开启，请关闭在这里使用Wampserver的mySql服务。确认完毕后点击Wampserver标志，选择restart all services 重试。

当Wampserver启动完毕，访问http://localhost/ 即可对Wampserver进行操作。

### 2.在本地安装openCart，搭建数据库环境。

解压压缩包中的opencart-2.1.0.1.zip。其中upload文件夹是opencart的所有代码以及安装脚本。

在C:\wamp\www路径下新建一个文件夹，这里我们统一取名opencart。 将解压得到的upload目录下的所有文件和目录全部拷贝到刚刚新建立的opencart目录下（C:\wamp\www\opencart）.随后将C:\wamp\www\opencart\config-dist.php 文件重命名为config.php,将C:\wamp\www\opencart\admin\config-dist.php 同样重命名为config.php。

 接下来进行OpenCart的安装:

1. 打开浏览器,在地址栏上输入http://localhost/opencart/,进入opencart的安装页面，点击continue 进入下一步。

2. 此时进入Pre-Installation页面。若Pre-Installation 页面显示所有配置都已经完成每个项目右边都是绿色小勾，继续点击continue 进入下一步。若cURL那里显示配置不成功，点击Wampserver图标，PHP=>PHP extensions 将php_curl勾上，然后restart all services 重试。

3. 此时进入Configuration页面，配置数据库以及opencart后台管理的admin账号。

首先新建一个浏览器页面，访问http://localhost/，在右下角的Your Aliases菜单进入phpmyadmin，为opencart新建一个数据库。

进入phpmyadmin后，点击页面中上方Databases tab,进入创建数据库界面。在 Create database 下方输入要新建的数据库名，我们这里统一设置为opencartdb,后面的Collation选择utf8-general_ci,然后点击create 创建。创建成功后，左边的数据库列表会显示opencartdb。

创建完成后回到Configuration页面,在Database域输入opencartdb，统一把数据库名定为opencartdb。第2部分的username和password是设置管理员的账户和密码,我们暂时都设置为admin。其他不做修改。点击continue。

4.安装完成后，会进入Installation complete 页面，并且提示你删除C:\wamp\www\opencart\intsall 文件夹 。因为它已经没用了。

此时我们本地已经可以尝试访问本地opencart的前台：http://localhost/opencart/  以及后台：http://localhost/opencart/admin/

### 3.将本地opencart项目导入eclipse

1.打开eclipse for php,因为php支持热部署,所以我和weijie都觉得直接把workspace设在C:\wamp\www 最方便，在eclipse中的任何改动马上就能生效。因此我们暂且把eclipse的workspace设置为C:\wamp\www。

2.随后，新建一个php project，project name写opencart，eclipse就会将C:\wamp\www下的opencart项目所有资源读取，导入成功。
