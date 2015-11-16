### VPS: <br/>
107.170.194.160<br/>

### mysql: <br/>
107.170.194.160:3306<br/>

Check mysql是否启动：<br/>
ps -ef| grep mysql<br/>

重启mysql：<br/>
sudo /etc/init.d/mysql restart<br/>
mysql -u root -p

权限：
create database opencartdb DEFAULT CHARSET utf8 COLLATE utf8_general_ci;<br/>
grant all privileges on opencartdb.* to opencartuser@"%" identified by "opencartuser_s****t" with grant option;<br/>
### PHP:<br/>
检查php是否已经安装，使用php -v<br/>
PHP 目录：<br/>
cd /var/www/<br/>
测试页面：<br/>
http://107.170.194.160/testphp.php<br/>
