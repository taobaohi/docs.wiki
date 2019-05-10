# install
```shell
# https://dev.mysql.com/doc/mysql-yum-repo-quick-guide/en/
sudo wget https://dev.mysql.com/get/mysql80-community-release-el7-2.noarch.rpm
sudo rpm -Uvh mysql80-community-release-el7-2.noarch.rpm
sudo yum install mysql-community-server
sudo systemctl start mysqld
sudo systemctl status status
```
## yum install
```shell
$ mkdir -p /mysql/datadir
$ docker run --name mysql --net=host -v /mysql/datadir:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=c21mysql2019 -e "TZ=Asia/Shanghai" -d mysql
```
## 远程登录
```sql
SELECT User,Password,Host FROM user;
## mysql8
SELECT User,authentication_string,Host FROM user;
## 可以更新为@'%'允许任意ip访问
UPDATE user SET Host=@'%' WHERE User='root' AND Host='localhost';
flush privileges;
```
## 修改密码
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
## CREATE TABLE
```sql
CREATE TABLE `db_name`.`hdic_county` (
  `city_id` bigint(20) DEFAULT NULL COMMENT '市id',
  `county_id` bigint(20) NOT NULL COMMENT '区县id',
  `county_name` varchar(255) DEFAULT NULL COMMENT 'varchar(100)',
  `county_latitude` float DEFAULT NULL COMMENT 'float',
  `create_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '时间',
  `create_timestamp` timestamp(14) default current_timestamp comment '时间戳'
  PRIMARY KEY (`county_id`),
  UNIQUE KEY `hidc_county_county_id_uindex` (`county_id`),
  KEY `hidc_county_hdic_city_city_id_fk` (`city_id`),
  CONSTRAINT `hidc_county_hdic_city_city_id_fk` FOREIGN KEY (`city_id`) REFERENCES `hdic_city` (`city_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='县(地区、自治州)';

-- varchar(max_len)
/*
variable-length strings: total length of all columns should be less than 65,535 bytes.
data maximum length is 65,533 bytes;
VARCHAR values are stored as a 1-byte or 2-byte length prefix plus data.
2-byte=2^16-1=65536-1,==>maximum size (65,535 bytes).
*/
-- charset-unicode 
/*
https://dev.mysql.com/doc/refman/5.7/en/charset-unicode.html
utf8mb4: A UTF-8 encoding of the Unicode character set using one to four bytes per character.
utf8mb3: A UTF-8 encoding of the Unicode character set using one to three bytes per character.
utf8: An alias for utf8mb3.
ucs2: The UCS-2 encoding of the Unicode character set using two bytes per character.
utf16: The UTF-16 encoding for the Unicode character set using two or four bytes per character. Like ucs2 but with an extension for supplementary characters.
utf16le: The UTF-16LE encoding for the Unicode character set. Like utf16 but little-endian rather than big-endian.
utf32: The UTF-32 encoding for the Unicode character set using four bytes per character.
*/
```