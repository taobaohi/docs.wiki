## database design
### time
>
时间是个复杂的概念，原子时与地球自转没有直接联系，由于地球自转速度长期变慢的趋势，**原子时**与**平均太阳时**的差异将逐渐变大，为了保证时间与季节的协调一致，便于日常使用，建立了以原子时秒长为计量单位、在时刻上与"**平均太阳时**"之差小于0.9秒的时间系统，叫做协调世界时，缩写为UTC，缩写来源于英文`CoordinatedUniversalTime`CUT和法文`TempsUniverselCoordonné`TUC。UTC时间是考虑了闰秒的时间。协调世界时与0度经线的平太阳时相差不超过1秒，不考虑夏令时。基于国际原子时，并通过不规则的加入闰秒来抵消地球自转变慢的影响。闰秒在必要的时候会被插入到UTC中，以保证协调世界时UTC与世界时UT1相差不超过0.9秒。

timestamp：与时区无关，可以在连接数据库时设置session的time zone，自动转化所有时区。  
datetime,时间类型，可以把系统时区设置为0时区，数据库时间统一使用UTC:0时间，在写入、更新数据时转化为标准时区时间，显示时转化为系统时区时间。  
bigint: UTC:0时间转化为距1970-1-1的毫秒数，注意Unix timestamp是32bit的距离1970-1-1的秒数。

## install
```shell
## yum install
# https://dev.mysql.com/doc/mysql-yum-repo-quick-guide/en/
sudo wget https://dev.mysql.com/get/mysql80-community-release-el7-2.noarch.rpm
sudo rpm -Uvh mysql80-community-release-el7-2.noarch.rpm
sudo yum install mysql-community-server
sudo systemctl start mysqld
sudo systemctl status status

## docker install
$ mkdir -p /mysql/datadir
$ docker run --name mysql --net=host -v /mysql/datadir:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=mypwd -e "TZ=Asia/Shanghai" -d mysql
```
## mysql cfg
```sql
SELECT User,Password,Host FROM user;
## mysql8
SELECT User,authentication_string,Host FROM user;
## 可以更新为@'%'允许任意ip访问
UPDATE user SET Host=@'%' WHERE User='root' AND Host='localhost';
flush privileges;
## 修改密码
sudo grep 'temporary password' /var/log/mysqld.log
mysql -uroot -p
ALTER USER 'root'@'localhost' IDENTIFIED BY 'aaa@aaa';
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