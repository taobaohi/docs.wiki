# 安装启动
```shell
# https://dev.mysql.com/doc/mysql-yum-repo-quick-guide/en/
sudo wget https://dev.mysql.com/get/mysql80-community-release-el7-2.noarch.rpm
sudo rpm -Uvh mysql80-community-release-el7-2.noarch.rpm
sudo yum install mysql-community-server
sudo systemctl start mysqld
sudo systemctl status status
```
# 密码
```
sudo grep 'temporary password' /var/log/mysqld.log
mysql -uroot -p
ALTER USER 'root'@'localhost' IDENTIFIED BY 'aaa@aaa';
```
# 密码认证插件
```
# https://dev.mysql.com/doc/refman/5.7/en/validate-password-options-variables.html
$ SHOW VARIABLES LIKE 'validate_password%';

```