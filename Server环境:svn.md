Welcome to the myOpencart wiki!

### opencart<br/>
http://www.opencart.com/<br/>

### svn:<br/>
svn://107.170.194.160/eCommerce<br/>

创建svn repo的命令：<br/>
========================================<br/>
cd /opt/svndata<br/>
mkdir cms<br/>
svnadmin create /opt/svndata/cms<br/>

root@easteamgeek:/opt/svndata/cms/conf# vi passwd<br/>
<br/>
[users]<br/>
lichlei = ***secret<br/>
duxiongli = ***secret<br/>
wangweijie = ***secret<br/>
gongbinfeng = ***secret<br/>
siheng = ***secret<br/>
</br>
//svnserve -d -r /opt/svndata/cms<br/>
//svnserve -d --list-port 3689 -r /opt/svndata/cms  <br/>
//svnserve -d --listen-port 3689 -r /opt/svndata/cms<br/>

root@easteamgeek:/opt/svndata/cms# mkdir project<br/>
root@easteamgeek:/opt/svndata/cms# svn import project/ file:///opt/svndata/cms/project  -m "initial cms import"<br/>

cd /opt/svndata/cms/conf<br/>
vi svnserve.conf<<br/>

// uncomment the lines below:<br/>
anon-access = none<br/>
auth-access = write<br/>

password-db = passwd<br/>

//svn restart<br/>
svnserve -d -r /opt/svndata<br/>

========================================
重启svn server:<br/>
root@easteamgeek:/opt/svndata/cms/conf# ps -ef | grep svn | grep -v grep<br/>
root     25516     1  0 03:59 ?        00:00:00 svnserve -d -r /opt/svndata<br/>

kill 25516<br/>

//svn restart<br/>
svnserve -d -r /opt/svndata<br/>


