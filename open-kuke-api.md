# open-kuke-api

## 签名Sign

### 通过http Header传递验签


headername|sample|Meaning
-|-|-
timestamp | 1588746313| unix时间戳
appid | 716519af-c4c2-11e9-b730-005056ad5561 | 应用ID
sign | ec610f4e3c6a0a3955345995c8975645 | 验签=md5(timestamp+appid)


## 日报表数据回调API

Method|Path|Produces
-|-|-
POST| /api/v1/report/create-daily | application/json

Request JSON 字段说明
name|type|sample|Meaning
-|-|-|-
CityCode | string |B024 | 城市区域编码
CccnCode | string | A02400156 |  经纪人账户
DNU | int | 1 | 新增客户数DayNewUsers
DAU| int | 1 | 日活数DailyActiveUser/访客数UV
PV| int | 1 | 页面浏览量PageView
PhoneCount| int | 1 |  获取手机数
ShareCount | int | 1 |  分享数
FollowupCount | int | 1 |  跟进量
SaleCount| int | 1 |  销售量
DataDate| int | 1 | 数据日期:unix时间戳


Response JSON Code 说明
Result|HTTP Code|Meaning
-|-|-
0 | 200 | 成功
1 | 500 | 服务器错误,需要通知C21技术人员处理
2 | 400 | RquestJSON格式错误

Sample Request
```json
{
	"CityCode": "B024",
	"CccnCode": "A02400156",
	"DNU": 1,
	"DAU": 2,
	"PV": 3,
	"PhoneCount": 4,
	"ShareCount": 5,
	"FollowupCount": 6,
	"SaleCount": 7,
	"DataDate": 8
}
```
Sample Response
```json
{
  "Code": 0,
  "Msg": "succ",
  "Data": null
}
```