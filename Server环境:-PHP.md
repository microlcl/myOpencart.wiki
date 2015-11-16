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
create database inst4team;<br/>
grant all privileges on inst4team.* to user_team@"%" identified by "teamsecret" with grant option;<br/>
use inst4lichlei;<br/>
create database db2wordpress;<br/>
grant all privileges on db2wordpress.* to user_wordpress@"%" identified by "teamsecret" with grant option;<br/>
create database db4store;<br/>
grant all privileges on db4store.* to user_store@"%" identified by "storesecret" with grant option;<br/>

### PHP:<br/>
检查php是否已经安装，使用php -v<br/>
PHP 目录：<br/>
cd /var/www/<br/>
测试页面：<br/>
http://107.170.194.160/testphp.php<br/>
