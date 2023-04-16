- 功能介绍：获取token
- 测试地址：http://dev.equicap.com/api/token
- 线上地址：http://api.equicap.com/api/token

- 请求方式：POST
- 请求参数：

| 名称 |	类型|	必填|	示例值|	参数说明|
| ----- | ----- | ----- | ----- | -----  | 
| app_id | string | 是 | - | APPID  | 
| secret | string | 是 | - | secret  |  

- 返回示例：
正确返回示例

````       
{
    "code": 200,
    "msg": "success",
    "data": "de856c672fbf6d33c781f93d8aba27cd47a6" // token
}

````



