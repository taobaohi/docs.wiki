## database design
### time
>
时间是个复杂的概念，跳跃原子时(SAT)、民用格林尼治时间(GMT Greenwich Mean Time)、世界时(UT Universal Time)、协调世界时UTC。 
>
SAT:国际原子时  
>
原子钟，是一种计时装置，精度可以达到每2000万年才误差1秒,目前世界上最准确的计时工具就是原子钟。
人们平时所用的钟表，精度高的大约每年会有1分钟的误差，这对日常生活是没有影响的，但在要求很高的生产、科研中就需要更准确的计时工具。直到上世纪20年代，最精确的时钟还是依赖于钟摆的有规则摆动。取代它们的更为精确的时钟是基于石英晶体有规则振动而制造的，这种时钟的误差每天不大于千分之一秒。   
>
UT/GMT:世界时/格林尼治平太阳时
>
Greenwich Mean Time
以地球自转为基础的时间计量系统。 
格林尼治平太阳时间，是指格林尼治所在地的标准时间，也是表示地球自转速率的一种形式。地球自转的角度可用地方子午线相对于地球上的基本参考点的运动来度量。为了测量地球自转，人们在地球上选取了两个基本参考点：春分点（见分至点）和平太阳点，由此确定的时间分别称为恒星时和平太阳时。 
>
世界时，即格林尼治平太阳时，是表示地球自转速率的一种形式。由于地球自转速率曾被认为是均匀的，因此在1960年以前，世界时被认为是一种均匀时。Newcomb所提出的世界时定义就是以此为基础的。现已证实，地球自转实际上是不均匀的，所以世界时是一种非均匀时，它与原子时或力学时都没有任何理论上的关系，只有通过观测才能对它们进行比较。这样，世界时的定义主要应该是表示它与地球自转速率的关系。 
>
恒星时与地球自转的角度相对应，这虽然符合以地球自转为基础的时间计量标准的要求，但不能满足日常生活和科学应用的需要。因此，又选用了以真太阳周日视运动的平均速度为基础的平太阳时。因为地球公转轨道是椭圆的，所以真太阳的视运动是不均匀的（或真太阳时是不均匀的）。为了得到以真太阳周日视运动为基础、同时又与其不均匀性无关的时间计量系统，纽康在十九世纪末引进了一个假想的参考点——**平太阳**。它在天赤道上作匀速运动，其速度与真太阳的平均速度相一致，其赤经用一个约定的表达式来确定，并规定平太阳赤经与太阳平黄经相差应尽量小。用**平太阳假想点**作为基本参考点来规定的时间，称为平太阳时。
>
UTC：协调世界时 
>
原子时与地球自转没有直接联系，由于地球自转速度长期变慢的趋势，**原子时**与**平均太阳时**的差异将逐渐变大，为了保证时间与季节的协调一致，便于日常使用，基于国际原子时，并通过不规则的加入闰秒来抵消地球自转变慢的影响。闰秒在必要的时候会被插入到UTC中，以保证协调世界时UTC与世界时UT1(0度经线的平太阳)相差不超过0.9秒。做协调世界时，缩写为UTC，其缩写来源于英文`CoordinatedUniversalTime`CUT和法文`TempsUniverselCoordonné`TUC。UTC时间是考虑了闰秒的时间。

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