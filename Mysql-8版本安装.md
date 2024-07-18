***
1、准备Linux服务器
      操作环境说明：腾讯云Linux服务器
CentOS-7.6

2、下载rmp安装包
官网下载
官网链接：https://dev.mysql.com/downloads/mysql/

rmp包的选择：

        选择 (mysql-8.0.25-1.el7.x86_64.rpm-bundle.tar)

3、MySQL 安装
3.1 检查当前系统是否安装过 MySQL
#安装前先检查下，是否之前安装过mysql服务
[root@worker01 ~]# rpm -qa | grep mysql
> mysql-community-libs-compat-5.7.42-1.el7.x86_64

> mysql-community-common-5.7.42-1.el7.x86_64

> mysql-community-client-5.7.42-1.el7.x86_64

> mysql-community-libs-5.7.42-1.el7.x86_64

> mysql-community-server-5.7.42-1.el7.x86_64
 
如果之前安装过，我们可以通过下面命令来卸载安装包

`[root@worker01 ~]# rpm -e --nodeps 安装包名称`

3.2 将 MySQL 安装包拷贝到/opt/mysql 目录下
#移动安装包到/opt/mysql目录
[root@worker01 ~]# mv mysql-8.0.25-1.el7.x86_64.rpm-bundle.tar /opt/mysql
3.3 解压 MySQL 安装包
#解压安装包

    [root@worker01 ~]# tar -xvf mysql-8.0.25-1.el7.x86_64.rpm-bundle.tar


3.4 在安装目录下执行 rpm 安装命令
按顺序执行下面命令

    rpm -ivh mysql-community-common-8.0.25-1.el7.x86_64.rpm 
    rpm -ivh mysql-community-libs-8.0.25-1.el7.x86_64.rpm
    rpm -ivh mysql-community-libs-compat-8.0.25-1.el7.x86_64.rpm
    rpm -ivh mysql-community-client-8.0.25-1.el7.x86_64.rpm
    rpm -ivh mysql-community-server-8.0.25-1.el7.x86_64.rpm

Tips：按照顺序依次执行安装命令

_如果在安装过程中遇到了缺少依赖的报错，我们可以通过添加 --force --nodeps，来跳过依赖检查，进行强制安装。_

3.5 删除/etc/my.cnf 文件中 datadir 指向的目录下的所有内容
如果之前安装过mysql，datadir目录下会有数据存在，需要清空该目录

查看 datadir 指定的目录
`[root@worker01 mysql]# cat /etc/my.cnf | grep datadir`
`datadir=/var/lib/mysql`
 
#删除 /var/lib/mysql 目录下的所有内容

    cd /var/lib/mysql

#执行rm命令前，一定要查看所在目录的位置
    
    rm -rf ./* 

3.6 初始化数据库
#初始化MySQL数据库

    [root@worker01 mysql]# mysqld --initialize --user=mysql

3.7 查看临时生成的 root 用户的密码
#查看root用户的临时密码

    [root@worker01 mysql]# cat /var/log/mysqld.log | grep 'temporary password'


3.8 启动 MySQL 服务
#启动MySQL服务

    [root@worker01 mysql]# systemctl start mysqld

#查看MySQL服务状态

    [root@worker01 mysql]# systemctl status mysqld


3.9 登录 MySQL 数据库
#使用root的临时密码登入

    [root@worker01 mysql]# mysql -uroot -p临时密码

3.10 修改 root 用户的密码

    mysql> set password = password("新密码");

3.11 开启远程连接(任意ip使用root用户连接)

    mysql> update mysql.user set host='%' where user='root';
    mysql> flush privileges;

4、开放3306端口，重启防火墙

**重要：需要开通云服务器的防火墙端口和云平台的防火墙端口，云平台端口在页面可以直接添加配置**

#服务器开放3306端口

    firewall-cmd --zone=public --add-port=3306/tcp --permanent
    sudo firewall-cmd --zone=public --add-port=3306/tcp --permanent
    sudo firewall-cmd --reload

    netstat -tunlp | grep 3306       --查询端口

 
#重启防火墙

#systemctl restart firewalld

#通过本地工具连接

5、 修改数据库字符编码集
-- 查看数据库字符编码集

`show variables like 'character%';`

-- 修改已存在表的字符编码集

`alter table books character set 'utf8';`

-- 查询已存在表的字符编码集

`show create table mysql.user;`


***
相关命令如下：

`CREATE USER 'root'@'%' IDENTIFIED BY 'root';`
`GRANT ALL PRIVILEGES ON *.* TO 'root'@'%';`
`FLUSH PRIVILEGES;`

`UPDATE user SET authentication_string=PASSWORD('root') WHERE User='root';`
`ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';`

`CREATE USER 'myuser'@'%' IDENTIFIED BY 'myuser';  `

`UPDATE user SET host='%' WHERE User='root';`


`ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY 'password'; `
`FLUSH PRIVILEGES; `

`alter user 'root'@'localhost' identified with caching_sha2_password by 'root';`

`update user set authentication_string=""  where User='root';`


`GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'root' WITH GRANT OPTION`


`netstat -apn`

`download`
`wget https://downloads.mysql.com/archives/get/p/23/file/mysql-8.0.26-linux-glibc2.12-x86_64.tar.xz`
`mysql-5.7.42-1.el7.x86_64.rpm-bundle.tar`

`https://downloads.mysql.com/archives/get/p/23/file/mysql-8.0.25-1.el7.x86_64.rpm-bundle.tar`

`set password = password("root");`
`ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';`
`update mysql.user set host='%' where user='root';`
`flush privileges;`

`sudo firewall-cmd --zone=public --add-port=3306/tcp --permanent`
`sudo firewall-cmd --reload`

`netstat -tunlp | grep 3306`